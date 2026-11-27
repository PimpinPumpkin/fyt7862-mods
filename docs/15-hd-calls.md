# 15 - HD (wideband) Bluetooth calls + wireless ADB without the USB port

Callers said we sounded far away and muffled, like an old pre-HD call. Part of that is mic placement, but
the big one was that **every call was forced to 8 kHz narrowband (CVSD)**. One property fixes it. Tested
on a rooted 7862 (6315, Android 10): the person on the other end said it sounded way better.

## Why calls were narrowband

The FYT's phone side is **not** a sealed BT module. It is a userspace Bluetooth stack running on Android:
`/system/bin/blink` (version string `BLINK_2161_V5.0_RELEASE`, `sys.fyt.bt_version`), launched from
`/oem/bin/blink`. It has full mSBC (wideband, 16 kHz) support built in, but ships with it **off**:

- It sends `AT+BRSF=127` with no codec-negotiation bit and never sends `AT+BAC`, so the phone can only
  pick CVSD. (Seen in a Pixel btsnoop: the phone advertises wideband, the head unit never asks.)
- It also sends `AT+NREC=0`, which turns off the phone's own echo cancel / noise reduction. That is
  expected, since blink does its own (WebRTC-based AEC/NS/AGC).

Why FYT leaves it off is a guess: older or cheap phones handle mSBC badly (garbled or robotic audio,
dropped SCO), and WiFi/BT share one radio on these units, so packet loss is more audible in wideband. CVSD
works with everything, so it is the safe default.

## The fix (root)

```sh
su -c setprop persist.blinkbt.msbc 1
```

blink watches this property. Its watchdog logs `cvsdormsbc(0 1) change ,so reboot blink` and restarts
itself, so no reboot is needed. It persists across reboots.

Undo:

```sh
su -c setprop persist.blinkbt.msbc 0
```

## Verify it worked

blink logs to logcat under the tag `blink`:

```sh
adb logcat -s blink | grep -E 'SCOTYPE|ESCO msbc|SCOR|SCOP'
```

| When | Narrowband (stock) | Wideband (fixed) |
|---|---|---|
| blink startup line | `... SCOTYPE(0) ...` | `... SCOTYPE(1) ...` |
| Call audio connects | (no msbc line) | `dm_sync_hci_conn_request ESCO msbc(1 2)` |
| SCO PCM rate during call (`SCOR`/`SCOP`) | ~16000 byte/s (8 kHz) | ~32160 byte/s (16 kHz) |

If the phone refuses mSBC, it falls back to CVSD on its own; you will just see the narrowband numbers.

To see the startup line without rebooting, kill blink's child process. The parent respawns it:

```sh
su -c 'kill $(pidof blink | tr " " "\n" | sort -n | tail -1)'
```

## Road test results

Tested in the Outback with mSBC on, mic gain **5**, and the **external** stock puck mic (plugged into the
mic jack, not the head unit's built-in mic) taped into the **top-left corner of the windshield**. The
built-in mic was not tested; it is probably worse, since it sits in the dash near the AC vents and fan. We drove around the city and at 70 mph on the highway, with the listener on the other
end at home:

- A **huge improvement** over stock. Callers can still hear the engine under hard acceleration and cars
  passing, but it is not bad. It is slightly worse than a 2018 Outback's factory CarPlay, which is a good
  result for a head-unit kit mic.
- **CarPlay calls go through blink too.** Before this fix, CarPlay calls sounded 8 kHz. With
  `persist.blinkbt.msbc=1` they sound HD (checked parked). So CarPlay call audio is carried by blink's
  HFP/SCO link, and the msbc and AEC settings here apply to both CarPlay and plain BT calls.
- **Faint echo on the far end.** On a plain Bluetooth call (not CarPlay) at highway speed, the person on
  the other end could occasionally hear their own voice come back quietly, on a delay. That is the car speakers leaking into the car mic past blink's echo canceller.
  It was quiet enough to ignore. If it bothers you, lower the call volume a notch first, then try tuning
  `persist.btaec.delay` (see below).
- Phone compatibility, the likely reason FYT ships mSBC off, was not an issue with an iPhone 15.

## Other knobs blink reads

All are `persist.*` props read at blink startup. Unset means the built-in default.

| Prop | What | Seen on unit |
|---|---|---|
| `persist.blinkbt.msbc` | 1 = mSBC wideband calls | unset (= CVSD) |
| `persist.btmic.gain` | Call mic gain. Also the hidden "MIC增益" slider in Settings. 7 = 1.6x digital | 7 |
| `persist.btspk.gain` | Call speaker gain | unset |
| `persist.btaec.switch` | blink's echo canceller on/off (`sys.btaec.switch` too) | unset (on) |
| `persist.btaec.delay` | AEC delay (ms) | unset (10) |
| `persist.blinkbt.a2dp.codec` | A2DP codec (aac/ldac flags in startup line) | unset |

During a call it logs `Aec mic(...) delay(...) aec(1) noice(3) agc(2) ...`, which shows the live
processing settings.

Mic gain 5 worked well on the road (7 boosts road noise and can clip). Wideband fixes the muffled sound;
mic position fixes the "far away" sound.

Echo tuning, if the far end hears itself: the log line during a call showed `delay(0)` even though the
startup default is 10. Try `setprop persist.btaec.delay` at 20, 40, then 60, restarting blink and making a
test call each time; keep whichever value makes the echo quietest. `persist.btaec.switch 0` turns AEC off
entirely, which only makes sense as a diagnostic.

Noise suppression runs at WebRTC level 3 (the most aggressive, `noice(3)` in the log) and no prop for it
was found. If callers hear a "swooshy" or underwater sound when you accelerate, lowering it would mean
patching the binary.

Config files, for reference: `/system/res/bluetooth/blink_config.ini` (the AT-style command/indicator
table between the SYU apps and blink), `/data/blink/bt_conf.ini` (local name + pair list),
`/data/blink/.BLINKAECLICENSE`.

## Wireless ADB when the rear USB is buried

If the 4-pin USB lead (the only one that does Device mode, see [12](12-newer-builds-and-second-units.md))
is tucked behind the dash, turn on ADB over WiFi from the unit itself:

1. Install **Termux** (F-Droid or GitHub `arm64-v8a` APK, **not** the old Play Store build).
2. In Termux, run `su` by itself first and grant it in Magisk. The prompt must change from `$` to `#`.
   Without root, `setprop` / `stop` / `start` show "No command found".
3. Run:

   ```sh
   setprop persist.adb.tcp.port 5555
   setprop service.adb.tcp.port 5555
   stop adbd; start adbd
   ifconfig wlan0          # note the inet addr
   ```

4. From the PC on the same network: `adb connect <ip>:5555`.

`persist.adb.tcp.port` survives reboots, and adbd listens on whatever network the unit joins. Note that
anyone on that network can connect, so avoid public WiFi. Driveway WiFi is flaky; a phone hotspot that both
the unit and the laptop join works better.

# Roadmap

Our MeshCore fork for the ELECROW ThinkNode M5, M1 and M6 and the Seeed
SenseCAP Solar, branch `meshcore_obook` of obook/MeshCore. It is the
official `dev` branch plus the changes below, built as the companion
Bluetooth firmware (`ThinkNode_M5_companion_radio_ble`,
`ThinkNode_M1_companion_radio_ble`), the M1 USB companion
(`ThinkNode_M1_companion_radio_usb`) and the M6 and Solar repeaters
(`ThinkNode_M6_repeater`, `SenseCap_Solar_repeater`).

Only `meshcore_obook` is built and flashed. Each upstream PR has its own
branch, started from the official `dev`, then merged into
`meshcore_obook`. Test the same commit on the M1, then the M6, then the
Solar after a few days without errors on the M6.

## Done

- [x] Adafruit GFX pinned to 1.12.6, as in the official v1.18.0 binary
- [x] The radio's own partition table, so the app image can be flashed
  alone without losing the identity key, contacts and channels
- [x] EU summer time and battery percentage on the screen (PR #3744,
  replaced by #3964 for summer time only; the percentage stays in the fork)
- [x] Time zone UTC+1 by default
- [x] The clock no longer goes back at boot (PR #3741)
- [x] M5 GPS switch: it cuts the GPS power by itself, so the firmware
  does nothing (PR #3748 closed)
- [x] Short sleeps when the phone disconnects (upstream PR #1686, not
  merged yet)
- [x] The sleep checks whether the GPS really runs, not the app setting
- [x] CPU at 80 MHz
- [x] The firmware version carries the git commit (`v1.18.0-<commit>`)
- [x] M1: same clock, time zone, battery percentage and version as the M5
- [x] M1: the sleep cycle no longer cuts a phone that is still pairing
- [x] The node name sits under the date, out of the title bar where the
  battery percentage covered it
- [x] M1: the USB build gets the same screen settings and the GPS (PR
  #3929, merged)
- [x] M6: LEDs and button as in the Elecrow manual, plus a short red flash
  every 3 s on battery (PR #3928)
- [x] M6: the I2C bus is freed at boot, after a reset left the RTC holding
  it (PR #3926, merged)
- [x] M6: watchdog. Upstream now has a 30 s watchdog for every nRF52
  board, so our 90 s one is gone (PR #3927 closed)
- [x] M6: a short red flash every second while the sun charges, steady red
  on USB only. The manual's steady light stayed on for seconds at a time
  under changing light. Added to #3928 as its last commit on 2026-12-10
- [x] M6 repeater: a double-click saves the GPS position and sends a
  zero-hop advert, a triple-click turns the GPS on or off
- [x] M1 USB: beeps and wakes the screen on new messages. Over USB the
  radio always looks connected to an app, so it did neither (PR #4072)
- [x] The backlight setting for messages also lights on channel messages
  (PR #4074)
- [x] E-ink: accented letters show without their accents instead of
  vanishing, emoji show as "?" (PR #4075)
- [x] Periodic GPS: a first fix that takes more than 5 minutes now sets the
  clock (PR #4218). Checked on the Solar on 2026-12-27, with the limit cut
  to 20 s
- [x] M6 and Solar repeaters: `ver` shows the git commit, like the M1

## To check on the hardware

- [ ] Phone disconnected for over a minute, GPS off: the M5 sleeps 12 s,
  wakes 3 s, and MeshVox reconnects
- [ ] Battery life at 80 MHz, against the 8 hours measured on 0558a0e3
  with the GPS off
- [x] Bluetooth, LoRa and the screen still work normally at 80 MHz
- [x] M1 and M5 exchange adverts and direct messages over LoRa
  (v1.18.0-be405ddc). Each radio needs the other's advert before it can
  read its messages
- [ ] M1: pair a phone (PIN 123456) more than a minute after boot
- [ ] M1: clock, time zone and battery percentage on the screen
- [ ] M6: current after a short press on a powered-off board, against a
  normal power off (the radio must sleep in both cases)
- [ ] M6: a short press on battery, in the dark, keeps the board off (the
  charger status pin has no internal pull-up at boot)
- [ ] M6: BLE OTA update with the watchdog running
- [ ] M6: double-click outdoors, with a GPS fix
- [ ] M6: solar only, under changing light: the red LED flashes every
  second and never stays lit (`power` shows `solar_chg:yes`)

## To do

Next, in this order (decided 2026-12-10): the M6 DC/DC converter (check
the inductor first), the M6 double-click without a GPS, the missing
`initiateShutdown()`, then the M1 `gps_switch` PR. Meanwhile, answer the
reviews of #4072, #4074, #4075 and the #1686 comment.

- [ ] The M5 never sleeps while the phone stays connected
- [ ] M1: the short sleep cycle saves nothing, since `sleep()` on the
  nRF52 only waits for the next interrupt
- [ ] The light follows the screen again, so the brightness knob has time
  to act (commit bdaf7613, branch `m5-avant-rebase`). Until then:
  `set ui.backlight_delay 15`, and `set ui.backlight_on_keys 1` so both
  side buttons light it
- [ ] Merge the official `dev` into `meshcore_obook` from time to time
- [ ] Follow PRs #3741, #3964, #4072, #4074, #4075, #4218 and #1686: once
  they are merged upstream, take the upstream version when merging `dev`.
  For #4072, also drop our first beep code (new UI only,
  `CAN_TELL_APP_CONNECTED`)
- [ ] Once #3964 is merged: replace `UI_CLOCK_EU_DST` with
  `-D UI_CLOCK_DST=1` in the fork's M1 and M5 builds
- [ ] PR #3928 (M6) is on hold: the maintainer wants LEDs and buttons
  shared across boards, after the UI refactor
- [ ] M6: the DC/DC converter is never enabled (`begin()` calls
  `NRF52Board::begin()`, not `NRF52BoardDCDC::begin()`). Check first that
  the PCB has the DC/DC inductor, for example in Meshtastic
- [x] M6: from a powered-off board, a double reset may not open the UF2
  drive; plug the USB first. Noted in the M6 notes
- [ ] M6: skip the double-click when no GPS was detected
  (`sensors.isGPSDetected()`)
- [ ] M6: `initiateShutdown()` is declared but never defined, so turning
  on `NRF52_POWER_MANAGEMENT` would fail to link (also upstream)
- [ ] Upstream PR: the M6 double and triple click, on hold like #3928
- [ ] Upstream PR: the M1 read-only `gps_switch` custom var (check how the
  official app lists custom vars first)

## Flashing the M5

Take a full 4 MB backup, then write only the app image at 0x10000:

    esptool.py --chip esp32s3 -p /dev/ttyUSB0 -b 230400 read_flash 0 0x400000 backup.bin
    esptool.py --chip esp32s3 -p /dev/ttyUSB0 -b 230400 write_flash 0x10000 .pio/build/ThinkNode_M5_companion_radio_ble/firmware.bin

Do not use `pio run -t upload`, which also rewrites the bootloader and
the boot selection, nor the `-merged.bin` image, which erases the
Bluetooth pairing. Keep the backup out of git: it holds the private key.
At 460800 baud the backup read failed once with "Corrupt data".

## Flashing the M1

On the M1, `pio run -t upload` writes the app over USB and leaves the
bootloader alone:

    pio run -e ThinkNode_M1_companion_radio_ble -t upload --upload-port /dev/ttyACM0

The serial bootloader cannot read the flash back, so there is no backup
step. A double press on reset opens the UF2 drive instead, where you can
copy `firmware.uf2` (built with `-t create_uf2`).

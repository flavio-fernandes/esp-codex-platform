# ESP identity, backups and flashing

Hold the approved slot first. Identify **before writing**:

```sh
ssh bench-agent flash-esp SLOT4 flash-id
ssh bench-agent flash-esp SLOT4 chip-id
```

SLOT4 is an example, not blanket authorization. Check the chip and flash capacity
against the build target. The helper also runs identity before every read/write
and refuses images exceeding capacity. Back up an unknown board privately:

```sh
umask 077
ssh bench-agent esp-save SLOT4 > before.bin.part && mv before.bin.part before.bin
```

Omitting SIZE reads detected flash size (or ALL if unavailable); explicit SIZE
accepts decimal, `0x` hex (1 byte to 1 GiB) or ALL. Backup begins at zero and may contain credentials.
Stop on failure; a partial file is not a backup. Never publish it or place it in
the repository. Use a single **merged image at 0x0** containing bootloader,
partition table and application:

```sh
sha256sum firmware.factory.bin
ssh bench-agent flash-esp SLOT4 write-flash 0x0 < firmware.factory.bin
ssh bench-agent serial-wait SLOT4 30 'HELLO 5678'
```

Replace the nonce for every build. Do not flash an app-only `firmware.bin` at
zero; do not invent an erase or arbitrary esptool verb. The flash helper pauses
only this slot, takes its lock, uses reset-aware esptool and resumes the owner.
Inspect fresh logs and a display photo; programming success is not boot proof.

## DTR/RTS and native USB

For ESP UART bridges the serial owner sets DTR/RTS **deasserted before open**,
then holds the tty open once per attach. It does not intentionally reset on open;
Linux can still pulse the lines. Connecting/disconnecting serial clients does
not reopen or reset the board. `reset SLOTn` is an explicit UART EN pulse and is
unsupported for native USB. RP2 has the opposite DTR requirement; never apply
ESP modem-line policy to it.

Native-USB ESP (including S3) can change tty during flashing or remain in ROM.
Monitoring defaults off (`monitor=auto`); only an administrator who has verified
safe behavior should configure `monitor=on`. Missing serial output under this
policy is not itself a failure. The helper re-resolves the same USB port path,
uses bounded reset-aware retries and settling time, and reports an application
that never returns as 71 after a write. No client-side retry loops or manual
GPIO BOOT/EN forcing. For failures capture health/status/tail; request physical
recovery if required. Never bypass the restricted interface.
Do not infer an ESP chip from a USB-UART bridge, or infer a board from the last
slot logs. A native USB board can appear as `kind=unknown` in its application
and `esp-usb` in ROM. If a MagTag (ESP32-S2) cannot be identified remotely, have
the operator hold BOOT/DFU, tap RESET, then release BOOT/DFU. Recheck `status`
and use `flash-id` only after `esp-usb` appears. The probe can reset the board
back into its application. `esp-save`/`write-flash` run their own identity
probe first; a successful identity line does not mean the USB tty survives
that probe. If the tty disappears before the data phase, stop, discard any
partial backup, and recheck the slot. Do not use repeated `flash-id` calls to
check ROM readiness; use `status` so the check itself doesn't reset it. For a
MagTag that drops out of ROM during the flash helper's preflight, have the
operator keep the physical BOOT button held through a single approved write
so it re-enters ROM after the probe's watchdog reset. The final watchdog reset
can also land in ROM. An ESP32-S2 app that logs over USB-CDC keeps USB VID:PID
`303a:0002`, the same as ROM download mode, so the ID cannot tell them apart.
After a write the helper decides by application output: on a `monitor=on` slot
a printing app gives rc 0 plus a note. rc=71 "only 303a:0002 is there" means
no output was seen, often only because the slot is not monitored. Check the
fresh display marker or another build-specific behavior before asking for a
physical reset. A fresh app log or marker is stronger evidence than the USB ID.
Do not use `flash-id` to exit ROM. `usb-reset` can re-enumerate the port without
resetting the MCU or cycling VBUS. If independent checks establish the board
is stuck in download mode, request a physical reset or cold boot with BOOT
released rather than another flash or a shared-hub reset. If
`usb-reset` refuses a mass-storage interface, do not bypass it: CircuitPython
and UF2 bootloaders can expose USB storage.

For MagTag e-paper bring-up, identify the panel revision independently of the
ESP32-S2 and flash size. The original uses GDEW029T5/IL0373 (ESPHome documents
`gdew029t5`, with GPIO5 `inverted: true` because the original BUSY is active
low); later panels use SSD1680, with panel-specific offsets. Do not assume a
generic 2.9-inch Waveshare model is equivalent. A completed flash or
black e-paper alone is not proof that the display lambda drew the new frame.
After a physical reboot, check the display independently of native-USB serial.
`open=no` or a missed heartbeat does not by itself prove the board stayed in ROM.
A legible new greeting confirms the requested display change, but do not claim
nonce or serial verification unless you can actually read the matching value.

For the MagTag's four NeoPixels, data is GPIO1 and power enable is active-low
GPIO21. In ESPHome, pair `esp32_rmt_led_strip` (four WS2812, GRB) with an
inverted GPIO21 `power_supply`. Camera evidence of the new animation verifies
application behavior even if the helper reports 71 and serial stays closed.
If the previous build already showed the same animation, motion alone cannot
identify the new build. Verify a fresh visible marker or a behavior unique to
it; testing physical button mappings requires actual button presses.

## Wi-Fi for ESPHome images

Images are built without credentials (`wifi: ap: {}` + `improv_serial:`, no `!secret`). After
`write-flash` and a fresh serial line, run
`printf '%s\n%s\n' "$SSID" "$PASSWORD" | ssh bench-agent wifi-provision SLOTn`. Do it after every
flash; it is idempotent. A re-flash does **not** erase the credentials: with esp-idf, ESPHome's `nvs`
partition (0x390000 on 4 MB) is outside the factory image. To retire a board, write the image padded
with 0xFF to the full flash size at 0x0. On a CP2102/CH340 board the port is opened with DTR/RTS
deasserted, so provisioning does not reset the chip.

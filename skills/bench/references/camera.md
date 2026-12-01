# Camera: photos you can trust

The UVC camera is not a slot. Use its installed defaults from bench.env unless
the scene needs an override; `snap` without options does **not** imply auto
exposure. Capture is locked (default lock wait 5 seconds), and a snap has a total
20-second deadline. A truncated JPEG is retried once by the server, then fails.

If v4l2-ctl fails or the device disappears, the server waits up to 5 seconds for
the configured path to be openable and retries the exposure controls and capture
once, logging on stderr. This applies to snap, snap-stats, each seq frame and
burst, under the original deadline and lock. Timeouts are not retried, a second
failure is returned unchanged, and no USB reset is attempted. The separate
truncated-JPEG retry does not replenish the device retry budget.

```sh
ssh bench-agent snap > overview.jpg
ssh bench-agent snap exposure=auto res=640x480 > small.jpg
# EXPOSURE is a measured value from local notes, not a universal constant.
ssh bench-agent snap exposure="$EXPOSURE" > display.jpg
ssh bench-agent snap-stats exposure="$EXPOSURE" threshold=128
ssh bench-agent seq 6 2 exposure="$EXPOSURE" > frames.tar
ssh bench-agent burst 30 exposure="$EXPOSURE" > burst.tar
```

Check each exit status before opening results. For automation write to a `.part`
file and rename only on success. Never combine stderr with JPEG/tar stdout.
Inspect archive entries before extracting into a fresh private directory. `seq`
is timed (1–60 images, interval 0–600 seconds); `burst` is consecutive frames
(1–300), not a promise of an exact frame rate. Resolution is `res=WxH` (16–4096 each); `skip=N`
(0–300) discards warm-up frames. `exposure` is `auto` or 1–10000, `threshold` 0–255; anything
outside is refused with 2. Do not assume a camera supports focus controls.

- **Manual exposure for LEDs.** Auto exposure can turn pixels into white blobs.
  Lower N gives darker, crisper pixels. Tune once for the scene, then reuse it
  from machine-local notes. Every capture sets exposure explicitly on the server.
- **Numeric checks.** `snap-stats` reports mean colour of pixels above threshold
  (default 128), dominant colour and lit fraction. Near-zero lit fraction means
  off **or underexposed**, not proof the firmware failed. It captures a new image;
  it is not statistics for the preceding snap.
- **Timing.** Use seq/burst for changing displays; avoid sampling at the exact
  firmware cycle period or you may repeatedly catch only one phase. For an LED
  chase, compare the dominant channel and its peak location within a tight crop
  of the LED row across frames; changing color alone does not prove motion.
  Share a contact sheet of equipment crops rather than the raw sequence.
- **Debugging.** Change one visible thing at a time; keep backlight consistent.
- **Auto-exposure warm-up.** If the first frame after the camera has been idle is dark, take one more at the same auto-exposure setting before changing controls or declaring the display unreadable. Reflective e-paper needs actual room light; a bright LED is not evidence the panel is readable.
- **Inspect.** Open every cited photo, read the fresh nonce and describe uncertainty
  honestly (for example, a blurred digit). Stats or a grayscale ASCII rendering
  alone cannot prove rendered text. If the current session has no image-capable
  tool, try a local vision or OCR path on a crop of just the equipment; keep
  full-room frames private. If the text is still unreadable, report photo capture
  and display verification as separate results.
- **Privacy.** Frames can show the room. Keep photos private and untracked; never
  publish automatically. No focus or exposure adjustment repairs bad framing.
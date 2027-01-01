# numixplusrb

[![Instagram: @i.erhan.es](https://img.shields.io/badge/Instagram-%40i.erhan.es-E4405F?logo=instagram&logoColor=white)](https://instagram.com/i.erhan.es)

[![Instagram: @frankhashdj](https://img.shields.io/badge/Instagram-%40frankhashdj-E4405F?logo=instagram&logoColor=white)](https://instagram.com/frankhashdj)

**Run the Pioneer DJ XDJ-RX3 *rekordbox* standalone player on a Numark Mixstream Pro Plus, with the original Denon DJ SC Live 4 port retained.**

numixplusrb runs the ARM32 `rekordbox` player application (`rbp`, called `rb`
internally) extracted from **XDJ-RX3 firmware v1.20** on the **Numark Mixstream
Pro Plus** (`NH08S`, Rockchip RK3288, az0x/systemd). The original **Denon DJ SC
Live 4** (`JP21` / `SCX-4`) target remains supported by the same tree.

Both controllers share the RK3288 SoC, ILI2117 touchscreen, 800×1280 portrait
panel and ALSA MIDI control-surface transport. The device-specific work is the
MIDI map, audio codec layout and vendor-service handling; the shims and
launchers detect the product at runtime, so one build serves both.

> numixplusrb is an **interoperability / preservation** project. It contains **no
> Pioneer/AlphaTheta firmware, no `rbp` binary, no Denon software and no
> rekordbox content.** You supply your own extracted assets. See
> [NOTICE.md](NOTICE.md).

---

## What it does

The table below is the shared/JP21 baseline; the Mixstream Pro Plus additions
follow immediately after it.

| Subsystem | Detail | Doc |
|---|---|---|
| Display | 800×1280 portrait framebuffer, rotated, rekordbox UI full-screen | [docs/06](docs/06-display.md) |
| Touchscreen | ILI2117 capacitive, identity calibration installed in the chroot | [docs/07](docs/07-touch.md) |
| Controls | transport, deck, mixer/4-strip, jog, pads and DJ / Sound Color FX mapped from the SC Live 4 MIDI surface | [docs/08](docs/08-controls.md) |
| Panel LEDs | PLAY / CUE / SYNC / KEY LOCK / VINYL / SLIP and FX LEDs mirror rbp's own LED state (blink included) | [docs/08](docs/08-controls.md) |
| VU meters | master L/R + channel 1/2 live levels | [docs/08](docs/08-controls.md) |
| Audio | master (XLR/RCA), headphones + cue, booth and built-in monitors on the JP21 8-channel codec | [docs/09](docs/09-audio.md) |
| USB | rekordbox-exported stick detection and `export.pdb` import into DeviceSQL | [docs/10](docs/10-usb.md) |
| Launcher | `start-rb.sh` stops Engine OS and brings up the player | [docs/11](docs/11-runtime-launcher.md) |
| Device access | persistent root SSH via the `/data` overlay (`freelive4` method) | [docs/01](docs/01-device-survey.md) |

## Implemented on the Numark Mixstream Pro Plus (NH08S)

| Area | Implemented behaviour | Doc |
|---|---|---|
| Runtime | Patched ARM32 `rbp` in the soft-float glibc-2.13 chroot; manual launcher with core capture and real exit-status reporting (`/data/start-rb-coredump.sh` during diagnosis) | [docs/11](docs/11-runtime-launcher.md), [docs/13](docs/13-mixstream-pro-plus-roadmap.md) |
| Controls | Full NH08S MIDI map: decks on ch 2/3, four pads per deck plus SHIFT page, jog touch/rotate, pitch fader/bend, browse/menu/view, two mixer strips and Beat FX | [docs/08](docs/08-controls.md) |
| Beat FX | Four select buttons are Echo, Flanger, Delay and **Phaser**; `SHIFT + DELAY` / `SHIFT + PHASER` select channel 1 / 2, and pressing the same channel button again returns Beat FX to **MASTER**; the deck paddles toggle the effect without changing the channel | [docs/08](docs/08-controls.md) |
| Settings keys | **Tap** opens rbp's settings MENU; **SHIFT + Settings** opens rbp's SHORTCUT menu (restored original mapping) | [docs/08](docs/08-controls.md) |
| Recording | **SHIFT + right-deck Wheel/VINYL** starts/stops master-mix WAV recording into `PIONEER REC` on slot 2 (SD card); native REC icon/timer follow the engine, and eject/power stop the file first | [docs/08](docs/08-controls.md#master-mix-recording-to-usb2-nh08s), [docs/10](docs/10-usb.md) |
| Audio | 6-channel S24_LE on `hw:1,0`: master 0/1, headphones 2/3 and ETA5805 speakers 4/5; software speaker gain follows CC17; startup mute/fade retained | [docs/09](docs/09-audio.md), [docs/13](docs/13-mixstream-pro-plus-roadmap.md) |
| Display / touch | Rotated DirectFB deck UI (`DFB_ROTATE=right`), single-buffered software rotation, runtime ILI2117 event-node detection and axis mirroring for the Mixstream panel | [docs/06](docs/06-display.md), [docs/07](docs/07-touch.md) |
| LEDs / meters | Transport and FX LEDs mirror rbp state; global stereo 5-LED VU from post-main peaks; pad LEDs and FX-select LEDs follow rbp's own state | [docs/08](docs/08-controls.md) |
| USB / source | Stick or SD presented as USB1 with `export.pdb` import; Browse push opens SOURCE then selects USB1; SoundSwitch is repurposed as SOURCE; hotplug remounts stale slots | [docs/10](docs/10-usb.md) |
| Eject / power | **SHIFT + SoundSwitch** stops both USB channels and ejects all removable media; the stock power button runs a graceful rbp shutdown before power-off; the pre-existing `/data/enginex` layer is preserved | [docs/15](docs/15-nh08s-power-and-eject.md) |
| Stability | Required rbp crash patch applied; optional BeatSync NULL-`BeatPosInfo` fix is available with `--fix-beat-sync-null` but is not enabled by default | [docs/12](docs/12-troubleshooting.md), [tools/patch-rbp](tools/patch-rbp/PATCHES.md) |

The SC Live 4 (`JP21`) checks and launcher remain unchanged; this table is the
Mixstream Pro Plus feature set. See the [roadmap](docs/13-mixstream-pro-plus-roadmap.md)
and [live survey](docs/14-mixstream-pro-plus-survey.md) for the measured device
facts.

## Limitations

* Autostart is not provided; launchers are run manually. On the Mixstream the
  diagnostic launcher is `sh /data/start-rb-coredump.sh`.
* The Mixstream has no dedicated LOOP, KEY LOCK, SLIP, CENSOR, QUANTIZE or
  MASTER button; those actions use SHIFT gestures or are forced off.
* Built-in speaker audibility and final touch alignment still need subjective
  confirmation on the Mixstream; the core two-deck workflow is working.
* Software rotation is single-buffered, so tearing can still be visible during
  fast waveform/UI motion. Page flipping via `FBIOPAN_DISPLAY` was tried and
  rolled back because it makes the Mixstream panel flash and become unreadable;
  any future tear-free attempt needs a DRM atomic flip/plane ([docs/06](docs/06-display.md)).
* On the Mixstream the Sweep FX (Sound Color FX) knob can miss its startup
  selection and then stop adjusting the filter until rbp is restarted; see
  [docs/08](docs/08-controls.md) and [docs/12](docs/12-troubleshooting.md) for the
  workaround and fix direction.
* The optional BeatSync NULL fix is opt-in and is not applied to deployed
  binaries.
* SC Live 4 pad RGB colours and its four-strip mixer behaviour remain
  unchanged; the Mixstream uses its own two-strip map.

---

## The idea

```
        XDJ-RX3 v1.20 assets (extracted externally)
                              │
       ┌──────────────────────┴───────────────────────┐
       │ pdj/rbp  (ARM32, soft-float)                 │
       │ + interoperability patches                   │  tools/patch-rbp
       └──────────────────────┬───────────────────────┘
                              │  rbp-audio
                              ▼
   Mixstream Pro Plus / SC Live 4 ── soft-float glibc-2.13 chroot ── rbp
        │                    ( /data/rbx3-run )
        │
        ├── display   : rebuilt DirectFB fbdev module (rotate + real fb format)
        ├── touch     : fbshim-tsc.so  (ILI2117 evdev → RX3 tsc2007 protocol)
        ├── controls  : knobshim2.so   (NH08S or JP21 MIDI → rbp keys + LEDs/VU)
        ├── audio     : audioshim.so   (JUCE/ALSA → 6-ch NH08S or 8-ch JP21 codec)
        ├── usb       : usb-watch.sh + native DeviceSQL import
        └── daemons   : edb_streamd
```

There is no emulation: the real `rbp` binary from the XDJ-RX3 firmware runs
directly, with a set of thin shims translating each controller's hardware into
what `rbp` expects.

## Why it works

Both targets are Rockchip **RK3288** (ARMv7 hard-float) devices with an
800×1280 portrait framebuffer and an ILI2117 touch controller. The Mixstream
Pro Plus runs az0x 5.0.19 **scarthgap** with systemd and a newer 6.18 RT
kernel; the SC Live 4 runs Buildroot 2023.02.11 with a 6.1 kernel. The
subsystems `rbp` cares about still match closely:

* **Display** — `/dev/fb0` `rockchipdrmfb`, 800×1280 portrait, 32 bpp. The fb is
  3-page-capable (`yres_virtual=3840`), but the rotation module runs
  single-buffered (`FRONTONLY`); page flipping is disabled because it makes the
  panel flash. Mixstream needs `DFB_ROTATE=right`.
* **Touch** — **ILI2117** capacitive; the shim resolves the event node at
  runtime and mirrors both axes for the Mixstream rotation.
* **Controls** — ALSA MIDI **"Control Surface"** (seq client 16, raw MIDI
  `midiC0D0`). The transport is shared; the NH08S and JP21 maps differ.
* **Audio** — Mixstream NH08 codec on `hw:1,0` with **6 channels S24_LE**
  (master, headphones, ETA5805 speakers); SC Live 4 JP21 uses **8 channels**.
* **Storage** — `/data` holds the chroot and launchers on both devices.
* **Root access** — persistent on the SC Live 4 via the `freelive4` overlay;
  the Mixstream already exposes root SSH through its `/data/enginex` layer,
  which this project preserves.

The real work is therefore the **device-specific MIDI map**, the **audio
layout shim**, and safe handling of each vendor's services. The SC Live 4
baseline remains in [docs/03](docs/03-port-plan.md).

---

## Repository layout

```
numixplusrb/
├── README.md                 you are here
├── TUTORIAL.md               build → deploy → run, end to end
├── NOTICE.md                 copyright / legal notes
├── LICENSE                   MIT (our code)
├── docs/                     findings & subsystem documentation (see docs/README.md)
│   ├── 00-overview … 12-troubleshooting
│   ├── 13-mixstream-pro-plus-roadmap.md
│   ├── 14-mixstream-pro-plus-survey.md
│   └── 15-nh08s-power-and-eject.md
├── scripts/
│   ├── build-chroot.sh       host: assemble the soft-float chroot tarball
│   ├── patch-rbp-sclive4.py  rbp getPcController crash patch
│   ├── device/               launchers/eject/power helpers for both devices
│   └── shims/                LD_PRELOAD shims (soft-float, NH08S + JP21) + Makefile
├── tools/
│   ├── patch-rbp/            shared rbp patch table (stock -> rbp-audio)
│   ├── build-directfb/       DirectFB 1.4.16 patch + build notes
│   └── touchdump.c           ILI2117 touch diagnostic
└── work/                     local scratch (gitignored)
```

## Quick start

Full instructions live in **[TUTORIAL.md](TUTORIAL.md)**. The short version:

```bash
# 0. prerequisites (WSL/Linux): arm-linux-gnueabi-gcc, python3, tar
#    extracted XDJ-RX3 assets (see docs/04-firmware-assets.md)

# 1. build the patched DirectFB stack (tools/build-directfb/README.md)
#    -> work/dfb/lib/...

# 2. build the soft-float chroot (rootfs + rbp-audio + shims + DirectFB
#    + directfbrc + touch calibration)
RX3=/path/to/extracted scripts/build-chroot.sh   # -> work/rbx3-run.tgz

# 3. deploy (stop rbp and follow the unmount-first recipe in docs/05)
scp work/rbx3-run.tgz root@<device>:/data/

# 4. ship the device scripts + run the right launcher
scp scripts/device/* root@<device>:/data/
ssh root@<device> 'sh /data/start-rb.sh'                         # SC Live 4 (JP21)
ssh root@<device> 'nohup setsid sh /data/start-rb-coredump.sh &'  # Mixstream Pro Plus (NH08S)
```

## What is *not* in this repo

To stay clean, numixplusrb deliberately excludes:

* any `.UPD`, `.iso`, firmware image or `rbp` executable,
* Denon / Numark / Engine OS files,
* rekordbox music databases or media,
* any firmware key,
* downloaded firmware or decryption tooling (handled by the related projects),
* built binaries of the shims (build them from source).

## Related projects

numixplusrb is one of several XDJ-RX3 `rb` porting projects. Firmware acquisition,
decryption and key handling are **out of scope** here; the separate **PrimeBox**
project (the Prime GO port) covers that pipeline, and **rb2go** / **chromebit**
explore other targets. Root-shell access to the SC Live 4 is covered by
**freelive4**; the Mixstream Pro Plus already exposes root SSH through its
`/data/enginex` layer. Obtain those projects separately.

## Credits

* Pioneer DJ / AlphaTheta — XDJ-RX3 and its GPL source distribution.
* Denon DJ / inMusic — SC Live 4 hardware.
* Numark / inMusic — Mixstream Pro Plus hardware.
* DirectFB, JUCE, ALSA and glibc maintainers.

See [NOTICE.md](NOTICE.md) for licensing details.

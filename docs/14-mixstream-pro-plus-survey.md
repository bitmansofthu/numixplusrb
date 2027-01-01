# 14 — Mixstream Pro Plus device survey (live)

Read-only survey of the **Numark Mixstream Pro Plus** (`NH08S`) captured over
root SSH. Use this as the ground truth for the port; the SC Live 4 survey in
[01](01-device-survey.md) still applies only to `JP21`.

## 1. Identity / platform

```
model:       Numark MIXSTREAM PRO PLUS
compatible:  inmusic,nh08s  inmusic,az05  rockchip,rk3288
product:     inmusic,product-code = NH08S
pcb rev:     inmusic,az05-pcb-rev = L
panel rot:   inmusic,panel-rotation = Z   (panel@0/rotation = 90)
OS:          az0x 5.0.19 (scarthgap), systemd
kernel:      6.18.57-az01-2026-10-15-rt6  (PREEMPT_RT, armv7l)
CPU:         Rockchip RK3288, 4× Cortex-A17 (CPU part 0xc0d), 2 GB RAM
```

This is the **newer scarthgap/Yocto 5.x** userland, not the SC Live 4's
Buildroot 2023.02.11. Same SoC and ARMv7 ABI; the soft-float chroot approach
still applies.

## 2. Storage

```
rootfs:  /dev/dm-0 (dm-verity)  727.4M total, 701.0M used, 11.6M free  (ro)
/data:   /dev/mmcblk0p11        2.1G total, 74.0M used, 1.9G free
media:   /dev/sda (Corsair Survivor 3.0) whole-disk vfat -> /media/DMBEST
         mounted by edisksd (no partition table; /dev/sda1 does not exist)
```

`/data` is large enough for the ~60 MB chroot and the player assets. Do not
write to the read-only rootfs.

## 3. Display

```
/dev/fb0:              rockchipdrmfb
modes:                 U:800x1280p-0
virtual_size:          800,3840        (triple buffered)
bits_per_pixel:        32
stride:                3200
rotate:                0
/sys/class/drm/card1-DSI-1: connected, 800x1280
```

The framebuffer geometry is **identical to the SC Live 4 / Prime GO**
(800×1280 portrait, RGB32, triple-buffered DRM fb). The device-tree panel
rotation resolves to **90°**:

```sh
xxd -p -s2 -c2 /sys/firmware/devicetree/base/mipi@ff960000/panel@0/rotation
# 005a  -> 90
```

Measured on the panel: `DFB_ROTATE=left` (the SC Live 4 value) renders the UI
**upside down**; `DFB_ROTATE=right` is correct. `start-rb.sh` defaults to
`right` on this device and accepts a `DFB_ROTATE=` override.

Observed while Engine was running: `/sys/class/graphics/fb0/blank` = `4`
(powerdown), because Engine renders through DRM/KMS. rbp/DirectFB may need the
fbdev blank state cleared. `/sys/class/graphics/fb0/vsync_on_pan` was empty /
not readable on this kernel.

## 4. Touch

```
/dev/input/event0:  ILI2117 Touchscreen  (Bus=0018, ABS)
/dev/input/event1:  gpio-keys (kbd)
```

Same ILI2117 controller as the SC Live 4 and Prime GO, on `event0`.
`fbshim-tsc.c` currently assumes raw coordinates in `[0, 2048)` and the
`rot=left` mapping; confirm the ABS range and orientation on-device.

## 5. Audio

```
card 0: "Control Surface"  (MIDI UART)
card 1: "NH08"
  PCM playback: S32_LE, 6 channels, 44100 Hz, period 512, buffer 1024
  (state RUNNING under Engine PID 1503)

kernel modules: snd_soc_inmusic_nh08, snd_soc_rockchip_inmusic_nh08,
                snd_soc_rockchip_i2s, snd_soc_eta5805
dmesg:          eta5805 2-002f (speaker amplifier), nh08-codec
```

The speaker amplifier is **ETA5805** (`eta5805@2f`), not a TAS5805M; the
stock UCM is `NH08` (`/usr/share/alsa/ucm2/NH08/`), with one `HiFi` verb.
UCM presence:

```
alsaucm -c NH08 list _verbs   ->  0: HiFi
```

`amixer`, `aplay`, `arecord`, `alsactl`, `alsamixer` and `evtest` are **not**
installed. `alsaucm`, `amidi`, `aplaymidi`, `aseqdump` and `aconnect` are.
The amp's UCM EnableSequence targets TAS5805M controls (`Input Mixer`,
`Device Modulation`) that the ETA5805 card does **not** expose, so
`alsaucm -c NH08 set _verb HiFi` fails with `unable to execute cset
'Input Mixer'`. The amp keeps the kernel/Engine boot configuration; the
launcher therefore does not depend on UCM. Card 1 exposes only four simple
controls: `Master Playback Switch/Volume`, `DSP Volume`, `Analog Gain`.

`audioshim` requests `SND_PCM_FORMAT_S24_LE=6`. Measured on the device: the
NH08 **accepts S24_LE**, and the launcher now opens **6 channels** (master
0/1, headphones 2/3, ETA5805 speakers 4/5): `S24_LE, 6 ch, 44100`, period 64,
buffer 128, RUNNING. Engine uses `S32_LE, 6 ch` — both are valid
configurations of the same card, so no format conversion is needed.

## 6. Controls / MIDI

```
raw:        /dev/snd/midiC0D0
seq client: 16:0 "Control Surface"  (UART platform-ff190000.serial)
by-path:    /dev/snd/by-path/platform-ff190000.serial -> ../controlC0
Engine:     clients 129/130 (Midi::In/Out::Control Surface, PID 1503)
```

The transport is identical to the SC Live 4. The mapping comes from:

```
/usr/Engine/AssignmentFiles/PresetAssignmentFiles/NH08S/
    NH08S_Controller_Assignments.qml
    NH08S_Controller_Device.qml
```

`NH08S_Controller_Assignments.qml` is byte-identical to
`NH08_Controller_Assignments.qml` except for the objectName
(`MIXSTREAM PRO PLUS` vs `MIXSTREAM PRO`). The **NH08 map is therefore the
Mixstream Pro Plus map**.

### MIDI map (0-based channels)

| Surface | Channel |
|---|---|
| Global (transport/mix/FX/VU) | 15 |
| Deck Left / Right | **2 / 3** |
| Mixer strips 1 / 2 | 0 / 1 |
| FX select/activate | 4 (paddles also 5) |

| Control | MIDI | Notes |
|---|---|---|
| BACK | n3 | |
| Browse push / turn | n6 / CC5 | |
| MENU | n7 | |
| VIEW | n16 | shift = SwitchMainViewLayout; **SHIFT + VIEW** in this port = `0x0205` K_SEARCH |
| SoundSwitch | n34 | no LED |
| Cue mix / cue gain | CC9 / CC10 | |
| Crossfader | CC14 | |
| Master level | CC15 | |
| Speaker level | CC17 | |
| Load deck L/R | n1 / n2 | on deck channels 2/3 |
| SYNC | n8 | plain tap = `0x4112`, hold = `0x4111` K_MASTER |
| CUE | n9 | shift = Backtrack |
| PLAY/PAUSE | n10 | simple LED |
| Pad mode select | n11, n12, n14, n13 | order as listed; LEDs follow rbp's reported mode |
| Pads | **n15–n18 only** (four physical pads) | simple LEDs (`0x7f`/`0x00`); SHIFT selects rbp's pads 5–8 (`0x411b`–`0x411e`) in LOOP/SLIP/BEAT JUMP modes |
| SHIFT | n28 | per deck; also sends rbp's internal `0x4103` on that deck channel (see pad evidence below) |
| Pitch bend − / + | n29 / n30 | repurposed as deck TEMPO RANGE / MASTER TEMPO (`0x4107` / `0x4108`), press-only; **SHIFT + `+`** = `0x410b` DeckQuantize toggle (ch2 → deck 1, ch3 → deck 2) |
| Jog touch | n33 | |
| Jog rotate | CC **0x37 / 0x4D** (14-bit) | 1638 hardware counts/rev; position rescaled to rbp's 3600 pulses/rev, speed ×1.5 |
| Wheel | n35 | shift = Scratch, hold = GridEdit |
| Pitch fader | CC 0x1F / 0x4B (14-bit) | top = faster (JP21 QML has `invert: true`, NH08S does not) |
| PFL | n13 | on mixer ch 0/1 |
| Trim / HI / MID / LOW | CC3 / CC4 / CC6 / CC8 | |
| Channel fader | CC14 | |
| Sweep FX | CC11 | Sound Color FX; Filter selected at startup, parameter default 50 % |
| FX select | n0–n3 | Echo/Flanger/Delay/Phaser buttons; mapped to RX3 selector positions 1/6/0/7 (4th = PHASER); their LEDs mirror rbp's selector position (read from `StatWatcher`, byte +0xa), all off when unknown. No depth knob, so the shim fixes K_DEPTH at 50 % |
| FX activate (paddle) | n4 | ch4 and ch5; press toggles the effect on, press again turns it off — never changes the Beat FX channel (starts on MASTER) |
| Beat FX channel | SHIFT + n2 / n3 | DELAY → channel 1 (`K_BFXCH` 0), PHASER → channel 2 (`K_BFXCH` 1); press the same button again → **MASTER** (`K_BFXCH` 5) |
| Beat FX beat | SHIFT + n0 / n1 | ECHO → `0x4490` beat down, FLANGER → `0x4491` beat up |
| VU | **ch15** CC32 / CC33 | incremental [0,14,27,40,53,66] = 0..5 lit on the 5-LED stereo main meter; lit thresholds -35/-25/-21/-15/**-10** dBFS (top lowered from the QML -3 because rbp peaks ~-8 dBFS post-Main-Vol; trailing 30 dB is the above-top sentinel), applied per side to the post-Main-Vol peak; no pre-main meter fallback, so master-at-zero is dark; `VU_OFFSET_DB` (default 0) calibrates, `VU_RELEASE` (default 0.98) sets the decay |

The **Settings** button is the QML `Menu` control (global ch15 **n7**). A plain
press is mapped to rbp's `0x0206` K_MENU; holding the per-deck Shift (n28) maps
it to `0x0210` K_SHORTCUT. Master-mix recording stays on SHIFT + right-deck
Wheel/VINYL. The SHORTCUT code comes from rbp's
`ui::KeyInput::keyCodeAsText()` binary-search table: keycode `0x0210` returns
the string `Shortcut` (0x420d returns `Back`, 0x420c `RotarySelector`).

There are **no** dedicated loop-in/out, keylock, vinyl, slip, censor, layer,
stop-time, quantize or master-cue controls. The 4-pad-mode row is the only pad
mode selector; the "Wheel" button (n35) is the only spare transport-style
control. Because there is no QUANTIZE key, `knobshim2.c` clears deck 1/2 and
Beat FX quantize through `djengine::DjEngineIF` for the first ~30 s after
startup, so quantize defaults to **off**. **SHIFT + pitch bend +** toggles that
deck's quantize and marks the deck so the startup sweep leaves it alone.

**SHIFT + VIEW** sends rbp's SEARCH key (`0x0205`), and **SHIFT + DELAY /
PHASER** select Beat FX channel 1 / 2; pressing the same channel button again
returns to **MASTER**. The deck FX paddles are latching
toggles: one press switches the effect on, the next turns it off, and they
never change the Beat FX channel. The deck sync master is selected by holding
SYNC (note 8) for ~600 ms; SHIFT is ignored for that gesture.

**Pad-mode source (measured).** `ui::StatWatcher::getPadMode` reads
`g_ui = *(0x02685f2c)`, `StatWatcher = *(g_ui + 0x38)`, then deck pointer
`*(StatWatcher + 0x0c)` / `+0x10` and a byte at `+0x281`. `PlayerInnards::
getStat()` writes that byte from its own `+0x7c..+0x79` fields as the base mode
**plus an extended flag**: `+0x7c` → 7 (BEAT JUMP), `+0x7b` → 6 (SLIP LOOP),
`+0x7a` → 5 (AUTO LOOP), `+0x79` → 4 (HOT CUE), otherwise 0..3. The shim masks
with `&3` so 4..7 behave as the four base modes. Dereferencing `StatWatcher +
0x1c` here (it is the MixBeatFx sub-struct) crashes rbp at `addr=0x3161`.

**HOT CUE delete (disassembled).** `ui::KeyInput::getShiftKeyCode()` at
`0x37dffc` returns `0x4103`. `uif::IKeyManager::sendKey()` (`0x37ad64`) checks
`isPressed(0x4103, ch)` for channels 1/2 and appends the deck channel to
`IKeyInput`'s parameter vector at `+0x18`/`+0x20`. `PlayerInnards::
pad_HotCue()` (`0x307918`) scans that vector (branches at `0x307d70` /
`0x307db0`) and calls `clearHotCue()` when its own channel is present. High-bit
keycodes do not work: `sendKey()` stores only the low 16 bits at
`IKeyInput+0x8`. The shim therefore sends `0x4103` press/release on the deck
channel while n28 is held; plain and shifted pad presses keep `0x4117..0x411a`.

**SHIFT + pitch bend +** toggles that deck's quantize (left deck = deck 1,
right deck = deck 2); pressing it again switches the deck back off.

### SysEx (device initialisation)

`NH08S_Controller_Device.qml` uses the `F0 00 01 3F 7F 3F ...` family, not
the SC Live 4's `F0 00 02 0B 7F 12 ...`:

| Purpose | SysEx |
|---|---|
| Absolute-control query | `F0 00 01 3F 7F 3F 04 00 00 F7` |
| Initialisation | `F0 00 01 3F 7F 3F 60 00 04 04 01 01 05 F7` |
| Power-on state request | `F0 00 01 3F 7F 3F 42 00 00 F7` |
| GM reset | `F0 7E 00 06 01 F7` |

The current `knobshim2.c` sends the JP21 SysEx and the JP21 jog CCs; it needs
a device-specific NH08S path.

## 7. Services / existing custom layer

Running units include:

```
engine.service                 (Engine; wrapped by /data/enginex engine-ui-guard)
edisksd.service                (mounts internal media + USB at label paths)
engine-guardian.service        (EngineX boot safety watcher)
enginex-rb-bridge.service      (Pro DJ Link / rekordbox bridge)
enginex-stream-sync.service    (audio analyzer, --cpu 3)
enginex-sc5000-deemixd.service (streaming download queue)
az01-power-button.service
az01-script-runner.service
az01-usbsata-fixer.service
sshd.service
```

`engine.service` has a drop-in that replaces `ExecStart` with
`/data/enginex/bundle/bin/engine-ui-guard service /usr/Engine/Scripts/runengine`
and pulls in the `enginex-*` units. A launcher must stop not only
`engine.service` and `edisksd.service`, but also `engine-guardian` and the
`enginex-*` units, or they can restart/compete for audio, MIDI and CPU 3.

`/data/enginex` is a pre-existing custom layer (v5.3.0.4-r5,
`MIXSTREAMPROPLUS`): `sc5000-suite`, `engine-ui-guard`, `libengine-ui-hook.so`,
`libedisksd-hook.so`, `boot-activate.sh`, `install.sh`, `uninstall.sh`, and
UI packs under `/data/enginex/ui`. Preserve it; do not overwrite it during
the rbp port. Root SSH is provided by a bind-mounted
`/data/enginex/authorized_keys`; `/etc/ld.so.preload` is empty.

## 8. Delta vs SC Live 4 (`JP21`)

| Area | SC Live 4 (`JP21`) | Mixstream Pro Plus (`NH08S`) | Impact |
|---|---|---|---|
| OS | Buildroot 2023.02.11 | scarthgap 5.0.19 | commands/services differ; chroot still valid |
| Kernel | 6.1.111 | 6.18.57 | verify fbdev/DirectFB |
| Display | 800×1280×32, rot 90 | same | reuse DirectFB + fbshim |
| Touch | ILI2117 event0 | same | reuse, verify calibration |
| Audio | JP21 8-ch | NH08 6-ch, ETA5805 | measured S24_LE 6-ch RUNNING |
| MIDI transport | seq 16 / midiC0D0 | same | reuse transport |
| MIDI map | JP21 | NH08S | implemented (`g_nh08s` branch) |
| Deck channels | 4/5 | 2/3 | implemented |
| Jog CCs | 0x11/0x31 | 0x37/0x4D | implemented; 1638 counts/rev → 3600 pulses/rev |
| VU | bitwise 7-level | incremental, 5-LED stereo pair on ch15 | implemented |
| Decks/strips | 4 | 2 | implemented |
| Extra services | none | enginex-* | stop before launch |
| USB | partition-based | `/dev/sda1` vfat, either port | verified: mounts as USB1, 257-song export reads |
| Source menu | hardware SOURCE key | none (Engine picker is touch-only) | shim: Browse push opens SOURCE / selects USB1; SoundSwitch = SOURCE |
| USB eject | hardware USB STOP keys | SHIFT + SoundSwitch → `UsbStop 0x8002` ch1+2 | `usb-eject.sh` removes all USB devices ([15](15-nh08s-power-and-eject.md)) |
| Power button | `az01-power-button.service` | same daemon + runtime `LD_PRELOAD` | graceful rbp teardown before poweroff ([15](15-nh08s-power-and-eject.md)) |

### MIDI SysEx (from `NH08S_Controller_Device.qml`)

| Purpose | Message |
|---|---|
| Query all absolute controls | `F0 00 01 3F 7F 3F 04 00 00 F7` |
| Initialisation | `F0 00 01 3F 7F 3F 60 00 04 04 01 01 05 F7` |
| Power-on button state | `F0 00 01 3F 7F 3F 42 00 00 F7` |
| Identity request | `F0 7E 00 06 01 F7` |

The shim sends the NH08S query at startup (and while rbp initialises). The
panel answers with ordinary CCs for every trim/EQ/fader/knob. Complete dump
captured with `aseqdump -p 16:0` right after a fresh launch:

```
ch0  cc3=67  cc4=64  cc6=64  cc8=64  cc11=64  cc14=0     # strip 1
ch1  cc3=67  cc4=64  cc6=64  cc8=64  cc11=64  cc14=0     # strip 2
ch2  cc31=64 cc75=0                                      # deck 1 pitch (0x1F/0x4B)
ch3  cc31=64 cc75=0                                      # deck 2 pitch
ch15 cc9=0   cc10=0  cc14=63  cc15=0  cc17=5             # cue mix/gain, crossfader,
                                                         # master, speaker
```

Interpretation: both channel faders were down (`cc14 = 0`), MASTER was down
(`ch15 cc15 = 0`), and the SPEAKER knob was near minimum (`ch15 cc17 = 5`) —
i.e. silence at the speakers was the **physical** state, not a shim bug. The
crossfader reads 63 (7-bit) ≈ 507 in the shim's 10-bit scale (centred).
This dump lets rbp's mixer start at the physical positions instead of
defaulting to a silent state until a control is moved.

## 9. Survey commands (reproducible)

```sh
ssh -i ~/.ssh/id_ed25519 root@mixstreamproplus.local
uname -a; cat /etc/os-release
cat /proc/device-tree/model; cat /proc/device-tree/compatible
cat /sys/firmware/devicetree/base/inmusic,product-code
cat /sys/class/graphics/fb0/{modes,virtual_size,bits_per_pixel,stride,blank}
cat /proc/bus/input/devices
cat /proc/asound/cards
cat /proc/asound/card1/pcm0p/sub0/hw_params
cat /proc/asound/seq/clients
find /usr/Engine/AssignmentFiles/PresetAssignmentFiles/NH08S -type f
systemctl list-units --type=service --state=running --no-pager
```

## 10. Bottom line

The hardware is **closer to the SC Live 4 than expected**: same RK3288,
800×1280 RGB32 fb, ILI2117 touch, ALSA MIDI transport and NH08 codec family.
The chroot, DirectFB, touch and USB mechanisms carried over.

Measured so far: S24_LE **6-channel** audio runs (master 0/1, headphones 2/3,
ETA5805 speakers 4/5), the crash patch is required, rotation must be `right`,
and a rekordbox stick on either USB-A port mounts and reads as USB1. rbp has
no touch-driven source picker, so the shim maps Browse push (open SOURCE, then
select USB1) and the spare SoundSwitch button (SOURCE).

The NH08S control map is implemented and deck transport is verified on
hardware (LOAD / PLAY / CUE on ch 2/3). The pitch fader polarity, jog scaling
(1638 hardware counts/rev, position sent to rbp as 3600 pulses/rev so scratch
and seek match the wheel, speed ×1.5 to clear the 0.5 rev/s bend dead zone),
Sound Color FX default (Filter, 50 %) and the ch15 incremental VU output are
fixed; remaining is touch/LOOP verification, audible confirmation of the
ETA5805 speaker path (the physical master/speaker knobs and channel faders must
be raised; the panel reports them at startup), and subjective confirmation of
the new jog feel.

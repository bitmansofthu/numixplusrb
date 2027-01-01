# 13 — Mixstream Pro Plus port roadmap

Roadmap for running the XDJ-RX3 `rbp` (rekordbox player) from this repo on a
**Numark Mixstream Pro Plus** (`NH08S`). Device facts are in
[14 — Mixstream Pro Plus survey](14-mixstream-pro-plus-survey.md); the
SC Live 4 baseline is [01](01-device-survey.md) / [03](03-port-plan.md).

## 1. Verified device summary

| Item | Mixstream Pro Plus | vs SC Live 4 |
|---|---|---|
| SoC | RK3288, 4× Cortex-A17, 2 GB | same |
| OS | az0x 5.0.19 **scarthgap**, systemd | newer (SC Live 4: Buildroot 2023.02.11) |
| Kernel | 6.18.57-az01-2026-10-15-rt6 | newer (6.1.111) |
| Display | 800×1280×32 `rockchipdrmfb`, 3-page-capable (module single-buffered), panel rot 90° | same geometry |
| Touch | ILI2117 on `/dev/input/event0` | same |
| Controls | ALSA MIDI seq 16 / `midiC0D0` | same transport, **different map** |
| Audio | NH08 `hw:1,0`, 6-ch S24_LE (Engine uses S32_LE), ETA5805 amp | different codec |
| Storage | `/data` 2.1 GB, ~1.9 GB free | enough |
| Root | persistent root SSH via `/data/enginex/authorized_keys` | already available |
| Custom layer | `/data/enginex` v5.3.0.4-r5 + `enginex-*` services | **pre-existing, preserve** |

The hardware is very close to the SC Live 4: the chroot, DirectFB, touch and
MIDI transport should carry over. The real work is the **NH08S control map,
VU/LED protocol**, audio format/channel bring-up, and cleanly stopping the
existing `enginex-*` services.

## 2. Current implementation status (working tree)

| Area | Status | Notes |
|---|---|---|
| Soft-float chroot / `rbp` | **deployed, running** | tarball rebuilt 2026-11-15 and extracted to `/data/rbx3-run`; rbp stays up |
| Shared rbp patches | ready | `tools/patch-rbp/rbp_patch.py` |
| Crash patch | **required (measured)** | stock `rbp-audio` dies at `pc=0x0031df70 addr=0x9c`; `scripts/patch-rbp-sclive4.py` fixes it |
| DirectFB fbdev + rotation | **working** | needs `/lib/directfb-1.4-6` → `/usr/lib/...` link (see below); rotation upright with `right` |
| `fbshim-tsc.so` | likely ready | assumes ILI2117 raw `[0,2048)`; both axes mirrored for `right`; touch untested |
| `audioshim.c` | **working (6 ch)** | S24_LE 6 ch RUNNING (master 0/1, phones 2/3, speakers 4/5); audible speaker check pending |
| `start-rb.sh` | **working** | selects JP21 vs NH08/NH08S, stops enginex units, unblanks fb, tracks rbp |
| `knobshim2.c` | **NH08S map implemented** | decks ch 2/3, jog 0x37/0x4D, NH08S SysEx, incremental VU; LOAD/PLAY/CUE verified |
| `usb-watch.sh` | **working** | mounts either port as USB1; rbp reads `export.pdb` |
| Docs | updated | controls launch/audio/USB/troubleshooting reflect both products |

## 3. Reuse vs change map

| Piece | Mixstream Pro Plus | Action |
|---|---|---|
| `rbp` chroot (glibc 2.13 soft-float) | reuse | **rebuild** `work/rbx3-run.tgz` first (it bundles the shims); smoke-test `ld-linux`, then deploy |
| `rbp-audio` + shared patch table | reuse | verify the SC Live 4 crash patch only if needed |
| DirectFB 1.4 fbdev module | reuse/verify | same fb geometry; confirm rotation and blank state |
| `fbshim-tsc.c` | reuse/verify | ILI2117 + rot-left; confirm raw range/calibration |
| `audioshim.c` | adapt/verify | done: NH08 layout, 6 ch by default (master/phones/speakers) |
| `knobshim2.c` | **rewrite map** | done: NH08S channels/notes/CCs, SysEx, jog, VU, LEDs |
| `start-rb.sh` | adapt | done: stops `engine-guardian` + `enginex-*`, detects product, unblanks fb |
| `usb-watch.sh` | verify | whole-disk `/dev/sda` vfat; `edisksd` label mounts |
| `fix-dev.sh` | reuse | same device stubs; `/dev/mem` is absent on this unit |

## 4. Roadmap

### Phase 0 — Safety and prerequisites
- [ ] Back up `/data` and the `enginex` state before experiments.
- [ ] Keep the stock `enginex` layer intact; deploy rbp under `/data` only.
- [ ] Do not enable autostart until display/audio/controls are stable.
- [ ] Keep a manual recovery path (SSH is already persistent).

### Phase 1 — Device survey (done)
- [x] Platform/OS/kernel/DT/product code.
- [x] Storage, display/DRM, touch, audio, MIDI, services.
- [x] Read the NH08S assignment/device QML (`NH08S` == `NH08` map).
- [x] Confirm panel rotation (90°) and framebuffer geometry.
- [x] Identify the ETA5805 amp and NH08 UCM.
- Results: [14 — survey](14-mixstream-pro-plus-survey.md).

### Phase 2 — Base runtime bring-up (done 2026-11-14)
- [x] Rebuild `work/rbx3-run.tgz` (it predated the NH08 shim changes);
      `build-chroot.sh` now rebuilds shims whose sources are newer.
- [x] Deploy to `/data/rbx3-run`, run `fix-dev.sh`, smoke-test the loader.
- [x] Stop `engine`, `edisksd`, `engine-guardian` and the three `enginex-*`
      units. The launcher now does this itself.
- [x] rbp stays up, opens `/tmp/udev_usb1`, subscribes to MIDI `16:0`, and
      streams audio on `hw:1,0`.
- [x] Apply `scripts/patch-rbp-sclive4.py`: **the crash is real on NH08S**
      (`CRASH pc=0x0031df70 addr=0x0000009c`), so the patch is required.
      Ship the patched binary as `/data/rbp-audio`; `start-rb.sh` copies it
      over the chroot copy.

**Measured findings (fixes already in the tree):**
- DirectFB's module loader uses `/lib/directfb-1.4-6`, but the RX3 `/lib` is
  a real directory, so `build-chroot.sh` must create
  `/lib/directfb-1.4-6 → /usr/lib/directfb-1.4-6` (and `-1.4-0`). Without it
  `dfb_core_create ret=17` and rbp crashes in `DS_HW_Glib3_DFB.c`.
- Engine leaves `fb0/blank=4`; the launcher unblanks it before starting rbp.
- BusyBox `ps w` only lists the current TTY. The launcher and `usb-watch.sh`
  must use `ps -e -o pid,args`, otherwise they never find rbp and clean up
  under it.
- `audioshim` S24_LE works: early bring-up PCM was `S24_LE, 4 ch, 44100`
  RUNNING; the default is now 6 ch (see Phase 3). The S32_LE fallback is not
  required (keep it as hardening only).
- UI renders through DirectFB (`rot=90`, RGB32); framebuffer dump confirms
  the rbp deck view.
- USB media was not attached during the test; hotplug remains Phase 6.

**Exit met:** rbp stays up in the chroot with no fatal init, correct UI and
working audio.

### Phase 3 — Audio bring-up
- [x] NH08 accepts **S24_LE** (`format=6`); no S32_LE conversion needed.
      Verified `S24_LE, 4 ch, 44100` during early bring-up.
- [x] 4 channels open cleanly with the layout master 0/1, headphones 2/3.
- [x] Default switched to **6 channels** (master 0/1, headphones 2/3,
      ETA5805 speakers 4/5): measured `S24_LE, 6 ch, 44100`, period 64,
      buffer 128, state RUNNING.
- [x] PLAY/CUE now work, rbp's master/cue streams produce non-zero peaks in
      `audioshim` after raising the physical channel fader / MASTER knob.
- [ ] Audibly confirm the built-in speakers (slots 4/5). The physical
      SPEAKER knob and channel faders must be up; the shim's software speaker
      gain follows CC17.
- [ ] `alsaucm -c NH08 set _verb HiFi` **fails** on this unit: the UCM targets
      TAS5805M controls (`Input Mixer`, `Device Modulation`) that the ETA5805
      card does not expose. Only 4 simple controls exist on card 1
      (`Master Playback Switch/Volume`, `DSP Volume`, `Analog Gain`). The amp
      keeps the kernel/Engine boot configuration; verify audibly.
- [x] Check startup mute/fade (unchanged) and master/headphone offsets
      (measured correct: master 0/1, phones 2/3).
- Note: Engine runs the PCM at S32_LE/6 ch; the shim's 6-ch S24_LE is a
  different, valid configuration of the same card.

**Exit:** stable master + cue/headphone audio; speakers either working or
explicitly deferred with known UCM/amp requirements.

### Phase 4 — Display and touch bring-up
- [x] DirectFB initializes and rotates; fb dumps show the rbp deck UI.
- [x] Physical orientation measured: `DFB_ROTATE=left` is **upside down** on
      the Mixstream; `right` is correct. `start-rb.sh` defaults to `right`
      (env-overridable).
- [x] `fb0/blank=4` after Engine; the launcher now writes `0` before rbp.
- [x] Detect the touch event node at runtime: the ILI2117 is **event1** on
      some boots (`event0` = `gpio-keys`), so `fbshim-tsc.c` resolves the
      by-path link (`platform-ff160000.i2c-event`), then the sysfs device
      name, then `event0`. `FBSHIM_TOUCH_EVDEV` overrides; `FBSHIM_DEBUG=1`
      logs the node and each tap. Without this, touch died after a restart.
- [ ] Verify touch alignment with `DFB_ROTATE=right`. `fbshim-tsc.c` now
      mirrors both axes when `DFB_ROTATE=right` (panel is 180° from SC Live 4);
      confirm with a tap and adjust only if measured off.
- [ ] Verify the ILI2117 raw range (`[0,2048)` assumed) and touch mapping
      (`rot-left` transform in `fbshim-tsc.c`); adjust the `TouchCalib`
      identity files only if measured off.
- [ ] Check `vsync_on_pan` availability on the 6.18 kernel; the SC Live 4
      setup writes `0` there.

**Exit:** rbp UI renders correctly and touch coordinates align.

### Phase 5 — Controls, LEDs, and VU (NH08S-specific)
- [x] Add a device-detected NH08S path to `knobshim2.c` (product code
      `NH08S`, compatible `inmusic,nh08s`); keep the JP21 path.  Detection
      order: `KNOBSHIM_PRODUCT` (exported by `start-rb.sh`) then
      `/proc/device-tree/inmusic,product-code`.
- [x] Implement the NH08S map from
      `NH08S_Controller_Assignments.qml`:
      - global ch15; decks ch **2/3**; mixer ch 0/1; FX ch4 (paddles ch4/5)
      - load n1/n2 and BACK n3 on **ch15** (measured; physical presses are
        global, not on the deck channels); SYNC n8; CUE n9; PLAY n10
      - **four** physical pads n15–n18 (n19–n22 are reached with SHIFT);
        pad modes n11/n12/n14/n13
      - jog touch n33; jog rotate CC **0x37/0x4D** (replace 0x11/0x31)
      - pitch fader CC 0x1F/0x4B; pitch bend n29/n30; SHIFT n28; Wheel n35
      - browse n6/CC5; MENU n7; VIEW n16; SoundSwitch n34 (SOURCE)
      - mixer PFL n13, trim CC3, HI CC4, MID CC6, LOW CC8, fader CC14,
        sweep CC11
      - cue mix CC9, cue gain CC10, crossfader CC14, master CC15,
        speaker CC17
      - FX activate paddle n4 (ch4/5), **latching and channel-preserving**:
        one press seeds the depth (when switching the effect on) and toggles
        the selected effect; the next press turns it off and the release does
        nothing.  It never changes the Beat FX channel.  The channel starts
        on **MASTER** (re-asserted for ~3 s while rbp's mixer initialises) and
        SHIFT + DELAY / SHIFT + PHASER select channel 1 / channel 2, and
        pressing the same channel button again returns to **MASTER**.
      - effect select n0–n3 = Echo (pos 1), Flanger (pos 6), Delay (pos 0),
        Phaser (pos 7); Beat FX depth fixed at 50 %
        (`K_DEPTH`) because the Mixstream has no LEVEL/DEPTH knob.  The four
        select LEDs mirror rbp's selector position read from `StatWatcher`
        (`g_ui → +0x38 → +0x1c`, byte `+0xa`, which stores the position
        0..13), and all four are turned off when it is unknown/out of range.
- [x] Use the NH08S SysEx `F0 00 01 3F 7F 3F 04 00 00 F7` for the
      absolute-control query/initialisation (from `NH08S_Controller_Device.qml`).
      Measured: the panel replies with CCs for trim/EQ/fader/knobs, so rbp's
      mixer now starts at the physical positions (no more "move once").
- [x] Settings / SHORTCUT: the Mixstream Settings button is the global Menu
      note 7. A plain press sends rbp's `0x0206` K_MENU; while the per-deck
      Shift note 28 is held it sends `0x0210` K_SHORTCUT (decoded from rbp's
      `ui::KeyInput::keyCodeAsText()` table). Recording remains on
      SHIFT + right-deck Wheel/VINYL.
- [x] Adapt VU output: the panel is one **stereo main-level pair**, not
      per-channel strips — `NH08S_Controller_Assignments.qml` has a `VUMeter`
      on the global **ch15**, CC32 (L) / CC33 (R), with
      `VULedCCIndexing.Incremental` and six `ledCCValues`
      `[0,14,27,40,53,66]` for the 5-LED strips (0..5 lit).  Lit count now
      comes from the QML thresholds with the top step lowered to **-10 dBFS**
      (`-35/-25/-21/-15/-10`), applied to the **post-Main-Vol** peak, L/R
      independently, instead of the rescaled JP21 6-step table.  The QML `-3`
      top step is unreachable because rbp peaks ~-8 dBFS post-Main-Vol at full
      master; `VU_OFFSET_DB` (default `0`) calibrates the scale and
      `VU_RELEASE` (default `0.98`, ~70 ms) sets the release speed.  rbp's
      pre-Main-Vol mono meter is **not** used, so master-at-zero shows no LEDs.
- [x] Pitch bend **−/+** (n29/n30) repurposed as the RX3 deck TEMPO RANGE /
      MASTER TEMPO keys, deck-scoped and press-only; plain `+` toggles rbp's
      key lock per deck, while **SHIFT + `+`** sends `0x410b` DeckQuantize to
      toggle *that* deck's quantize (left deck = deck 1, right deck = deck 2,
      independent; pressing again turns it off).
- [x] SYNC hold (deck n8) toggles the deck's sync master: `0x4111`
      K_MASTER as a one-shot press/release (rbp's `onKey_Master` acts only on
      press), with the sync release swallowed so no `K_SYNC` is sent.  A plain
      tap still sends `0x4112`; SHIFT is ignored for this gesture.
- [x] SHIFT + VIEW (ch15 n16) sends `0x0205` K_SEARCH; a plain VIEW press
      still sends `0x0202` K_BROWSE.  A press-edge latch keeps the right
      release even if SHIFT is let go first.
- [x] Quantize defaults to **off** on NH08S: `djengine::DjEngineIF` deck 1/2
      and Beat FX quantize are cleared for the first 30 s (the panel has no
      QUANTIZE key).  SHIFT + pitch bend `+` toggles a deck's quantize and
      marks it user-set, which makes the startup sweep skip that deck.
- [x] Pitch fader polarity: the NH08S `SpeedSlider` has no `invert: true`
      (the JP21 one does), so `handle_pitch()` negates the normalised value
      for NH08S (top = faster).
- [x] Jog scale: NH08S default `JOG_PPR=1638` (QML `jogSensitivity`
      1638.7 × 3.6) for the rev/s speed value, and the position pulse delta
      is rescaled to rbp's **3600 pulses/rev** (`JOG_OUT_PPR`), because
      `JogPulse::SAMPLE_PER_PULSE_ = 12.25` samples and 3600 × 12.25 = 44.1 kHz.
      Before that fix a scratch/seek travel covered only ~45 % of the wheel's
      real speed. `JOG_SPEED_GAIN=1.5` lifts the bend past rbp's 0.5 rev/s
      dead zone (`controlPitchbend` = `(speed − 0.5) × 0.08`). The previous
      `JOG_PPR=128` saturated the ±8 rev/s clamp, while 1638 alone made slow
      nudges inert.
- [x] Sound Color FX: no select buttons on the Mixstream, so the **Filter**
      effect is re-asserted for the first 30 s (the one-shot select in `init()`
      is dropped before rbp's mixer exists) and the parameter is seeded at
      **50 %** until the panel reports CC11.
- [x] Adapt LEDs: transport notes 8/9/10 unchanged; only the Wheel LED is
      driven from rbp's vinyl state, JP21 loop/keylock/slip LEDs are skipped.
- [x] Two mixer strips only; the SC Live 4 strip-3/4 master-cue hack is
      disabled on NH08S (master cue is enabled once at startup).
- [x] Four-pad performance layer (notes 15–18) on both decks: the mode is read
      live from rbp's `StatWatcher` deck byte `+0x281`, masked with `&3`
      because `getStat()` encodes base mode **+4** with its extended flags.
      Plain pad = `K_PAD1..4`; SHIFT selects `K_PAD5..8` in LOOP/SLIP/BEAT JUMP
      modes. HOT CUE SHIFT keeps `K_PAD1..4` and deletes the cue via rbp's
      internal `0x4103` SHIFT key (`sendKey()` + `isPressed(0x4103, ch)`
      parameter vector), which was verified on both decks.
- [x] Pad LEDs: mode buttons follow rbp's reported mode; pad LEDs use
      `LedType.Simple` velocities (`0x7f`/`0x00`). HOT CUE mirrors `LedStat`
      ids 18–25 (state 2 = blink), LOOP/SLIP light all four, BEAT JUMP lights
      the normal pads and all four while SHIFT is held (pads 5–8 layer).

**Exit:** core 2-channel workflow usable (browse/load/play/cue/mix/monitor)
with reliable input and a working four-pad layer; advanced FX optional.

### Phase 6 — Integration and hardening
- [x] Launcher is Mixstream-safe: stops `enginex-*` + `engine-guardian` and
      `edisksd`, unblanks fb, starts rbp, then the USB watcher.
- [x] USB import verified with a real 57 GB rekordbox stick on **both**
      USB-A ports: `usb-watch.sh` mounts `/dev/sda1` at `/media/usb1/sda1`,
      binds it into the chroot, notifies rbp, and DeviceSQL opens
      `export.pdb` (257 songs / 1 playlist read).
- [x] USB hotplug hardened: sticks enumerate in attach order (`sda1`, then
      `sdb1` after a pull/re-insert). `attach()` compares the mount source in
      `/proc/mounts` with the current partition and remounts a stale
      `/media/usb1/sda1` instead of treating it as "already mounted"; `run()`
      detaches a stale mount when no media device is present. Verified with
      a 32 GB stick after the 64 GB one was pulled (`stale … -> remounting`,
      `USB1 detected -> registered (dev=3)`). See [10 — USB](10-usb.md).
- [x] Safe USB eject: **SHIFT + SoundSwitch** sends rbp's native
      `UsbStop 0x8002` on USB manager channels 1+2 (parallel default,
      `USBSTOP_SEQUENTIAL=1` fallback), then `usb-eject.sh` unmounts and
      removes **all** USB `sdX` devices via sysfs `device/delete`. An
      unshifted SoundSwitch press keeps the SOURCE mapping. See
      [15 — power and eject](15-nh08s-power-and-eject.md).
- [x] Graceful power button: a runtime systemd drop-in preloads
      `poweroff-hook.so` into the stock `az01-pwrbtn` daemon; its
      `reboot(RB_POWER_OFF)` first runs `rbp-shutdown.sh` (stop rbp, eject
      USB, release chroot binds, sync) and then powers off. The drop-in lives
      under `/run` because `/etc` is read-only and is removed by
      `stop-rbp-return-engine.sh`. See
      [15 — power and eject](15-nh08s-power-and-eject.md).
- [x] Source selection solved for the Mixstream: with no source selected,
      **Browse push** opens rbp's SOURCE menu and a second push selects
      **USB1**; **SoundSwitch** is repurposed as a SOURCE button. Measured
      `browseMode` 1/3 → 12 and browse device 0 → 3. See
      [10 — USB](10-usb.md).
- [x] Recovery (stop rbp, restore `engine.service`) documented in
      [11 — runtime launcher](11-runtime-launcher.md).
- [ ] Optional: performance/stability tuning and selective advanced controls.
- [x] NH08S MIDI map implemented in `knobshim2.c` (decks ch 2/3, jog
      `0x37/0x4D`, incremental VU) — Phase 5. LOAD/PLAY/CUE verified live.
- [x] Final deliverables rebuilt and verified: `work/rbx3-run.tgz` contains
      the VU/Settings/pitch/quantize shims (hashes checked against
      `scripts/shims/*.so`); `work/mixstream-pro-plus.patch` applies to a
      pristine `6003702` with both `git apply --check` and `patch -p1
      --dry-run`.
- [x] Re-deployed with the unmount-first recipe in
      [05 — chroot](05-chroot.md): 6-ch S24_LE PCM RUNNING, VU bridge up
      (5-LED post-Main-Vol pair), quantize forced OFF, rbp + USB watcher up.
      Final clean restart without `VU_DEBUG`: VU confirmed on hardware
      (5 LEDs at full master, dark at master zero), Settings/Shift+Settings
      verified, USB1 re-registered on the restarted player.
      `fix-dev.sh` now refuses to touch a still-mounted `/data/rbx3-run/*`
      (deleting a mounted tree wipes the host `/dev` through the bind mount).

**Exit:** repeatable manual start procedure and documented device config.

## 5. Key files

- **Survey / roadmap**: `docs/14-mixstream-pro-plus-survey.md`, this file
- **Runtime**: `scripts/device/start-rb.sh`, `fix-dev.sh`, `usb-watch.sh`,
  `usb-eject.sh`, `rbp-shutdown.sh`, `scripts/build-chroot.sh`
- **Power hook**: `scripts/device/poweroff-hook.c` (`poweroff-hook.so`)
- **Patching**: `tools/patch-rbp/rbp_patch.py`, `scripts/patch-rbp-sclive4.py`
- **Shims**: `scripts/shims/audioshim.c`, `knobshim2.c`, `fbshim-tsc.c`,
  `scripts/shims/Makefile`
- **Display stack**: `tools/build-directfb/`
- **Engine assignments (on device)**:
  `/usr/Engine/AssignmentFiles/PresetAssignmentFiles/NH08S/`

## 6. Open questions / risks

1. ~~**S24_LE vs S32_LE**~~ — resolved: the NH08 accepts S24_LE; playback is
   RUNNING at 6 ch. S32_LE fallback kept as hardening only.
2. ~~**4 vs 6 channels**~~ — resolved: 6 channels (master 0/1, phones 2/3,
   ETA5805 4/5) open and run; audible speaker confirmation still pending.
3. ~~**ETA5805 amp/UCM**~~ — resolved negative: the stock `NH08` UCM targets
   TAS5805M controls that the ETA5805 does not expose, so `alsaucm` fails. The
   amp keeps its boot configuration and follows the physical SPEAKER knob.
4. ~~**Rotation direction**~~ — resolved: `DFB_ROTATE=right`; `left` is
   upside down. The launcher defaults to `right`.
5. **Touch range/calibration** — ILI2117 assumed `[0,2048)` and both axes
   mirrored for `right`; measure the ABS range and alignment on hardware.
6. **VU semantics** — resolved: the Mixstream has a single stereo main-level
   pair on global ch15 CC32/CC33, incremental values `[0,14,27,40,53,66]` for
   its 5 LEDs.  The shim sends post-Main-Vol master L/R with the top step at
   -10 dBFS; rbp's pre-main meter is not used.  `VU_TEST=1` sweeps the five
   steps.
7. ~~**Master cue**~~ — resolved: no physical button, so rbp's master cue is
   enabled once at startup (the JP21 strip-3/4 PFL hack is disabled).
8. **enginex coexistence** — the pre-existing `enginex-*` services and UI hook
   must not restart Engine or fight rbp for audio/MIDI/CPU 3.
9. ~~**rbp crash patch**~~ — resolved: the crash **does** occur on the
   Mixstream (`CRASH pc=0x0031df70 addr=0x9c`); `patch-rbp-sclive4.py` is
   required, and `/data/rbp-audio` must be the patched binary.

## 7. Notes

- Base all changes on measured facts; the Mixstream is NH08S/scarthgap, not
  JP21/Buildroot.
- Keep the existing `/data/enginex` layer intact and reversible.
- Prefer a manual, reversible launch path before any persistence/autostart.

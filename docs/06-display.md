# 06 — Display

The rekordbox UI renders full-screen on the 800×1280 panel, correctly rotated.

## Facts (live)

* `/dev/fb0` = `rockchipdrmfb`, **800×1280 portrait**, 32 bpp, stride 3200,
  3-page-capable (`virtual_size = 800,3840`). The rotation module uses a single
  page (`FRONTONLY`); page flipping is disabled — see Notes.
* DSI-1 connector, `modes: 800x1280`. Mali lib bind-mounted at
  `/usr/lib/libmali.so.14.0`.

## The stack

```
 rbp  ──renders RGB565 1280×800──►  DirectFB 1.4.16 (RX3 libs)
                                        │
                          patched libdirectfb_fbdev.so (rot16)
                          • forces the real fb format, serialises ioctls
                          • rotates 1280×800 RGB565 → 800×1280 RGB32
                                        ▼
                              /dev/fb0 (rockchipdrmfb)
 LD_PRELOAD fbshim.so: reports a 1280×800 RGB565 logical fb, 60 fps pacing
```

On device, `/tmp/dfbdig9.log` contains
`ROTINIT: real_fb=800x1280 pitch=3200 (orig_var=1280x800)`.

## Required: `directfbrc`

`usr/etc/directfbrc` (and `/etc/directfbrc`) **must** contain:

```
no-hardware
no-cursor
system=fbdev
fbdev=/dev/fb0
```

Without `no-hardware`, DirectFB takes the GPU/dri path and **oopses the
kernel**; the SC Live 4 boots with `panic_on_oops=1`, so the unit reboots.
`scripts/build-chroot.sh` writes this file.

## Artifacts

All supplied by the shared RK3288 display build (see
[`scripts/build-chroot.sh`](../scripts/build-chroot.sh)):

| Piece | Source |
|---|---|
| DirectFB 1.4.16 core libs | DirectFB build tree |
| patched fbdev module | `libdirectfb_fbdev-rot16.so` |
| `libdirectfb_linux_input.so`, `libdirectfbwm_default.so` | display build modules |

Rotation is selected at runtime with `DFB_ROTATE=left`.

## Module path

DirectFB 1.4.16 looks for modules in `/lib/directfb-1.4-6`, but the RX3 rootfs
keeps `/lib` separate from `/usr/lib`. `scripts/build-chroot.sh` creates

```
/lib/directfb-1.4-6 -> /usr/lib/directfb-1.4-6
/lib/directfb-1.4-0 -> /usr/lib/directfb-1.4-0
```

Without them DirectFBCreate fails (`dfb_core_create ret=17`,
`opendir /lib/directfb-1.4-6/systems failed`) and rbp crashes in
`DS_HW_Glib3_DFB.c` with `addr=0x30`.

## Blank state

Engine stops with `/sys/class/graphics/fb0/blank = 4` (powerdown).
`start-rb.sh` writes `0` before launching rbp; with the panel blanked the
first DirectFB surface setup is unreliable.

## Notes

* Do **not** set `layer-size` or `layer-rotate` in `directfbrc`.
* Legacy fb page flipping is **not usable** on this panel. The driver advertises
  3 pages (`yres_virtual=3840`, `xpanstep=ypanstep=1`) and `FBIOPAN_DISPLAY`
  accepts nonzero offsets, but cycling frames through the off-screen pages makes
  the panel **flash and become unreadable** (tested 2026-12-12, NH08S panel).
  Keep the single-buffer rotation (the module still requests `FRONTONLY`).
  **Do not retry `FBIOPAN_DISPLAY` page flipping here**; a future tear-free
  attempt should use a DRM atomic flip/plane instead. Implementation notes and
  the preserved Phase 2 code are in
  `work/mixstream-pro-plus-rotation-tearing.md` and
  `work/phase2-pageflip-20261212T174510Z/` (untracked scratch, not shipped).
* Rotation direction: the SC Live 4 uses `DFB_ROTATE=left`; on the Mixstream
  Pro Plus that renders the UI **upside down**, so `start-rb.sh` defaults to
  `DFB_ROTATE=right` there. Override with `DFB_ROTATE=left|right` for other
  panels. A wrong value shows the UI sideways or inverted, not garbled.
* The patched fbdev module no longer writes `/tmp/rot_surface.dump` (6 MB per
  flip) or logs every flip/surface lock to `/tmp/dfbdig9.log`. The one-shot
  startup/probe logs remain. When rebuilding the module, remember the
  `patchelf --replace-needed ...so.6 ...so.0` step from
  `tools/build-directfb/README.md`: without it the module asks for
  `libdirect-1.4.so.6`, DirectFB fails to load it, and rbp segfaults in
  `DS_HW_Glib3_DFB.c`.

# mesa-aliveos

AliveOS patched Mesa package built on top of official Mesa releases using a clean patch queue (`CachyOS`-style PKGBUILD on upstream tarballs).

Current base: **Mesa 26.3.2** (patches `0001`-`0017` apply with `-F0`).

Provides universal x86_64 Gallium OpenGL and VA-API hardware video acceleration drivers while coexisting cleanly with Arch Linux's standalone `vulkan-radeon`, `vulkan-intel`, `vulkan-nouveau`, `vulkan-swrast`, and `opencl-mesa` packages.

## Key Fixes & Improvements (26.3.1-4)

- **Arch Linux `extra/mesa 1:26.3.1-3` Base Patches (`0001`–`0002`)**:
  - Includes `0001-panfrost-Fix-types-of-panfrost_vdrm-functions.patch` and `0002-Revert-mesa-don-t-advertise-APIs-that-are-not-built.patch` (Mesa #16934 fix for `-Dgles1=disabled` builds) as the Arch Linux baseline beneath the AliveOS patches (`0003`–`0006`).
- **Chromium `VaapiVideoDecoder` & Direct Progressive `NV12` (`0006`)**:
  - Decodes progressive `NV12` directly from VP4 `MSPPP` (`low700 &= ~0x10`) with zero extra VRAM or VPP copy, and enables `nvc0` block-linear `DRM_FORMAT_NV12` DMABUF modifier support for `gbm_bo_import()` in Chromium and `mpv`.
- **Nouveau Fermi / VP4 (`NVC3` / `GF106M`) VA-API Stability**:
  - Fixed `nouveau_vp3_decoder_destroy()`, `firmware_present()`, and `nvc0_screen_destroy()` channel/subchannel teardown ordering to eliminate PFIFO `CTXSW_TIMEOUT` hangs.
  - Implemented `fence_wait` / `destroy_fence` and `out_fence` export on `nouveau_vp3` decoder channels and isolated decoder pushbuf callbacks from the 3D screen fence sequence.
  - Fixed VA-API interlaced surface sizing, image upload clamping (`GF100_M2MF` `XY_OUT_OF_BOUNDS`), and H.264 `max_references` decoder recreation.
- **VL Compositor `yuv420p` Chroma Output**:
  - Fixed plane-order indexing and `VL_COMPOSITOR_PLANE_V` sampler binding on the graphics shader deinterlace path so VA-API VPP `yuv420p` outputs accurate U/V planes.
- **Nouveau `nvc0` Compiler, `gl_FragCoord.z`, & OpenGL 4.6 (`0005`, `0007`, `0008`)**:
  - Forced linear interpolation for `TGSI_SEMANTIC_POSITION` (`VARYING_SLOT_POS` / `gl_FragCoord`) in `nv50_ir_from_nir.cpp` even when NIR marks it `INTERP_MODE_SMOOTH`, fixing `gl_FragCoord.z` corruption in Dolphin (`FastDepthCalc`, e.g., *Metal Gear Solid: The Twin Snakes* cargo dock perspective fog).
  - Added experimental opt-in draw batching (`NOUVEAU_BATCH_DRAWS=1`) in `nvc0_vbo.c` to skip per-draw `PUSH_KICK(push)` and batch consecutive draws into fewer kernel pushbuf submissions (default off for compatibility; `NOUVEAU_BATCH_DRAWS=1 dolphin-emu` more than doubles MGS:TS FPS on `NVC3`).
  - Increased register allocator spill retry limit from `3` to `8` for high-register-pressure shaders.
  - Enabled GLSL `460` (`OpenGL 4.6`) feature level on `nvc0`.
- **Nouveau `nvc0` 32bpp Color Tile Compression (`0017`)**:
  - Selects `NV_MMU_PTE_KIND_C32_2C` (`0xd8`) for 32bpp MS0 color resources on the `gf100`/`gk104` and `gm200`/`gp100` MMU kind tables (Fermi through Pascal). `MS2/4/8` keep their existing kinds, 32bpp depth/stencil keeps the uncompressed MS0 kind, and scanout/shared/display-target surfaces stay tiled but uncompressed. `NVC0_NO_COMPRESSION=1` forces the uncompressed path.
  - Gated on the UVMM comp-page shift from [`nouveau-dkms` #59](https://github.com/Twilight0/nouveau-dkms/pull/59) (`0038`); allocations are padded to the comp page and `NVC0_COMPRESS_MIN_KB` (default `64`) bounds the padding.
- **Full Codec & x86_64 Gallium Support**:
  - Built with `-Dvideo-codecs=all`, `-Dgallium-va=enabled`, `-Dgallium-extra-hud=true`, and drivers `r300,r600,radeonsi,nouveau,virgl,svga,llvmpipe,softpipe,iris,crocus,i915,zink`.

## Installation

### From `aliveos-repo` (Prebuilt Binary)

With `[aliveos-repo]` configured in `/etc/pacman.conf`:

```bash
sudo pacman -Syu mesa-aliveos
```

### From GitHub Releases

Download the `.pkg.tar.zst` archive from [Releases](https://github.com/Twilight0/mesa-aliveos/releases/latest) and install:

```bash
sudo pacman -U mesa-aliveos-26.3.2-1-x86_64.pkg.tar.zst
```

### From AUR

```bash
yay -S mesa-aliveos
```

### Manual Build

```bash
git clone https://github.com/Twilight0/mesa-aliveos.git
cd mesa-aliveos
makepkg -si
```

## Documentation

- [CHANGELOG.md](CHANGELOG.md) — release history and included patches
- [NOTES-nvc0-m2mf-xy-out-of-bounds.md](NOTES-nvc0-m2mf-xy-out-of-bounds.md) — root-cause analysis of Fermi VP4 and M2MF bugs
- [TODO.md](TODO.md) — ongoing investigations (Dolphin PR #14993 `gl_FragCoord.z`, Chromium progressive `NV12` DMABUF export)

## Support

This project is free and open-source software, maintained by Twilight0.
It is provided free of charge; no physical goods, paid support, priority
service, or other benefits are sold.

If the project helps keep your older NVIDIA GPU useful on a modern Linux
system, you can voluntarily sponsor its maintenance through
[GitHub Sponsors](https://github.com/sponsors/Twilight0) or
[Open Collective](https://opencollective.com/nouveau-dkms).
Sponsorship supports maintainer time, hardware testing, documentation, and
releases. It does not purchase software, support, or priority treatment.

Questions and problem reports are welcome through GitHub Issues and
Discussions. Monthly sponsorships can be cancelled at any time.

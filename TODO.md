# mesa-aliveos TODO

Target hardware: NVIDIA GeForce GT 555M (`GF106M`, `NVC3`, Fermi / `nvc0`, VP4).

## 1. Pre-Existing Functional Changes Since Upstream (Tested)

- [x] **MRT / `separateFragData` handling** — **Reverted to upstream (bug found during testing)**
  - Files: `src/gallium/drivers/nouveau/codegen/nv50_ir_from_nir.cpp`, `src/gallium/drivers/nouveau/nvc0/nvc0_program.c`
  - Finding: The pre-existing patch inverted the semantics of `separateFragData` and `fp->hdr[0] |= 0x4000` (`SPHV3_T1_MRT_ENABLE`), breaking legacy `gl_FragColor` broadcast to multiple render targets (`RT1` got `(0,0,0,255)` in Test `1d`) and allowing single-output `layout(location = 0) out` shaders to broadcast. Upstream `separateFragData` is a misnomer for `color0_writes_all_cbufs` (`MRT_ENABLE = 0` broadcasts, `MRT_ENABLE = 1` enables separate MRTs). Reverted both files to upstream; all 6 MRT/broadcast tests (`1a`–`1f`) now pass.
- [x] **Register allocator spill retry increase (`3 -> 8`)**
  - File: `src/gallium/drivers/nouveau/codegen/nv50_ir_ra.cpp`
  - Verified: 72-live-scalar compute shader (`max_err = 3.8e-6`) and 96-live-scalar fragment shader both compiled and matched CPU reference outputs with zero GPU faults.
- [x] **GLSL feature level bump (`430 -> 460`)**
  - File: `src/gallium/drivers/nouveau/nvc0/nvc0_screen.c`
  - Verified: `glxinfo` and EGL Core 4.6 context report OpenGL `4.6` / GLSL `4.60` on `NVC3` (all GL 4.4–4.6 required extensions are exposed by `nvc0`). Tested `#version 450 core` (`ARB_enhanced_layouts` `component` + `offset`, `dFdxFine`/`dFdyFine`, `gl_CullDistance`) and `#version 460 core` (`gl_BaseVertex`/`gl_BaseInstance`/`gl_DrawID`, `allInvocations`/`allInvocationsEqual`/`anyInvocation`, `atomicCounterAdd`) — all passed with exact readbacks and zero GPU faults.

## 2. Investigate & Fix `gl_FragCoord.z` Corruption in Complex Shaders (Dolphin PR #14993)

Reference: https://github.com/dolphin-emu/dolphin/pull/14993 (closed because root cause is in Mesa/Nouveau, not Dolphin).

- **Symptom**: With `FastDepthCalc` enabled (deriving fog/ztexture depth `zCoord` from hardware `gl_FragCoord.z` / `rawpos.z`), full game shaders on Fermi (`NVC3`) read a wrong `gl_FragCoord.z`, saturating perspective fog across scenes:
  - *Metal Gear Solid: The Twin Snakes* — cargo dock renders as a solid dark-green wash (HUD/minimap unaffected)
  - *Super Smash Bros. Melee* — menus wash out, some characters/stages wrong
  - *Super Mario Sunshine* — Mario turns monochrome in goop
- **Key clue from PR #14993**: Minimal isolated GL repros (fog math, `gl_FragCoord.z` under `ARB_clip_control`/reversed depth, `early_fragment_tests`, dynamic sampler indexing) passed, whereas full game shaders failed with a cold shader cache.
- **Mesa Investigation Plan**:
  - [ ] Capture the failing fragment shader NIR + `nv50_ir` / emitted Fermi SASS (e.g. via `MESA_SHADER_CAPTURE_PATH` or `NV50_PROG_DEBUG` on a debug build, or apitrace/RenderDoc capture of one failing draw call) and compare `gl_FragCoord.z` (`SV_POSITION.z` / `IPA` / `INTERP`) lowering against a working shader.
  - [ ] Audit `nv50_ir_from_nir.cpp`, `nv50_ir_lowering_nvc0.cpp`, `nv50_ir_peephole.cpp`, and `nv50_ir_ra.cpp` for:
    - `FRAG_COORD` / `SV_POSITION` interpolation (`IPA` / `0x78` slot, `fragCoord` register allocation or spilling across heavy register pressure / multiple RA retries!).
    - `nvc0_program.c` (`nvc0_fp_gen_header`: `fp->hdr[5]` `imap.sysval` bit for `SV_POSITION.z` / `0x78` when `gl_FragCoord.z` is read, `early_fragment_tests`, `depth_layout`, or `centroid`/sample shading interactions).
    - `nvc0_state_validate.c` / `nvc0_shader_state.c` (`NVC0_3D_DEPTH_RANGE` / `CLIP_CONTROL` / `VIEWPORT_TRANSFORM` / `FRAG_COORD` state dirtying across draws).
  - [ ] Build a minimal standalone Mesa reproducer once the failing NIR/SASS pattern is identified, implement the fix in `nvc0` / `nv50_ir`, and verify with `FastDepthCalc = True` on cold shader cache.

## 3. Chromium / VA-API DMABUF Export Experiments (Completed — Branch B Shipped in `26.3.1-2`)

Both approaches were implemented and verified on dedicated git branches in `src-dev/`:

### Branch A: VPP Copy (`vaapi-export-vpp-nv12`) — Verified & Kept for Reference (`f8f2d2d6`)
- [x] Implemented lazy progressive `PIPE_FORMAT_NV12` `export_buffer` + `vlVaUpdateExportBuffer()` (`vlVaPostProc` weave) + `nvc0` YUV DMABUF modifier support.
- [x] Verified in `mpv`, `test_va_export`, `test_gbm_nv12`, and YouTube H.264 in `google-chrome-stable` with zero kernel errors.

### Branch B: Direct Progressive `NV12` from `MSPPP` (`vaapi-msppp-progressive-nv12`) — Shipped in `26.3.1-2` (`a47e2a6b`)
- [x] Disassembled `nvc3_fuc086` (`MSPPP`) and confirmed bit `0x10` of `low700` controls field-separated output (`0x718`/`0x71c`, `0x720`/`0x724`).
- [x] Cleared `0x10` when `!target->base.interlaced`, enabled `PIPE_VIDEO_CAP_SUPPORTS_PROGRESSIVE` on `nvc0`, allocated progressive `PIPE_TEXTURE_2D` `NV12` surfaces, and added `util_format_is_yuv()` `tile_flags = 0xfe` in `nvc0_choose_tiled_storage_type()`.
- [x] Verified byte-for-byte identical `YUV420p` output at `64x64`, `640x360`, `854x480`, `1280x720`, `1920x1080`, and `720x480` interlaced H.264, `52.69 dB` PSNR on `1280x720` MPEG-2, smooth YouTube H.264 playback in Chrome, and 15x rapid teardown stress testing with zero kernel errors.

## 4. Additional Verification & Packaging

- [x] Test MPEG-1/2 hardware decoding clips through VA-API to confirm VP4 teardown and fence sync beyond H.264 (verified on `GF106` / `NVC3`, `mesa-aliveos 26.3.2-1`: MPEG-1 `320×240` **bit-exact**, MPEG-2 `640×360` **PSNR=66.11 dB**, 10× rapid teardown stress pass, zero kernel faults; VC-1 still needs a sample clip since `ffmpeg` lacks a built-in VC-1 encoder).
- [x] Check `src/gallium/frontends/va/decode.c` (`handleVASliceDataBufferType`) for packed multi-slice H.264 buffers (verified 4-slice `640×360` H.264 **bit-exact** + 10× rapid teardown stress pass on `NVC3`, zero kernel faults).
- [x] **Package & distribute `mesa-aliveos` 26.3.1-1** — published to GitHub (`Twilight0/mesa-aliveos`), AUR (`mesa-aliveos`), and `aliveos-repo` (`v26.3.1-1`).
- [x] **Import remaining `francesco-stimola/mesa-nouveau-fixes` (`v2.2.0`, MR `!46660` & `!45340`) patches (`0015`, `0016`)**
  - `0015`: `vl/compositor` progressive `VL_COMPOSITOR_NONE` `bob` fix (`35.22 dB -> inf` bit-exact H.264 `scale_vaapi` PSNR on `NVC3`), `nvc0_video_buffer_create_with_modifiers` for GStreamer VA, `nvc0_dmabuf_storage_type`, VP3 (`nv98`) progressive `NV12` + `bitplane_bo` teardown wait + `mpeg12_last_structure` reset, and VP2 (`nv84`) progressive `nv50_blit_weave`.
  - `0016`: Tesla VP2 (`nv84`) H.264 (`0022`–`0028`), MPEG-2 (`0030`–`0033`), and decode-only VA entrypoint (`0034`) fixes.

## 5. Compiler & Gallium `nvc0` Performance (`nv50_ir` / Z-Cull / Tile Compression)

- [ ] **Reduce `nvc0` Draw-Call / State-Validation & `GEM_PUSHBUF` Overhead** (note: skipping `PUSH_KICK` in `nvc0_draw_vbo()` requires retaining `3D_IDX`/`3D_TEXT`/`3D_BINDLESS`/`3D_VTX_TMP` in `bufctx_3d` until kick/flush to avoid dynamic VBO/texture corruption)
  - Files: `src/gallium/drivers/nouveau/nvc0/nvc0_state_validate.c`, `nvc0_vbo.c`, `nouveau_winsys.h`
  - *1080p `GF106M` (`0f`) benchmark signal:* On draw-call/state-heavy `glmark2` `ideas`, Vulkan (`Zink/NVK GF106`) beat native OpenGL `nvc0` by **2.0x (`649` vs `326 FPS`)** even with Zink translation overhead.
  - Trim redundant `nvc0_validate_3d` state checks and constant-buffer re-uploads, re-evaluate `mesa_glthread` stability once Fermi context-teardown/locking is verified, and investigate migrating `nvc0` submission toward modern `NOUVEAU_EXEC` / `VM_BIND` UAPI to reduce per-flush `DRM_IOCTL_NOUVEAU_GEM_PUSHBUF` syscall overhead.
- [ ] **Dual-Issue Warp Scheduling & Superscalar Execution in `nv50_ir`**
  - Files: `src/nouveau/codegen/nv50_ir_*.cpp` / `src/gallium/drivers/nouveau/codegen/`
  - Fermi SM20/SM21 (`GF100`/`GF104`/`GF106`) features two warp schedulers and superscalar dispatch units per SM capable of co-issuing independent instruction pairs (e.g. ALU + TEX/MEM or INT + FP32 FMA). Enhance `nv50_ir` scheduling to bundle dual-issue pairs (`terrain`: `60 FPS`, `jellyfish`: `504 FPS` at 1080p `0f`).
- [x] **Register Spilling Mitigation & Graph-Coloring Constant Rematerialization** (`0014` immediate & constbuf rematerialization in `SpillCodeInserter::run()`)
  - File: `src/gallium/drivers/nouveau/codegen/nv50_ir_ra.cpp`
  - Rematerialize uniform expressions, constants, and address calculations during register allocation instead of spilling to slow local DDR3 VRAM (especially impactful on register-heavy fragment shaders like `terrain` and `jellyfish`).
- [ ] **Lossless Z-Cull & Color Tile Compression Integration**
  - Files: `src/gallium/drivers/nouveau/nv50/nv50_surface.c`, `nvc0/`
  - Bind kernel `TAGRAM` buffer allocations (paired with `nouveau-dkms`) to depth/stencil and color targets to activate hardware Z-Cull and tile compression, reducing DDR3 rasterization bandwidth pressure (`terrain`: `60 FPS`, `refract`: `124 FPS` at `95%` HW busy).

## 6. Compute, OpenGL 4.x Stability & Desktop Compatibility (`nvc0` / Wayland EGL)

- [x] **Fermi SSBO 64-Bit Address Bounds Clamping (`TargetNVC0`)**
  - Files: `src/gallium/drivers/nouveau/codegen/nv50_ir_lowering_nvc0.cpp`, `nv50_ir_lowering_nvc0.h` (`0011`)
  - Clamps effective SSBO offsets via `MIN(offset, length - end)` (with `length < end` guard to avoid 32-bit unsigned wrap-around) before `OP_ADD(TYPE_U64)` pointer construction in `lowerMemoryBufferOp()`, preventing `OOR_ADDR` / `PT_NOT_PRESENT` faults on OOB reads/writes/atomics (verified on `NVC3`).
- [x] **Color Target 256-Byte (`0x100`) Base Alignment Enforcement**
  - Files: `src/gallium/drivers/nouveau/nouveau_buffer.c`, `nvc0/nvc0_surface.c` (`0009`)
  - Audited: `nouveau_buffer_allocate` already aligns buffer widths to `0x100`, `nouveau_mm` uses `MM_MIN_ORDER = 7` (`128B`), and `nvc0_clear_buffer` handles `offset & 0xff` alignment.
- [ ] **Non-Fatal Compute/Shader Fault Containment & Zero-Page / OOB Guarding (Mesa-Side)**
  - Complement `TargetNVC0` SSBO bounds clamping with safe OOB read/write lowering in `nv50_ir` / `nvc0` so invalid shader/compute dispatches never trigger fatal channel kills (`nvkm_runl_rc_cgrp`).
- [x] **Wayland EGL Visual Format Matching & Graceful Fallback**
  - File: `src/gallium/drivers/nouveau/nvc0/nvc0_screen.c` (`0012`)
  - Restricted `PIPE_BIND_DISPLAY_TARGET | PIPE_BIND_SCANOUT` for `>8 bpc` RGB formats (`10`-bit and `16`-bit/float) on pre-Kepler (`class_3d < NVE4_3D_CLASS`); verified `eglinfo -p wayland` on `NVC3` exposes only `8`-bit visuals.
- [x] **Nouveau Fermi `drirc` (`mesa_glthread=false`)**
  - File: `src/util/00-mesa-defaults.conf` (`0013`)
  - Added `<device driver="nouveau">` setting `mesa_glthread_driver=false` and `mesa_glthread_app_profile=0` by default.
- [x] **Missing Native OpenGL 4.5 / 4.6 Extensions on `nvc0`**
  - Verified in `nvc0_screen.c` and `glxinfo` on `NVC3`: `GL_ARB_indirect_parameters`, `GL_ARB_pipeline_statistics_query`, `GL_ARB_transform_feedback_overflow_query`, and `GL_ARB_gl_spirv` are already exposed.
- [x] **Mesa Rusticl: `CL_DEVICE_MAX_MEM_ALLOC_SIZE`** *(already set in `nvc0_screen.c`)*
  - Location: `src/gallium/drivers/nouveau/nvc0/nvc0_screen.c:184-185`
  - Verified on `NVC3` (`RUSTICL_ENABLE=nouveau clinfo`): `nvc0_screen.c` already exposes `caps->max_mem_alloc_size = caps->max_global_size = nouveau_device_get_global_mem_size(dev)`. `rusticl` caps `CL_DEVICE_MAX_MEM_ALLOC_SIZE` at `2147483647` (`2047 MiB`, `i32::MAX`) out of `3063 MiB` global VRAM (not 25% / `768 MiB`).
- [ ] **Mesa Rusticl: Enable `gallium-rusticl` & Optimize `h2d_pinned` Upload Throughput**
  - Files: `PKGBUILD` (`-D gallium-rusticl=true`), `src/gallium/drivers/nouveau/nouveau_buffer.c`, `nvc0/nvc0_transfer.c`
  - Root cause isolated on `NVC3` (`64 MiB × 10` microbench): pure GPU `clEnqueueCopyBuffer` is symmetric (`h2d = 2.00 GB/s`, `d2h = 1.95 GB/s`), and pure CPU `memcpy` on `pin_buf` is symmetric (`write = 1.61 GB/s`, `read = 1.82 GB/s`). The `h2d_pinned` (`0.39 GB/s`) vs `d2h_pinned` (`2.83 GB/s`) asymmetry comes from `nouveau_buffer_transfer_map()`:
    1. Every `clEnqueueWriteBuffer` allocates/maps/frees a fresh GART staging BO (`nouveau_mm_allocate` + `BO_MAP`) and copies `host -> GART` before `nvc0_m2mf_copy_linear(VRAM, GART)` (`h2d_before_d2h = 0.65 GB/s`).
    2. After any `clEnqueueReadBuffer`, `nouveau_buffer_cache()` keeps a persistent `buf->data` sysmem shadow copy, turning later `d2h` reads into RAM-to-RAM `memcpy` (`2.83 GB/s`) while forcing later `h2d` writes through an extra copy (`host -> buf->data -> GART -> VRAM`, dropping to `0.58 GB/s`).
- [x] **Handle `nir_op` `pack`/`unpack_32_2x16` Ops in `nv50_ir_from_nir.cpp` (Issue `#2` — Cemu OpenGL 4.6)**
  - File: `src/gallium/drivers/nouveau/codegen/nv50_ir_from_nir.cpp` (`0018`)
  - Implemented `nir_op_unpack_32_2x16`, `nir_op_unpack_32_2x16_split_x`, `nir_op_unpack_32_2x16_split_y`, `nir_op_pack_32_2x16`, and `nir_op_pack_32_2x16_split`.

## 7. Hardware Video Encoding, Hybrid H.265/HEVC & Vulkan (`VA-API` / `nvk-fermi`)

- [ ] **Hybrid Compute-Shader VA-API H.264 Encoder (`VAEntrypointEncSlice`)**
  - Files: `src/gallium/frontends/va/`, `src/gallium/drivers/nouveau/nvc0/`
  - Implement a 4-stage compute-backed `pipe_video_codec` (`RGB -> NV12`, parallel SM `SAD/SATD` motion estimation, integer DCT/quantization, host CAVLC/CABAC packing) for OBS Studio (`obs-vaapi`), FFmpeg (`h264_vaapi`), PipeWire, and GStreamer.
- [ ] **Hybrid CPU + GPU Compute H.265/HEVC Decoder (`VAProfileHEVCMain` / `VAProfileHEVCMain10`)**
  - Files: `src/gallium/frontends/va/`, Gallium NIR compute shaders (`nvc0` and architecture-independent Gallium drivers)
  - Precedent: NVIDIA proprietary hybrid HEVC decoder on Kepler/Maxwell Gen 1 (`GM107`) and Intel Haswell/Broadwell.
  - Architecture split:
    - **CPU (serial)**: CABAC entropy decoding and slice/tile header syntax parsing into flat per-CTU command/residual buffers.
    - **GPU Compute (parallel, ~70–80% of decode cost)**: Inverse quantization + IDCT/IDST (`4x4`–`32x32`), 8-tap luma / 4-tap chroma motion compensation, wavefront/row-parallel intra prediction, and in-loop deblocking filter (DBF) + Sample Adaptive Offset (SAO).
    - **Zero-Copy Presentation**: Output directly into GPU `NV12` (8-bit) or `P010` / dithered `NV12` (10-bit `Main 10` — unlocking 10-bit HEVC on 8-bit VP4 hardware) for `mpv`, `ffmpeg`, VLC, Jellyfin, and Chromium.
  - Expected impact: ~50–70% CPU reduction vs. pure software `libavcodec`, making 1080p60 8-bit/10-bit HEVC smooth on reclocked Fermi GPUs (and reusable on Kepler/Maxwell 1).
- [ ] **Hybrid CPU + GPU Compute H.265/HEVC Encoder (`VAProfileHEVCMain` + `VAEntrypointEncSlice`)**
  - Natural extension after the hybrid H.264 compute encoder (~60% of GPU compute scaffolding — pyramid downscaler, hierarchical `SAD/SATD` motion estimation, rate control, VA-API encode plumbing — transfers directly).
  - Target a constrained real-time subset (e.g., `16x16` / `32x32` CUs, fast 1-pass CBR/CQP, simplified intra modes, GPU hierarchical ME + transform/quant/loop-filter + CPU rate control & CABAC packing) for OBS / screen recording / streaming.
- [ ] **Kepler (`GK104+`) & Maxwell (`GM107+`) Fixed-Function `MSENC` (`0x1c2000` / `0x1c8000`) VA-API Encode**
  - Files: `src/gallium/drivers/nouveau/nve4/`, `nvc0/`, `nv50/`
  - Expose hardware `NVENC`/`MSENC` H.264 encoding via Gallium VA-API.
- [ ] **Investigate `@Youssef3mk`'s Kepler (`GK104`) VP5 Video Decode & NVENC Encode Patches**
  - Sources: [`Youssef3mk/mesa-git`](https://github.com/Youssef3mk/mesa-git) (userspace) paired with [`Youssef3mk/kernelpatch/patches`](https://github.com/Youssef3mk/kernelpatch/tree/main/patches) (`0002-video_deoce_gk104_fix.patch`, `0003_video_decode_gk104.patch`, `0004_video_encode_gk104.patch`; kernel audit tracked in [`Twilight0/nouveau-dkms/docs/TODO.md`](https://github.com/Twilight0/nouveau-dkms/blob/master/docs/TODO.md), Discussion `#51`).
  - **VP5 Decode & VA-API Plumbing**: Audit `va.patch`, `video.patch`, `0004-mesa-nouveau-gbm-nv12-multiplane.patch`, and `0010-mesa-vl-fix-rgb-to-yuv-gfx-csc-matrix.patch` against existing `mesa-aliveos` VA-API/progressive-NV12 patches (`0003`, `0010`, `0015`, `0016`) to separate Kepler VP5 decode fixes from already-merged or Fermi-conflicting changes.
  - **Kepler (`GK104`) NVENC H.264 Encode**: Audit `0001-mesa-nouveau-gk104-nvenc-channel.patch`, `0002-mesa-gk104-h264-encode.patch`, `0009-mesa-nouveau-gk104-h264-rc-range.patch`, and `0011-mesa-nouveau-gk104-h264-encode-limits-perf.patch` for:
    - Kernel UAPI alignment (`NOUVEAU_FIFO_ENGINE_NVENC = 0x400`, `GK104_NVENC` class `0x90b7`, `nouveau/nve4_fuc1c2` firmware) and clean fallback on stock kernels and non-NVENC GPUs (such as Fermi `GF106M`).
    - Encoder teardown/fence safety (no PFIFO hangs), rate-control behavior, and real-world validation with `ffmpeg -c:v h264_vaapi`, OBS Studio, and GStreamer.
    - Clean portability onto `mesa-aliveos` (`26.3.2+`) and generalization beyond `GK104` (`0xe4`) to other Kepler (`GK106`/`GK107`/`GK110`/`GK208`) and Maxwell 1 (`GM107`) GPUs.
- [ ] **Fermi Vulkan 1.0 / 1.1 (`nvk-fermi`) & Zink** — *Tracked in sibling project `vulkan-nouveau-aliveos`*
  - Location: `src/nouveau/vulkan/`, `src/nouveau/compiler/nak/sm20.rs`
  - Upstream `NAK` already contains a 3,155-line `sm20.rs` backend with Fermi `TexRef::Bound(idx)` implemented in `OpTex::encode()` (currently gated at `sm >= 30`), and `NVK` already supports Kepler (`0xa097`). See `vulkan-nouveau-aliveos/TODO.md` for Milestones 1–3 (`sm < 30` hardware-scoreboarded emission, `hasvk`-style 128 `TIC` / 32 `TSC` / 8 `SU` bound-descriptor lowering, `0x90c0` compute, DXVK 1.10.3, and Zink).

---

## 8. Split `0003` by Layer — Actionable Work Items

Context: Mesa closed MR !47149 ("frontends/va: recreate the h264 decoder only for
more references") unmerged on 2026-12-08. @nowrep's objection was **layering**,
not correctness: the VA frontend is shared by radeonsi/i965/nouveau, so a
nouveau-specific workaround does not belong there. @airlied then noted the driver
fix already covers the hazard, so the frontend change was an optimisation without
a real-world stream to justify it.

The reason `0003` exists at all still holds — on Fermi (`GF106M`/`NVC3`, VP4),
tearing down a decoder that is still in flight hangs the GPU (PFIFO
`CTXSW_TIMEOUT`, `SCHED_ERROR 0d`). That fix belongs in the gallium nouveau
driver, **not** the kernel (`nouveau-dkms` is unrelated: it carries VM_BIND/EXEC
syncobj uAPI and reclocking for NVK/Vulkan). `0003` is already 100 % userspace
Mesa; the work below is about splitting it so each layer is separable.

### 8.1 Current state of `0003`

`0003-nouveau-vaapi-vp4-fix-teardown-sync-and-m2mf-bounds.patch` mixes four
layers across 10 files:

| Layer | Files | Hunks |
|---|---|---|
| Gallium nouveau driver (teardown/fence) | `nouveau_fence.c`, `nouveau_screen.c`, `nouveau_vp3_video.c`, `nvc0_screen.c`, `nvc0_video.c` | 12 |
| Gallium nouveau winsys | `winsys/nouveau/drm/nouveau.c` | 1 |
| Gallium nouveau (transfer bounds) | `nvc0/nvc0_transfer.c` | 1 |
| VA frontend (shared) | `va/surface.c`, `va/image.c`, `va/picture_h264.c` | 5 |

### 8.2 Target layout — three patches, one deletion

- [ ] **`0003-nouveau-vp4-decoder-teardown-sync.patch`** *(rename of current 0003)*
  - Keep hunks in: `nouveau_fence.c` (both), `nouveau_screen.c`
    (`nouveau_pushbuf_cb`), `nouveau_vp3_video.c` (all 4),
    `nvc0_screen.c` (both), `nvc0_video.c` (both),
    `winsys/nouveau/drm/nouveau.c`.
  - Drop from it: `nvc0_transfer.c`, `va/surface.c`, `va/image.c`,
    `va/picture_h264.c`.
  - Rename because it will no longer touch VA or M2MF.

- [ ] **`0017-nouveau-nvc0-m2mf-transfer-bounds.patch`** *(new)*
  - Move the `nvc0_transfer.c` hunk here: defensive clamp of
    `nvc0_m2mf_transfer_rect()` dimensions.
  - Independent bug: prevents a `GF100_M2MF` `XY_OUT_OF_BOUNDS` hardware fault.
    No VA dependency; applies standalone.

- [ ] **`0018-va-interlaced-surface-size-and-upload-bounds.patch`** *(new)*
  - Move `va/surface.c` (1 hunk: sync `surface->templat.interlaced`) and
    `va/image.c` (3 hunks: `vlVaVideoSurfaceSize`, `vlVaGetImage`,
    `vlVaUploadImage` clamp) here.
  - Isolated deliberately: this is the shared VA frontend, the layer upstream is
    trying to shrink. Keeping it separate means a Mesa bump can drop or rebase
    it without disturbing the driver fixes.

- [ ] **Delete the `va/picture_h264.c` hunk entirely.**
  - The behaviour it provided is already delivered by the driver hunks kept in
    the renamed `0003`: `nouveau_vp3_decoder_destroy()` waits on `ref_bo` /
    `inter_bo` / `bsp_bo` and frees `dec->pushbuf` / `dec->channel` before
    deleting the VP4 engine objects, and `nvc0_screen_destroy()` idles and
    orders channel-first before releasing `eng3d..nvsw`.
  - The frontend hunk only avoided *triggering* a teardown — a redundant
    optimisation on top of a hazard already removed two files away in the same
    patch. Nothing needs relocating.

- [ ] Update `PKGBUILD` `source=()` and `sha256sums=()` for the new file names.

### 8.3 Conflict check against the MR backports already in tree

Verified — no conflicts, all three patches apply on top of `0001`–`0016`:

- `0010` touches `va/picture_mpeg12.c` in the frontend only; no overlap with the
  `va/image.c` / `va/surface.c` hunks moving to `0018`.
- `0010`'s `nouveau_screen.c` hunk is in `nouveau_screen_bo_get_handle()`
  (`whandle->size`); `0003`'s is in `nouveau_pushbuf_cb()`. Different functions,
  both needed.
- `0016` is VP2/`nv84` only — zero overlap.

### 8.4 Not to be resubmitted upstream

`va/picture_h264.c` — closed as !47149, correctly. Keep no local copy. If
@nowrep later removes late decoder creation from the VA frontend, test it on the
GT 555M first: nouveau sizes its buffers and VP reference slots from
`max_references`, so that is the part needing verification on Fermi.

### 8.5 Upstream status of each layer (checked against `main`, 2026-12-08)

| Change | In `main`? | Open MR? |
|---|---|---|
| M2MF bounds clamp (`nvc0_transfer.c`) | No | No |
| Subchannel teardown ordering (`nvc0_screen.c`) | No | No |
| `nouveau_pushbuf_cb` fence guard (`nouveau_screen.c`) | No | No |
| Fence state promotion (`nouveau_fence.c`) | No | No |
| `obj->parent` on subchan (`winsys/.../nouveau.c`) | No | No |
| VP4 teardown wait / `out_fence` (`nouveau_vp3_video.c`) | No | **!45340** (open) |
| Interlaced surface size (`va/surface.c`) | No | No |
| Upload clamp (`va/image.c`) | No | No |

Nothing here is obsolete; it is simply unsubmitted. !45340 and !46660 are still
`opened`, not merged, so the driver-layer fixes in `0003` remain the only
working copies on this machine.

### 8.6 Verification after the split

- [ ] `0003` + `0017` + `0018` apply cleanly in order on a pristine
      `mesa-26.3.1` + `0001`–`0016` tree.
- [ ] `makepkg -f` builds from a **clean** `src/` (`rm -rf src` first — a cached
      tree with `--noextract` silently skips newly added patches).
- [ ] `testing/` in `vulkan-nouveau-aliveos` is unaffected (different project).
- [ ] Byte-for-byte `YUV420p` comparison against software decode at `64x64`,
      `640x360`, `854x480`, `1280x720`, `1920x1080`, `720x480` interlaced, plus
      rapid-teardown stress with zero kernel errors — the same matrix used for
      `26.3.1-1`.

---

## 9. OpenCL (`rusticl` on `nvc0`) — Patch Surface and Known Limits

Finding: **OpenCL on this machine already compiles through `mesa-aliveos`'s patched
`nv50_ir`.** No flag change is needed to benefit from the codegen patches.

### 9.1 Driver linkage (verified)

```
/etc/OpenCL/vendors/rusticl.icd  →  libRusticlOpenCL.so.1     (opencl-mesa 1:26.3.1-3)
/usr/lib/dri/nouveau_dri.so      →  owned by mesa-aliveos 26.3.1-9
```

rusticl loads the *installed* Gallium driver via the DRI loader, so every OpenCL
kernel goes through `nv50_ir_ra.cpp` and `nv50_ir_from_nir.cpp` — the files
patched by `0005` (RA spill retries), `0007` (interpolation lowering) and `0014`
(constant rematerialisation on spill).

`PKGBUILD` still has `-D gallium-rusticl=false`, so the OpenCL **frontend**
(`src/gallium/frontends/rusticl/`) comes from stock `opencl-mesa`. That split is
fine: the compiler lives in `nouveau_dri.so`, so codegen patches apply regardless.

- [ ] Optional: flip `-D gallium-rusticl=true` in `mesa-aliveos` to own the
      frontend too, and drop the `opencl-mesa` dependency. Only worth it if a
      frontend-side fix is needed; otherwise the current split is simpler.

### 9.2 Verified working (2026-12-08)

`clpeak` on the native device:

| Metric | Value |
|---|---|
| Device | `NVC3`, 3 CUs, 512 MHz, 3.0 GB, max alloc 2.0 GB |
| FP32 `float` | 62.3 GFLOPS |
| FP32 `float2` | 89.7 GFLOPS |
| FP32 `float4` | 101 GFLOPS |
| FP32 `float16` | 110 GFLOPS |

(A prior session measured **326 GFLOPS** `float2` at `0f` pstate — same silicon,
reclocked. Clock state dominates these numbers; compare only at matched pstate.)

A `float4` multiply-add kernel round-trips correctly: `got [1,3,5,7]` = expected.

### 9.3 Known limitation — vector ALU ops rejected by `nv50_ir`

`cv2.GaussianBlur` on a `cv2.UMat` emits:

```
ERROR: nir_alu_instr only supported with 1 component!
nvc0_program_translate:660 - shader translation failed: -2
```

Source, in `src/gallium/drivers/nouveau/codegen/nv50_ir_from_nir.cpp`
(upstream code, *not* one of our patches):

```c
#define DEFAULT_CHECKS \
      if (insn->def.num_components > 1) { \
         ERROR("nir_alu_instr only supported with 1 component!\n"); \
         return false; \
      }
```

A blanket rejection of multi-component ALU instructions. It does not break all
OpenCL — scalar and `float4` arithmetic work — but some kernels (OpenCV's blur
among them) hit ops this guard refuses.

- [ ] **If an OpenCL workload needs it:** identify which `nir_op` values fall
      through `DEFAULT_CHECKS` with `num_components > 1`, and add vector handling
      for the ones that matter (likely integer or bitwise ops where the visitor
      only implements the scalar path). Same file `0007` already patches.
- [ ] Track whether upstream Mesa lifts this guard; check before writing a patch.

### 9.4 Practical note

OpenCL is the *more mature* compute path on this hardware than NVK's Fermi
bring-up: stock Gallium `nvc0` + rusticl, no non-conformance opt-in, and correct
results. For any GPU compute workload, prefer it over `nvk-fermi` until the
sampled-texture corruption in `vulkan-nouveau-aliveos/TODO.md` §12 is resolved.

---

## 10. Candidates from `nouveau-dkms` PR #59 (Maxwell 1 / `nvc0` Compression)

Tracked here rather than bundling a separate `mesa/` tree inside `nouveau-dkms`:

- [x] **Evaluate & Test `nvc0` 32bpp MS0 Color Compression (`C32_2C` kind `0xd8`)** — merged in PR `#4` (`0017-nouveau-nvc0-compress-32bpp-color.patch`, `a8f4180`):
  - Enables compressed PTE kind `0xd8` (`C32_2C`) for MS0 32bpp color targets gated on `NOUVEAU_GETPARAM_COMP_PAGE_SHIFT` (`0x1001`) while keeping `PIPE_BIND_SCANOUT | PIPE_BIND_SHARED | PIPE_BIND_DISPLAY_TARGET` uncompressed, preserving existing `MS2/4/8` & `Z32` compression on stock kernels, bounding comp-page padding via `NVC0_COMPRESS_MIN_KB` (default `64`), and keeping `NVC0_NO_COMPRESSION=1` opt-out.
  - Verified on `GM108` (full sweep + old-kernel fallback) and `GF106M` (`NVC3`, Mesa `26.3.2-aliveos.1` OpenGL 4.6 + pixel-exact 4 MiB FBO readback).
- [x] **Bump `mesa-aliveos` to Mesa `26.3.2`** — merged in PR `#4` (`26.3.2-1`, all patches `0001`–`0017` apply with `-F0`).

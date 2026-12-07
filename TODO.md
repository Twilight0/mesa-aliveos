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

- [ ] Test MPEG-1/2 and VC-1 hardware decoding clips through VA-API to confirm VP4 teardown and fence sync beyond H.264.
- [ ] Check `src/gallium/frontends/va/decode.c` (`handleVASliceDataBufferType`) for packed multi-slice H.264 buffers without start codes between slices.
- [x] **Package & distribute `mesa-aliveos` 26.3.1-1** — published to GitHub (`Twilight0/mesa-aliveos`), AUR (`mesa-aliveos`), and `aliveos-repo` (`v26.3.1-1`).

## 5. Compiler & Gallium `nvc0` Performance (`nv50_ir` / Z-Cull / Tile Compression)

- [ ] **Reduce `nvc0` Draw-Call / State-Validation & `GEM_PUSHBUF` Overhead**
  - Files: `src/gallium/drivers/nouveau/nvc0/nvc0_state_validate.c`, `nvc0_vbo.c`, `nouveau_winsys.h`
  - *1080p `GF106M` (`0f`) benchmark signal:* On draw-call/state-heavy `glmark2` `ideas`, Vulkan (`Zink/NVK GF106`) beat native OpenGL `nvc0` by **2.0x (`649` vs `326 FPS`)** even with Zink translation overhead.
  - Trim redundant `nvc0_validate_3d` state checks and constant-buffer re-uploads, re-evaluate `mesa_glthread` stability once Fermi context-teardown/locking is verified, and investigate migrating `nvc0` submission toward modern `NOUVEAU_EXEC` / `VM_BIND` UAPI to reduce per-flush `DRM_IOCTL_NOUVEAU_GEM_PUSHBUF` syscall overhead.
- [ ] **Dual-Issue Warp Scheduling & Superscalar Execution in `nv50_ir`**
  - Files: `src/nouveau/codegen/nv50_ir_*.cpp` / `src/gallium/drivers/nouveau/codegen/`
  - Fermi SM20/SM21 (`GF100`/`GF104`/`GF106`) features two warp schedulers and superscalar dispatch units per SM capable of co-issuing independent instruction pairs (e.g. ALU + TEX/MEM or INT + FP32 FMA). Enhance `nv50_ir` scheduling to bundle dual-issue pairs (`terrain`: `60 FPS`, `jellyfish`: `504 FPS` at 1080p `0f`).
- [ ] **Register Spilling Mitigation & Graph-Coloring Constant Rematerialization**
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
- [ ] **Mesa Rusticl: Raise `CL_DEVICE_MAX_MEM_ALLOC_SIZE`**
  - Location: `src/gallium/drivers/nouveau/nvc0/`
  - Raise single-buffer allocation cap from 25% of VRAM (`768 MiB`) to ~90% (`~2.75 GiB`) so `llama.cpp` and `CLBlast` can load quantized SLM weights into contiguous buffers.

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
- [ ] **Kepler (`GK104+`) & Maxwell (`GM107+`) Fixed-Function `MSENC` (`0x1c8000`) VA-API Encode**
  - Files: `src/gallium/drivers/nouveau/nve4/`, `nv50/`
  - Expose hardware `NVENC`/`MSENC` H.264 encoding via Gallium VA-API.
- [ ] **Fermi Vulkan 1.0 / 1.1 (`nvk-fermi`) & Zink** — *Tracked in sibling project `vulkan-nouveau-aliveos`*
  - Location: `src/nouveau/vulkan/`, `src/nouveau/compiler/nak/sm20.rs`
  - Upstream `NAK` already contains a 3,155-line `sm20.rs` backend with Fermi `TexRef::Bound(idx)` implemented in `OpTex::encode()` (currently gated at `sm >= 30`), and `NVK` already supports Kepler (`0xa097`). See `vulkan-nouveau-aliveos/TODO.md` for Milestones 1–3 (`sm < 30` hardware-scoreboarded emission, `hasvk`-style 128 `TIC` / 32 `TSC` / 8 `SU` bound-descriptor lowering, `0x90c0` compute, DXVK 1.10.3, and Zink).

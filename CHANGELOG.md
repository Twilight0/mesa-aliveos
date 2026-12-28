# Changelog

All notable changes to **mesa-aliveos** will be documented in this file.

---

## [26.3.2-2] - 2026-12-28

### Nouveau Codegen `32_2x16` Pack/Unpack Support (`0018`)
- `0018-nouveau-codegen-handle-32-2x16-pack-unpack.patch`: handle `nir_op_unpack_32_2x16`, `nir_op_unpack_32_2x16_split_x`, `nir_op_unpack_32_2x16_split_y`, `nir_op_pack_32_2x16`, and `nir_op_pack_32_2x16_split` in `nv50_ir_from_nir.cpp` (using `OP_SHR` + `OP_CVT` `U32 -> U16` for unpack, and `OP_CVT` `U16 -> U32` + `OP_INSBF` for pack).
- Fixes Cemu OpenGL 4.6 shader translation failures (`ERROR: unknown nir_op unpack_32_2x16_split_y` / `nvc0_program_translate:660 - shader translation failed: -2`, Issue `#2`).

### Verification & Docs
- Verified VA-API MPEG-1 (`320×240` bit-exact), MPEG-2 (`640×360` `PSNR=66.11 dB`), 4-slice H.264 (`640×360` bit-exact), and 10× rapid teardown stress on `GF106M` (`NVC3`, `VP4`) with zero kernel faults.
- Updated `TODO.md` §6 (`rusticl`): noted `CL_DEVICE_MAX_MEM_ALLOC_SIZE` is already exposed (`2047 MiB`, capped at `i32::MAX` by `rusticl`) and isolated the `h2d_pinned` (`0.39 GB/s`) vs `d2h_pinned` (`2.83 GB/s`) asymmetry to `nouveau_buffer_transfer_map()` staging allocation and `buf->data` sysmem shadow caching (while pure GPU `clEnqueueCopyBuffer` is symmetric at `2.00` vs `1.95 GB/s`).

### Packaging
- Package version `26.3.2-2`; `0018` added to `source` and `sha256sums`.

---

## [26.3.2-1] - 2026-12-13

### Mesa 26.3.2 Rebase
- Bumped the base tarball to Mesa `26.3.2`. All patches `0001`-`0017` apply cleanly with `-F0`; the only packaging change is the new tarball SHA-256.

### Nouveau `nvc0` 32bpp Color Tile Compression (`0017`)
- `0017-nouveau-nvc0-compress-32bpp-color.patch`: select `NV_MMU_PTE_KIND_C32_2C` (`0xd8`) for 32bpp MS0 **color** resources. The kind is present in both the `gf100`/`gk104` and `gm200`/`gp100` MMU kind tables, so it covers Fermi through Pascal. `MS2/4/8` keep their existing kinds; 32bpp depth/stencil formats that reach the default case (`Z24S8`) keep the uncompressed MS0 kind, and scanout/shared/display-target surfaces stay tiled but uncompressed.
- Compression is gated on `NOUVEAU_GETPARAM_COMP_PAGE_SHIFT` from [`nouveau-dkms` #59](https://github.com/Twilight0/nouveau-dkms/pull/59) (`0038`), so a kernel without the UVMM comp-page support cannot enable the compressed kind. The allocation is padded to the comp page; `NVC0_COMPRESS_MIN_KB` bounds the padding (default `64`, `0` = every compressible resource) and `NVC0_NO_COMPRESSION=1` is the A/B opt-out.

### Packaging
- Package version `26.3.2-1`; `0017` added to `source` and `sha256sums`, tarball SHA-256 updated.

---

## [26.3.1-10] - 2026-12-08

### Packaging
- Maintenance `pkgrel` rebuild bump (`26.3.1-9` -> `26.3.1-10`) synced across GitHub and AUR (`provides` updated to `1:26.3.1-10`).

---

## [26.3.1-9] - 2026-12-08

### Upstream Mesa MR `!46660` & `!45340` (`mesa-nouveau-fixes` `v2.2.0`) Import (`0015`, `0016`)
- **`0015-mesa-mr46660-nouveau-progressive-video-and-vl-compositor.patch`**:
  - `vl/compositor` (`0029`): Use `bob` fragment shaders instead of falling through to `weave` for `VL_COMPOSITOR_NONE` progressive YUV conversions/scaling. Verified on `NVC3` (`scale_vaapi=format=yuv420p` H.264 PSNR improved from `35.22 dB` to **`inf` / bit-exact** across Y, U, and V; MPEG-2 reached `67.56 dB`).
  - `nvc0` (`0002`, `0011`): Implemented `nvc0_video_buffer_create_with_modifiers` (`pipe->create_video_buffer_with_modifiers`) for GStreamer's `va` plugin and `nvc0_dmabuf_storage_type` for multi-plane YUV DMABUF modifier queries.
  - `nouveau/vp3` (`0002`, `0006`, `0021` `v2.1.0`): Enabled progressive `NV12` output on `nv98` (VP3), added `dec->bitplane_bo` wait during `nouveau_vp3_decoder_destroy()`, and reset `mpeg12_last_structure` to `FRAME` after a second field when target surfaces are immediately reused.
  - `nv50/vp2` (`0002`): Enabled progressive video buffers on Tesla VP2 (`nv84`) via `nv50_blit_weave()`.
- **`0016-mesa-mr45340-mr46660-nouveau-vp2-h264-mpeg2-fixes.patch`**:
  - Imported all 12 Tesla VP2 (`nv84`: GeForce 8, 9, GT200) fixes from `mesa-nouveau-fixes` `v2.2.0` (`0022`–`0028` H.264 ring init, teardown wait, MV/reference slots, `PBSP`+`PVP2` pipelining; `0030`–`0034` MPEG-2 non-intra dequantization, field pictures, dual-prime prediction, skipped/vectorless macroblocks, and decode-only `VAEntrypointVLD` advertisement).

---

## [26.3.1-8] - 2026-12-08

### Nouveau Fermi Constant Rematerialization (`0014`, reverted adaptive draw batching)
- Reverted the experimental `0014` adaptive draw-batching patch: skipping `PUSH_KICK(push)` in `nvc0_draw_vbo()` before `nvc0_release_user_vbufs()` / `nouveau_bufctx_reset()` caused stale/overwritten dynamic buffer references (cursor trails and texture flickering in Vivaldi/Chromium).
- **`0014-nouveau-codegen-rematerialize-constants-on-spill.patch`** (`nv50_ir_ra.cpp`):
  - Rematerializes single-definition, unpredicated, unconstrained GPR `OP_MOV(FILE_IMMEDIATE)` and non-indirect `OP_LOAD(FILE_MEMORY_CONST)` values in `SpillCodeInserter::run()` instead of spilling and reloading via `FILE_MEMORY_LOCAL`.
- **Verification on `NVC3` (`glmark2 --off-screen`)**:
  - `ideas`: `159 FPS` -> `239 FPS` (**+50.3%**).
  - `shadow`: `1067 FPS` -> `1269 FPS` (**+18.9%**).
  - `terrain`: `61 FPS` -> `65 FPS` (**+6.6%**).
  - Overall `glmark2` 3-scene score: `428` -> `523` (**+22.2%**).

---

## [26.3.1-6] - 2026-12-03

### Nouveau Fermi Stability, Wayland EGL & `drirc` Fixes (`0011`, `0012`, `0013`)
- **`0011-nouveau-codegen-clamp-ssbo-offsets-before-u64-add.patch`** (`nv50_ir_lowering_nvc0.h`, `nv50_ir_lowering_nvc0.cpp`):
  - Deduplicated `handleATOM()` and `handleLDST()` `FILE_MEMORY_BUFFER` bounds checks into `NVC0LoweringPass::lowerMemoryBufferOp()`.
  - Fixed 32-bit unsigned wrap-around in `offset + size > length` by checking `length < size || offset > length - size`, and clamped `ptrOffset` via `OP_MIN` before `OP_ADD(TYPE_U64)` so speculative/out-of-bounds SSBO loads, stores, and atomics cannot fault with `OOR_ADDR` / `PT_NOT_PRESENT`.
  - Verified on `NVC3` (`GL_COMPUTE_SHADER` with negative, out-of-bounds, and wrap-around indices: `glGetError=0`, valid indices preserved, zero GPU faults).
- **`0012-nouveau-nvc0-restrict-10bit-and-16bit-display-formats-on-fermi.patch`** (`nvc0_screen.c`):
  - Restricted `PIPE_BIND_DISPLAY_TARGET` and `PIPE_BIND_SCANOUT` on pre-Kepler (`class_3d < NVE4_3D_CLASS`) for `>8 bpc` RGB color formats (`10`-bit `2101010` and `16`-bit/float `16161616`), so Wayland/EGL/GBM clients cleanly match `8`-bit visuals instead of hitting `EGL_BAD_MATCH` (verified with `eglinfo -p wayland` on `NVC3`).
- **`0013-drirc-disable-mesa_glthread-by-default-on-nouveau.patch`** (`src/util/00-mesa-defaults.conf`):
  - Added `<device driver="nouveau">` default profile setting `mesa_glthread_driver=false` and `mesa_glthread_app_profile=0` to prevent asynchronous pushbuf reordering races.
- **Verification & Audit**:
  - Audited `nouveau_buffer.c`, `nvc0_surface.c` (`0009`), and `nvc0_state_validate.c`: 256-byte (`0x100`) RT/buffer alignment is already enforced.
  - Audited `nv50_ir_from_nir.cpp` (`0007`) and `nvc0_program.c`: `gl_FragCoord.z` (`TGSI_SEMANTIC_POSITION`, slot `0x78`, `fp->hdr[5]` bit 30, `OP_LINTERP`) is already properly handled.
  - Verified `GL_ARB_indirect_parameters`, `GL_ARB_pipeline_statistics_query`, `GL_ARB_transform_feedback_overflow_query`, and `GL_ARB_gl_spirv` are exposed on `NVC3` (`glxinfo`, OpenGL `4.6`).

---

## [26.3.1-5] - 2026-11-29

### Upstream Mesa MR `!46135` & `!45340` Integration (`0009`, `0010`)
- **`0009-mesa-mr46135-nv50-nvc0-surface-clear-fixes.patch`** (upstream MR `!46135` commit `f6f4f55b`, merged in `main`; the first 3 commits `7a93a74b`, `ad784a5a`, `6f79c266` are already included in Mesa `26.3.1`):
  - `nv50,nvc0`: clear through a driver surface on the stack instead of reading past `pipe_surface` templates.
- **`0010-mesa-mr45340-nouveau-vaapi-codec-fixes.patch`** (selected non-overlapping commits from MR `!45340`):
  - `1fcec6d3`: keep H.264 references in the same VP slot (`nouveau_vp3`).
  - `1f2b23a0`: stop advertising unsupported H.264 High 10, 4:2:2, and 4:4:4 profiles.
  - `3e464d2d`: report the size of exported DMABUF buffers (`nouveau_screen`).
  - `81a79f24`, `3af5cb8a`, `2d388360`: VC-1 start code, microcode selection, and picture height fixes.
  - `06cc5acb`, `f935b2c6`: MPEG-2 quantiser matrix and field order fixes.
  - *(Skipped `3fe47979` already in `0003`, `9e523913` covered by `0003`, and `f31fd5c3` covered by `0006`.)*

---

## [26.3.1-4] - 2026-11-24

### Nouveau `nvc0` Experimental Draw Batching (`0008`)
- **Opt-In Draw Batching via `NOUVEAU_BATCH_DRAWS=1` (`nvc0_vbo.c`)**:
  - Gated the per-draw `PUSH_KICK(push)` in `nvc0_draw_vbo()` behind `NOUVEAU_BATCH_DRAWS` (default `false` to preserve upstream compatibility).
  - When `NOUVEAU_BATCH_DRAWS=1` is set, consecutive draw calls batch into fewer `DRM_NOUVEAU_GEM_PUSHBUF` kernel submissions until pushbuf space runs low or an explicit flush/readback/swap occurs (more than doubling MGS: The Twin Snakes FPS from `~10.9 FPS` to `~25.3 FPS` on `NVC3`).

---

## [26.3.1-3] - 2026-11-24

### Nouveau Codegen `gl_FragCoord` Linear Interpolation Fix (`0007`)
- **Force Linear Interpolation for `TGSI_SEMANTIC_POSITION` (`nv50_ir_from_nir.cpp`)**:
  - Updated `Converter::setInterpolate()` to always set `var->linear = 1` for `TGSI_SEMANTIC_POSITION` (`VARYING_SLOT_POS` / `gl_FragCoord`), even when NIR marks it `INTERP_MODE_SMOOTH` in linked fragment shaders.
  - Prevents `OP_PINTERP` (`pinterp mul`) from multiplying screen-space `SV_POSITION.z` (`a[0x78]`) and `SV_POSITION.w` (`a[0x7c]`) by `w_clip`, fixing `gl_FragCoord.z` corruption in Dolphin (`FastDepthCalc`, e.g., *Metal Gear Solid: The Twin Snakes* cargo dock perspective fog).

---

## [26.3.1-2] - 2026-11-22

### Chromium VA-API & Direct Progressive `NV12` Output (`0006`)
- **Direct Progressive `NV12` from VP4 `MSPPP` (`nouveau_vp3_video.c`, `nvc0_video_ppp.c`)**:
  - Enabled `PIPE_VIDEO_CAP_SUPPORTS_PROGRESSIVE` on `nvc0` (`chipset >= 0xc0`) and allocated progressive `PIPE_TEXTURE_2D` (`array_size = 1`, `PIPE_BIND_SHARED`) `NV12` surfaces when `!templat->interlaced`.
  - Cleared `MSPPP` field-split bit `0x10` in `low700` (`nvc0_decoder_setup_ppp()`) for progressive targets so `MSPPP` writes full progressive `NV12` planes directly with zero VPP copy, zero extra VRAM, and zero extra `PGRAPH` draws.
  - Verified byte-for-byte identical `YUV420p` output against software decode at `64x64`, `640x360`, `854x480`, `1280x720`, `1920x1080`, and `720x480` interlaced H.264, plus `52.69 dB` PSNR on `1280x720` MPEG-2 and 15x rapid teardown stress testing with zero kernel errors.
- **GBM / DMABUF `NV12` Modifier Support (`nvc0_miptree.c`)**:
  - Returned `tile_flags = 0xfe` for `util_format_is_yuv(format)` in `nvc0_choose_tiled_storage_type()` so `nvc0_is_dmabuf_modifier_supported()` and `gbm_bo_import()` accept block-linear `DRM_FORMAT_NV12` DMABUFs.
  - Enables smooth hardware-accelerated `VaapiVideoDecoder` playback in Chromium / Google Chrome (YouTube H.264) and direct `vaapi[nv12]` EGL DMABUF interop in `mpv`.

---

## [26.3.1-1] - 2026-11-22

### Nouveau VA-API / VP4 Hardware Decode & Teardown Stability
- **Channel & Subchannel Object Teardown Ordering**:
  - Set `obj->parent = &drm->client` in `nouveau_object_subchan_new()` (`winsys/nouveau/drm/nouveau.c`) so engine objects outlive their parent channel cleanly.
  - Waited on active decoder BOs (`ref_bo`, `inter_bo`, `bsp_bo`) and freed `dec->pushbuf` and `dec->channel` (`DRM_NOUVEAU_CHANNEL_FREE`) before deleting VP4 engine objects (`bsp`, `vp`, `ppp`) in `nouveau_vp3_decoder_destroy()` and `firmware_present()`, eliminating PFIFO `CTXSW_TIMEOUT` (`SCHED_ERROR 0d`) hangs on Fermi (`GF106M` / `NVC3`).
  - Applied the same idle-and-channel-first teardown sequence to `nvc0_screen_destroy()` before releasing `eng3d..nvsw`.
- **Decoder Synchronization & Pushbuf Separation**:
  - Implemented `nouveau_vp3_decoder_fence_wait()` and `nouveau_vp3_decoder_destroy_fence()`, and exported `*picture->out_fence` in `nvc0_decoder_end_frame()` so `vaSyncSurface()` waits properly for video decode completion.
  - Passed `NULL` as the kick-notify context in `nvc0_create_decoder()` so decoder channel pushbuf flushes do not corrupt the 3D screen fence sequence.
  - Guarded `_nouveau_fence_update()` in `nouveau_pushbuf_cb()` to run only when `push->channel == p->screen->channel`, and promoted `NOUVEAU_FENCE_STATE_EMITTED` fences to `FLUSHED` even when `sequence_ack == sequence`.
- **Transfer Bounds & VA Frontend Interlaced / H.264 Handling**:
  - Added defensive bounds clamping in `nvc0_m2mf_transfer_rect()` to prevent `GF100_M2MF` `XY_OUT_OF_BOUNDS` hardware faults.
  - Synced `surface->templat.interlaced = surface->buffer->interlaced` in `vlVaHandleSurfaceAllocate()`, checked `surf->buffer->interlaced` in `vlVaVideoSurfaceSize()` and `vlVaGetImage()`, and clamped `vlVaUploadImage()` transfers to texture bounds (`tex->width0` / `tex->height0`).
  - Updated `vlVaHandlePictureParameterBufferH264()` to recreate `context->decoder` only when `context->templat.max_references < MIN2(num_ref_frames, 16)`.

### Video Layer (VL) Compositor YUV420p Chroma Fix
- **Plane Ordering & V-Plane Graphics Shader Sampling (`vl_compositor.c`)**:
  - Indexed destination surfaces through `vl_video_buffer_plane_order(dst->buffer_format)` in `vl_compositor_yuv_deint_full()` and `vl_compositor_convert_rgb_to_yuv()`.
  - Bound `sampler_views[1] = sampler_views[2]` in `set_yuv_layer()` when rendering `VL_COMPOSITOR_PLANE_V` on the graphics shader path (`fs_yuv.bob.uv` / `fs_yuv.weave.uv`), fixing duplicated U chroma in `yuv420p` VPP outputs (verified in `mpv` and `ffmpeg`).

### Nouveau NVC0 Compiler & OpenGL Capabilities
- **Register Allocator Spill Retries (`nv50_ir_ra.cpp`)**:
  - Increased `RegAlloc::execFunc()` spill retry limit from `3` to `8` for high-register-pressure compute and fragment shaders.
- **GLSL Feature Level (`nvc0_screen.c`)**:
  - Raised `caps->glsl_feature_level` and `caps->glsl_feature_level_compatibility` from `430` to `460` on `nvc0` (verified with OpenGL 4.6 / GLSL 4.50 and 4.60 feature tests).
- **Verified Pre-Existing Code Audit**:
  - Audited pre-existing `separateFragData` modifications against OpenGL MRT/broadcast compliance and reverted them to upstream semantics (`gl_FragColor` broadcast and explicit `layout(location = N)` MRT outputs verified).

### Packaging & Distribution
- **Arch Linux Base Patches & CachyOS-Style Mesa 26.3.1 Packaging (`mesa-aliveos`)**:
  - Carried Arch Linux `extra/mesa 1:26.3.1-2`'s upstream patches (`0001-panfrost-Fix-types-of-panfrost_vdrm-functions.patch` and `0002-Revert-mesa-don-t-advertise-APIs-that-are-not-built.patch` for Mesa #16934) as the base patch set (`0001`–`0002`) before applying the AliveOS patches (`0003`–`0005`).
  - Packaged upstream Mesa `26.3.1` with clean `git format-patch` patches, `options=(!lto !debug)`, full x86_64 Gallium drivers (`r300,r600,radeonsi,nouveau,virgl,svga,llvmpipe,softpipe,iris,crocus,i915,zink`), VA-API enabled, and `-Dvideo-codecs=all`.
  - Built as a drop-in replacement for Arch `mesa` that coexists cleanly with Arch's official `vulkan-*` and `opencl-mesa` packages.
  - Set `VERSION` to `26.3.1-aliveos.1` for automatic Chromium GPU shader cache invalidation on upgrades.
  - Added GitHub Actions build and release workflow (`.github/workflows/build.yml`).

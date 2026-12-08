# mesa-aliveos Benchmarks (`NVC3` / GeForce GT 555M)

## Rusticl OpenCL (`opencl-mesa 1:26.3.1-3`, `RUSTICL_ENABLE=nouveau`)

- **Date**: 2026-12-04
- **Device**: `NVC3` (`3` compute units, `512 MHz` reported clock, `2.983 GiB` VRAM, `2 GiB` max alloc, `OpenCL 1.2`)

### 1. `clpeak --opencl --compute --bandwidth --latency --max-time-gpu 250`

| Category | Metric | Default P-State | `0f` P-State | Speedup |
| :--- | :--- | ---: | ---: | ---: |
| **Single-precision (`FP32`)** | `float` | `58.5 GFLOPS` | **`209 GFLOPS`** | `3.57x` |
| | `float2` | `81.9 GFLOPS` | **`326 GFLOPS`** | `3.98x` |
| | `float4` | `175 GFLOPS` | **`324 GFLOPS`** | `1.85x` |
| | `float8` | `252 GFLOPS` | **`322 GFLOPS`** | `1.28x` |
| | `float16` | `268 GFLOPS` | `245 GFLOPS` | `0.91x` |
| **Integer (`INT32`)** | `int` / `int16` | `88.0` / `88.8 GOPS` | **`112` / `112 GOPS`** | `1.27x` |
| **Integer 24-bit (`mad24`)** | `int` / `int16` | `89.1` / `89.7 GOPS` | **`112` / `101 GOPS`** | `1.26x` |
| **Integer 8-bit (`char`)** | `char` / `char16` | `96.3` / `112 GOPS` | **`112` / `111 GOPS`** | `1.16x` |
| **Integer 16-bit (`short`)** | `short` / `short16` | `112` / `112 GOPS` | `112` / `112 GOPS` | `1.00x` |
| **INT8 dot-product** | `int8_dp` / `int8_dp16` | `32.8` / `32.8 GOPS` | `31.8` / `33.0 GOPS` | `1.01x` |
| **Global memory bandwidth** | `float` | `9.65 GB/s` | `9.64 GB/s` | `1.00x` |
| | `float2` | `9.61 GB/s` | `9.64 GB/s` | `1.00x` |
| | `float4` | `9.63 GB/s` | `9.64 GB/s` | `1.00x` |
| | `float8` | `9.08 GB/s` | `9.26 GB/s` | `1.02x` |
| | `float16` | `7.22 GB/s` | `7.55 GB/s` | `1.05x` |
| **Transfer bandwidth (`pinned`)** | `h2d_pinned` | `873 MB/s` | **`1.18 GB/s`** | `1.35x` |
| | `d2h_pinned` | `8.06 GB/s` | **`8.23 GB/s`** | `1.02x` |
| **Kernel launch latency** | `dispatch` | `58.3 us` | **`39.8 us`** | `1.46x` |
| | `roundtrip` | `199 us` | **`163 us`** | `1.22x` |

### 2. `CLBlast` FP32 `SGEMM` (`clblast::Gemm`, default untuned parameters)

| Matrix Size (`M x N x K`) | Default P-State | `0f` P-State | Speedup |
| :--- | ---: | ---: | ---: |
| `256 x 256 x 256` | `3.09 ms` (`10.85 GFLOPS`) | **`1.32 ms` (`25.46 GFLOPS`)** | `2.35x` |
| `512 x 512 x 512` | `28.20 ms` (`9.52 GFLOPS`) | **`11.05 ms` (`24.29 GFLOPS`)** | `2.55x` |
| `1024 x 1024 x 1024` | `205.41 ms` (`10.45 GFLOPS`) | **`85.77 ms` (`25.04 GFLOPS`)** | `2.40x` |

### 3. CPU Baseline (`Intel Core i7-2670QM` @ `3.1 GHz`, 4C/8T, AVX)

- **FP32 Compute**: `151 GFLOPS` (AVX MT) / `87.8 GFLOPS` (SSE2 MT) — `NVC3` at `0f` (`326 GFLOPS`) is **2.16x** faster.
- **INT32 Compute**: `76.7 GOPS` (SSE4.2 MT) — `NVC3` at `0f` (`112 GOPS`) is **1.46x** faster.
- **DRAM Bandwidth**: `16.7 GB/s` read / `15.6 GB/s` copy — faster than `NVC3` global memory bandwidth (`9.64 GB/s`).

### Key Takeaways
- **Locking `0f` pstate** boosted peak FP32 (`float2`) to **`326 GFLOPS`** (`2.16x` the i7-2670QM AVX peak), `CLBlast` SGEMM by **`2.35x`–`2.55x`** (`~25 GFLOPS`), and cut kernel launch latency (`58.3 -> 39.8 us` dispatch).
- **Global memory bandwidth stayed flat at `9.64 GB/s`** between default and `0f` pstates (confirming `CLBlast` SGEMM is still memory-bandwidth-bound and untuned for `NVC3`).

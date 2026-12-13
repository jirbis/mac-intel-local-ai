# Issue #13 — P3: flash attention / KV-cache quantization (Qwen3.5-4B) and thread count (GPT-OSS-20B)

Run: 2026-12-13 18:58–19:31 CET. llama.cpp b12905 Vulkan/MoltenVK, 3 monitors, AC, evening after a full day of tests. Same guard as P2 (CPU_Speed_Limit < 80, dGPU ≥ 105 °C, swap +2 GiB, mem free < 15 %), cool-down to limit 100 / dGPU < 75 °C + 60 s before each run.

## A. Qwen3.5-4B Q4_K_M: `-fa on`, `-ctk/-ctv q8_0`

The log shows why FA does not help: `resolve_fused_ops: Flash Attention over K/V rows is assigned to device CPU (usually due to missing support) … not supported, set to disabled`. **Flash attention isn't available on the GPU through MoltenVK in this build.**

### Server: app arg shape + `--reasoning off`

| Config | VRAM in use, loaded (idle ≈ 800) | strictly free | gen tok/s (128) | Hex cleanup EN / RU | notes |
|---|---|---|---|---|---|
| `-c 4096 -fa off` (baseline) | 3 910 | 1 818 | **33.3** | 1.73 / 0.77 s, correct | |
| `-c 4096 -fa on` | 3 804 | 1 923 | 27.4 | 1.52 / 0.87 s, correct | FA disabled by loader, still −18 % gen |
| `-c 4096 -fa on -ctk/ctv q8_0` | 3 751 | 1 976 | 27.3 | 1.42 / 0.85 s, correct | saves only 160 MiB |
| `-c 16384 -fa off` | 4 708 | 1 020 | 33.6 | 1.68 / 0.75 s, correct | needle test passed: 5 863-token prompt, 28.9 s |
| `-c 16384 -fa on -ctk/ctv q8_0` | 3 998 | 1 729 | 24.5 | 1.47 / 0.88 s, correct | saves 710 MiB; dGPU hit 106 °C on the long prompt → guard abort |

At `-c 4096` the needle prompt (5.9 k tokens) was correctly rejected as too long (HTTP 400). That was a test-design issue, not a model failure.

### llama-bench (`-p 512 -n 128 -d 0,4096 -r 2`)

| Config | pp512 @0 | tg128 @0 | pp512 @4096 | tg128 @4096 |
|---|---|---|---|---|
| `-fa 0` | **290** | **34.3** | **182** | **18.6** ± 4.9 |
| `-fa 1` | 278 | 26.1 | 81* | 5.7* |
| `-fa 1 -ctk/ctv q8_0` | 247 | 27.6 | 24* | 5.0* |

*The guard tripped (CPU_Speed_Limit 79 / 75) ~22–25 s into these runs. llama-bench **ignores SIGINT**, so it kept running throttled and the depth-4096 numbers are throttled values. The depth-0 numbers were measured before the trip. Even so, quantized KV at depth is clearly worse (prefill 24 vs 182 t/s), consistent with dequantization/attention falling back to the CPU.

### Findings A
1. **Don't use `-fa on` or quantized KV with this build/MoltenVK.** FA isn't supported on the GPU path, so it is slower (−18–20 % generation) and loads the CPU more. That makes it throttle sooner, and q8 KV collapses prefill on long contexts.
2. Qwen3.5-4B has few full-attention layers, so the KV cache is small: 4k → 16k context costs only **+800 MiB** with f16. `-c 16384 -fa off` works and leaves 1 GiB strictly free with 3 monitors. A ~6 k-token document is read in ~29 s (≈200 t/s) and retrieved correctly.
3. To save VRAM, lower `-c`; don't quantize KV.

## B. GPT-OSS-20B `--cpu-moe`: threads 8 / 6 / 4 / 8

`-ngl 99 -ncmoe 99 -fa 0 -p 128 -n 256 -b 128 -ub 128 -r 2`. The guard now hard-kills llama-bench 3 s after a violation.

| Run | threads | guard tripped at | min CPU_Speed_Limit | peak dGPU |
|---|---|---|---|---|
| 1 | 8 | 22 s | 52 | 90 °C |
| 2 | 6 | 23 s | 52 | 89 °C |
| 3 | 4 | 23 s | 56 | 89 °C |
| 4 | 8 | 27 s | 64 | 88 °C |

**No result.** Every run throttled before llama-bench printed anything (it outputs JSON only at the end), even with 4 threads. Time-to-throttle didn't depend on thread count. In the morning (P2) the same config ran for minutes. Tonight the machine reached throttle within ~25 s of starting a 12 GB model, even after the cool-down criteria were met. The cool-down criteria (speed limit 100, GPU < 75 °C) evidently don't capture residual chassis heat after a long day of tests.

### Findings B
- In this thermal state, thread count is not the lever. The throttle trigger comes before any thread effect could show.
- Repeating it needs a cold machine (morning, after ≥ 30 min idle) or a cooling pad. A meaningful run would also need tg-only short runs (`-p 0 -n 64`) with per-repetition output.

## Method notes
- The owner's `powermetrics -o ~/powermetrics.log` didn't flush during the run (file unchanged since 18:53), so CPU die temperature/frequency couldn't be correlated. Telemetry used ioreg + `pmset -g therm` only.
- Fixed in the P3b runner: llama-bench ignores SIGINT, so the guard now SIGKILLs it.

## Recommendation
- Keep the daily profile at `-fa off`, f16 KV. Optionally offer `-c 16384` for longer inputs; it fits.
- Add to #14: warn when the user sets `-fa on` / `-ctk`/`-ctv` on a Vulkan/MoltenVK backend.
- Thread tuning: inconclusive. Retry only together with the cooling-pad comparison.

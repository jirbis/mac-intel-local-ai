# Issue #13 — P2: GPT-OSS-20B MXFP4 heterogeneous placement

Run: 2026-12-13 09:30–09:58 CET. llama.cpp b12905 (`6fd26a7`) Vulkan/MoltenVK, 3 monitors, AC. Model `ggml-org/gpt-oss-20b-GGUF` `gpt-oss-20b-MXFP4.gguf`, 12 109 566 624 B, SHA256 `27cd6c432c7672cb812a92f611cf3ba7bbc35928262bb1e1253ff4ee6ae35901`, Apache-2.0. Server: `-dev Vulkan0 -fa off -c 4096 -np 1 --reasoning-effort low`.

Safety guard (kills the job): CPU_Speed_Limit < 80, dGPU ≥ 105 °C, swap growth > 2 GiB, memory free < 15 %. Cool-down: limit 100, dGPU < 75 °C, +60 s.

## llama-bench (`-p 128 -n 128 -b 128 -ub 128 -t 8 -fa 0 -r 2`)

| Placement | flags | pp128 t/s | tg128 t/s | peak VRAM in use (idle ≈ 780) | strictly free min | notes |
|---|---|---|---|---|---|---|
| CPU only | `-dev none -ngl 0` | 43.1 | 11.1 | 807 | 4.8 GiB | throttle abort (limit 62) near the end; swap +1.2 GB; mem free min 57 % |
| Layer split | `-ngl 10` | 53.7 | **10.3** | 5 425 | 283 MiB | worst generation despite most VRAM |
| CPU-MoE | `-ngl 99 -ncmoe 99` (= `--cpu-moe`) | 45.0 | 11.1 | **2 200** | 3.4 GiB | |
| Hybrid | `-ngl 99 -ncmoe 16` (8 of 24 expert layers on GPU) | **57.7** | **13.0** | 5 437 | 270 MiB | best; each expert layer ≈ 405 MiB VRAM |
| Hybrid 12 | `-ncmoe 12` | — | — | predicted 7 056 | — | skipped: over 6.8 GiB budget |
| CPU-MoE + direct I/O | `-lm dio` (n=32, 1 rep) | 74.4* | 11.5* | 2 198 | 3.4 GiB | *not comparable (short, single run); dio loads and runs on macOS; uses anonymous RAM → mem free 48 % |
| CPU-MoE + `-lm none` | | — | — | 2 158 | | throttle abort before results; mem free 49 % |

## llama-server (burst: 150 tokens, 15 s gaps)

| Placement | gen tok/s per request | short-prompt prefill | VRAM in use loaded | outcome |
|---|---|---|---|---|
| `--cpu-moe` (run 1) | 11.45 / 11.51 / 11.45 / 11.43 / 11.48 | 17–18 t/s | 2 701 | 5/5, then quality tasks |
| `--cpu-moe` (run 2) | 11.36 / 11.49 / 11.47 / 11.40 / 11.53 | 16–18 t/s | 2 701 | throttle (limit 75) after 5th request (~2.5 min) |
| `--n-cpu-moe 16` | 12.94 / 13.19 / 13.14 / 13.24 | 18–21 t/s | **5 955 (194 MiB free)** | throttle (limit 79) after 4 (~2 min) |
| `--cpu-moe --moe-cache-mib 1024` | **first 150-token request not finished after 34 s** (baseline 13 s) | — | 3 730 (+1 GiB cache) | throttle abort; GPU power only 17–21 W; no cache hit/miss lines in log |

Server prefill on real chat prompts (50–135 tokens): **15–20 tok/s**, i.e. a 135-token prompt took 7.0 s before the first token. A 1 000-token context would need ≈ 50–60 s TTFT.

## Quality (cpu-moe, temp 0, reasoning effort low, single run)

| Task | Result |
|---|---|
| JSON invoice | ✅ |
| JSON classify (Kündigung letter) | ✅ |
| JSON action items (2 owners, 1 unowned) | ✅ — first model in this issue to pass all three JSON tasks |
| Code `is_palindrome` | ✅ |
| `parse_duration`, translations, Hex cleanup | not run — thermal guard stopped the server (two attempts) |

## Findings

1. **GPT-OSS-20B runs on this Mac** with 8 GB Radeon + 32 GB RAM: 11–13 tok/s generation, stable unload, no swap growth with GPU placements.
2. **Tensor placement beats layer split** (hypothesis 2 confirmed): CPU-MoE gives the same generation speed as layer split with 2.2 GiB instead of 5.4 GiB VRAM; the hybrid gives +17 % generation / +28 % prefill over CPU-MoE. Gains are far smaller than the reported CUDA laptop numbers.
3. **Generation is CPU/RAM-bandwidth bound**: CPU-only (11.1) ≈ CPU-MoE (11.1). The GPU mainly helps prefill a little and frees CPU for other work. Moving 8 expert layers to the GPU (+3.2 GiB VRAM) buys only ~2 tok/s.
4. **Prefill is the usability killer**: 15–20 tok/s on real prompts → long contexts (documents, ASGARD context preparation, agents) are impractical.
5. **Thermal**: CPU-MoE loads the CPU, which shares cooling with the GPU; even paced requests (15 s gaps) throttle after ~2–2.5 min. Back-to-back quality tasks throttled after ~2.5 min in both attempts.
6. **`--moe-cache-mib` is present but not usable on macOS/Vulkan here**: it allocates the VRAM, but the first request ran > 2.6× slower than without it and logged no cache statistics (n = 1). Recorded as negative/unsupported; deeper investigation would need upstream source review (PRs #33490/#33698) — out of scope without approval.
7. **`-lm dio` (direct I/O) is accepted on desktop macOS** and runs; it replaces mmap page cache with resident anonymous memory (mem free 80 % → 48 %). No throughput claim from the single short run.
8. Hybrid placement leaves only ~200–270 MiB strictly free VRAM with 3 monitors — same risk profile as Coder-7B; not suitable while calls/display changes may happen. **CPU-MoE is the safe 20B profile** (2.7 GiB VRAM in use incl. displays).

## Comparison with daily profile

| | Qwen3.5-4B (P1/P1b) | GPT-OSS-20B cpu-moe |
|---|---|---|
| generation | 34 tok/s | 11.5 tok/s |
| short-prompt prefill (server) | hundreds t/s | 15–20 t/s |
| VRAM in use | 3.9 GiB | 2.7 GiB |
| JSON tasks | 1/3 strict pass | 3/3 |
| sustained | throttles after ~30 s continuous | throttles after ~2–2.5 min paced |

## Recommendation (decision gate)

- **Not a daily model.** GPT-OSS-20B is ~3× slower than Qwen3.5-4B and its prefill makes anything context-heavy impractical. It is a plausible *on-demand* "harder short task" model (strict JSON, reasoning on short inputs) with `--cpu-moe`.
- **Do not pursue Qwen 35B-A3B now**: similar active-parameter count → similar CPU-bound speed, 13–18 GB RAM, and the same prefill limit; expected benefit is quality only. Revisit only with a concrete task where 4B/20B quality is insufficient.
- SSD expert cache (`--moe-cache-mib`) and Engram: deferred — cache measured slower here; Engram not tested (no Qwen4 model downloaded).
- **Smallest worthwhile next step:** a separate issue/PR for the app: (a) per-model default extra args (`--reasoning off`), (b) a Qwen3.5-4B daily profile, (c) an optional "large MoE" profile using `--cpu-moe`, (d) thermal status (CPU_Speed_Limit) in the UI. Stop the #13 matrix here unless the owner wants the 35B quality check.

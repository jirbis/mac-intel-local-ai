# Issue #13 — P0 read-only inventory

Captured: 2026-12-13 05:19 CET. Read-only commands only (no builds, no model loads, no service changes).
Conditions: AC power, lid open + 3 external displays, normal desktop workload (Chrome, Claude, ChatGPT/Codex), uptime 4 d 9 h, load avg ~2.3.

## System

| Item | Value |
|---|---|
| Model | MacBookPro16,1 (16-inch 2019) |
| macOS | 15.8.3 (build 24H241), x86_64 |
| CPU | Intel Core i9-9880H @ 2.30 GHz, 8C/16T, 16 MB L3 |
| RAM installed | 32 GB (34 359 738 368 B) |
| Firmware | 2103.160.2.0.0 |
| Toolchain | Apple clang 16.0.0 (CLT), cmake 4.4.5 |

## Memory state (snapshot, not sustained)

| Metric | Value | Note |
|---|---|---|
| System-wide free (memory_pressure) | 73 % | |
| Swap | **6.98 GB used of 8.19 GB** | ⚠ high; issue stop condition is *sustained* swap — re-check in an idle window before benchmarks |
| Compressor | ~4.4 GB occupied (1.15 M pages), ~20 GB logical stored | |
| Wired | ~4.1 GB | |
| Pageouts since boot | 796 k | |

Budget implication: 32 GB physical is the hard ceiling for CPU-resident MoE experts. With the current desktop workload, a 13–18 GB model file in RAM would compete with ~20 GB of compressed/swapped app memory. Plan P2 runs with browsers/apps closed or accept swap risk.

## GPU

| Item | Value |
|---|---|
| dGPU | AMD Radeon Pro 5500M (Navi 14, 0x7340), 8 GB GDDR6, PCIe x16, Metal 3 |
| Driver class | AMDRadeonX6000_AMDNavi14GraphicsAccelerator |
| iGPU | Intel UHD 630 (Metal 3), dynamic VRAM max 1536 MB |
| Displays on dGPU | Built-in 3072×1920 Retina + 3× BenQ 1920×1080@60 (GW2470, BL2780, EW2780) |
| Idle temp / power | 68 °C / 5 W (ioreg) |

VRAM (ioreg `PerformanceStatistics`, dGPU, idle, 4 displays):

| Field | Bytes | GiB |
|---|---|---|
| inUseVidMemoryBytes | 1 103 896 576 | 1.03 |
| vramFreeBytes | 2 457 427 968 | 2.29 |
| orphanedReusableVidMemoryBytes (driver cache) | 5 008 363 520 | 4.66 |
| gartSize / gartUsed | 11.0 GiB / 0.11 GiB | |

**Finding:** llama.cpp/MoltenVK reports `Vulkan0: AMD Radeon Pro 5500M (8176 MiB, 8176 MiB free)` — MoltenVK does not report real free VRAM. Actual display-related use is ~1.0 GiB; strictly free is ~2.3 GiB, the remaining ~4.7 GiB is reclaimable driver cache. Practical budget for weights+KV+compute is therefore ≈ 6.5–7 GiB *if* the driver reclaims its cache, and must be validated by measuring ioreg before/after load — never trust the Vulkan number. Vulkan1 (UHD 630) is also enumerated; always pin `-dev Vulkan0`.

## Storage

| Item | Value |
|---|---|
| SSD | APPLE SSD AP2048N, 2 TB NVMe, PCIe 3.0 x4 (8 GT/s), SMART verified |
| Free | **152–164 GB** (Data volume 92 % used) |

Free space is sufficient for P0–P2 (3B + 7B + GPT-OSS-20B ≈ 20 GB, one Qwen 35B-A3B low-bit ≈ 11–18 GB) but not for downloading many variants. Keep ≥ 50 GB headroom for swap/APFS.

## Power / thermal

AC attached, battery 77 % (not charging). `pmset -g therm`: no thermal or performance warning recorded; CPU_Speed_Limit 100, all 16 CPUs available. No unprivileged CPU temperature tool installed (`powermetrics` needs sudo — ask owner before using).

## Installed inference stack (known-good, do not overwrite)

| Component | Path | Version / commit |
|---|---|---|
| llama.cpp (app's Vulkan + CPU backends) | `~/GitHub/mac-intel-GPU-AI/llama.cpp/build-vulkan`, `/build` | 0.9.0-dev, `3b4d6ab` (2026-11-10), upstream ggml-org |
| llama.cpp (newer, unused by app) | `~/GitHub/llama.cpp/build-vulkan` | 1.1.0-dev, `6fd26a7` / tag b12905 (2026-12-01), upstream; Release, GGML_VULKAN=ON, GGML_METAL=OFF, GGML_NATIVE=ON |
| OllamaGPU bundled llama-server | `~/Downloads/OllamaGPU.app/Contents/Resources/llama-server` | 0.7.0-dev, `a37cc4610` |
| Ollama.app (app's "ollamaGPU" backend) | `/Applications/Ollama.app` (`/usr/local/bin/ollama` symlink) | 0.40.10-24-gdc3d660 |
| Homebrew ollama | `/usr/local/opt/ollama` | 0.6.3 |
| Momin010 ollama-vulkan-macos | `~/Library/Application Support/Mac Intel Local AI/backends/ollama-vulkan-macos` | checksums in `momin010-checksums.txt` |
| MoltenVK | Homebrew `molten-vk` | 1.4.2; ICD `/usr/local/etc/vulkan/icd.d/MoltenVK_icd.json` (api 1.4.0, portability driver) |
| Vulkan loader / headers | Homebrew | 1.4.363.0; glslang 16.6.0, shaderc 2026.4 |
| vulkaninfo | not installed | |

App state: active backend `ollamaGPU` (Ollama.app on 127.0.0.1:11434), model `qwen2.5:3b`, no model currently loaded (`ollama ps` empty), context 32768. App's llamaVulkan profile: Nov-10 binary, `-dev Vulkan0`, all layers on GPU, FA off, ctx 4096, port 8080, explicit MoltenVK ICD.

## Models on disk

- Baseline GGUF: `~/models/qwen2.5-3b-instruct-q4_k_m.gguf`, 1.8 GB, SHA256 `5ee4f07cdb9beadbbb293e85803c569b01bd37ed059d2715faa7bb405f31caa6` — identical to the Ollama blob the app uses.
- Ollama store 39 GB: qwen2.5:3b, deepseek-r1:7b/14b, qwen:7b, mistral, aya, openchat, YandexGPT-5-Lite-8B, bge-m3, moondream, tinyllama, deepseek-coder.
- Qwen3-VL 2B Q4 + projector (ocr-quality-assurance repo) — candidate for the optional VLM check.
- **None** of the P1/P2 targets (Qwen3.5 4B, Qwen2.5-Coder 7B, GPT-OSS-20B, Qwen3.6/Qwen4 35B-A3B) are present.

## Flag availability (from `--help`, not yet runtime-tested)

Both installed builds (Nov-10 and Dec-1) expose: `--cpu-moe`, `--n-cpu-moe`, `-ot/--override-tensor`, `--moe-cache-mib`, `--moe-cache-cpu-share`, `--load-mode`, `--lazy-mode`, `-fa on|off|auto`, `-ctk/-ctv`, `-dev`.
Dec-1 build additionally lists `--spec-type … draft-mtp …` (MTP speculative decoding) and `--spec-default`.

Not verified yet: whether `--moe-cache-mib` / direct-I/O is actually functional on macOS + Vulkan (help text presence ≠ platform support), and whether `--lazy-mode` covers Qwen4 Engram tensors.

## Contention / safety notes

- 3 external displays + Retina on the dGPU: ~1 GiB VRAM pinned for framebuffers; display hot-plug or call screen-sharing will change this — relevant to the owner's instability reports.
- No active call apps (only FaceTime's background XPC service). ControlCenter (AirPlay receiver) listens on *:5000 — avoid port 5000.
- Ollama.app holds 127.0.0.1:11434 with no model loaded; the app's llama.cpp profiles use 8080 — use a separate test port (e.g. 8081).

## Status of P0 checklist

- [x] Read-only inventory (above).
- [~] Known-good binaries/commits/MoltenVK recorded. A modern pinned upstream build **already exists** (`b12905`, Dec-1) in an isolated directory — candidate to use as the "new" build instead of compiling another one. Optional Metal build not done.
- [x] Old-vs-new Qwen2.5 3B benchmark — see "Benchmark run" below.
- [ ] #7 physical acceptance baseline cross-check.

## Benchmark run (2026-12-13 05:54–06:10)

Owner decisions: Dec build (`6fd26a7`/b12905) as modern baseline; 3 external monitors connected; heavy apps quit; sudo approved.
Deviations: Chrome did not quit via AppleScript and stayed open (idle); sudo password not cached in the agent shell, so **no powermetrics** — throttling tracked via `pmset -g therm` CPU_Speed_Limit and ioreg GPU temp/power. ChatGPT quit; swap fell 6.98 → 1.85 GB before the run. Ollama.app idle (no model loaded).
Common: `VK_ICD_FILENAMES=/usr/local/etc/vulkan/icd.d/MoltenVK_icd.json`, model SHA256 `5ee4f07c…`, `-dev Vulkan0 -ngl 99`, FA off. Order alternated old/new to avoid first-run bias; 30 s cool-down between benches, unload + 15 s between servers. Scripts: sampler (2 s) + runner, kept in session scratchpad.

### llama-bench (`-p 128 -n 128 -b 128 -ub 128 -t 8 -fa 0 -r 3`)

| Run | Build | pp128 t/s | tg128 t/s | CPU_Speed_Limit |
|---|---|---|---|---|
| r1 | old 3b4d6ab (Vulkan+BLAS) | 374.40 ± 0.44 | 48.03 ± 0.28 | 100 |
| r1 | new 6fd26a7 (Vulkan) | 368.82 ± 0.48 | 48.54 ± 0.49 | 100 |
| r2 | new | 367.84 ± 0.18 | 48.02 ± 0.19 | 100 |
| r2 | old | 372.38 ± 0.14 | 47.40 ± 0.27 | 100 |
| CPU | new, `-dev none -ngl 0` | 128.52 ± 2.26 | 15.09 ± 0.08 | 100 |

→ **No regression.** Generation equal within noise (new 48.0–48.5 vs old 47.4–48.0); prompt ~1.5 % slower on new (368 vs 372–374). Matches the 2026-11-25 baseline (373–375 / 46.8–47.4). CPU number is not comparable to the old doc's BLAS row (different build config).

### llama-server, 200 tokens, temp 0, `ignore_eos`, 1 warm-up + 3 runs

| Round | Build | gen tok/s (3 runs) | wall s | CPU_Speed_Limit |
|---|---|---|---|---|
| r1 | old | 46.74 / 46.18 / 45.97 | 4.5–5.2 | 100 |
| r1 | new | 47.08 / 46.85 / 46.77 | 4.4–4.5 | 100 |
| r2 | new | 47.07 / 46.61 / 41.62 | 4.5–5.0 | 97–100 |
| r2 | old | 45.47 / **24.24 / 13.47** | 5.3–15.1 | **100 → 43** |

Unthrottled: new 46.6–47.1, old 46.0–46.7 → equal within noise. old_r2 runs 2–3 are thermal artefacts, not a build difference.

### Sustained (new, 3 × 1000 tokens)

| Run | gen tok/s | prompt tok/s | wall s |
|---|---|---|---|
| 1 | 8.69 | 14.6 | 116 |
| 2 | 5.94 | 2.2 | 173 |
| 3 | 6.38 | 2.1 | 162 |

### Thermal / VRAM telemetry

| Phase | dGPU temp °C | dGPU W | VRAM in use MiB | CPU_Speed_Limit |
|---|---|---|---|---|
| idle (3 monitors) | 68–69 | 5–6 | 977–981 | 100 |
| llama-bench Vulkan | up to 95 | ≤ 51 | ≤ 2918 | 100 |
| server, model loaded | 92–104 | 50 → 27 → 18 | 3115–3138 | 100 → 20 |
| sustained | 89–99 | mostly 18–28 | 3115–3138 | **20–22 for ~7 min** |
| after unload | 70–71 | 5–8 | 985–989 | 20–22 (56 after +15 min) |

Findings:
1. **Thermal throttling, not the build, limits sustained throughput.** After ~3 min of cumulative GPU load the GPU hits 103–104 °C, its power is pulled from ~50 W to 18–27 W and macOS drops CPU_Speed_Limit to 20. Generation falls from ~47 to 6–9 tok/s (−80–87 %), and prompt processing to 2 tok/s. The limit stays low for >15 min after unload. Short-burst numbers (all existing benchmarks) overstate real long-task throughput by ~5–7×.
2. **VRAM:** 3B Q4_K_M server at ctx 4096 uses ~2.15 GiB on top of ~0.96 GiB display use. Strictly-free VRAM fell to ~700 MiB while the driver kept ~4.35 GiB of "orphaned reusable" cache — the cache was *not* reclaimed during this load, so whether it is reclaimable under pressure is still unproven (test in P1 with 7B).
3. **Unload is clean:** all 5 servers exited on SIGINT within ~1 s, VRAM returned to idle level (≤ +10 MiB), no GPU errors, no swap growth (1.85 GB constant), memory free 79–80 %.
4. The runner had no automatic thermal stop; the sustained phase ran ~7 min at CPU_Speed_Limit 20. Future runs must abort when CPU_Speed_Limit < 80 or GPU > 100 °C (issue's stop condition).

### P0 conclusions

- Modern upstream build b12905 is a safe drop-in: same speed, clean unload. Use it as the P1/P2 base (it also exposes `--cpu-moe`, `--n-cpu-moe`, `-ot`, `--moe-cache-mib`, `--lazy-mode`, MTP).
- The binding constraint on this laptop is **heat**, then VRAM. Report every later result as burst *and* sustained, and treat thermal-aware profiles (power/tok-rate caps, cooling pauses, `-t` limits, possibly smaller ubatch) as a first-class P4 item.
- Before P1: add auto-abort on throttle to the runner; consider a cooling-pad / clamshell-vs-open comparison only with owner approval.

## Open questions for owner

1. Should P1 use a thermal-limited profile (e.g. pauses between requests or capped generation rate) as the daily-use target, given sustained throughput collapses to ~6–9 tok/s?
2. Cache sudo for powermetrics in the next window (`sudo -v` in the same shell the runner uses) to get CPU package temp/frequency.
3. Next: P1 Qwen2.5-Coder 7B + compact 4B — needs ~5–6 GB downloads; OK?

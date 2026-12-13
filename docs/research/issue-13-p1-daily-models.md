# Issue #13 — P1 daily-use models

Run: 2026-12-13 06:20–06:36 CET. llama.cpp b12905 (`6fd26a7`) Vulkan via MoltenVK 1.4.2, `-dev Vulkan0 -ngl 99 -fa off -c 4096 -np 1`, loopback port 8081. 3 external monitors + Retina, AC power, Chrome idle in background, Ollama.app idle. `sudo powermetrics --samplers smc,cpu_power,gpu_power -i 2000` run by owner in Terminal. Thinking disabled via `chat_template_kwargs.enable_thinking=false` (no think blocks in output).

Safety guard: phase aborted when `CPU_Speed_Limit < 80` or dGPU ≥ 105 °C; cool-down to limit 100 and dGPU < 75 °C before each phase.

## Models

| Model | File | Size | SHA256 | License |
|---|---|---|---|---|
| Qwen3.5-4B Q4_K_M | unsloth/Qwen3.5-4B-GGUF `Qwen3.5-4B-Q4_K_M.gguf` | 2.74 GB | `00fe7986ff5f6b463e62455821146049db6f9313603938a70800d1fb69ef11a4` | Apache-2.0 |
| Qwen2.5-Coder-7B-Instruct Q4_K_M | Qwen/Qwen2.5-Coder-7B-Instruct-GGUF | 4.68 GB | `509287f78cb4d4cf6b3843734733b914b2c158e43e22a7f4bf5e963800894d3c` | Apache-2.0 |
| Qwen2.5-3B-Instruct Q4_K_M (reference) | existing | 1.93 GB | `5ee4f07c…` | Qwen Research |

## VRAM (ioreg, MiB; idle display use ≈ 930–990)

| Model | in use loaded | Δ vs idle | strictly free | driver cache (orphaned) | after unload |
|---|---|---|---|---|---|
| Qwen2.5-3B | 3065 | +2134 | 2780 | 2328 | 932 |
| Qwen3.5-4B | 3953 | +2966 | 441 | 4352 → 3778 | 983 |
| Qwen2.5-Coder-7B | **5589** | **+4603** | **256** | 3778 → 2328 | 931 |

- **The driver does reclaim its "orphaned" cache under pressure** (−1.45 GiB during 7B load) — answers the open P0 question. 7B fully offloads with 3 monitors attached.
- But 7B leaves only **256 MiB strictly free**. Any extra display/video-call allocation would have to evict; this is the scenario most likely to relate to the owner's call/display instability. 7B full offload should not be the default while calls or display changes are expected.
- Every unload (9 servers) returned VRAM to idle level within seconds; no GPU errors, no server hung on SIGINT.

## Speed

| Model | burst: 10 × 150 tok, 15 s gaps | sustained (continuous 300-tok requests) |
|---|---|---|
| Qwen2.5-3B | **47.6–47.9 tok/s, all 10, no throttle** | 46.9–47.6 until abort at **26 s** |
| Qwen3.5-4B | **33.6–33.8 tok/s, all 10, no throttle** | 33.0–33.5 until abort at **29 s** |
| Qwen2.5-Coder-7B | 22.8–23.5 tok/s; **aborted after 6** (limit 75) | 23.1 → 16.7 until abort at **32 s** |

Qwen3.5-4B is ~30 % slower than Qwen2.5-3B (hybrid architecture, less-tuned Vulkan path), still interactive.

## Thermal (powermetrics + pmset)

- Fans reached ~5600 rpm (max) by 06:24 and stayed there for the rest of the run.
- CPU die 89–90 °C under *GPU* load with only ~14–18 W CPU package power; CPU die peaked **97–99.6 °C**; CPU_Speed_Limit fell to 70–31 within ~25–30 s of continuous generation.
- The trigger is shared cooling: GPU heat (~50 W) heat-soaks the common heat-pipe and the CPU sensor, so macOS throttles the CPU even though the CPU is lightly loaded.
- Cool-down criterion was too weak: dGPU fell below 75 °C in 10–40 s while CPU die was still ~85–89 °C, so later phases started heat-soaked. P0's 2–3 min to throttle (cold machine) vs P1's ~25–30 s (warm machine) is the same effect.
- With 15 s gaps, 3B and 4B stayed below the throttle point indefinitely (GPU plateau 80–89 °C); 7B did not.

## Quality tasks (temp 0, single run each — indicative only)

| Task | Qwen3.5-4B | Coder-7B | Qwen2.5-3B |
|---|---|---|---|
| JSON invoice (DE → fields) | ≈ (date `2026-03-03T00:00:00`, valid ISO but not date-only) | ✅ | ✅ |
| JSON classify (German Kündigung letter) | ✅ | ❌ `contract` | ✅ |
| JSON action items (2 owners, 1 unowned) | ❌ invented owner "Nobody" | ✅ | ❌ added empty-owner item |
| JSON invoice with `response_format: json_object` | ≈ same as above | ✅ (no code fence) | ✅ |
| Code `is_palindrome` (executed) | ✅ | ✅ | ✅ |
| Code `parse_duration` (executed) | ❌ | ❌ | ❌ |
| RU → DE | ✅ natural (formal *Sie*) | ✅ natural | ✅ ("Konferenzschaltung" slightly odd) |
| EN → RU | ✅ | ✅ best ("падает") | ≈ slang "лагает" (wrong meaning) |
| Hex cleanup | ✅ | ✅ | ✅ (kept "I think") |

All three produced parseable JSON every time (7B wraps in ```json fences unless `response_format` is used). Differences are within what one-shot tests can resolve; a larger fixture set is needed before choosing on quality.

## Conclusions

1. **Daily-use candidate: Qwen3.5-4B Q4_K_M** — ~34 tok/s, stable with request gaps, best translation/cleanup quality of the three, leaves ~0.4 GiB strictly free + 3.8 GiB reclaimable cache. Keep **Qwen2.5-3B** as the fast/cool fallback (48 tok/s, 2.8 GiB free).
2. **Coder-7B** fits in VRAM but is thermally marginal even in burst mode and leaves 256 MiB headroom. Use on demand for coding only, not as an always-loaded daily model; re-test partial offload (`-ngl ~20`) for a cooler profile if wanted.
3. **Heat, not VRAM, is the main limit.** Any continuous generation longer than ~30 s on a warm machine throttles the whole laptop. Product implication (P4): request pacing / generation-length caps, throttle-aware pause, and showing CPU_Speed_Limit in the app's status.
4. P2 (GPT-OSS-20B / 35B-A3B with CPU-MoE) will put more load on the *CPU*, which shares the same thermal budget — expect sustained throughput to be throttle-bound; measure burst-with-gaps as the primary metric.

## Fixes for the next runner

- Cool-down: require CPU die < 75 °C (powermetrics) as well as limit 100 / GPU < 75.
- Bigger fixture set (≥ 10 per category, reuse llm-gateway #256 where applicable) and 3 repeats.
- Log fan rpm and CPU die alongside ioreg in one CSV.

## Owner decisions needed

1. Accept Qwen3.5-4B as the daily profile candidate (and 3B as fallback) for further P1 validation (OpenAI API / offline / Hex)?
2. Proceed to P2 GPT-OSS-20B MXFP4 (~12–13 GB download, uses `--cpu-moe`, heavier CPU/RAM load)?
3. Optional: one comparison run with the laptop raised / on a cooling pad to quantify how much of the throttle is airflow.

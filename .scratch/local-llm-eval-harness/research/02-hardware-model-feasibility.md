# Research: Hardware / model feasibility

Source issue: [`02-hardware-model-feasibility.md`](../issues/02-hardware-model-feasibility.md)

## Scope and hardware

This researches what's practically runnable, in LM Studio (llama.cpp/GGUF backend), on:

- AMD Ryzen 9 5900XT, 16-core
- 128GB DDR4 RAM @ **2667 MHz** — notably slower than the DDR4-3200/3600 kits most community CPU-offload benchmarks use, which matters directly for question 2/3 below
- Nvidia RTX 3080, **10GB GDDR6X**, 320-bit bus, 19 Gbps effective, ~760 GB/s peak bandwidth ([Nvidia RTX 3080 product page](https://www.nvidia.com/en-us/geforce/graphics-cards/30-series/rtx-3080/); bandwidth figure per [TechPowerUp](https://www.techpowerup.com/272420/the-reason-why-nvidias-geforce-rtx-3080-gpu-uses-19-gbps-gddr6x-memory-and-not-faster-variants))
- 2+TB NVMe SSD (not a bottleneck for anything below; not investigated further)

A general sourcing note up front: **every tokens/sec (tok/s) number in this document is a community-reported or self-derived estimate, not a vendor spec.** Neither Nvidia, LM Studio, nor the llama.cpp project publish official throughput numbers for consumer hardware. Where I could not find a benchmark for the RTX 3080 specifically, I used the nearest available card (3060/3070/3090) and flagged the substitution. Where I had to extrapolate from a measured number rather than cite one directly, I've marked it "derived/estimated" and shown the reasoning.

> **Amendment (2026-08-08)**: this document's "overnight feasibility" analysis (Question 3, and the 30-32B dense verdict throughout) was written against an assumed ~8hr overnight batch window. The map's standing preferences were subsequently revised: this machine isn't the user's only computer, and **batch runs up to ~48hr are acceptable** if they yield valuable insights. Under that revised budget, the 30-32B dense tier (~1.3-1.9 tok/s, ~31-45hrs for a full ~210K-token batch) is usable, not impractical — tight at the low end of the estimate, comfortable at the high end. The raw throughput numbers and sourcing below are unchanged and still accurate; only the "is this practical" verdict has moved. See the [ticket's Answer section](../issues/02-hardware-model-feasibility.md) for the current bottom line.

---

## Question 1: VRAM fit — which GGUF quant levels fit fully in 10GB?

### How LM Studio's GPU offload works (primary source)

LM Studio (via llama.cpp) offloads a model **layer by layer** to the GPU; the GPU-offload control in the load-model UI (and the `--gpu`/`n_gpu_layers` setting) lets you choose how many transformer layers live in VRAM vs. system RAM, with `-1`/`max` meaning "fit as many layers as VRAM allows, run the rest on CPU" ([LM Studio docs: Per-model defaults](https://lmstudio.ai/docs/app/advanced/per-model); [LM Studio `lms load` CLI docs](https://lmstudio.ai/docs/cli/local-models/load)). LM Studio's official system-requirements page confirms GPU acceleration is optional/best-effort and that RAM is the hard floor (16GB+ recommended) while VRAM is a "nice to have, more is better" ([LM Studio: System Requirements](https://lmstudio.ai/docs/app/system-requirements)).

**The rookie mistake this ticket flagged is real and worth stating plainly**: a quant's *file size* is only the weights. Two more things eat into the same 10GB budget:

1. **KV cache** — grows linearly with context length, and is *not* covered by the GGUF file size at all.
2. **Runtime/CUDA context overhead** — typically a few hundred MB for the CUDA driver context, compute buffers, etc.

**KV cache sizing (calculated from the standard formula, not a single vendor figure):**
`KV cache bytes = 2 (K and V) × n_layers × n_kv_heads × head_dim × n_ctx × bytes_per_element` (formula per general derivations used across the field, e.g. this KV-cache optimization writeup: [Spheron: KV Cache Optimization Guide](https://www.spheron.network/blog/kv-cache-optimization-guide/)). Modern models use grouped-query attention (few KV heads), which makes this much smaller than naive "2 × layers × hidden_size" napkin math would suggest. Worked examples at fp16 KV cache, computed from each model's published architecture:
- An 8B-class GQA model (~32 layers, 8 KV heads, head_dim 128): ~128 KB/token → **~0.5GB at 4K context, ~1GB at 8K context**.
- A 14B-class GQA model (~48 layers, 8 KV heads, head_dim 128): ~192 KB/token → **~0.8GB at 4K context, ~1.5GB at 8K context**.

llama.cpp also supports **quantizing the KV cache itself** (`--cache-type-k`/`--cache-type-v`, e.g. `q8_0` or `q4_0`), which can roughly halve or quarter that overhead at a small, K/V-asymmetric quality cost — useful headroom if long-context judge prompts are needed ([llama.cpp KV cache quantization discussion #5932](https://github.com/ggml-org/llama.cpp/discussions/5932); community writeup with concrete VRAM numbers: [dev.to — Q4 KV cache 32K context in 8GB VRAM](https://dev.to/plasmon_imp/q4-kv-cache-fit-32k-context-into-8gb-vram-only-math-broke-209k)).

### Quant file sizes by size class (primary source: Hugging Face GGUF model cards)

All sizes below are pulled directly from the quant tables on Bartowski's/TheBloke's Hugging Face GGUF repos — these are the standard, widely-mirrored GGUF quant sets you'd actually download for LM Studio.

**~7-8B dense** (source: [bartowski/Meta-Llama-3.1-8B-Instruct-GGUF](https://huggingface.co/bartowski/Meta-Llama-3.1-8B-Instruct-GGUF)):

| Quant | Size |
|---|---|
| Q2_K | 3.18 GB |
| Q3_K_M | 4.02 GB |
| Q4_K_S | 4.69 GB |
| Q4_K_M | 4.92 GB |
| Q5_K_M | 5.73 GB |
| Q6_K | 6.60 GB |
| Q8_0 | 8.54 GB |

→ Even **Q8_0 (8.54GB) + KV cache (~1GB) + runtime overhead (~0.3-0.5GB) ≈ 9.8-10GB fits, but tightly**, and only at modest context (~4K). **Q6_K is the comfortable practical ceiling** — 6.6GB weights leaves ~2.5-3GB for KV cache/overhead, enough for 8K+ context. Q4_K_M/Q5_K_M leave the most headroom for long context.

**~13-14B dense** (source: [bartowski/Qwen2.5-14B-Instruct-GGUF](https://huggingface.co/bartowski/Qwen2.5-14B-Instruct-GGUF)):

| Quant | Size |
|---|---|
| Q2_K | 5.77 GB |
| Q3_K_M | 7.34 GB |
| Q4_K_S | 8.57 GB |
| Q4_K_M | 8.99 GB |
| Q5_K_M | 10.51 GB |
| Q6_K | 12.12 GB |
| Q8_0 | 15.70 GB |

→ **Q4_K_S/Q4_K_M is the practical ceiling, and it's borderline**: 8.99GB weights + ~0.8-1.5GB KV cache already meets or exceeds the 10GB budget at anything beyond short context. In practice this size class either needs a short context window (~2-4K) to stay fully GPU-resident at Q4, drops to Q3_K_M (7.34GB, more KV cache headroom, some quality cost — see Q3 caveat below), or needs partial CPU offload. **Q5_K_M and above (10.5GB+) exceed 10GB on weights alone** and require offload.

**~30-32B dense** (source: [bartowski/Qwen2.5-32B-Instruct-GGUF](https://huggingface.co/bartowski/Qwen2.5-32B-Instruct-GGUF)):

| Quant | Size |
|---|---|
| IQ2_XXS | 9.03 GB |
| IQ2_XS | 9.96 GB |
| Q2_K | 12.31 GB |
| Q3_K_M | 15.94 GB |
| Q4_K_M | 19.85 GB |
| Q6_K | 26.89 GB |
| Q8_0 | 34.82 GB |

→ **No quant at reasonable quality fits fully in 10GB.** Only the most extreme sub-3-bit quants (IQ2_XXS/IQ2_XS, ~9-10GB) get close on weights alone, and any KV cache pushes them over — and 2-bit quants carry serious quality risk (see Q3 caveat). **This size class requires CPU/RAM offload on this hardware, full stop**, at any quant level worth using as a judge.

**MoE, Mixtral-8x7B class (46.7B total / 12.9B active)** (source: [TheBloke/Mixtral-8x7B-Instruct-v0.1-GGUF](https://huggingface.co/TheBloke/Mixtral-8x7B-Instruct-v0.1-GGUF)):

| Quant | Size |
|---|---|
| Q2_K | 15.64 GB |
| Q3_K_M | 20.36 GB |
| Q4_K_M | 26.44 GB |
| Q5_K_M | 32.23 GB |
| Q6_K | 38.38 GB |
| Q8_0 | 49.62 GB |

→ Total weight size never fits in 10GB at any usable quant — but MoE architecture changes the calculus for offload, not full-VRAM-residency: only ~2 of 8 experts activate per token, so the "hot path" per token is much smaller than the total file. LM Studio has a dedicated **"Force Model Expert Weights onto CPU"** advanced load setting, which is a GUI wrapper around llama.cpp's `--n-cpu-moe`/tensor-override mechanism: it keeps attention/shared tensors on GPU and pins the bulky, less-frequently-touched routed-expert FFN weights on CPU RAM ([LM Studio bug tracker — "Restore Force Model Expert Weights onto CPU toggle"](https://github.com/lmstudio-ai/lmstudio-bug-tracker/issues/1421); [LM Studio bug tracker — numeric MoE offload issue](https://github.com/lmstudio-ai/lmstudio-bug-tracker/issues/897); underlying llama.cpp mechanism: [llama.cpp MoE CPU offload guide (HF blog)](https://huggingface.co/blog/Doctor-Shotgun/llamacpp-moe-offload-guide)). This is architecturally a much better offload story than a same-total-size dense model — see Q2/Q3 for why.

### Quant-quality caveat that interacts with the "fit ceiling" choice

Don't just chase the biggest quant that fits — very aggressive quants lose real quality, which matters if the same model becomes the default judge. Per the original k-quants design doc (primary source, llama.cpp project): Q2_K measured **6.7764 perplexity** vs. **5.9066** for fp16 on a 7B model (~15% relative increase — significant), while Q4_K and up stay within ~2% and Q6_K is within ~0.1% ([llama.cpp PR #1684 — k-quants introduction](https://github.com/ggml-org/llama.cpp/pull/1684)). A more recent, benchmark-based (not just perplexity) evaluation on Llama-3.1-8B-Instruct found Q3_K_S loses **~9.3 points on GSM8K** (reasoning) vs. fp16 and ~5.7% aggregate score, while Q4_K_M holds to ~0.3% aggregate loss ([arXiv: Which Quantization Should I Use? — llama.cpp quant eval on Llama-3.1-8B-Instruct](https://arxiv.org/html/2601.14277v1)). **Practical takeaway for judge selection: treat Q4_K_M as the quality floor for anything used as an LLM judge; avoid Q2_K/Q3_K_S for that role even where they're the only way to keep a bigger model VRAM-resident.**

---

## Question 2: Throughput impact — GPU-only vs. CPU-offloaded tok/s

All numbers in this section are **community-reported, not vendor-published**, gathered from llama.cpp's own community benchmark megathreads (semi-authoritative — it's the project's official discussion space, but individual numbers are user-submitted and unverified) and other community sources. Ranges are given wherever more than one data point exists.

### GPU-only (fully resident), RTX 3080 specifically

From llama.cpp's official CUDA and Vulkan benchmark megathreads, users posted matching numbers for a Llama-2-7B Q4_0 model, fully offloaded to an RTX 3080 (10GB):

- CUDA backend: **~139.6-140.0 tok/s** generation ([llama.cpp discussion #15013 — CUDA performance megathread](https://github.com/ggml-org/llama.cpp/discussions/15013))
- Vulkan backend: **~139.2 tok/s** generation ([llama.cpp discussion #10879 — Vulkan performance megathread](https://github.com/ggml-org/llama.cpp/discussions/10879))

For context/scaling sanity-check, other cards in the same threads: RTX 3060 12GB ~75.6-76.9 tok/s, RTX 3070 ~78.7 tok/s, RTX 3090 ~164.1 tok/s — roughly tracking memory bandwidth (3080's 760GB/s vs. 3090's ~936GB/s), which is the expected pattern since token generation is memory-bandwidth-bound, not compute-bound, at these batch sizes.

**So: ~7-8B fully GPU-resident on this exact card, community-reported, ≈ 130-140 tok/s.** That's fast enough that GPU-only judging at this size is a non-issue for batch throughput.

**13-14B GPU-only on a 3080 specifically**: no direct community benchmark found for this pairing. As a **derived estimate** (not measured): token-gen throughput for a bandwidth-bound model scales roughly inversely with weight bytes moved per token. Q4_K_M 14B (8.99GB) is ~1.8x the bytes of Q4_K_M 8B (4.92GB), so scaling the measured 3080 number down by that ratio gives a rough **~75-80 tok/s estimate** — but note from Q1 that 14B at Q4_K_M is already borderline for full VRAM residency, so this number only applies at short context where it stays fully GPU-resident; anything pushing part of it to CPU drops well below this.

**30B+ dense, GPU-only**: not applicable — established in Q1 that this class doesn't fit in 10GB at any usable quant, so there's no fully-GPU-resident number to report.

### CPU-only / CPU-offloaded, DDR4 systems (community numbers)

The single most relevant data point found is from a guide that tabulates **13B tok/s vs. RAM speed**, including a DDR4-2666 configuration — almost exactly this project's DDR4-2667 RAM speed:

| RAM | tok/s (13B, Q4) |
|---|---|
| DDR4-3600 | ~7.0 |
| DDR4-3200 | ~6.3 |
| **DDR4-2666** | **~5.1** |

(Source: [hardware-corner.net — Llama hardware requirements guide](https://www.hardware-corner.net/guides/computer-to-run-llama-ai-model/); CPU differs across rows there, but the guide's own conclusion — echoed independently in llama.cpp's community discussion — is that DDR4 CPU-only token generation is bandwidth-bound, not core-count-bound, once you have roughly 6-8 threads: "memory bandwidth is likely the main bottleneck" ([llama.cpp discussion #394 — Speeding up 30-65B models](https://github.com/ggml-org/llama.cpp/discussions/394)). That means the 16-core 5900XT is unlikely to beat a 4-8 core CPU on the same RAM by much for pure CPU inference — RAM bandwidth dominates.)

The same hardware-corner.net source gives a CPU-only sweep at DDR4-3600 across sizes (Ryzen 7 3700X, 128GB): **7B ~8.5 tok/s, 13B ~4.62 tok/s, 30B ~1.87 tok/s, 65B ~0.91 tok/s.** A different community thread corroborates the 30B number independently: a Ryzen 7 5800X posted 521-538ms/token at best thread count for a 30B Q4 model ≈ **~1.9 tok/s** ([llama.cpp discussion #394](https://github.com/ggml-org/llama.cpp/discussions/394)) — consistent with the 1.87 tok/s figure above.

**Applying this project's specific (slower) DDR4-2667 RAM**: since generation scales roughly linearly with RAM bandwidth (per the sources above) and 2667MHz is ~74% of 3600MHz bandwidth, expect the 3600MHz numbers above to scale down by very roughly 25-30% for this hardware if running CPU-only:
- 7B CPU-only: **~6-8 tok/s (estimated)**
- 13-14B CPU-only: **~5 tok/s (community number at matching DDR4-2666 speed — this one's a fairly direct match, not just scaled)**
- 30B CPU-only: **~1.3-1.9 tok/s (estimated, scaled down from the 3600MHz number)**

### CPU-offloaded MoE (Mixtral-8x7B class) — a genuinely different curve

Because MoE only activates a fraction of total weights per token, community numbers for Mixtral-8x7B are notably better than a dense model of the same total size:

- CPU-only (Ryzen 5 3600 + RAM, no GPU offload at all): **~7 tok/s**
- Partial GPU offload, 10 of ~32 layers: **~10 tok/s**
- Partial GPU offload, 15 layers: **~12 tok/s**
- RTX 3090, ~30 layers offloaded, Q4_K_M: **~40 tok/s**

(All four points from the same user thread: [Hugging Face — TheBloke/Mixtral-8x7B-v0.1-GGUF discussion #9, "How many tokens per second?"](https://huggingface.co/TheBloke/Mixtral-8x7B-v0.1-GGUF/discussions/9). Note the CPU used there, a Ryzen 5 3600, is weaker per-core than the 5900XT but the workload is bandwidth-bound like the dense cases above, so it should be a reasonable — if imperfect — proxy.) No benchmark was found for the newer, more VRAM-efficient `--n-cpu-moe`/expert-tensor-override technique specifically on RTX 3080-class hardware; that's a gap worth validating empirically once the harness exists rather than trusting an estimate here.

---

## Question 3: Overnight batch feasibility

Framing: "many hours available, throughput not a hard constraint" per the map's standing preference ([map.md](../map.md) — "judge cost isn't a hard constraint — slow local judge TPS can run overnight in batch"). Call an overnight window **~8 hours = 28,800 seconds**, and a representative judge task **~500-1000 tokens** of judge output+context per evaluation (order-of-magnitude assumption for this napkin math, not sourced — actual figure depends on the rubric design from a later ticket). At, say, 300 evaluations × ~700 tokens ≈ **210,000 tokens** for a full-suite overnight run.

| Tok/s | Time for 210,000 tokens | Verdict |
|---|---|---|
| 140 (7-8B, GPU-only) | ~25 min | Trivial — not even overnight-constrained |
| ~75 (13-14B, GPU-only, derived estimate) | ~47 min | Comfortable |
| ~5-8 (7-14B, CPU-only fallback) | ~7-12 hrs | Usable overnight, fills most/all of the window |
| ~1.3-1.9 (30B dense, CPU-offloaded) | ~31-45 hrs | **Not usable in a single overnight window** at full-suite scale |
| ~7-12 (Mixtral-class MoE, CPU/partial-offload) | ~5-8 hrs | Usable overnight |

(All tok/s figures carried over from Q2 with the same community/estimated caveats attached there.)

**Where the line falls**: dense 30B+ models, heavily CPU-offloaded on this hardware, land at roughly 1-2 tok/s — that's the point where even an 8-hour window can't clear a few-hundred-item judge batch; it would take multiple nights or a much smaller batch (e.g., spot-checking a few dozen items) to be practical. Everything at 7-14B, whether GPU-resident or pushed fully to CPU, comfortably clears a single overnight window even at the low end of the estimated range. **MoE models in the Mixtral-8x7B class land in the "usable overnight" bucket too**, despite their large total footprint, specifically because of the active-parameter architecture — this is the one place where "big total size" doesn't map directly to "impractical," which is worth carrying into the model-roster ticket.

**Secondary concerns beyond raw time:**

- **Quality degradation at low quants is the sharper cliff, not speed.** As covered in Q1, Q2_K and Q3_K_S show real, measured degradation on reasoning benchmarks (~9 points on GSM8K for Q3_K_S per the arXiv eval cited above) — a judge that's technically fast enough overnight at Q2/Q3 may still produce judgments that aren't trustworthy, which defeats the purpose more thoroughly than slowness does. This argues for choosing offload-heavy *larger* models at Q4_K_M+ over VRAM-resident *smaller* models pushed down to Q2_K/Q3_K for the sake of fitting in 10GB.
- **Thermal/stability for long unattended runs**: I did not find credible evidence of general NVIDIA-GPU thermal-throttling or driver-crash risk specific to long sustained llama.cpp batch inference — the one relevant thread found was about an integrated-GPU-specific kernel scheduling bug, not applicable to a discrete RTX 3080 ([llama.cpp discussion #11793 — GPU throttling/lockups](https://github.com/ggml-org/llama.cpp/discussions/11793)). A more consistent, lower-severity finding: consumer Windows power plans can throttle CPU/GPU clocks under sustained load unless set to a high-performance profile, which is a real (if easily fixed) risk for an unattended overnight run losing throughput partway through ([Puget Systems — Effects of CPU speed on GPU inference in llama.cpp](https://www.pugetsystems.com/labs/articles/effects-of-cpu-speed-on-gpu-inference-in-llama-cpp/)). Recommend explicitly setting a high-performance power plan before kicking off overnight batches — a config/process note for the later test-runner design, not a hardware limitation.

---

## Confidence / caveats summary

**Primary-sourced facts** (high confidence): RTX 3080 VRAM (10GB) and memory bus/bandwidth ([Nvidia](https://www.nvidia.com/en-us/geforce/graphics-cards/30-series/rtx-3080/), [TechPowerUp](https://www.techpowerup.com/272420/the-reason-why-nvidias-geforce-rtx-3080-gpu-uses-19-gbps-gddr6x-memory-and-not-faster-variants)); all GGUF quant file sizes ([bartowski](https://huggingface.co/bartowski/Meta-Llama-3.1-8B-Instruct-GGUF)/[TheBloke](https://huggingface.co/TheBloke/Mixtral-8x7B-Instruct-v0.1-GGUF) HF model cards); LM Studio's layer-based GPU offload mechanism and MoE expert-offload toggle ([LM Studio docs](https://lmstudio.ai/docs/app/system-requirements), [LM Studio bug tracker](https://github.com/lmstudio-ai/lmstudio-bug-tracker/issues/1421)); k-quant bits-per-weight and perplexity data ([llama.cpp PR #1684](https://github.com/ggml-org/llama.cpp/pull/1684)).

**Community-reported, reasonably solid** (moderate-high confidence — multiple independent sources agreeing): 7B GPU-only tok/s on RTX 3080 specifically (~140 tok/s, corroborated across two independent llama.cpp benchmark megathreads on two different backends); CPU-only DDR4 tok/s scaling by size and RAM speed (multiple independent threads landing in the same ballpark, and one — DDR4-2666 — an unusually close match to this project's actual RAM speed); Mixtral CPU/partial-offload numbers (single user thread, but internally consistent progression across offload levels).

**Derived/estimated, lower confidence** (explicitly flagged inline above, treat as rough): 13-14B GPU-only tok/s on RTX 3080 (no direct benchmark found, scaled from the measured 7B number); this project's exact DDR4-2667 numbers for 7B and 30B (scaled from DDR4-3600 community numbers by bandwidth ratio, not independently measured); MoE performance specifically on RTX 3080-class hardware using the newer `--n-cpu-moe` technique (mechanism confirmed to exist, but no throughput benchmark found for it — worth validating empirically rather than trusting the estimate here); all "time to clear N evaluations overnight" math (napkin arithmetic on an assumed, unsourced tokens-per-evaluation figure).

**Known gaps**: no RTX 3080-specific 13B/30B GPU-only benchmark; no clean, citable "partial-offload penalty" number for a dense (non-MoE) model split between this project's specific GPU/RAM combination; no direct evidence either way on long-run thermal stability for a discrete RTX 3080 specifically (only found: an unrelated iGPU driver bug, and general power-plan-throttling advice).

---

## Bottom line (for the model-roster & rotation policy ticket)

- **7-8B dense**: fits fully in 10GB up to Q6_K comfortably, Q8_0 at a squeeze; GPU-only ~130-140 tok/s (community-measured on this exact card); trivially fast for any overnight batch, even CPU-only fallback (~6-8 tok/s, estimated) clears a full batch overnight. Good candidate for a fast secondary/cross-check model.
- **13-14B dense**: Q4_K_S/Q4_K_M is the practical full-GPU-residency ceiling, and it's borderline once KV cache is counted — short context or partial offload likely needed in practice. GPU-only throughput ~75-80 tok/s (estimated, unmeasured on this card); CPU-only fallback ~5 tok/s (community number, close hardware match on RAM speed) — still comfortably overnight-viable. Reasonable default-judge candidate if context needs are modest.
- **30-32B dense**: does not fit in 10GB at any quality-acceptable quant; requires heavy CPU/RAM offload; ~1.3-1.9 tok/s estimated on this RAM. **Crosses into "not practical for a full overnight batch" at typical few-hundred-item judge scale** — usable only for small spot-check batches or multi-night runs, not as a primary judge run overnight.
- **MoE, Mixtral-8x7B class (46.7B total/12.9B active)**: also doesn't fit in 10GB, but the active-parameter architecture plus LM Studio's expert-CPU-offload feature puts it at ~7-12 tok/s (community numbers, different hardware) — **usable overnight** despite the large total footprint. This is the one place total model size is a misleading proxy for feasibility; worth flagging explicitly in the roster ticket rather than ruling MoE out on file size alone.
- **Quant floor for any judge role, regardless of size class**: Q4_K_M or better. Q2_K/Q3_K_S show measurable reasoning-benchmark degradation (documented, not just theoretical) and shouldn't be used for judging even when they're the only way to keep a model VRAM-resident — prefer a smaller model at Q4_K_M+ or an offloaded larger model over a VRAM-resident model quantized down to Q2/Q3.
- **Process note, not a hardware limit**: set Windows to a high-performance power plan before overnight runs — sustained-load throttling under default "Balanced" plans is a real, easily-avoided risk for unattended batches.

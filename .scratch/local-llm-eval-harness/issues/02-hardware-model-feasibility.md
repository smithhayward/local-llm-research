# Hardware / model feasibility

Type: research
Status: resolved

## Question

What's practically feasible on this hardware (AMD Ryzen 9 5900XT 16-core, 128GB DDR4 RAM @2667MHz, Nvidia RTX 3080 10GB VRAM, 2+TB NVMe, running LM Studio)?

- Which model sizes/quantization levels fit fully in 10GB VRAM vs. require CPU/RAM offload in LM Studio?
- What's the rough tokens/sec impact of GPU-only vs. offloaded inference at a few representative sizes (e.g. 7B, 13B/14B, 30B+, MoE models)?
- Is offloaded (slow) inference usable for an overnight batch-judging workflow, or does it degrade badly enough to rule out certain sizes entirely?

This feeds the model roster & rotation policy ([Model roster & rotation policy](../issues/05-model-roster-rotation-policy.md)).

## Answer

Using primary-sourced GGUF quant tables and KV-cache math, plus community-benchmarked throughput (all confidence levels labeled inline in the findings doc):

- **7-8B dense**: fits fully in 10GB up to Q6_K comfortably (Q8_0 fits but tight); ~130-140 tok/s GPU-only, measured on this exact card. Trivially fast for overnight batches, even CPU-only fallback (~6-8 tok/s) clears a full run.
- **13-14B dense**: Q4_K_S/Q4_K_M is the practical full-GPU-residency ceiling, and it's borderline once KV cache is counted — short context or partial offload likely needed. ~75-80 tok/s GPU-only (estimated), ~5 tok/s CPU-only fallback (a close DDR4-2666 match to this project's RAM) — still comfortably overnight-viable.
- **30-32B dense**: doesn't fit in 10GB at any quality-acceptable quant; CPU-offloaded throughput is ~1.3-1.9 tok/s, which crosses **out of a strict overnight (~8hr) window** at full-suite (few-hundred-item) scale — 30-45+ hours for ~210K tokens. **Revised per standing preference**: this machine isn't the user's only computer and ~48hr batch runs are acceptable, so this tier is usable for a full-suite run within that extended window — tight at the low end of the estimate (~45hrs against a ~48hr budget), comfortable at the high end (~31hrs). No longer treated as impractical outright; just the slowest tier, worth budgeting the full window for.
- **MoE (Mixtral-8x7B class, 46.7B total/12.9B active)**: also doesn't fit in 10GB, but LM Studio's "Force Model Expert Weights onto CPU" (`--n-cpu-moe`) only offloads the routed-expert weights, not whole layers — ~7-12 tok/s, **usable overnight** despite the large total footprint. This is the one place total model size is a misleading feasibility proxy — worth carrying into the model-roster ticket.
- **Quant floor for any judge role, regardless of size**: Q4_K_M or better. Q2_K/Q3_K_S show measurable reasoning-benchmark degradation (e.g. ~9-point GSM8K drop for Q3_K_S vs. fp16, per a cited llama.cpp quant evaluation) — prefer a smaller model at Q4_K_M+ over a bigger model quantized down to fit.
- **Process note for the test-runner**: set a high-performance Windows power plan before overnight runs — default "Balanced" plans risk mid-run throttling.

No official LM Studio/vendor VRAM-fit table exists; all throughput figures are community-reported or explicitly-flagged derived estimates (RTX 3080 GPU-only 7B numbers are a direct, corroborated measurement; most other numbers are scaled/estimated — see the findings doc's confidence summary).

Full findings with citations: [research/02-hardware-model-feasibility.md](../research/02-hardware-model-feasibility.md)

# 2027-01 Same-Prompt Multi-Model Benchmark Notes

> Methodology: Identical prompts and reference-photo constraints tested at 1K resolution across **Nano Banana 3**, **GPT Image 2.6 / 2.5**, **Seedream 5.0 Flash**, and **Grok Imagine Image 2.0**. Cost multipliers reflect relative 1K generation cost (GPT Image 2.6 1K = `1.0x` baseline).

## 1. Side-by-Side Capability Matrix

| Evaluation Dimension | Nano Banana 3 | GPT Image 2.6 / 2.5 | Seedream 5.0 Flash | Grok Imagine Image 2.0 |
|---|---|---|---|---|
| **Exact Text Rendering** | Strong | **Best** (lowest typo rate) | Good (strong on Chinese) | Good for short headlines |
| **Multi-Ref Face / Product Consistency** | **Best** (up to 10 refs) | Good (1–4 refs) | Good | Moderate |
| **Natural Skin Texture (Low Plastic Look)** | **Best** | Very Good (specify *"natural skin texture"*) | Good | Stylized / contrasty |
| **Speed & Cost Efficiency (1K)** | ~2.5x baseline | **1.0x baseline** | ~1.25x baseline | ~1.25x baseline |
| **Best Practical Workflow Role** | Final reference edits, headshots, product labels | Posters, covers, daily high-volume drafts | Lighting concepts, Chinese prompts | Thumbnails & bold creative exploration |

## 2. Production Latency Observation
- Sample: **136 recent real multi-model HD image generations** (December 2026).
- **Median wait time:** `56 seconds`
- **90th percentile (P90):** `116 seconds`
- **Practical takeaway:** Complex multi-reference and 2K/4K generations rarely finish in 5 seconds; design prompts carefully upfront rather than blindly re-rolling.

## 3. Common Failure Modes & Quick Fixes
1. **Plastic / airbrushed skin on portraits:** Add `natural skin texture with subtle pores, no plastic smoothing, 85mm f/2.0 lens`.
2. **Garbled extra letters on posters:** Put exact text inside double quotes (`reading "EXACT TEXT"`) and append `zero typos or extra gibberish text`.
3. **Face-swap drift when restoring old photos:** Explicitly state `strictly preserving the original facial features, expressions, and natural film grain; no face-swapping`.
4. **Warped brand labels on product shots:** Keep the bottle centered with moderate angle and append `preserve original label text and bottle proportions`.

### Andrei Bucur

Independent AI researcher & systems builder working on **hybrid sequence architectures, GPU/Metal kernel optimization, memory-constrained LLM inference, sample-efficient self-improvement, and full-stack AI applications**. Studying Business Administration & Management at ASE Bucharest (Erasmus+ exchange at Kozminski University, Warsaw); previously founded Digital CLS.

#### Selected Research & Engineering
- **[anchor-kda](https://github.com/AndreiBucur/anchor-kda)** — Value reuse lowered validation loss by **1.53%** versus baseline across three matched seeds at 200M tokens. The 16-page paper includes a stop-gradient control. A standalone Triton `BlockAttnRes` kernel ran **6.3×** faster than eager PyTorch on an L4.
- **[metal-flash-lfm](https://github.com/AndreiBucur/metal-flash-lfm)** — Custom Metal kernels for LFM3-VL-2B. On a 16-token INT8 decode, the turbo pipeline reached **25.61 tok/s** versus **1.18** for the PyTorch baseline (21.7×).
- **[bio-moe-ssd](https://github.com/AndreiBucur/bio-moe-ssd)** — Streamed a 30.5B MoE from SSD on an 8 GB M1 Air with **3.71 GB** active Metal memory. Draft acceptance was 96.7% on one coding prompt and 68.9% across 12 tasks. Output matched greedy decoding on the measured single-prompt run.
- **[local-rsi-arena](https://github.com/AndreiBucur/local-rsi-arena)** — 80 experiments on self-improvement. On 50 MBPP+ tasks, EvoTDD + SP-KL-LoRA solved **44/50** versus **36/50** for GRPO, using fewer training rollouts (70 vs 480) and more evaluation rollouts (142 vs 50).
- **[thinking-vs-knowing](https://github.com/AndreiBucur/thinking-vs-knowing)** — 130 distillation and memory experiments. A bit-exact 12K state snapshot for the 2B model restored in **91.7 ms** versus **44.34 s** for full prefill (483.7×). The 4B model peaked at **3,474.2 MiB (3.39 GiB)** in release testing.
- **[service-margin](https://github.com/AndreiBucur/service-margin)** — Full-stack financial P&L and menu-pricing platform (`Next.js`, `TypeScript`, `Cloudflare Workers/D1`, `Drizzle ORM`) combining deterministic code-verified math with schema-validated AI insights.
- **OptiEngine** *(private)* — Full-stack autonomous CRO & A/B testing engine (`Next.js`, `Convex`, `Cloudflare Browser Run`, isolated sandboxes) requiring human approval before release.

#### Stack & Links
`Python` · `PyTorch` · `Apple MLX` · `Metal (MSL)` · `Triton` · `C / C++` · `TypeScript` · `Next.js` · `React` · `Cloudflare Workers`

[ORCID](https://orcid.org/0009-0007-3257-1579) · [LinkedIn](https://www.linkedin.com/in/andrei5bucur/) · [Email](mailto:andreibucur555@gmail.com)

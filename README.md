### Andrei Bucur

Independent AI researcher & systems builder working on **hybrid sequence architectures, GPU/Metal kernel optimization, memory-constrained LLM inference, sample-efficient self-improvement, and full-stack AI applications**. Studying Business Administration & Management at ASE Bucharest (Erasmus+ exchange at Kozminski University, Warsaw); previously founded Digital CLS.

#### Selected Research & Engineering
- **[anchor-kda](https://github.com/AndreiBucur/anchor-kda)** — Controlled study of backward-path value reuse in KDA/MLA hybrid attention (`-1.53%` loss across 3 matched seeds, 16-page paper, offline verification suite, fused Triton `BlockAttnRes` kernel with `6.3×` L4 speedup).
- **[metal-flash-lfm](https://github.com/AndreiBucur/metal-flash-lfm)** — Custom Apple Silicon Metal shaders (FlashAttention-3-style attention + fused INT8 GEMV/SwiGLU/RoPE) accelerating `LFM3-VL-2B` by **21.7×** (`1.18 → 25.61 tok/s`) with `0.99999+` parity.
- **[bio-moe-ssd](https://github.com/AndreiBucur/bio-moe-ssd)** — Live `30.5B` MoE (`Qwen3-Coder-30B-A3B`, `61 GB` FP16) running on an 8 GB M1 Air (`3.71 GB` Metal active RAM, Zero-Shot ODE prefetch `93.9%` R@16, `96.7%` bit-exact speculative decode).
- **[local-rsi-arena](https://github.com/AndreiBucur/local-rsi-arena)** — 16-mechanism Recursive Self-Improvement benchmark (`80` runs on `EvalPlus`: `E2D-Hyper`, Router-Weighted `TIES`, `SEAL-AZR`) reaching `88.0%` blind `MBPP+` vs `72.0%` GRPO in `6.86×` fewer rollouts.
- **[thinking-vs-knowing](https://github.com/AndreiBucur/thinking-vs-knowing)** — `130`-run distillation lab separating reasoning from static knowledge (`81/81` gates, 524-LOC C `F_NOCACHE` SSD Engram, `483.7×` faster bit-exact `12K` hybrid state snapshots, `235` tests).
- **[service-margin](https://github.com/AndreiBucur/service-margin)** — Full-stack financial P&L and menu-pricing platform (`Next.js`, `TypeScript`, `Cloudflare Workers/D1`, `Drizzle ORM`) combining deterministic code-verified math with schema-validated AI insights.
- **OptiEngine** *(private)* — Full-stack autonomous CRO & A/B testing engine (`Next.js`, `Convex`, `Cloudflare Browser Run`, isolated sandboxes) requiring human approval before release.

#### Stack & Links
`Python` · `PyTorch` · `Apple MLX` · `Metal (MSL)` · `Triton` · `C / C++` · `TypeScript` · `Next.js` · `React` · `Cloudflare Workers`

[ORCID](https://orcid.org/0009-0007-3257-1579) · [LinkedIn](https://www.linkedin.com/in/andrei5bucur/) · [Email](mailto:andreibucur555@gmail.com)

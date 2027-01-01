# Hi, I'm `under-stand` 👋

**AI Inference Systems · Cross-Silicon GPU Kernels (Triton / CUDA / PTX) · Low-Bit Quantization · Heterogeneous Distributed Serving**

I build production inference services (`C++17`, `TensorRT 10`, `vLLM`, `SGLang`), hand-tuned zero-spill GPU kernels across **NVIDIA Blackwell (`sm_120` / `sm_100a`)** and **Ada Lovelace (`sm_89`)**, and deterministic control planes and tooling for AI agents and LLM serving runtimes.

---

### Core Engineering Labs (`226 / 226` CI Tests Green · 4/4 Released)

| Repository | Latest | Focus & Hardware-Verified Highlights |
| --- | :---: | --- |
| **[`polymorphic-kernel-lab`](https://github.com/under-stand/polymorphic-kernel-lab)** | [`v1.7.0`](https://github.com/under-stand/polymorphic-kernel-lab/releases/tag/v1.7.0) | **32 zero-spill OpenAI Triton (`3.2–3.9`) kernel families** (`150/150` tests, `0` spills on `sm_120` & `sm_89`): fused `s-means` (`#31`, `1.51×–1.94×`, `99.997%` parity), single-CTA `MDCT+SynthID+CodeAudio` (`#32`, `2.34×–3.37×`, `103.67 dB` TDAC), single-pass bitmask `Tree-MLA INT4+FP8` (`#29`, `88.5 MiB` `128K` prefix read once, `2.53×–2.69×` vs `8× #28`), single-CTA fused EBM `MALA` (`#30`, `15.78×–21.78×` vs Eager), single-pass `Absorbed-MLA` (`#28`, `4.21×–5.22×` vs `#27`), Blackwell 5th-gen `MXFP4/MXFP8` `block_scale`, `0-ULP` continuous batching (`2,590–2,660 tok/s` `Qwen3.5-9B`), `46.18×` `1M` hybrid KV, zero-stall `4.0 GiB` `Engram`, and 3-node `C12 EPLB` (`3.48×`). |
| **[`llm-inference-lab`](https://github.com/under-stand/llm-inference-lab)** | [`v0.3.0`](https://github.com/under-stand/llm-inference-lab/releases/tag/v0.3.0) | Reproducible `vLLM` serving sweeps + pure-stdlib (`34/34` tests) `Wide-EP` / topology-aware asymmetric `EPLB` roofline, heterogeneous `PD` KV wire break-even, `PivotRL` prefix-cache savings, `1M` hybrid KV capacity, single-pass `#28` Absorbed-MLA (`96 MiB` L2 cliff `142,179` tok), and Thin-MatMul `FMM` decode roofline. |
| **[`tensorrt-optimization-lab`](https://github.com/under-stand/tensorrt-optimization-lab)** | [`v0.3.0`](https://github.com/under-stand/tensorrt-optimization-lab/releases/tag/v0.3.0) | `ONNX / TensorRT 10` FlashAttention (`FMHA`) fusion diagnostics (`154/154` `_gemm_mha_v2`), selective `FP8 E4M3FN` & Blackwell Block-32 `MXFP4` (`H_32 + MSE2`) gates (`24/24` tests), `UE8M0` `Inf/NaN → 255` propagation guard, bit-level sub-byte FP4 TMA alignment, and Fisher `Δδ²/ΔB` mixed-precision allocator. |
| **[`agent-reliability-harness`](https://github.com/under-stand/agent-reliability-harness)** | [`v0.3.0`](https://github.com/under-stand/agent-reliability-harness/releases/tag/v0.3.0) | Zero-dependency deterministic control plane (`18/18` tests): idempotent outbox, `uncertain`-delivery read-only probe reconciliation, contiguous prefix watermarks, multi-branch `(lease_id, snapshot_epoch)` KV promotion sagas, cross-PID-namespace SHM orphan fencing, `V ⊂ VA` tool capability gate, and Compute-First async prefetch model. |

---

### AI Infra & Agent Tooling (`83 / 83` CI Tests Green · 2/2 Released)

| Repository | Latest | Focus & Highlights |
| --- | :---: | --- |
| **[`llm-price-mcp`](https://github.com/under-stand/llm-price-mcp)** | [`v0.3.0`](https://github.com/under-stand/llm-price-mcp/releases/tag/v0.3.0) | MCP server (`27/27` tests, Python `3.10–3.12`) comparing live OpenRouter API pricing, GPU rental CSV feeds, and self-hosting TCO — with `plan_kv_self_host` across 15 GPU specs (`B200`–`RTX 3090`), `mxfp4`/`fp8`/`int4` weights, `Absorbed-MLA INT4+FP8` (`354 B/tok/layer`), and `3:1` hybrid `GDN + MLA` VRAM concurrency planning. |
| **[`agent-traffic-analyzer`](https://github.com/under-stand/agent-traffic-analyzer)** | [`v0.3.0`](https://github.com/under-stand/agent-traffic-analyzer/releases/tag/v0.3.0) | Zero-SDK Nginx/Apache log analyzer (`56/56` tests, Python `3.10–3.12`) detecting AI training/search/agent crawlers with sourced YAML signatures (`TikTokSpider`, `AI2Bot-Dolma`, `PhindBot`, `ExaBot`, `FirecrawlAgent`, `JinaBot`), HTML/Markdown/JSON reports, `robots.txt` policies, and Nginx WAF `map` rule export. |

---

### Selected Upstream Open-Source Contributions

- **Merged**
  - [`tile-ai/tilelang#5498`](https://github.com/tile-ai/tilelang/pull/5498) — *[BugFix][CUDA] Keep SM100 cluster-barrier TMA loads off the 1D bulk path* (merged into `main` on 2026-12-31).
- **Maintainer-Approved (Ordinary CI green · 12/14 Heavy CI jobs passed, awaiting failed-job rerun)**
  - [`kvcache-ai/Mooncake#7051`](https://github.com/kvcache-ai/Mooncake/pull/7051) — *[TransferEngine] Keep the restored auto GID for existing peers* (RoCEv2 transient GID recovery + `rdma_gid_probe.h`).
- **Active Open PRs (reproduction + regression tests attached)**
  - Contributing kernel, quantization, KV-cache lifecycle, and distributed scheduling fixes across [`sgl-project/sglang`](https://github.com/sgl-project/sglang/pulls?q=is%3Apr+author%3Aunder-stand+is%3Aopen), [`vllm-project/vllm`](https://github.com/vllm-project/vllm/pulls?q=is%3Apr+author%3Aunder-stand+is%3Aopen), [`flashinfer-ai/flashinfer`](https://github.com/flashinfer-ai/flashinfer/pulls?q=is%3Apr+author%3Aunder-stand+is%3Aopen), [`LMCache/LMCache`](https://github.com/LMCache/LMCache/pulls?q=is%3Apr+author%3Aunder-stand+is%3Aopen), [`kvcache-ai/Mooncake`](https://github.com/kvcache-ai/Mooncake/pulls?q=is%3Apr+author%3Aunder-stand+is%3Aopen), [`tile-ai/tilelang`](https://github.com/tile-ai/tilelang/pulls?q=is%3Apr+author%3Aunder-stand+is%3Aopen), [`verl-project/verl`](https://github.com/verl-project/verl/pulls?q=is%3Apr+author%3Aunder-stand+is%3Aopen), and [`vllm-project/production-stack`](https://github.com/vllm-project/production-stack/pulls?q=is%3Apr+author%3Aunder-stand+is%3Aopen).

---

### Focus Areas

- **GPU Kernels & Compilers**: OpenAI Triton `3.2–3.9`, CUDA/PTX (`mma.sync`, `block_scale`, TMA / `cluster_barrier`), zero register spills, L2 residency phase transitions.
- **Serving & Distributed Systems**: `TensorRT 10`, `vLLM V1`, `SGLang`, `FlashInfer`, continuous batching, `CUDA Graph` + `0-ULP` determinism, `Wide-EP` / `EPLB`, `PD Disaggregation`.
- **Quantization & Verification**: `FP8 E4M3FN`, `OCP MXFP4/MXFP8`, Hadamard/Cauchy-Schwarz conditioning, zero-flip promotion gates.

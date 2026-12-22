**Hongxin Zhang — AI Application Engineer · Triton Operator Kernels · Digital IC Backend (OpenROAD / ORFS)** · Yunnan, China (UTC+8) · remote-only

Portfolio (evidence, screenshots, and stated limits) → **https://1ouxilisi.github.io/**

What I take on, how long, how much, how it gets accepted → **https://1ouxilisi.github.io/services.html**

## Featured: Triton Operator Kernel Portfolio

- **[triton-operator-portfolio](https://github.com/1ouxilisi/triton-operator-portfolio)** — 7 hand-written Triton kernels for LLM inference: **RMSNorm, Softmax, RoPE, SwiGLU, Fused Add+RMSNorm, INT8 per-token Dequant, FlashAttention-2 forward** (tiled online softmax, causal / non-causal).
- **Correctness on real GPU:** **21/21 tests passed** on NVIDIA Rockchip-published laptop? `NVIDIA GeForce RTX 5060 Laptop GPU 8GB` (Triton 3.9.0, PyTorch 2.11.0+cu128, CUDA 12.8); max absolute error **≤ 9.54e-7** (fp32). Debugged FlashAttention TF32 precision drift (1.8e-3 → ≤ 9.54e-7 with `input_precision="ieee"`).
- **Measured GPU performance (fp16, vs PyTorch eager):** **up to 9.51×** (Fused Add+RMSNorm), RoPE **6.27×**, INT8→FP16 Dequant **6.24×**, SwiGLU **5.46×**, Softmax **5.00× / 4.06×**, FlashAttention-2 **1.77× / 22.1 TFLOPS**; effective bandwidth **251.9–268.6 GB/s**. Honest result kept: RMSNorm 8192×4096 is **0.86×** on this hand-written kernel.
- **Evidence:** [README](https://github.com/1ouxilisi/triton-operator-portfolio/blob/main/README.md), [4-page portfolio PDF (v3)](https://github.com/1ouxilisi/triton-operator-portfolio/blob/main/docs/张鸿鑫_算子作品集_Triton_7算子_GPU实测_2026-12.pdf), [gpu_bench.json](https://github.com/1ouxilisi/triton-operator-portfolio/blob/main/results/gpu_bench.json), [correctness.json](https://github.com/1ouxilisi/triton-operator-portfolio/blob/main/results/correctness.json). Every number is reproducible from the repo.
- **Boundary:** self-initiated project, no enterprise GPU-kernel employment claimed; CPU reference results are also included from a 4-vCPU VM.

## Featured: Digital IC Backend Portfolio (OpenROAD / ORFS)

- **[digital-backend-portfolio](https://github.com/1ouxilisi/digital-backend-portfolio)** — reproducible sky130hd block-level RTL→GDS work: original `stream_mac` RTL, two RTL versions, Icarus regression **2,007 checks / 0 errors**, **7 OpenROAD/ORFS runs** (utilization sweep, clock sweep, 6 ns timing ECO), full GDS/DEF/SPEF/netlist artifacts, raw logs, per-run evidence, CSV/JSON QoR, figures, scripts, and a 9-page Chinese report.
- **Selected results:** baseline 20 ns worst setup slack **+12.91 ns**, **0 DRC / 0 antenna / 0 hold**, Kepler LEC PASS; 8 ns worst slack **+0.91 ns**; 6 ns ECO improves worst slack **−0.08 ns → +0.07 ns**, 0 setup violations, logic area **+7.2%**, latency **2→3 cycles**, II=1.
- **Boundary stated in repo:** open-source sky130hd / ORFS only — not commercial tapeout, not a 3-year full-time replacement; the ECO is RTL-level pipeline retiming, not post-route metal-only ECO. [Full Chinese report (PDF)](https://github.com/1ouxilisi/digital-backend-portfolio/blob/main/reports/Portfolio_Report_zh.pdf)

## Featured projects (AI application engineering)

- **spruce-rag-qa** — document Q&A with hybrid retrieval, citations and pre-LLM refusal: 60-question eval Recall@5 46/46 = 100%, MRR@5 0.989 (BM25-only 0.973, dense-only 0.964); real-LLM eval 25/25 answerable + 5/5 refusals; 13 tests passed · [case study](https://github.com/1ouxilisi/spruce-rag-qa/blob/main/CASE_STUDY.md)
- **taskpilot-langgraph-agent** — LangGraph agent with approval gate and SQLite checkpoints: 30-task eval 30/30; no gate → 6/6 unapproved writes, gate + reject → 0/6 writes; API token + per-thread resume token; 20 tests passed · [case study](https://github.com/1ouxilisi/taskpilot-langgraph-agent/blob/main/CASE_STUDY.md)
- **leadflow-ai-automation** — inbound email → validated lead → CRM with confidence routing, idempotency and dead-letter replay: 30-email eval 30/30; router ablation keyword 83% vs shipped 100%; 22 tests passed · [case study](https://github.com/1ouxilisi/leadflow-ai-automation/blob/main/CASE_STUDY.md)
- **framepilot-vision-agent** — image chat + MP4 frame-stream agent: OpenCV sampling + Qwen3-VL observations stored on a SQLite timeline; real VLM eval 5/5 image QA, 4/4 stream QA; OCR baseline 8/10; 12 tests passed · [English README](https://github.com/1ouxilisi/framepilot-vision-agent/blob/main/README.en.md) · [case study](https://github.com/1ouxilisi/framepilot-vision-agent/blob/main/CASE_STUDY.md)

## Other engineering work

- **[llm-security-bench](https://github.com/1ouxilisi/llm-security-bench)** — 60 OWASP LLM Top 10 (2025) security evaluation cases with a zero-dependency harness and before/after reports.
- **[ai-security-agent-platform](https://github.com/1ouxilisi/ai-security-agent-platform)** — AI full-stack security testing platform: web pentest, mobile, cloud, blockchain and LLM security; FastAPI + AI agent + real toolchain.
- **[sha256-openlane-tapeout](https://github.com/1ouxilisi/sha256-openlane-tapeout)** — SHA-256 accelerator on SkyWater sky130A via OpenLane 1.1.1: RTL→GDS, 218 DRC rule classes at 0 with positive controls, GDS XOR and LVS evidence; boundaries stated explicitly.
- **[web-fps-demo](https://github.com/1ouxilisi/web-fps-demo)** — NEON RANGE browser 3D FPS range: Three.js + WebGL + Web Audio; scenes, weapons, enemies, effects and sound generated in code.
- **[plc-robot-cell](https://github.com/1ouxilisi/plc-robot-cell)** — PLC × SCARA flexible sorting cell simulation: soft PLC + robot motion control + cycle/OEE acceptance + Industry 4.0 data layer (Python stdlib, 10 ms scan cycle).
- **[app-privacy-checker](https://github.com/1ouxilisi/app-privacy-checker)** — Android APK / iOS IPA privacy static checker: 119 rules, 7 report formats, 973 tests, evidence pointers for every finding.
- **[citygrid](https://github.com/1ouxilisi/citygrid)** — parametric urban grid planning: IEC 60909 short-circuit, 20 code clauses, 333 tests, four deliverables with clause-level traceability.
- **[livestream-compliance-guard](https://github.com/1ouxilisi/livestream-compliance-guard)** — deterministic e-commerce copy compliance engine: 24 rules / 314 terms, MCP + REST, 274 tests.
- **[local-llm-case-studies](https://github.com/1ouxilisi/local-llm-case-studies)** — two reproducible local-LLM case studies on real public data: CLUENER2020 entity extraction with QLoRA (Qwen2.5-1.5B, base F1 0.079 → LoRA F1 0.660, 120 items, bootstrap 95% CI [0.596, 0.718]) and DuReader-robust grounded QA with citations and refusal, plus a FastAPI demo service and a cost note.
- **[rag-demo-api](https://github.com/1ouxilisi/rag-demo-api)** — deployable multi-instance RAG kernel (FastAPI, pure Python, no weights in repo): BM25 + bge-m3 hybrid retrieval, two-stage refusal gate, citation support check, three answer tiers (generative / extractive / refuse), 32 unit tests + CI retrieval gate on 240 questions.
- **[claude-code-read-lab](https://github.com/1ouxilisi/claude-code-read-lab)** — local prompt-injection lab for Claude Code: three injection carriers, local collector, fake canary file and report skeleton; run logs only, no real secrets.
- **[demo-portfolio](https://github.com/1ouxilisi/demo-portfolio)** — three zero-dependency, double-click-to-run AI demo products (cited RAG, approval-gated agent, explainable inbox triage); no API key required.

## What I take on

- **AI 算子 / 推理内核实现与基准**：Triton kernel 实现、数值对齐、真 GPU 性能分析与调优。
- **评测集 / 题集构建**：真实场景出题、参考答案、评分维度（Rubric / GSB 分层）、对抗样本与回归基线。
- **红队与边界测试**：拒答失败坏例单独成组，做正负对照，不只报通过率。
- **Agent / MCP 链路复现与定位**：工具调用链逐步重放，错误定位到工具与参数。
- **RAG 交付**：入库切分、引用溯源、拒答阈值、验收用例、使用说明五件套。
- **数字后端流程自动化 / 证据链整理**：开源 EDA 流程复现、QoR 汇总、回归脚本、报告与证据索引。

## Stack and boundaries

**会**：Python / Triton / CUDA 基准 / PyTorch、FastAPI、规则与词表工程、评测体系、RAG、Agent / MCP、QLoRA 微调、Docker / Linux / CI、Node.js / MySQL。  
**不做**：模型训练与算法研究（微调可做，训练不做）；不承诺“过审 / 合规 / 准确率 100%”，只交付风险提示、改写建议与可复核的分项结论。

## 怎么核实

上面每个数字都能指到仓库里的文件、日志或 verification JSON；结论有口径的地方，我把口径写在结论旁边，**包括对我自己不利的那些**（例如 Triton RMSNorm 8192×4096 只有 0.86×）。发现对不上的地方，直接开 issue，我会改。

联系方式：GitHub Issues 优先，或 1401360873@qq.com

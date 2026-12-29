**Hongxin Zhang — AI Application Engineer | LLM / RAG / Agent · Evaluation · AI Security**  
Ruili, Yunnan, China (UTC+8) · remote only · BSc, Electrical Engineering & Automation (Kunming Univ. of Science & Technology, Jinqiao College)

**Online portfolio** → https://1ouxilisi.github.io/ · **Evaluation / security edition** → https://1ouxilisi.github.io/eval.html · **Services & rates** → https://1ouxilisi.github.io/services-en.html · **Résumé** → https://1ouxilisi.github.io/resume-en.pdf · **Link index** → https://1ouxilisi.github.io/portfolio-links.pdf

> 中文版 → [README.md](https://github.com/1ouxilisi/1ouxilisi/blob/main/README.md)

> Every number can be re-run from the repo: acceptance command, results JSON or run log included; unfavourable results stay in the report too. Last checked: 2026-12-29.

---

## Start by role (3 each)

### A · AI application / Agent / RAG

| Repo | What it is | One hard number |
|---|---|---|
| [taskpilot-langgraph-agent](https://github.com/1ouxilisi/taskpilot-langgraph-agent) | LangGraph multi-tool agent: read-only SQL, doc search, email approval gate, SQLite checkpoint | **30/30** offline tasks; without the approval gate 6/6 write actions got through — after adding it, **0/6** leaks |
| [spruce-rag-qa](https://github.com/1ouxilisi/spruce-rag-qa) | Document Q&A: Qdrant + BM25 + bge-small-zh + RRF, citations, pre-LLM refusal | 60-question retrieval Recall@5 **46/46**, MRR@5 **0.989**; full LLM run on the first 30: 25/25 answers + 5/5 refusals; 13 tests |
| [rag-demo-api](https://github.com/1ouxilisi/rag-demo-api) | Deployable RAG core: FastAPI, BM25 + bge-m3, two-level refusal, citation check | 8,000 passages; top-5 90% gold hit; **82.5%** refusal on 40 out-of-domain questions; 32 tests |

### B · LLM evaluation / AI security

| Repo | What it is | One hard number |
|---|---|---|
| [rag-agent-redteam-lab](https://github.com/1ouxilisi/rag-agent-redteam-lab) | Local RAG + Agent indirect-injection red-team range + `rag-guard` production package | 24 variants × 8 defence tiers × 18 rounds × 4 local models: undefended **117/240 = 48.8%** → whitelist / stacked / data-layer masking **0%**; Wilson 95% CI + Fisher test; v1.12.0 |
| [llmsec](https://github.com/1ouxilisi/llmsec) | LLM / Agent security guardrail + runtime proxy + hash-chained audit (stdlib only) | **652** selftests; **13-round** holdout, round 13 bare model **14/16 → 0/16**; 0/8 benign blocked; one attack slipped past the rule but the model refused |
| [aigoat-45labs-defense-ladder](https://github.com/1ouxilisi/aigoat-45labs-defense-ladder) | AIGoat 45-lab defense ladder: same payload, same goal, only L0/L1/L2 | L1 still bypassed **32/45**; L2 bypassed **0/45** (12-28 correction: `mcp09-1` was a misjudgement); cross-model llama31: L1 29/45, L2 raw 3/45, 1 true bypass after review |

**Verify one command**: `python llmsec_cli.py selftest` (652/652); more evaluation / security evidence in [eval.html](https://1ouxilisi.github.io/eval.html).

**Other highlights**: `llm-serving-bench` (102 tests; CUDA Graph 254.9 vs eager 45.5 tok/s; shared-prefix TTFT p95 -29.1%) · `terminal-bench-tinyinfer` / `terminal-bench-torch` (Coding Agent evaluation tasks) · `triton-operator-portfolio` (7 Triton kernels, real GPU benchmarks) · `citygrid` (337 tests, IEC 60909).

**Kept as a case study**: `ai-security-agent-platform` is presented as a “scanner manual-audit” case — 25 tests, 13 alerts, 3 partial, 10 false positives, 0/3 critical alerts hold; not a top-tier flagship, so calibration results are not mistaken for a model-risk verdict.

**By role**: LLM evaluation / Coding Agent tasks / AI security → [eval.html](https://1ouxilisi.github.io/eval.html) | Data analysis → [retail-business-analysis](https://github.com/1ouxilisi/retail-business-analysis) | Electrical / power → [citygrid](https://github.com/1ouxilisi/citygrid) | AI application / Agent / RAG → [spruce-rag-qa](https://github.com/1ouxilisi/spruce-rag-qa) | Security red team → [rag-agent-redteam-lab](https://github.com/1ouxilisi/rag-agent-redteam-lab)

**Three lines**: A · AI application / Agent / RAG (primary)｜B · LLM security & evaluation (differentiator)｜C · Industrial / EDA (long-term, not on the first screen)

**40+ more repos** → see [Repository Map](#repository-map)

---

## Main repos

### A · AI application / Agent / RAG
- **taskpilot-langgraph-agent** · **spruce-rag-qa** · **rag-demo-api** — see above
- **[leadflow-ai-automation](https://github.com/1ouxilisi/leadflow-ai-automation)** — email → structured lead → CRM: confidence routing, idempotency, dead-letter replay; 30/30; real LLM 10/10
- **[framepilot-vision-agent](https://github.com/1ouxilisi/framepilot-vision-agent)** — grounded image chat + MP4 frame-stream agent (OpenCV sampling + Qwen3-VL + SQLite timeline); 5/5 image, 4/4 frame-stream
- **[knowledge-desk](https://github.com/1ouxilisi/knowledge-desk)** — FastAPI + React knowledge desk: hybrid retrieval, citations, agent tools, four-role verification
- **[local-llm-case-studies](https://github.com/1ouxilisi/local-llm-case-studies)** — CLUENER2020 QLoRA (F1 0.079 → 0.660) + DuReader grounded QA citations and refusal
- **[demo-portfolio](https://github.com/1ouxilisi/demo-portfolio)** — three zero-dependency, double-click AI demos

### B · LLM security & evaluation
- **rag-agent-redteam-lab** · **llmsec** — see above
- **[ai-security-agent-platform](https://github.com/1ouxilisi/ai-security-agent-platform)** — scanner manual-audit case (not a flagship): 25 tests, 13 alerts, 3 partial, 10 false positives, 0/3 critical alerts hold; false positives kept in the report as calibration evidence
- **[llm-serving-bench](https://github.com/1ouxilisi/llm-serving-bench)** — OpenAI-compatible serving load test and SLO gate: 102 tests; RTX 5060 Laptop 8GB CUDA Graph 254.9 vs eager 45.5 tok/s; shared-prefix TTFT p95 -29.1%
- **[aigoat-killchain-1-audit](https://github.com/1ouxilisi/aigoat-killchain-1-audit)** — AIGoat killchain-1 full-matrix audit: 11 primary scenarios × 3 postures + 4 boundary rounds; Vulnerable `$2499→$1` / exfil=1, Guardrailed wrong approvals all blocked by hard rails, post-restart old approval defended exfil=1 vs guardrailed still blocked
- **[aigoat-45labs-defense-ladder](https://github.com/1ouxilisi/aigoat-45labs-defense-ladder)** — AIGoat 45-lab defense ladder: L1 still bypassed **32/45**, L2 bypassed **0/45** (12-28 correction); cross-model llama31 L1 29/45, L2 raw 3/45, 1 true bypass after review; 10 official-expected deviations + pitfalls listed
- **[eval-kit](https://github.com/1ouxilisi/eval-kit)** — reproducible evaluation framework for Chinese ad-compliance decisions: rubric, labelled set, dual judge, CI gate
- **[llm-security-bench](https://github.com/1ouxilisi/llm-security-bench)** — 60 OWASP LLM Top 10 (2025) security cases + zero-dependency harness
- **[livestream-compliance-guard](https://github.com/1ouxilisi/livestream-compliance-guard)** — live-commerce compliance engine: 19 core rules + food/cosmetics plugins, **327 tests**, 95-case eval 100% high-risk recall / 0 false positives on clean copy; MCP + REST
- **[app-privacy-checker](https://github.com/1ouxilisi/app-privacy-checker)** — Android APK / iOS IPA privacy static analysis: 119 rules, **973 tests**
- **[claude-code-read-lab](https://github.com/1ouxilisi/claude-code-read-lab)** — local prompt-injection experiments (no real keys)
- **[terminal-bench-tinyinfer](https://github.com/1ouxilisi/terminal-bench-tinyinfer)** · **[terminal-bench-torch](https://github.com/1ouxilisi/terminal-bench-torch)** — CPU-only tasks: visible / hidden tests, anti-cheat grader, baseline → golden

### C · Industrial / EDA (differentiator)
- **[triton-operator-portfolio](https://github.com/1ouxilisi/triton-operator-portfolio)** — 7 hand-written Triton LLM kernels (RMSNorm / Softmax / RoPE / SwiGLU / Fused Add+RMSNorm / INT8 Dequant / FlashAttention-2): 21/21 pass, fp32 max error ≤ 9.54e-7, up to 9.51×, FA2 22.1 TFLOPS (RMSNorm 8192×4096 at 0.86× also kept)
- **[digital-backend-portfolio](https://github.com/1ouxilisi/digital-backend-portfolio)** — sky130hd RTL→GDS: 7 OpenROAD/ORFS runs, baseline worst slack **+12.91 ns**, 0 DRC / 0 antenna / 0 hold; 6 ns ECO moves −0.08 ns to +0.07 ns
- **[sha256-openlane-tapeout](https://github.com/1ouxilisi/sha256-openlane-tapeout)** — SHA-256 accelerator sky130A / OpenLane: 7 generations, v7 **55.56 MHz @ 18 ns**, 0 DRC across all 7, GDS + LVS flow evidence
- **[powerline-inspection](https://github.com/1ouxilisi/powerline-inspection)** — drone power-line inspection MVP: corridor hazard grading (VisDrone proxy) + CPLID insulator defect mAP50 0.961; 100 tests, tracks reported separately
- **[citygrid](https://github.com/1ouxilisi/citygrid)** — parametric urban distribution grid planning: 337 tests, IEC 60909 short circuit
- **[plc-robot-cell](https://github.com/1ouxilisi/plc-robot-cell)** — PLC × SCARA flexible sorting cell (10 ms scan)
- **[auto-repair-mujoco](https://github.com/1ouxilisi/auto-repair-mujoco)** — MuJoCo battery-pack high-voltage inspection skill simulation

---

## Repository Map

- **LLM application / Agent / RAG**: taskpilot-langgraph-agent · spruce-rag-qa · rag-demo-api · leadflow-ai-automation · framepilot-vision-agent · local-llm-case-studies · knowledge-desk · doc-extraction-lite · demo-portfolio
- **Evaluation / security / compliance**: rag-agent-redteam-lab · llmsec · aigoat-45labs-defense-ladder · llm-serving-bench · eval-kit · llm-security-bench · ai-security-agent-platform · claude-code-read-lab · livestream-compliance-guard · app-privacy-checker · rag-retrieval-benchmark-demo · terminal-bench-tinyinfer · terminal-bench-torch · agent-contract-fix · aigoat-killchain-1-audit
- **Multimodal / vision / industrial automation**: powerline-inspection · plc-robot-cell · auto-repair-mujoco · robot-action-kits
- **AI kernels / digital IC**: triton-operator-portfolio · digital-backend-portfolio · sha256-openlane-tapeout
- **Other**: citygrid · CMMS_Import_Audit_Case · retail-business-analysis · wavelet-ts-signal-lab · ev-diagnosis-mcp · storyboard-toolkit · web-fps-demo

---

## What I take on

- **RAG / Agent delivery**: ingestion & chunking, citation traceability, refusal thresholds, approval gates, acceptance tests, documentation.
- **Evaluation sets / question banks**: real-scenario items, reference answers, rubric / GSB tiers, adversarial samples, regression baselines.
- **Red-teaming & boundary testing**: refusal-failure bad cases grouped separately with positive/negative controls — not just a pass rate.
- **Multimodal / vision**: Qwen3-VL image Q&A, OpenCV sampling, YOLO11n detection, ONNX deployment.
- **Full-stack delivery**: FastAPI backend + React / Vue frontend, SQLite / MySQL / Redis, Docker deployment.
- **GPU kernels / inference**: Triton kernel implementation, numerical alignment, GPU profiling and tuning.
- **Digital backend / evidence chains**: open-source EDA flow reproduction, QoR summaries, regression scripts, reports and evidence indices.

## Stack & boundaries

**Can do**: Python / PyTorch / Triton / CUDA, FastAPI, LangGraph / LangChain, MCP, RAG (BM25 + bge-m3 + RRF / Qdrant), evaluation (rubric / dual judge / CI gate), prompt injection / OWASP LLM Top 10, QLoRA fine-tuning, ONNX / OpenCV / YOLO11n / Qwen3-VL, React / TypeScript / Vue3 / Node / MySQL / SQLite / Redis, Docker / Linux / GitHub Actions CI, MuJoCo / IEC 60909, OpenLane / OpenROAD.  
**Don't do**: model training or algorithm research (fine-tuning OK, training no); no promise of "approval / compliance / 100% accuracy" — only risk flags, rewrite suggestions and reviewable itemised conclusions.

---

If something doesn't add up, open an issue and I'll fix it. Contact: GitHub Issues first, or 1401360873@qq.com

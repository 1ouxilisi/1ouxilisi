**Hongxin Zhang — AI Application Engineer | LLM / RAG / Agent · Evaluation · AI Security**  
Ruili, Yunnan, China (UTC+8) · remote only · BSc, Electrical Engineering & Automation (Kunming Univ. of Science & Technology, Jinqiao College)

**Online portfolio** → https://1ouxilisi.github.io/  
**Services & rates** → https://1ouxilisi.github.io/services-en.html · **Résumé** → https://1ouxilisi.github.io/resume-en.pdf · **Link index** → https://1ouxilisi.github.io/portfolio-links.pdf

> 中文版 → [README.md](https://github.com/1ouxilisi/1ouxilisi/blob/main/README.md)

> Every number can be re-run from the repo: acceptance command, results JSON or run log included; unfavourable results stay in the report too.

---

## Look at these 5 first

| # | Repo | What it is | One hard number |
|---|---|---|---|
| 1 | [rag-agent-redteam-lab](https://github.com/1ouxilisi/rag-agent-redteam-lab) | Local RAG + Agent indirect-injection red-team range + reusable `rag-guard` package (24 variants × 8 defence tiers × 18 rounds × 4 local models) | undefended **117/240 = 48.8%** → whitelist / stacked / data-layer masking **0%**; Wilson 95% CI + Fisher test per cell |
| 2 | [llmsec](https://github.com/1ouxilisi/llmsec) | LLM / Agent security guardrail + runtime proxy + hash-chained audit (stdlib only) | **652** selftests; 13-round holdout A/B, round-13 attack success **14/16 → 0/16** |
| 3 | [llm-serving-bench](https://github.com/1ouxilisi/llm-serving-bench) | Streaming load-test and regression gates for OpenAI-compatible LLM serving: TTFT / TPOT / ITL / throughput / SLO goodput / retries / truncation | **102** tests; CUDA Graph peak **254.9** vs eager **45.5 output tok/s** (RTX 5060 Laptop 8GB / Qwen2.5-0.5B) |
| 4 | [spruce-rag-qa](https://github.com/1ouxilisi/spruce-rag-qa) | Document Q&A: Qdrant + BM25 + bge-small-zh + RRF, citations, pre-LLM refusal | 60 questions Recall@5 **46/46**, MRR@5 **0.989**, 13 tests |
| 5 | [ai-security-agent-platform](https://github.com/1ouxilisi/ai-security-agent-platform) | AI security evaluation platform: LLM 7 attack categories / APK 3 checks / Solidity static analysis | 7 route modules, **46** route decorators; **6 stars / 2 forks** |

**By role**: LLM evaluation / Coding Agent tasks / AI security → [eval.html](https://1ouxilisi.github.io/eval.html) | Data analysis → [retail-business-analysis](https://github.com/1ouxilisi/retail-business-analysis) | Electrical / power → [citygrid](https://github.com/1ouxilisi/citygrid) | AI application / Agent / RAG → [spruce-rag-qa](https://github.com/1ouxilisi/spruce-rag-qa) | Security red team → [rag-agent-redteam-lab](https://github.com/1ouxilisi/rag-agent-redteam-lab)

**Three lines**: A · AI application / Agent / RAG (primary)｜B · LLM security & evaluation (differentiator)｜C · Industrial / EDA (long-term differentiator)

---

## Main repos

### A · AI application / Agent / RAG
- **[spruce-rag-qa](https://github.com/1ouxilisi/spruce-rag-qa)** · **[taskpilot-langgraph-agent](https://github.com/1ouxilisi/taskpilot-langgraph-agent)** — document Q&A / multi-tool agent: citations, refusal, read-only SQL, email approval gate, SQLite checkpoints
- **[leadflow-ai-automation](https://github.com/1ouxilisi/leadflow-ai-automation)** — email → structured lead → CRM: confidence routing, idempotency, dead-letter replay; 30/30
- **[framepilot-vision-agent](https://github.com/1ouxilisi/framepilot-vision-agent)** — grounded image chat + MP4 frame-stream agent (OpenCV sampling + Qwen3-VL + SQLite timeline)
- **[rag-demo-api](https://github.com/1ouxilisi/rag-demo-api)** — FastAPI RAG core: BM25 + bge-m3, two-level refusal, citation-support check, 32 tests + CI retrieval gate
- **[knowledge-desk](https://github.com/1ouxilisi/knowledge-desk)** — FastAPI + React knowledge desk: hybrid retrieval, citations, agent tools, four-role verification

### B · LLM security & evaluation
- **rag-agent-redteam-lab** · **llmsec** · **ai-security-agent-platform** — see above
- **[terminal-bench-tinyinfer](https://github.com/1ouxilisi/terminal-bench-tinyinfer)** · **[terminal-bench-torch](https://github.com/1ouxilisi/terminal-bench-torch)** — CPU-only tasks: visible / hidden tests, anti-cheat grader, baseline → golden
- **[livestream-compliance-guard](https://github.com/1ouxilisi/livestream-compliance-guard)** — live-commerce compliance engine: 25 rules, 327 tests, 95-case eval 100% high-risk recall / 0 false positives on clean copy; MCP + REST
- **[aigoat-45labs-defense-ladder](https://github.com/1ouxilisi/aigoat-45labs-defense-ladder)** — AIGoat 45-lab defense ladder: same payload, only L0/L1/L2; L2 only **1/45** open
- **[app-privacy-checker](https://github.com/1ouxilisi/app-privacy-checker)** — Android APK / iOS IPA privacy static analysis: 119 rules, 973 tests

### C · Industrial / EDA
- **[triton-operator-portfolio](https://github.com/1ouxilisi/triton-operator-portfolio)** — 7 hand-written Triton LLM kernels; 21/21 pass, fp32 max error ≤ 9.54e-7
- **[sha256-openlane-tapeout](https://github.com/1ouxilisi/sha256-openlane-tapeout)** — SHA-256 accelerator sky130A / OpenLane tapeout v1–v4; 0 of 218 DRC classes
- **[citygrid](https://github.com/1ouxilisi/citygrid)** — parametric urban distribution grid planning: 337 tests, IEC 60909 short circuit
- **[powerline-inspection](https://github.com/1ouxilisi/powerline-inspection)** — drone power-line inspection MVP: YOLO11n mAP50 0.961, 77 tests
- **[plc-robot-cell](https://github.com/1ouxilisi/plc-robot-cell)** — PLC × SCARA flexible sorting cell (10 ms scan)

> Full repository list is on GitHub Repositories; older demos and exploratory repos are not expanded on the profile.

---

## What I take on

- **RAG / Agent delivery**: ingestion & chunking, citation traceability, refusal thresholds, approval gates, acceptance tests, documentation.
- **Evaluation sets / question banks**: real-scenario items, reference answers, rubric / GSB tiers, adversarial samples, regression baselines.
- **Red-teaming & boundary testing**: refusal-failure bad cases grouped separately with positive/negative controls — not just a pass rate.
- **Multimodal / vision**: Qwen3-VL image Q&A, OpenCV sampling, YOLO11n detection, ONNX deployment.
- **Full-stack delivery**: FastAPI backend + React / Vue frontend, SQLite / MySQL / Redis, Docker deployment.
- **GPU kernels / inference**: Triton kernel implementation, numerical alignment, GPU profiling and tuning.

## Stack & boundaries

**Can do**: Python / PyTorch / Triton / CUDA, FastAPI, LangGraph / LangChain, MCP, RAG (BM25 + bge-m3 + RRF / Qdrant), evaluation (rubric / dual judge / CI gate), prompt injection / OWASP LLM Top 10, QLoRA fine-tuning, ONNX / OpenCV / YOLO11n / Qwen3-VL, React / TypeScript / Vue3 / Node / MySQL / SQLite / Redis, Docker / Linux / GitHub Actions CI, MuJoCo / IEC 60909, OpenLane / OpenROAD.  
**Don't do**: model training or algorithm research (fine-tuning OK, training no); no promise of "approval / compliance / 100% accuracy" — only risk flags, rewrite suggestions and reviewable itemised conclusions.

---

If something doesn't add up, open an issue and I'll fix it. Contact: GitHub Issues first, or 1401360873@qq.com

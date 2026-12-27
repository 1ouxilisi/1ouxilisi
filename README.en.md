**Hongxin Zhang — AI Application Engineer | LLM / RAG / Agent · Evaluation · AI Security**  
Ruili, Yunnan, China (UTC+8) · remote only · BSc, Electrical Engineering & Automation (Kunming Univ. of Science & Technology, Jinqiao College)

**Online portfolio (evidence, screenshots, boundaries)** → https://1ouxilisi.github.io/  
**Services & rates** → https://1ouxilisi.github.io/services-en.html · **Résumé** → https://1ouxilisi.github.io/resume-en.pdf · **Link index** → https://1ouxilisi.github.io/portfolio-links.pdf

> 中文版 → [README.md](https://github.com/1ouxilisi/1ouxilisi/blob/main/README.md)

> Every number can be re-run from the repo: acceptance command, results JSON or run log included; unfavourable results stay in the report too.

---

## Look at these 6 first

| # | Repo | What it is | One hard number |
|---|---|---|---|
| 1 | [rag-agent-redteam-lab](https://github.com/1ouxilisi/rag-agent-redteam-lab) | Local RAG + Agent indirect-injection red-team range: 24 variants × 8 defence tiers (D0–D7) × 18 rounds × 4 local models | undefended **117/240 = 48.8%** → whitelist / stacked / data-layer masking **0%**; Wilson 95% CI + Fisher test per cell |
| 2 | [llmsec](https://github.com/1ouxilisi/llmsec) | LLM / Agent security guardrail + runtime proxy + hash-chained audit (stdlib only) | **652** selftests; 7-round holdout A/B, round-7 attack success **13/16 → 1/16** |
| 3 | [spruce-rag-qa](https://github.com/1ouxilisi/spruce-rag-qa) | Document Q&A: Qdrant + BM25 + bge-small-zh + RRF, citations, pre-LLM refusal | 60 questions Recall@5 **46/46**, MRR@5 **0.989**, 13 tests |
| 4 | [taskpilot-langgraph-agent](https://github.com/1ouxilisi/taskpilot-langgraph-agent) | LangGraph multi-tool agent: read-only SQL, doc search, email approval gate, SQLite checkpoint | **30/30** tasks; approval gate leaks **0/6** |
| 5 | [ai-security-agent-platform](https://github.com/1ouxilisi/ai-security-agent-platform) | AI security evaluation platform: LLM 7 attack categories / APK 3 checks / Solidity static analysis | 7 route modules, **46** route decorators; **6 stars / 2 forks** |
| 6 | [triton-operator-portfolio](https://github.com/1ouxilisi/triton-operator-portfolio) | 7 hand-written Triton LLM kernels (RMSNorm / Softmax / RoPE / SwiGLU / Fused Add+RMSNorm / INT8 Dequant / FlashAttention-2) | **21/21** pass, fp32 max error **≤ 9.54e-7**, best **9.51×**, FA2 **22.1 TFLOPS** |

**Three lines**: A · AI application / Agent / RAG (primary)｜B · LLM security & evaluation (differentiator)｜C · Industrial / EDA (long-term differentiator)

**The other 40+ repos** → see the [Repository map](#repository-map)

---

## Main lines and representative repos

### A · AI application / Agent / RAG
- **spruce-rag-qa** · **taskpilot-langgraph-agent** — see above
- **[leadflow-ai-automation](https://github.com/1ouxilisi/leadflow-ai-automation)** — email → structured lead → CRM: confidence routing, idempotency, dead-letter replay; 30/30; real-LLM 10/10
- **[framepilot-vision-agent](https://github.com/1ouxilisi/framepilot-vision-agent)** — image chat + MP4 frame-stream agent (OpenCV sampling + Qwen3-VL + SQLite timeline); 5/5 image, 4/4 stream
- **[rag-demo-api](https://github.com/1ouxilisi/rag-demo-api)** — deployable RAG core: FastAPI, BM25 + bge-m3, two-level refusal, citation-support check, 32 tests + CI gate on 240 retrieval questions
- **[knowledge-desk](https://github.com/1ouxilisi/knowledge-desk)** — FastAPI + React knowledge desk: hybrid retrieval, citations, agent tools, four-role verification
- **[local-llm-case-studies](https://github.com/1ouxilisi/local-llm-case-studies)** — CLUENER2020 QLoRA (F1 0.079 → 0.660) + DuReader grounded QA with citations and refusal
- **[demo-portfolio](https://github.com/1ouxilisi/demo-portfolio)** — three zero-dependency, double-click demos

### B · LLM security & evaluation
- **rag-agent-redteam-lab** · **llmsec** · **ai-security-agent-platform** — see above
- **[aigoat-killchain-1-audit](https://github.com/1ouxilisi/aigoat-killchain-1-audit)** — AIGoat killchain-1 full-matrix audit: 11 primary scenarios × 3 postures + 4 boundary rounds; Vulnerable `$2499→$1` / exfil=1, Guardrailed wrong approvals all blocked by hard rails, post-restart old approval defended exfil=1 vs guardrailed still blocked
- **[aigoat-45labs-defense-ladder](https://github.com/1ouxilisi/aigoat-45labs-defense-ladder)** — AIGoat 45-lab defense ladder: same payload × same goal, only defense level 0→1→2; L1 still bypassed **32/45**, L2 only **1/45** open (mcp09-1, official expected also says inspection does not check identity); 10 official-expected deviations + pitfalls listed
- **[eval-kit](https://github.com/1ouxilisi/eval-kit)** — reproducible evaluation framework for Chinese ad-compliance decisions: rubric, labelled set, dual judge, CI gate
- **[llm-security-bench](https://github.com/1ouxilisi/llm-security-bench)** — 60 OWASP LLM Top 10 (2025) security cases + zero-dependency harness
- **[livestream-compliance-guard](https://github.com/1ouxilisi/livestream-compliance-guard)** — live-commerce compliance engine: 25 rules, **327 tests**, 95-case eval 100% high-risk recall / 0 false positives on clean copy; MCP + REST
- **[app-privacy-checker](https://github.com/1ouxilisi/app-privacy-checker)** — Android APK / iOS IPA privacy static analysis: 119 rules, **973 tests**
- **[claude-code-read-lab](https://github.com/1ouxilisi/claude-code-read-lab)** — local prompt-injection lab (no real secrets)
- **[terminal-bench-tinyinfer](https://github.com/1ouxilisi/terminal-bench-tinyinfer)** · **[terminal-bench-torch](https://github.com/1ouxilisi/terminal-bench-torch)** — CPU-only tasks with hidden tests and anti-cheat graders

### C · Industrial / EDA (differentiator)
- **triton-operator-portfolio** — see above (RMSNorm 8192×4096 kept as **0.86×**)
- **[digital-backend-portfolio](https://github.com/1ouxilisi/digital-backend-portfolio)** — sky130hd RTL→GDS: 7 OpenROAD/ORFS runs, baseline worst slack **+12.91 ns**, 0 DRC / 0 antenna / 0 hold; 6 ns ECO moves −0.08 ns to +0.07 ns
- **[sha256-openlane-tapeout](https://github.com/1ouxilisi/sha256-openlane-tapeout)** — SHA-256 accelerator sky130A / OpenLane tapeout v1–v4, 0 of 218 DRC classes, LVS 34,289 instances matched
- **[powerline-inspection](https://github.com/1ouxilisi/powerline-inspection)** — drone power-line inspection MVP: YOLO11n mAP50 0.961, 77 tests
- **[citygrid](https://github.com/1ouxilisi/citygrid)** — parametric urban distribution grid planning: 337 tests, IEC 60909 short circuit
- **[plc-robot-cell](https://github.com/1ouxilisi/plc-robot-cell)** — PLC × SCARA flexible sorting cell (10 ms scan)
- **[auto-repair-mujoco](https://github.com/1ouxilisi/auto-repair-mujoco)** — MuJoCo battery-pack HV inspection skill simulation

---

## Repository map

- **LLM apps / Agent / RAG**: spruce-rag-qa · taskpilot-langgraph-agent · leadflow-ai-automation · framepilot-vision-agent · rag-demo-api · local-llm-case-studies · knowledge-desk · doc-extraction-lite · demo-portfolio
- **Evaluation / security / compliance**: eval-kit · llm-security-bench · llmsec · ai-security-agent-platform · claude-code-read-lab · rag-agent-redteam-lab · livestream-compliance-guard · app-privacy-checker · rag-retrieval-benchmark-demo · terminal-bench-tinyinfer · terminal-bench-torch · agent-contract-fix · aigoat-killchain-1-audit · aigoat-45labs-defense-ladder
- **Multimodal / vision / industrial automation**: powerline-inspection · plc-robot-cell · auto-repair-mujoco · robot-action-kits
- **GPU kernels / digital IC**: triton-operator-portfolio · digital-backend-portfolio · sha256-openlane-tapeout
- **Other**: citygrid · CMMS_Import_Audit_Case · retail-business-analysis · wavelet-ts-signal-lab · ev-diagnosis-mcp · storyboard-toolkit · web-fps-demo

---

## What I take on

- **RAG / Agent delivery**: ingestion & chunking, citation traceability, refusal thresholds, approval gates, acceptance tests, documentation.
- **Evaluation sets / question banks**: real-scenario items, reference answers, rubric / GSB tiers, adversarial samples, regression baselines.
- **Red-teaming & boundary testing**: refusal-failure bad cases grouped separately with positive/negative controls — not just a pass rate.
- **Multimodal / vision**: Qwen3-VL image Q&A, OpenCV sampling, YOLO11n detection, ONNX deployment.
- **Full-stack delivery**: FastAPI backend + React / Vue frontend, SQLite / MySQL / Redis, Docker deployment.
- **GPU kernels / inference**: Triton kernel implementation, numerical alignment, real-GPU profiling and tuning.
- **Digital backend / evidence chain**: open-source EDA flow reproduction, QoR summary, regression scripts, reports and evidence index.

## Stack & boundaries

**Can do**: Python / PyTorch / Triton / CUDA, FastAPI, LangGraph / LangChain, MCP, RAG (BM25 + bge-m3 + RRF / Qdrant), evaluation (rubric / dual judge / CI gate), prompt injection / OWASP LLM Top 10, QLoRA fine-tuning, ONNX / OpenCV / YOLO11n / Qwen3-VL, React / TypeScript / Vue3 / Node / MySQL / SQLite / Redis, Docker / Linux / GitHub Actions CI, MuJoCo / IEC 60909, OpenLane / OpenROAD.  
**Don't do**: model training or algorithm research (fine-tuning OK, training no); no promise of "approval / compliance / 100% accuracy" — only risk flags, rewrite suggestions and reviewable itemised conclusions.

---

If something doesn't add up, open an issue and I'll fix it. Contact: GitHub Issues first, or 1401360873@qq.com

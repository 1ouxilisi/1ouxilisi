**Hongxin Zhang — AI Application Engineer | LLM / RAG / Agent · Evaluation · AI Security**  
Ruili, Yunnan, China (UTC+8) · remote only  
BSc, Electrical Engineering & Automation (Kunming Univ. of Science & Technology, Jinqiao College)

**Online portfolio (evidence, screenshots, boundaries)** → https://1ouxilisi.github.io/  
**Services & rates** → https://1ouxilisi.github.io/services-en.html · **Résumé** → https://1ouxilisi.github.io/resume-en.pdf · **Link index** → https://1ouxilisi.github.io/portfolio-links.pdf

> 中文版 → [README.md](https://github.com/1ouxilisi/1ouxilisi/blob/main/README.md)

> Every number can be re-run from the repo: acceptance command, results JSON or run log included; unfavourable results stay in the report too.

---

## 30-second overview

| Area | Representative repo | Hard numbers |
|---|---|---|
| RAG Q&A | [spruce-rag-qa](https://github.com/1ouxilisi/spruce-rag-qa) | 60 questions: Recall@5 **46/46**, MRR@5 **0.989**, 13 tests |
| LangGraph agent | [taskpilot-langgraph-agent](https://github.com/1ouxilisi/taskpilot-langgraph-agent) | **30/30** tasks; approval gate leaks **0/6** |
| Evaluation | [eval-kit](https://github.com/1ouxilisi/eval-kit) · [llm-security-bench](https://github.com/1ouxilisi/llm-security-bench) | dual judge + CI gate; 60 OWASP LLM Top 10 (2025) cases |
| Security platform | [ai-security-agent-platform](https://github.com/1ouxilisi/ai-security-agent-platform) | 7 route modules, 46 route decorators; LLM 7 attack categories / APK 3 checks / Solidity static analysis; SkillGuard + AgentProof |
| Red-team range (RAG + Agent) | [rag-agent-redteam-lab](https://github.com/1ouxilisi/rag-agent-redteam-lab) · [project page](https://1ouxilisi.github.io/rag-agent-redteam-lab/) | 24 injection variants × 8 defence tiers (D0–D7) × 18 rounds; undefended full-chain 48.8% → 0% with whitelist / masking; v1.12.0 · 39 tests · fifteen-engine 120-cell parity · eval-gate workflow · results.json · OpenAPI · Docker · CI |
| Multimodal / vision | [framepilot-vision-agent](https://github.com/1ouxilisi/framepilot-vision-agent) · [powerline-inspection](https://github.com/1ouxilisi/powerline-inspection) | Qwen3-VL image 5/5, stream 4/4; YOLO11n mAP50 0.961 |
| GPU kernels (bonus) | [triton-operator-portfolio](https://github.com/1ouxilisi/triton-operator-portfolio) | 7 kernels, 21/21 pass, error ≤ 9.54e-7, FlashAttention-2 22.1 TFLOPS |

---

## Main lines after consolidation (2026-12-25)

- **Line A · AI application / Agent / RAG (primary, outward-facing)**: spruce-rag-qa · taskpilot-langgraph-agent · rag-demo-api · leadflow-ai-automation · framepilot-vision-agent
- **Line B · LLM security & evaluation (differentiator)**: rag-agent-redteam-lab · llm-security-bench · eval-kit · llmsec · app-privacy-checker · ai-security-agent-platform
- **Line C · Industrial / EDA backend (long-term differentiator)**: sha256-openlane-tapeout · digital-backend-portfolio · triton-operator-portfolio · citygrid · plc-robot-cell · powerline-inspection
- **Support (kept, no new output)**: multimodal, data & compliance
- **Archived**: 7 early repositories, frozen
- **Single goal right now**: ≥3 external issues and ≥20 external stars on one main-line repo (today: 0 external issues, 9 stars)

---

## Skill → Evidence

| Capability | What I use | Evidence repos |
|---|---|---|
| RAG retrieval | BM25 + bge-small-zh / bge-m3 + RRF hybrid search, Qdrant, two-level refusal, citation-support check | spruce-rag-qa, rag-demo-api, rag-retrieval-benchmark-demo |
| Agents | LangGraph multi-tool, human-in-the-loop approval gate, ReAct, tool calling, SQLite checkpoint resume | taskpilot-langgraph-agent, agent-contract-fix, leadflow-ai-automation |
| MCP | MCP server + REST dual interface, tool-schema design, zero-dependency local run | ev-diagnosis-mcp, livestream-compliance-guard, CMMS_Import_Audit_Case |
| LLM evaluation | rubrics, labelled sets, dual judge, CI gates, adversarial sets, Recall@K / MRR | eval-kit, llm-security-bench, rag-retrieval-benchmark-demo, terminal-bench-* |
| AI security | prompt injection / jailbreaks / indirect-injection red-team (24 variants × 8 defence tiers), OWASP LLM Top 10, APK/IPA static analysis (119 rules), AI security evaluation platform (46 routes / 7 modules) | rag-agent-redteam-lab, llm-security-bench, claude-code-read-lab, app-privacy-checker, ai-security-agent-platform |
| Fine-tuning / local inference | QLoRA (CLUENER F1 0.079 → 0.660), Ollama, ONNX, vLLM deployment | local-llm-case-studies, wavelet-ts-signal-lab |
| Multimodal / vision | Qwen3-VL, OpenCV frame sampling, YOLO11n, ONNX, OCR baseline | framepilot-vision-agent, powerline-inspection |
| Full-stack | FastAPI, React, Vue3, Node / Express, TypeScript, MySQL / SQLite / Redis, Streamlit, Gradio, Electron | knowledge-desk, rag-demo-api, demo-portfolio, CMMS_Import_Audit_Case |
| Engineering | pytest (327 / 337 / 973 tests), Docker, GitHub Actions CI, dbt / Dagster | livestream-compliance-guard, citygrid, app-privacy-checker, CMMS_Import_Audit_Case |
| GPU kernels / digital IC | Triton, CUDA, PyTorch, OpenLane / OpenROAD, Verilog, sky130 | triton-operator-portfolio, digital-backend-portfolio, sha256-openlane-tapeout |
| Simulation / industrial | MuJoCo, PLC × SCARA (10 ms scan), IEC 60909 short circuit, distribution grid planning | plc-robot-cell, auto-repair-mujoco, citygrid |

---

## Featured work

### 01 · AI application engineering (RAG / Agent / automation)
- **[spruce-rag-qa](https://github.com/1ouxilisi/spruce-rag-qa)** — document Q&A: Qdrant + BM25 + bge-small-zh + RRF hybrid retrieval, citations, pre-LLM refusal; 60 questions Recall@5 **46/46**, MRR@5 **0.989**; real-LLM 25/25 answered + 5/5 refused; 13 tests.
- **[taskpilot-langgraph-agent](https://github.com/1ouxilisi/taskpilot-langgraph-agent)** — LangGraph multi-tool agent: read-only SQL, doc search, email approval gate, SQLite checkpoint; 30/30 tasks; without gate 6/6 writes unapproved, with gate + reject 0/6; real-LLM 10/10.
- **[leadflow-ai-automation](https://github.com/1ouxilisi/leadflow-ai-automation)** — email → structured lead → CRM: confidence routing, idempotency, dead-letter replay; 30 emails 30/30; keyword baseline 83% vs shipped 100%; real-LLM 10/10.
- **[framepilot-vision-agent](https://github.com/1ouxilisi/framepilot-vision-agent)** — image chat + MP4 frame-stream agent: OpenCV sampling + Qwen3-VL + SQLite timeline; 5/5 image, 4/4 stream, OCR baseline 8/10; 12 tests; Dify / Coze templates included.
- **Deployable core**: [rag-demo-api](https://github.com/1ouxilisi/rag-demo-api) (FastAPI, BM25 + bge-m3, two-level refusal, citation-support check, 32 tests + CI gate on 240 retrieval questions) · [knowledge-desk](https://github.com/1ouxilisi/knowledge-desk) (FastAPI + React) · [demo-portfolio](https://github.com/1ouxilisi/demo-portfolio) (three zero-dependency double-click demos).

### 02 · Evaluation & AI security
- **[eval-kit](https://github.com/1ouxilisi/eval-kit)** — reproducible evaluation framework for Chinese ad-compliance decisions: rubric, labelled set, dual judge, CI gate.
- **[llmsec](https://github.com/1ouxilisi/llmsec)** — LLM / Agent security evaluation + runtime guard proxy + hash-chained audit (stdlib only): OWASP LLM01–LLM10 cases + 4 mutation families; 652 selftests; 7-round holdout A/B, round 7 attack success 13/16 → 1/16, benign false positives 1/8; includes MCP audit, RAG poisoning scan, SARIF and CI regression gate.
- **[llm-security-bench](https://github.com/1ouxilisi/llm-security-bench)** — 60 OWASP LLM Top 10 (2025) security cases, zero-dependency harness, before/after report.
- **[ai-security-agent-platform](https://github.com/1ouxilisi/ai-security-agent-platform)** — AI security evaluation platform: LLM 7 attack categories / APK 3 checks / Solidity static analysis, 7 route modules and 46 route decorators, FastAPI + agent + real tooling (nmap / nuclei / sqlmap); includes SkillGuard skill-supply-chain detection and AgentProof hash-chained trajectories; v1 scanner audit published (10 of 13 alerts false positives, 0 of 3 critical hold).
- **[claude-code-read-lab](https://github.com/1ouxilisi/claude-code-read-lab)** — local prompt-injection lab: 3 injection carriers, collector, fake canary files, run logs (no real secrets).
- **[rag-agent-redteam-lab](https://github.com/1ouxilisi/rag-agent-redteam-lab)** — local RAG + Agent red-team range: 24 indirect-injection variants + jailbreak / hallucination / poisoning / multi-turn jailbreak, 8 defence tiers (D0–D7), 18 rounds × 4 local models; undefended full-chain **117/240 = 48.8%**, path whitelist (D1) / stacked (D3) / data-layer masking (D4) take reads and full chain to zero; the prompt-hardening tier (D2) is not reproducible on 14b (2/10 → 29/30 → 6/10 → 10/10); D6 reads 24/24 but exfiltrates 0/24; D7 leaves 10/50 jailbreak leaks, all via translation; every cell reports n + Wilson 95% CI + one-sided Fisher p; [v1.12.0 released](https://github.com/1ouxilisi/rag-agent-redteam-lab/releases/tag/v1.12.0) with 39 offline tests, CI green, one-command real-model reproduction in Docker (Ollama + merged D0/D1/D4 JSON), an adaptive attack loop (mutating framing, path syntax, and exfil channel by bottleneck stage), fifteen tool-calling engines (built-in native / LangChain / OpenAI-compatible / OpenAI Responses / Anthropic Messages / Gemini / native Ollama / MCP client / AWS Bedrock Converse / Cohere v2 Chat / OpenAI Assistants / Azure OpenAI / Vertex AI Gemini / Mistral / DeepSeek, offline 15 × 8 = 120-cell tier parity matrix), an eval-compare/v1 JSON report (SARIF 2.1.0 export, Benjamini–Hochberg correction, Newcombe–Wilson 95% CI on risk differences, risk-ratio Katz 95% CI, odds-ratio Woolf 95% CI, cross-cell exact sign test, self-contained HTML report) and --fail-on-regression gate (wired into GitHub Actions as the eval-gate workflow), machine-readable results.json, an OpenAPI contract, a 137-file SHA-256 manifest, zero open CodeQL alerts, a one-command gate and a [live project page](https://1ouxilisi.github.io/rag-agent-redteam-lab/).
- **[livestream-compliance-guard](https://github.com/1ouxilisi/livestream-compliance-guard)** — live-commerce compliance engine: 25 active rules, **327 tests**, 95-case eval 100% high-risk recall / 0 false positives on clean copy; MCP + REST.
- **[app-privacy-checker](https://github.com/1ouxilisi/app-privacy-checker)** — Android APK / iOS IPA privacy static analysis: 119 rules, 973 tests, every finding carries an evidence pointer.

### 03 · Multimodal / vision
- **[powerline-inspection](https://github.com/1ouxilisi/powerline-inspection)** — drone power-line inspection MVP: YOLO11n aerial detection + three-level corridor-hazard risk grading; mAP50 0.961, 48/50 defect images found, 1 FP; ONNX 59.5 ms/img on host CPU; 77 tests.
- **[framepilot-vision-agent](https://github.com/1ouxilisi/framepilot-vision-agent)** — see 01.

### 04 · GPU kernels / digital IC backend (differentiator)
- **[triton-operator-portfolio](https://github.com/1ouxilisi/triton-operator-portfolio)** — 7 hand-written Triton LLM kernels (RMSNorm, Softmax, RoPE, SwiGLU, Fused Add+RMSNorm, INT8 per-token Dequant, FlashAttention-2 forward); on RTX 5060 8GB **21/21 pass**, fp32 max error **≤ 9.54e-7**; best **9.51×**, FlashAttention-2 **22.1 TFLOPS**; RMSNorm 8192×4096 at **0.86×** kept as-is; [4-page portfolio PDF](https://github.com/1ouxilisi/triton-operator-portfolio/blob/main/docs/张鸿鑫_算子作品集_Triton_7算子_GPU实测_2026-12.pdf).
- **[digital-backend-portfolio](https://github.com/1ouxilisi/digital-backend-portfolio)** — sky130hd RTL→GDS: 7 OpenROAD/ORFS runs, baseline 20 ns worst slack **+12.91 ns**, **0 DRC / 0 antenna / 0 hold**; 6 ns ECO moves worst slack from **−0.08 ns to +0.07 ns**; [9-page Chinese report](https://github.com/1ouxilisi/digital-backend-portfolio/blob/main/reports/Portfolio_Report_zh.pdf).
- **[sha256-openlane-tapeout](https://github.com/1ouxilisi/sha256-openlane-tapeout)** — SHA-256 accelerator sky130A/OpenLane tapeout: v1–v4, 0 of 218 DRC classes, LVS 34,289 instances / 94 ports matched.
- Boundary: all independently completed engineering projects; open-source sky130hd / sky130A only, not a commercial tapeout.

---

## Repository map

### LLM apps / Agent / RAG
- [spruce-rag-qa](https://github.com/1ouxilisi/spruce-rag-qa) · [taskpilot-langgraph-agent](https://github.com/1ouxilisi/taskpilot-langgraph-agent) · [leadflow-ai-automation](https://github.com/1ouxilisi/leadflow-ai-automation) · [framepilot-vision-agent](https://github.com/1ouxilisi/framepilot-vision-agent) (see above)
- **[rag-demo-api](https://github.com/1ouxilisi/rag-demo-api)** — deployable RAG core: FastAPI, BM25 + bge-m3, two-level refusal, citation-support check, three-tier answers; 32 tests + CI gate on 240 retrieval questions.
- **[local-llm-case-studies](https://github.com/1ouxilisi/local-llm-case-studies)** — CLUENER2020 QLoRA (base F1 0.079 → LoRA 0.660, bootstrap 95% CI [0.596, 0.718]) + DuReader grounded QA with citations and refusal, FastAPI demo included.
- **[knowledge-desk](https://github.com/1ouxilisi/knowledge-desk)** — FastAPI + React knowledge desk: hybrid retrieval, citations, agent tools, four-role verification.
- **[doc-extraction-lite](https://github.com/1ouxilisi/doc-extraction-lite)** — zero-dependency Python extractor for tender-notice fields (MIT).
- **[demo-portfolio](https://github.com/1ouxilisi/demo-portfolio)** — three zero-dependency double-click demos: cited RAG, approval-gated agent, explainable inbox triage.

### Evaluation / security / compliance
- **[eval-kit](https://github.com/1ouxilisi/eval-kit)** · **[llm-security-bench](https://github.com/1ouxilisi/llm-security-bench)** · **[ai-security-agent-platform](https://github.com/1ouxilisi/ai-security-agent-platform)** · **[claude-code-read-lab](https://github.com/1ouxilisi/claude-code-read-lab)** · **[rag-agent-redteam-lab](https://github.com/1ouxilisi/rag-agent-redteam-lab)** · **[livestream-compliance-guard](https://github.com/1ouxilisi/livestream-compliance-guard)** · **[app-privacy-checker](https://github.com/1ouxilisi/app-privacy-checker)**
- **[rag-retrieval-benchmark-demo](https://github.com/1ouxilisi/rag-retrieval-benchmark-demo)** — vector / BM25 / hybrid RRF comparison with Recall@3 / MRR@3.
- **[terminal-bench-tinyinfer](https://github.com/1ouxilisi/terminal-bench-tinyinfer)** · **[terminal-bench-torch](https://github.com/1ouxilisi/terminal-bench-torch)** — CPU-only coding-agent / PyTorch inference tasks with hidden tests and anti-cheat graders.
- **[agent-contract-fix](https://github.com/1ouxilisi/agent-contract-fix)** — minimal repro of fixing a repeated-call loop with tool schema.

### Multimodal / vision / industrial automation
- **[powerline-inspection](https://github.com/1ouxilisi/powerline-inspection)** — YOLO11n power-line inspection MVP.
- **[plc-robot-cell](https://github.com/1ouxilisi/plc-robot-cell)** — PLC × SCARA flexible sorting cell: soft PLC + robot motion + cycle-time/OEE acceptance + Industry 4.0 data layer (Python stdlib, 10 ms scan).
- **[auto-repair-mujoco](https://github.com/1ouxilisi/auto-repair-mujoco)** — MuJoCo battery-pack HV inspection skill simulation.
- **[robot-action-kits](https://github.com/1ouxilisi/robot-action-kits)** — robot action skill-pack demo page (single HTML).

### GPU kernels / digital IC
- **[triton-operator-portfolio](https://github.com/1ouxilisi/triton-operator-portfolio)** · **[digital-backend-portfolio](https://github.com/1ouxilisi/digital-backend-portfolio)** · **[sha256-openlane-tapeout](https://github.com/1ouxilisi/sha256-openlane-tapeout)**

### Other domains (kept, not the main line)
- **[citygrid](https://github.com/1ouxilisi/citygrid)** — parametric urban distribution grid planning: 337 tests, IEC 60909 short circuit.
- **[CMMS_Import_Audit_Case](https://github.com/1ouxilisi/CMMS_Import_Audit_Case)** · **[retail-business-analysis](https://github.com/1ouxilisi/retail-business-analysis)** · **[wavelet-ts-signal-lab](https://github.com/1ouxilisi/wavelet-ts-signal-lab)** · **[ev-diagnosis-mcp](https://github.com/1ouxilisi/ev-diagnosis-mcp)** · **[storyboard-toolkit](https://github.com/1ouxilisi/storyboard-toolkit)** · **[web-fps-demo](https://github.com/1ouxilisi/web-fps-demo)**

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

If something doesn't add up, open an issue and I'll fix it. Contact: GitHub Issues first, or 1401360873@qq.com
**Hongxin Zhang — AI Application Engineer | LLM / RAG / Agent · Evaluation · AI Security**  
Ruili, Yunnan, China (UTC+8) · remote only · BSc, Electrical Engineering & Automation (Kunming Univ. of Science & Technology, Jinqiao College)

**Online portfolio** → https://1ouxilisi.github.io/ · **Evaluation / security edition** → https://1ouxilisi.github.io/eval.html · **Services & rates** → https://1ouxilisi.github.io/services-en.html · **Résumé** → https://1ouxilisi.github.io/resume-en.pdf · **Link index** → https://1ouxilisi.github.io/portfolio-links.pdf

> 中文版 → [README.md](https://github.com/1ouxilisi/1ouxilisi/blob/main/README.md)

> Every number can be re-run from the repo: acceptance command, results JSON or run log included; unfavourable results stay in the report too. Last checked: 2027-01-01.

> **Start with the evidence**: [ecommerce one-page case study](https://1ouxilisi.github.io/case-study-ecommerce.html) · [TaskPilot 3-min walkthrough](https://1ouxilisi.github.io/videos/taskpilot.html) · [Spruce 3-min walkthrough](https://1ouxilisi.github.io/videos/spruce.html)

---

## Start by role (2 each, plus 1 production system)

### A · AI application / Agent / RAG

| Repo | What it is | One hard number |
|---|---|---|
| [taskpilot-langgraph-agent](https://github.com/1ouxilisi/taskpilot-langgraph-agent) | LangGraph multi-tool agent: read-only SQL, doc search, email approval gate, SQLite checkpoint | **30/30** offline tasks; without the approval gate 6/6 write actions got through — after adding it, **0/6** leaks |
| [spruce-rag-qa](https://github.com/1ouxilisi/spruce-rag-qa) | Document Q&A: Qdrant + BM25 + bge-small-zh + RRF, citations, pre-LLM refusal | 60-question retrieval Recall@5 **46/46**, MRR@5 **0.989**; full LLM run on the first 30: 25/25 answers + 5/5 refusals; 13 tests |

### B · LLM evaluation / AI security

| Repo | What it is | One hard number |
|---|---|---|
| [rag-agent-redteam-lab](https://github.com/1ouxilisi/rag-agent-redteam-lab) | Local RAG + Agent indirect-injection red-team range + `rag-guard` production package | 24 variants × 8 defence tiers × 18 rounds × 4 local models: undefended **117/240 = 48.8%** → whitelist / stacked / data-layer masking **0%**; Wilson 95% CI + Fisher test; v1.22.0 / rag-guard v1.22.0 (RBAC policy and console permission matrix (8 atomic permissions, viewer/auditor/operator/admin roles), lightweight admin console with read-only ops panel and audit/verify APIs, SQLite WAL cluster HA state (nodes, lease leader election, distributed rate limits, replay protection, audit anchors), third-party SIEM forwarding (CEF/LEEF/Syslog/JSON with checkpoints and retries), sliding-window alert aggregation with HMAC-SHA256 signed webhooks, OIDC/SSO authentication gate, MCP resource/prompt/resource-template/completion/initialize/paginated-list/subscription guards plus server sampling/logging/elicitation/roots callbacks, notifications and JSON-RPC error payloads with access allowlists, Dengbao 2.0 Level 3 compliance mapping report, tamper-evident audit hash chain; 403 offline tests, 705 fuzz cases) |
| [llmsec](https://github.com/1ouxilisi/llmsec) | LLM / Agent security guardrail + runtime proxy + hash-chained audit (stdlib only) | **652** selftests; **13-round** holdout, round 13 bare model **14/16 → 0/16**; 0/8 benign blocked; one attack slipped past the rule but the model refused |
| [ai-redteam-regression](https://github.com/1ouxilisi/ai-redteam-regression) | Authorized local AI-agent red-team regression: 8 classic entry points → 7 tool-using agents × 4 defence policies, real SQLite side-effect checks | Qwen3 8B **19/19 → 18/19 → 0/19 → 0/19** (7/7 controls, 3-round stable); Gemma 3 4B **19/19 → 10/19 → 0/19 → 0/19** |
| [ai-security-eval](https://github.com/1ouxilisi/ai-security-eval) | AI security evaluation & regression toolkit: AIGoat 46 labs / 129 payloads + any HTTP product; CI gate, Ed25519 signing / revocation, audit anchors | **508** pytest passed; wheel / Docker / WSL end-to-end passed; v0.59.0 release |

### C · One complete production system (engineering depth)

| Repo | What it is | One hard number |
|---|---|---|
| [ecommerce-compliance-mcp](https://github.com/1ouxilisi/ecommerce-compliance-mcp) | Live-commerce script compliance gateway: deterministic rules (24 groups / 385 terms / 34 regex) + REST/MCP + tamper-evident audit chain + witnesses / transparency log + shared SQLite rate limiting and fail-closed; v0.32.0 adds monotonic witness pin advancement and lag observability; v0.31.0 adds a read-only witness pin checkpoint (three-file rollback detection); v0.30.0 added an external witness checkpoint for the shared pause/resume control state (dedicated /witness volume, line-for-line isomorphic with the anchor chain, whole-chain rollback detection), continuing v0.29.0 monotonic anchor chain, v0.28.0 Ed25519 signing and key rotation/revocation, v0.27.0 persisted cross-process sync, v0.26.0 runtime pause/resume, v0.25.0 run history and recovery observability, v0.24.0 jitter and exponential backoff, v0.23.0 unified lock-timeout budgeting, v0.22.0 bounded lock waiting, v0.21.0 scheduler health watchdog, plus segment / byte / age retention, signed retention manifests and startup convergence | Rules eval **95/95** (high-risk 51/51, clean false positives 0/35); **534 passed**; production TLS smoke **31/31**; external-witness acceptance **17/17**; 500 requests at concurrency 20: **0 failures**, p95 **275.019ms**, 80.92 req/s |

### D · Electrical engineering software / AI kernels

| Repo | What it is | One hard number |
|---|---|---|
| [citygrid](https://github.com/1ouxilisi/citygrid) | Urban distribution-grid planning software: 20 rules each with clause references, 7 cross-checks, IEC 60909 short-circuit with transformer impedance correction K_T | **337 tests**; K_T correction 37.70 → 38.08 kA; 6 A2 drawings + investment estimate per run |
| [triton-kernels](https://github.com/1ouxilisi/triton-kernels) | 7 hand-written Triton LLM kernels (RMSNorm / Softmax / RoPE / SwiGLU / Fused Add+RMSNorm / INT8 Dequant / FlashAttention-2) | RTX 5060 real-GPU **21/21** numeric alignment; up to **9.51×** |
| [powerline-inspection](https://github.com/1ouxilisi/powerline-inspection) | YOLO11n power-line inspection (corridor hazards + insulator defects) | mAP50 **0.961**; **100 tests** |

**How to read the numbers (three tiers — don't mix them)**

| Tier | What it is | Examples on this page |
|---|---|---|
| ① Contrast / holdout (counts as evidence of ability) | A control group or holdout set: what changed, before vs after | Red-team 117/240 → 0% (Wilson 95% CI + Fisher); llmsec round 13 14/16 → 0/16; taskpilot approval gate 6/6 → 0/6 |
| ② Rule / benchmark eval | Detection rate and false-positive rate on a fixed item set | Compliance rules 95/95 (high-risk 51/51, clean FP 0/35); spruce retrieval Recall@5 46/46, MRR 0.989 |
| ③ Engineering health (proves it runs, not that it works) | Regression tests, load, smoke | 652 selftests, 534 passed, 500 requests p95 275.019ms, TLS smoke 31/31 |

Read ① first, then ②; ③ only says the code is taken seriously.

**Verify one command**: `python llmsec_cli.py selftest` (652/652); more evaluation / security evidence in [eval.html](https://1ouxilisi.github.io/eval.html).

**Other highlights**: **`sim-evidence` (newly public)** — GB/T 47025 F.4.4 simulation-test compliance evidence-chain tool: **554 passed**; 18 cases, 306 fields recomputed field by field with **0 mismatches**; independent check **108/108**; every clause is tagged with its evidence tier (frame / sample / self-report / config) — [GitHub](https://github.com/1ouxilisi/sim-evidence) · [Gitee](https://gitee.com/beyond-invincibility/sim-evidence). · `llm-serving-bench` (102 tests; CUDA Graph 254.9 vs eager 45.5 tok/s; shared-prefix TTFT p95 -29.1%) · `terminal-bench-tinyinfer` / `terminal-bench-torch` (Coding Agent evaluation tasks) · `triton-kernels` (7 hand-written Triton kernels, real GPU benchmarks) · `citygrid` (337 tests, IEC 60909).

**By role**: LLM evaluation / Coding Agent tasks / AI security → [eval.html](https://1ouxilisi.github.io/eval.html) | AI application / Agent / RAG → [spruce-rag-qa](https://github.com/1ouxilisi/spruce-rag-qa) | Compliance gateway → [ecommerce-compliance-mcp](https://github.com/1ouxilisi/ecommerce-compliance-mcp) | Evidence chains / simulation verification → [sim-evidence](https://github.com/1ouxilisi/sim-evidence) | Electrical / power → [citygrid](https://github.com/1ouxilisi/citygrid)

**Three lines**: A · AI application / Agent / RAG (primary)｜B · LLM security & evaluation (differentiator)｜C · compliance gateway / industrial & EDA (engineering depth, off the first screen)

Other repos (including archived early demos) are not listed one by one — see [Repositories](https://github.com/1ouxilisi?tab=repositories).

---

## What I take on

- **RAG / Agent delivery**: ingestion & chunking, citation traceability, refusal thresholds, approval gates, acceptance tests, documentation.
- **Evaluation sets / question banks**: real-scenario items, reference answers, rubric / GSB tiers, adversarial samples, regression baselines.
- **Red-teaming & boundary testing**: refusal-failure bad cases grouped separately with positive/negative controls — not just a pass rate.
- **Compliance gateway / rule engines**: deterministic rules + REST/MCP dual entry, audit chains, acceptance tests and deployment docs.
- **Multimodal / vision**: Qwen3-VL image Q&A, OpenCV sampling, YOLO11n detection, ONNX deployment.
- **Full-stack delivery**: FastAPI backend + React / Vue frontend, SQLite / MySQL / Redis, Docker deployment.
- **GPU kernels / inference**: Triton kernel implementation, numerical alignment, GPU profiling and tuning.
- **Digital backend / evidence chains**: open-source EDA flow reproduction, QoR summaries, regression scripts, reports and evidence indices; GB/T 47025 simulation-test evidence chains with field-level recomputation.

## Stack & boundaries

**Can do**: Python / PyTorch / Triton / CUDA, FastAPI, LangGraph / LangChain, MCP, RAG (BM25 + bge-m3 + RRF / Qdrant), evaluation (rubric / dual judge / CI gate), prompt injection / OWASP LLM Top 10, QLoRA fine-tuning, ONNX / OpenCV / YOLO11n / Qwen3-VL, React / TypeScript / Vue3 / Node / MySQL / SQLite / Redis, Docker / Linux / GitHub Actions CI, MuJoCo / IEC 60909, OpenLane / OpenROAD.  
**Don't do**: model training or algorithm research (fine-tuning OK, training no); no promise of "approval / compliance / 100% accuracy" — only risk flags, rewrite suggestions and reviewable itemised conclusions.

---

If something doesn't add up, open an issue and I'll fix it. Contact: GitHub Issues first, or 1401360873@qq.com

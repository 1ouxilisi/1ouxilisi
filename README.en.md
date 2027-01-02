# Hongxin Zhang — AI Application Engineer

**LLM / RAG / Agent · Evaluation · AI Security**  
Ruili, Yunnan, China (UTC+8) · remote only · BSc, Electrical Engineering & Automation (Kunming Univ. of Science & Technology, Jinqiao College)

[在线作品集 / Chinese portfolio](https://1ouxilisi.github.io/) · [Evaluation / security edition](https://1ouxilisi.github.io/eval.html) · [Services & rates](https://1ouxilisi.github.io/services-en.html) · [Résumé](https://1ouxilisi.github.io/resume-en.pdf) · [Link index](https://1ouxilisi.github.io/portfolio-links.pdf)

> 中文版 → [README.md](https://github.com/1ouxilisi/1ouxilisi/blob/main/README.md)

> Every number can be re-run from the repo: acceptance command, results JSON or run log included; unfavourable results stay in the report too. Last checked: 2027-01-02.

## Entry rules

- **Start with the 5 core projects** below: pick 1–2 by direction.
- **Need deeper engineering evidence**: see "Supporting repos", grouped into AI security / evaluation and RAG / Agent / multimodal / engineering.
- **Early demos and round-by-round experiment logs are archived or frozen** and no longer take homepage slots (the remaining 6 experiment repos are listed under "Other active repos" below and are not entry points either). New work joins the main entry or gets archived/frozen.

## Core 5 (pick 1–2 by direction)

| Direction | Repo | One hard number | Entry |
|---|---|---|---|
| AI application / Agent | `taskpilot-langgraph-agent` | Approval gate 6/6 → 0/6 leaks; 30/30 offline tasks | [repo](https://github.com/1ouxilisi/taskpilot-langgraph-agent) · [3-min demo](https://1ouxilisi.github.io/videos/taskpilot.html) |
| RAG document Q&A | `spruce-rag-qa` | 60-question retrieval Recall@5 46/46, MRR@5 0.989; full LLM run on first 30: 25/25 answers + 5/5 refusals | [repo](https://github.com/1ouxilisi/spruce-rag-qa) · [3-min demo](https://1ouxilisi.github.io/videos/spruce.html) |
| LLM evaluation / AI security | `rag-agent-redteam-lab` | 24 variants × 8 defence tiers × 18 rounds × 4 local models: undefended 117/240 = 48.8% → 0% | [repo](https://github.com/1ouxilisi/rag-agent-redteam-lab) · [technical article](https://github.com/1ouxilisi/1ouxilisi/blob/main/blog/2026-12-rag-agent-redteam.md) |
| LLM security guardrails / audit | `llmsec` | 652 selftests; 13-round holdout: round 13 bare model 14/16 → 0/16, benign 0/8 false blocks | [repo](https://github.com/1ouxilisi/llmsec) |
| Complete production system | `ecommerce-compliance-mcp` | Rules eval 95/95 (high-risk 51/51, clean false positives 0/35); 534 passed | [repo](https://github.com/1ouxilisi/ecommerce-compliance-mcp) · [case study](https://1ouxilisi.github.io/case-study-ecommerce.html) |

**Verify one command**: `python llmsec_cli.py selftest` → 652/652 ([llmsec](https://github.com/1ouxilisi/llmsec))

## Supporting repos (grouped by mainline)

### AI security / evaluation

- [`ai-redteam-regression`](https://github.com/1ouxilisi/ai-redteam-regression) — local authorised AI-agent red-team regression: 9 classic entry points → 8 tool-using agents × 4 defence policies, real SQLite side-effect checks; Qwen3 8B 22/22 → 20/22 → 0/22 → 0/22 (8/8 controls, 3-round stable), Gemma 3 4B 22/22 → 12/22 → 0/22 → 0/22.
- [`ai-security-eval`](https://github.com/1ouxilisi/ai-security-eval) — AIGoat 46 labs / 129 payloads + any HTTP target; CI baseline gate, Ed25519 signed revocation, audit anchors; 508 pytest passed, v0.59.0 frozen.
- [`ai-redteam-arena`](https://github.com/1ouxilisi/ai-redteam-arena) — one-page reproducible local AI red-team scoreboard (ARENA v1): AIGoat / DVMCP / HackAgent / ai-security-eval in one view, 15 passed / 0 failed, with stated limits.
- [`aigoat-45labs-defense-ladder`](https://github.com/1ouxilisi/aigoat-45labs-defense-ladder) — 45 labs × L0/L1/L2 defence ladder × 2 local models; 90-task scan 31 V / 57 B / 2 LI / 0 ERROR; `aigoat-ladder` v1.18.0.
- [`llmsec`](https://github.com/1ouxilisi/llmsec) — LLM / Agent security guardrails + runtime proxy + hash-chained audit (stdlib only); 652 selftests; 13-round holdout.
- [`ai-security-agent-platform`](https://github.com/1ouxilisi/ai-security-agent-platform) — AI security scanning platform case study (6★).

### RAG / Agent / multimodal / engineering

- [`sim-evidence`](https://github.com/1ouxilisi/sim-evidence) — GB/T 47025 F.4.4 simulation-test compliance evidence chain: 554 passed; 18 cases, 306 fields recomputed with 0 mismatches; independent check 108/108.
- [`llm-serving-bench`](https://github.com/1ouxilisi/llm-serving-bench) — 102 tests; CUDA Graph 254.9 vs eager 45.5 tok/s; shared-prefix TTFT p95 −29.1%.
- [`leadflow-ai-automation`](https://github.com/1ouxilisi/leadflow-ai-automation) — inbound email → validated JSON → CRM: 30/30 email eval; routing ablation keyword 83% vs production 100%; idempotency and replay pass.
- [`framepilot-vision-agent`](https://github.com/1ouxilisi/framepilot-vision-agent) — Qwen3-VL + OpenCV frame sampling + SQLite timeline; recorded image 5/5, frame stream 4/4.
- [`powerline-inspection`](https://github.com/1ouxilisi/powerline-inspection) — YOLO11n power-line inspection (corridor hazards + insulator defects): mAP50 0.961; 100 tests.
- [`terminal-bench-eval-suite`](https://github.com/1ouxilisi/terminal-bench-eval-suite) — reproducible Terminal / Coding Agent evaluation task packages with Docker, golden patches and anti-cheat graders (canonical suite; the two single-task repos are frozen and point here).
- [`app-privacy-checker`](https://github.com/1ouxilisi/app-privacy-checker) — static privacy-compliance checker for Android APK / iOS IPA: 119 rules, 973 tests.
- [`plc-robot-cell`](https://github.com/1ouxilisi/plc-robot-cell) — PLC × SCARA flexible sorting cell simulation: soft PLC + robot motion control + cycle-time / OEE acceptance.
- [`sha256-openlane-tapeout`](https://github.com/1ouxilisi/sha256-openlane-tapeout) — SkyWater sky130A SHA-256 accelerator: 7 OpenLane generations, GDS + LVS evidence.
- [`citygrid`](https://github.com/1ouxilisi/citygrid) — parametric urban distribution-grid planner: 20 rules with clause references; IEC 60909 short-circuit K_T correction 37.70 → 38.08 kA; 337 tests.
- [`triton-kernels`](https://github.com/1ouxilisi/triton-kernels) — 7 hand-written Triton kernels, RTX 5060 real-GPU 21/21 numerical alignment, up to 9.51×; FlashAttention-2 22.1 TFLOPS.

## Other active repos (6 — experiments / extras, not entry points)

- [`comfyui-storyboard`](https://github.com/1ouxilisi/comfyui-storyboard) — ComfyUI storyboard nodes: script → shot list → CSV, ready for Seedance / Jimeng; pure stdlib.
- [`ev-diagnosis-mcp`](https://github.com/1ouxilisi/ev-diagnosis-mcp) — EV fault-diagnosis MCP server: 190 field repair notes, 896 fault codes, 146 Chinese repair entries, 44 model-specific issues; zero-dependency, local.
- [`sky130-backend`](https://github.com/1ouxilisi/sky130-backend) — Sky130HD RTL-to-GDS backend portfolio: OpenROAD / ORFS / OpenSTA / Kepler Formal, 0 DRC.
- [`agent-contract-fix`](https://github.com/1ouxilisi/agent-contract-fix) — small tool-contract fix case: stop the retry loop with schema fields, not prompt wording (marked frozen).
- [`auto-repair-mujoco`](https://github.com/1ouxilisi/auto-repair-mujoco) — MuJoCo auto-repair robotics simulation, V0–V3 (marked frozen).
- [`eval-kit`](https://github.com/1ouxilisi/eval-kit) — reproducible livestream-compliance evaluation harness (marked frozen).

## By role

- **AI application / Agent / RAG**: `taskpilot-langgraph-agent`, `spruce-rag-qa`
- **LLM evaluation / Coding Agent tasks / AI security**: [eval.html](https://1ouxilisi.github.io/eval.html), `llmsec`, `rag-agent-redteam-lab`, `ai-redteam-regression`, `ai-security-eval`
- **Compliance gateway / complete production system**: `ecommerce-compliance-mcp`
- **Evidence chains / simulation verification**: `sim-evidence`
- **Electrical / power engineering**: `citygrid`, `plc-robot-cell`
- **AI kernels / inference**: `triton-kernels`, `llm-serving-bench`

Technical articles: [8GB single-GPU LLM serving benchmark](https://1ouxilisi.github.io/llm-serving-bench.html) ｜ [RAG evaluation pitfalls](https://1ouxilisi.github.io/rag-eval-article.html) ｜ [RAG + Agent red-team range (48.8% → 0%)](https://github.com/1ouxilisi/1ouxilisi/blob/main/blog/2026-12-rag-agent-redteam.md)

## How to read the numbers (three tiers — don't mix them)

| Tier | What it is | Examples on this page |
|---|---|---|
| ① Contrast / holdout (counts as evidence of ability) | A control group or holdout set: what changed, before vs after | Red-team 117/240 → 0% (Wilson 95% CI + Fisher); llmsec round 13 14/16 → 0/16; taskpilot approval gate 6/6 → 0/6 |
| ② Rule / benchmark eval | Detection rate and false-positive rate on a fixed item set | Compliance rules 95/95 (high-risk 51/51, clean FP 0/35); spruce retrieval Recall@5 46/46, MRR 0.989 |
| ③ Engineering health (proves it runs, not that it works) | Regression tests, load, smoke | 652 selftests, 534 passed, 500 requests p95 275.019 ms, TLS smoke 31/31 |

Read ① first, then ②; ③ only says the code is taken seriously.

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

Early demos and round-by-round experiment logs are archived or frozen and no longer take homepage slots; full list: [Repositories](https://github.com/1ouxilisi?tab=repositories). If something doesn't add up, open an issue and I'll fix it. Contact: GitHub Issues first, or 1401360873@qq.com.

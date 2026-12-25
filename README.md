**张鸿鑫 / Hongxin Zhang — AI Application Engineer｜LLM / RAG / Agent · 评测 · AI 安全**  
云南 · 德宏（UTC+8）· 只接远程  
本科 · 电气工程及其自动化（昆明理工大学津桥学院）

**English version** → [README.en.md](https://github.com/1ouxilisi/1ouxilisi/blob/main/README.en.md)  
**在线作品集（证据、截图、边界）** → https://1ouxilisi.github.io/  
**服务与报价** → https://1ouxilisi.github.io/services.html · **简历** → https://1ouxilisi.github.io/resume.pdf · **链接索引** → https://1ouxilisi.github.io/portfolio-links.pdf

> 每个数字都能在仓库里复跑：有验收命令、results JSON 或运行日志；不利结果也留在报告里。

---

## 30 秒看懂

| 方向 | 代表仓库 | 硬数字 |
|---|---|---|
| RAG 问答 | [spruce-rag-qa](https://github.com/1ouxilisi/spruce-rag-qa) | 60 题 Recall@5 **46/46**，MRR@5 **0.989**，13 tests |
| LangGraph Agent | [taskpilot-langgraph-agent](https://github.com/1ouxilisi/taskpilot-langgraph-agent) | **30/30** 任务，审批门 **0/6** 漏放 |
| 评测框架 | [eval-kit](https://github.com/1ouxilisi/eval-kit) · [llm-security-bench](https://github.com/1ouxilisi/llm-security-bench) | 双 judge + CI 门禁；60 条 OWASP LLM Top 10 (2025) |
| 安全评测平台 | [ai-security-agent-platform](https://github.com/1ouxilisi/ai-security-agent-platform) | 7 个路由模块、46 条路由装饰器；LLM 7 类攻击 / APK 3 类检查 / Solidity 静态分析；SkillGuard + AgentProof |
| 红队靶场（RAG + Agent） | [rag-agent-redteam-lab](https://github.com/1ouxilisi/rag-agent-redteam-lab) · [项目主页](https://1ouxilisi.github.io/rag-agent-redteam-lab/) | 24 个注入变体 × 8 档防御 D0–D7 × 18 轮；无防御全链 48.8% → 白名单/脱敏 0%；v1.12.0 · 39 tests · 十五引擎 120 格一致性 · eval-gate 工作流 · results.json · OpenAPI · Docker · CI |
| LLM 安全护栏 / 审计 | [llmsec](https://github.com/1ouxilisi/llmsec) | 652 selftest；7 轮留出集 A/B，第 7 轮攻破 13/16 → 1/16；OpenAI 兼容护栏代理 + 哈希链审计 |
| 多模态 / 视觉 | [framepilot-vision-agent](https://github.com/1ouxilisi/framepilot-vision-agent) · [powerline-inspection](https://github.com/1ouxilisi/powerline-inspection) | Qwen3-VL 图文 5/5、帧流 4/4；YOLO11n mAP50 0.961 |
| GPU 算子（加分项） | [triton-operator-portfolio](https://github.com/1ouxilisi/triton-operator-portfolio) | 7 算子 21/21 通过，误差 ≤9.54e-7，FlashAttention-2 22.1 TFLOPS |

---

## 整合后的主线（2026-12-25）

- **主线 A · AI 应用 / Agent / RAG（对外主推）**：spruce-rag-qa · taskpilot-langgraph-agent · rag-demo-api · leadflow-ai-automation · framepilot-vision-agent
- **主线 B · LLM 安全与评测（差异化）**：rag-agent-redteam-lab · llm-security-bench · eval-kit · llmsec · app-privacy-checker · ai-security-agent-platform
- **主线 C · 工业 / EDA（长期差异化，别人抄不走）**：sha256-openlane-tapeout · digital-backend-portfolio · triton-operator-portfolio · citygrid · plc-robot-cell · powerline-inspection
- **支撑库（保留，不再扩产）**：多模态、数据与合规
- **归档**：7 个早期仓库已停更

---

## 技能 × 证据 Skill → Evidence

| 能力 | 用什么 | 证据仓库 |
|---|---|---|
| RAG 检索 | BM25 + bge-small-zh / bge-m3 + RRF 混合检索、Qdrant、两级拒答、引用支持检查 | spruce-rag-qa、rag-demo-api、rag-retrieval-benchmark-demo |
| Agent | LangGraph 多工具、Human-in-the-loop 审批门、ReAct、Tool Calling、SQLite 断点续跑 | taskpilot-langgraph-agent、agent-contract-fix、leadflow-ai-automation |
| MCP | MCP server + REST 双端、工具 schema 设计、零依赖本地运行 | ev-diagnosis-mcp、livestream-compliance-guard、CMMS_Import_Audit_Case |
| LLM 评测 | rubric、标注集、双 judge、CI 门禁、对抗集、Recall@K / MRR 口径 | eval-kit、llm-security-bench、rag-retrieval-benchmark-demo、terminal-bench-* |
| AI 安全 | 提示注入 / 越狱 / 间接注入红队（24 变体 × 8 档防御）、OWASP LLM Top 10、APK/IPA 静态分析（119 规则）、AI 安全评测平台（46 条路由 / 7 个模块） | rag-agent-redteam-lab、llm-security-bench、claude-code-read-lab、app-privacy-checker、ai-security-agent-platform |
| 微调 / 本地推理 | QLoRA（CLUENER F1 0.079→0.660）、Ollama、ONNX、vLLM 部署 | local-llm-case-studies、wavelet-ts-signal-lab |
| 多模态 / 视觉 | Qwen3-VL、OpenCV 抽帧、YOLO11n、ONNX、OCR 基线 | framepilot-vision-agent、powerline-inspection |
| 全栈 | FastAPI、React、Vue3、Node / Express、TypeScript、MySQL / SQLite / Redis、Streamlit、Gradio、Electron | knowledge-desk、rag-demo-api、demo-portfolio、CMMS_Import_Audit_Case |
| 工程化 | pytest（327 / 337 / 973 项）、Docker、GitHub Actions CI、dbt / Dagster | livestream-compliance-guard、citygrid、app-privacy-checker、CMMS_Import_Audit_Case |
| GPU 算子 / 数字 IC | Triton、CUDA、PyTorch、OpenLane / OpenROAD、Verilog、sky130 | triton-operator-portfolio、digital-backend-portfolio、sha256-openlane-tapeout |
| 仿真 / 工业 | MuJoCo、PLC × SCARA（10 ms 扫描）、IEC 60909 短路、配电网规划 | plc-robot-cell、auto-repair-mujoco、citygrid |

---

## 重点作品 Featured

### 01 · AI 应用工程（RAG / Agent / 自动化）
- **[spruce-rag-qa](https://github.com/1ouxilisi/spruce-rag-qa)** — 文档问答：Qdrant + BM25 + bge-small-zh + RRF 混合检索、引用、LLM 前拒答；60 题 Recall@5 **46/46**、MRR@5 **0.989**；真实 LLM 25/25 作答 + 5/5 拒答；13 tests。
- **[taskpilot-langgraph-agent](https://github.com/1ouxilisi/taskpilot-langgraph-agent)** — LangGraph 多工具 Agent：只读 SQL、文档检索、邮件审批门、SQLite 断点；30/30 任务；无门控 6/6 写操作未审批，门控+拒绝 0/6；真实 LLM 10/10。
- **[leadflow-ai-automation](https://github.com/1ouxilisi/leadflow-ai-automation)** — 邮件→结构化线索→CRM：置信度路由、幂等、死信重放；30 封 30/30；关键词基线 83% vs 出货 100%；真实 LLM 10/10。
- **[framepilot-vision-agent](https://github.com/1ouxilisi/framepilot-vision-agent)** — 图文对话 + MP4 帧流 Agent：OpenCV 抽帧 + Qwen3-VL + SQLite 时间线；5/5 图文、4/4 帧流、OCR 基线 8/10；12 tests；带 Dify / Coze 模板。
- **可部署内核**：[rag-demo-api](https://github.com/1ouxilisi/rag-demo-api)（FastAPI、BM25 + bge-m3、两级拒答、引用支持检查，32 tests + CI 240 题检索门禁）· [knowledge-desk](https://github.com/1ouxilisi/knowledge-desk)（FastAPI + React 知识台）· [demo-portfolio](https://github.com/1ouxilisi/demo-portfolio)（三个零依赖双击可跑的演示）。

### 02 · 评测与 AI 安全
- **[llmsec](https://github.com/1ouxilisi/llmsec)** — LLM / Agent 安全评测 + 运行时代理护栏 + 哈希链审计（纯标准库）：OWASP LLM01–LLM10 用例 + 4 类变异（零宽 / 同形 / 拆词 / 角色扮演）；**652 项 selftest**；7 轮留出集 A/B，第 7 轮裸模型攻破 **13/16 → 1/16**、良性误报 1/8；含 MCP 审计、RAG 投毒扫描、SARIF 与 CI 回归门禁。
- **[eval-kit](https://github.com/1ouxilisi/eval-kit)** — 中文广告合规判定可复现评测框架：rubric、标注集、双 judge、CI 门禁。
- **[llm-security-bench](https://github.com/1ouxilisi/llm-security-bench)** — 60 条 OWASP LLM Top 10 (2025) 安全评测用例、零依赖 harness、前后对比报告。
- **[ai-security-agent-platform](https://github.com/1ouxilisi/ai-security-agent-platform)** — AI 安全评测平台：LLM 7 类攻击 / APK 3 类检查 / Solidity 静态分析，7 个路由模块、46 条路由装饰器，FastAPI + Agent + 真实工具链（nmap / nuclei / sqlmap）；含 SkillGuard 技能供应链检测、AgentProof 哈希链轨迹；v1 扫描器审计已公开（13 条告警 10 条误报，3 条 Critical 不成立）。
- **[claude-code-read-lab](https://github.com/1ouxilisi/claude-code-read-lab)** — 本地 prompt-injection 实验：3 类注入载体、collector、假 canary 文件、运行日志（不含真实密钥）。
- **[rag-agent-redteam-lab](https://github.com/1ouxilisi/rag-agent-redteam-lab)** — 本地 RAG + Agent 红队靶场：24 个间接注入变体 + 越狱 / 幻觉 / 投毒 / 多轮越狱，8 档防御（D0–D7），18 轮 × 4 个本地模型；无防御全链 **117/240 = 48.8%**，白名单（D1）/ 叠层（D3）/ 读侧脱敏（D4）读到与全链归零；D2 提示词层对 14b 不可复现（2/10→29/30→6/10→10/10），D6 读到 24/24 但外带 0/24，D7 越狱残余 10/50 全是翻译绕过；每格报 n + Wilson 95% CI + Fisher 单侧 p；[v1.12.0 已发布](https://github.com/1ouxilisi/rag-agent-redteam-lab/releases/tag/v1.12.0)，39 条离线测试 + CI 全绿，含 Docker 一条命令真实模型复现（Ollama + D0/D1/D4 合并 JSON）、自适应攻击循环（按瓶颈阶段换诱导框架/路径/外带通道）、十五引擎工具调用适配层（内置 native / LangChain / OpenAI 兼容 / OpenAI Responses / Anthropic Messages / Gemini / Ollama 原生 / MCP 客户端 / AWS Bedrock Converse / Cohere v2 Chat / OpenAI Assistants / Azure OpenAI / Vertex AI Gemini / Mistral / DeepSeek，离线 mock 下 15 × 8 = 120 格一致性矩阵）、eval-compare/v1 JSON 报告（含 SARIF 2.1.0 导出、Benjamini–Hochberg 多重校正、Newcombe–Wilson 风险差 95% CI、风险比 Katz 95% CI、优势比 OR Woolf 95% CI、跨格精确符号检验与自包含 HTML 报告）与 --fail-on-regression 回归门禁（已接入 GitHub Actions eval-gate 工作流）、机读结果 results.json、OpenAPI 契约、137 文件 SHA-256 清单、CodeQL 0 告警、一键门禁与[项目主页](https://1ouxilisi.github.io/rag-agent-redteam-lab/)。
- **[livestream-compliance-guard](https://github.com/1ouxilisi/livestream-compliance-guard)** — 直播电商合规判定引擎：25 条生效规则、**327 tests**，95 条评测高危检出 100% / 干净误报 0；MCP + REST。
- **[app-privacy-checker](https://github.com/1ouxilisi/app-privacy-checker)** — Android APK / iOS IPA 隐私静态检查：119 条规则、973 tests，每条发现带证据指针。

### 03 · 多模态 / 视觉
- **[powerline-inspection](https://github.com/1ouxilisi/powerline-inspection)** — 电力线路无人机巡检 MVP：YOLO11n 航拍目标检测 + 走廊外部隐患三级风险分级；mAP50 0.961，48/50 缺陷图检出、1 FP；ONNX 主机 59.5 ms/张；77 tests。
- **[framepilot-vision-agent](https://github.com/1ouxilisi/framepilot-vision-agent)** — 见 01。

### 04 · AI 算子 / 数字 IC 后端（差异化加分）
- **[triton-operator-portfolio](https://github.com/1ouxilisi/triton-operator-portfolio)** — 7 个手写 Triton LLM 算子（RMSNorm、Softmax、RoPE、SwiGLU、Fused Add+RMSNorm、INT8 per-token Dequant、FlashAttention-2 forward）；RTX 5060 8GB 上 **21/21 通过**，fp32 最大误差 **≤ 9.54e-7**；最高 **9.51×**，FlashAttention-2 **22.1 TFLOPS**；如实保留 RMSNorm 8192×4096 只有 **0.86×**；[4 页作品集 PDF](https://github.com/1ouxilisi/triton-operator-portfolio/blob/main/docs/张鸿鑫_算子作品集_Triton_7算子_GPU实测_2026-12.pdf)。
- **[digital-backend-portfolio](https://github.com/1ouxilisi/digital-backend-portfolio)** — sky130hd RTL→GDS：7 次 OpenROAD/ORFS run，baseline 20 ns worst slack **+12.91 ns**，**0 DRC / 0 antenna / 0 hold**；6 ns ECO 把 worst slack 从 **−0.08 ns 提到 +0.07 ns**；[9 页中文报告](https://github.com/1ouxilisi/digital-backend-portfolio/blob/main/reports/Portfolio_Report_zh.pdf)。
- **[sha256-openlane-tapeout](https://github.com/1ouxilisi/sha256-openlane-tapeout)** — SHA-256 加速器 sky130A/OpenLane 流片：v1–v4、218 类 DRC 为 0、LVS 34,289 实例 / 94 端口一致。
- 边界：以上均为独立完成的工程项目；仅开源 sky130hd / sky130A，不是商业流片。

---

## 仓库地图 Repository Map

### LLM 应用 / Agent / RAG
- [spruce-rag-qa](https://github.com/1ouxilisi/spruce-rag-qa) · [taskpilot-langgraph-agent](https://github.com/1ouxilisi/taskpilot-langgraph-agent) · [leadflow-ai-automation](https://github.com/1ouxilisi/leadflow-ai-automation) · [framepilot-vision-agent](https://github.com/1ouxilisi/framepilot-vision-agent)（见上）
- **[rag-demo-api](https://github.com/1ouxilisi/rag-demo-api)** — 可部署 RAG 内核：FastAPI、BM25 + bge-m3、两级拒答、引用支持检查、三级回答；32 tests + CI 240 题检索门禁。
- **[local-llm-case-studies](https://github.com/1ouxilisi/local-llm-case-studies)** — CLUENER2020 QLoRA（base F1 0.079 → LoRA 0.660，bootstrap 95% CI [0.596, 0.718]）+ DuReader grounded QA 引用与拒答，附 FastAPI demo。
- **[knowledge-desk](https://github.com/1ouxilisi/knowledge-desk)** — FastAPI + React 知识台：混合检索、引用、Agent 工具、四角色校验。
- **[doc-extraction-lite](https://github.com/1ouxilisi/doc-extraction-lite)** — 零依赖 Python 招标公告字段抽取器（MIT）。
- **[demo-portfolio](https://github.com/1ouxilisi/demo-portfolio)** — 三个零依赖、双击可跑的 AI 演示：带引用 RAG、审批门 Agent、可解释收件箱分流。

### 评测 / 安全 / 合规
- **[eval-kit](https://github.com/1ouxilisi/eval-kit)** · **[llm-security-bench](https://github.com/1ouxilisi/llm-security-bench)** · **[llmsec](https://github.com/1ouxilisi/llmsec)** · **[ai-security-agent-platform](https://github.com/1ouxilisi/ai-security-agent-platform)** · **[claude-code-read-lab](https://github.com/1ouxilisi/claude-code-read-lab)** · **[rag-agent-redteam-lab](https://github.com/1ouxilisi/rag-agent-redteam-lab)** · **[livestream-compliance-guard](https://github.com/1ouxilisi/livestream-compliance-guard)** · **[app-privacy-checker](https://github.com/1ouxilisi/app-privacy-checker)**
- **[rag-retrieval-benchmark-demo](https://github.com/1ouxilisi/rag-retrieval-benchmark-demo)** — vector / BM25 / hybrid RRF 检索对比与 Recall@3 / MRR@3。
- **[terminal-bench-tinyinfer](https://github.com/1ouxilisi/terminal-bench-tinyinfer)** · **[terminal-bench-torch](https://github.com/1ouxilisi/terminal-bench-torch)** — CPU-only coding agent / PyTorch 推理评测任务，含隐藏测试与防作弊 grader。
- **[agent-contract-fix](https://github.com/1ouxilisi/agent-contract-fix)** — 用工具 schema 修复 Agent 重复调用循环的最小复现。

### 多模态 / 视觉 / 工业自动化
- **[powerline-inspection](https://github.com/1ouxilisi/powerline-inspection)** — YOLO11n 电力巡检检测 MVP。
- **[plc-robot-cell](https://github.com/1ouxilisi/plc-robot-cell)** — PLC × SCARA 柔性分拣单元：软 PLC + 机器人运动 + 节拍/OEE 验收 + 工业 4.0 数据层（Python 标准库，10 ms 扫描）。
- **[auto-repair-mujoco](https://github.com/1ouxilisi/auto-repair-mujoco)** — MuJoCo 电池包高压检查技能仿真。
- **[robot-action-kits](https://github.com/1ouxilisi/robot-action-kits)** — 机器人动作技能包演示页（单文件 HTML）。

### AI 算子 / 数字 IC
- **[triton-operator-portfolio](https://github.com/1ouxilisi/triton-operator-portfolio)** · **[digital-backend-portfolio](https://github.com/1ouxilisi/digital-backend-portfolio)** · **[sha256-openlane-tapeout](https://github.com/1ouxilisi/sha256-openlane-tapeout)**

### 其他领域（保留，不作主线）
- **[citygrid](https://github.com/1ouxilisi/citygrid)** — 城市配电网参数化规划：337 tests、IEC 60909 短路。
- **[CMMS_Import_Audit_Case](https://github.com/1ouxilisi/CMMS_Import_Audit_Case)** · **[retail-business-analysis](https://github.com/1ouxilisi/retail-business-analysis)** · **[wavelet-ts-signal-lab](https://github.com/1ouxilisi/wavelet-ts-signal-lab)** · **[ev-diagnosis-mcp](https://github.com/1ouxilisi/ev-diagnosis-mcp)** · **[storyboard-toolkit](https://github.com/1ouxilisi/storyboard-toolkit)** · **[web-fps-demo](https://github.com/1ouxilisi/web-fps-demo)**

---

## 我能接什么 What I take on

- **RAG / Agent 交付**：入库切分、引用溯源、拒答阈值、审批门、验收用例、使用说明。
- **评测集 / 题集**：真实场景出题、参考答案、Rubric / GSB 分层、对抗样本与回归基线。
- **红队与边界测试**：拒答失败坏例单独成组，正负对照，不只报通过率。
- **多模态 / 视觉**：Qwen3-VL 图文问答、OpenCV 抽帧、YOLO11n 目标检测、ONNX 部署。
- **全栈落地**：FastAPI 后端 + React / Vue 前端、SQLite / MySQL / Redis、Docker 部署。
- **AI 算子 / 推理内核**：Triton kernel 实现、数值对齐、真 GPU 性能分析与调优。
- **数字后端 / 证据链**：开源 EDA 流程复现、QoR 汇总、回归脚本、报告与证据索引。

## 技术与边界 Stack & boundaries

**会**：Python / PyTorch / Triton / CUDA、FastAPI、LangGraph / LangChain、MCP、RAG（BM25 + bge-m3 + RRF / Qdrant）、评测体系（rubric / 双 judge / CI 门禁）、Prompt Injection / OWASP LLM Top 10、QLoRA 微调、ONNX / OpenCV / YOLO11n / Qwen3-VL、React / TypeScript / Vue3 / Node / MySQL / SQLite / Redis、Docker / Linux / GitHub Actions CI、MuJoCo / IEC 60909、OpenLane / OpenROAD。  
**不做**：模型训练与算法研究（微调可做，训练不做）；不承诺“过审 / 合规 / 准确率 100%”，只交付风险提示、改写建议与可复核的分项结论。

发现对不上的地方，直接开 issue，我会改。联系方式：GitHub Issues 优先，或 1401360873@qq.com
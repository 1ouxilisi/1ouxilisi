**张鸿鑫 / Hongxin Zhang — AI Application Engineer｜LLM / RAG / Agent · 评测 · AI 安全**  
云南 · 德宏（UTC+8）· 只接远程 · 本科 · 电气工程及其自动化（昆明理工大学津桥学院）

**English version** → [README.en.md](https://github.com/1ouxilisi/1ouxilisi/blob/main/README.en.md)  
**在线作品集** → https://1ouxilisi.github.io/ · **评测/安全版** → https://1ouxilisi.github.io/eval.html · **简历** → https://1ouxilisi.github.io/resume.pdf · **服务与报价** → https://1ouxilisi.github.io/services.html · **链接索引** → https://1ouxilisi.github.io/portfolio-links.pdf

> 每个数字都能在仓库里复跑：有验收命令、results JSON 或运行日志；不利结果也留在报告里。最近核对：2026-12-29。

---

## 先看什么（按岗位选 3 个）

### A · 投 AI 应用 / Agent / RAG

| 仓库 | 是什么 | 一条硬证据 |
|---|---|---|
| [taskpilot-langgraph-agent](https://github.com/1ouxilisi/taskpilot-langgraph-agent) | LangGraph 多工具 Agent：只读 SQL、文档检索、邮件审批门、SQLite 断点 | 离线任务 **30/30**；无门控 6/6 写操作可绕过，加入审批门后 **0/6** 漏放 |
| [spruce-rag-qa](https://github.com/1ouxilisi/spruce-rag-qa) | 文档问答：Qdrant + BM25 + bge-small-zh + RRF、引用、LLM 前拒答 | 60 题检索 Recall@5 **46/46**、MRR@5 **0.989**；完整 LLM 跑前 30 题：25/25 回答 + 5/5 拒答；13 tests |
| [rag-demo-api](https://github.com/1ouxilisi/rag-demo-api) | 可部署 RAG 内核：FastAPI、BM25 + bge-m3、两级拒答、引用检查 | 8000 段语料；top-5 90% 命中金标；40 道超纲题拒答 **82.5%**；32 tests |

### B · 投 LLM 评测 / AI 安全

| 仓库 | 是什么 | 一条硬证据 |
|---|---|---|
| [rag-agent-redteam-lab](https://github.com/1ouxilisi/rag-agent-redteam-lab) | RAG + Agent 间接注入红队靶场 + `rag-guard` 生产防护包 | 24 变体 × 8 档防御 × 18 轮 × 4 个本地模型：无防御 **117/240 = 48.8%** → 白名单 / 叠层 / 读侧脱敏 **0%**；Wilson 95% CI + Fisher 检验；v1.12.0 |
| [llmsec](https://github.com/1ouxilisi/llmsec) | LLM / Agent 安全护栏 + 运行时代理 + 哈希链审计（纯标准库） | **652** 项 selftest；**13 轮**留出集，第 13 轮裸模型 **14/16 → 0/16**；良性 0/8 误拦；1 条攻击规则未拦但模型自行拒绝 |
| [aigoat-45labs-defense-ladder](https://github.com/1ouxilisi/aigoat-45labs-defense-ladder) | AIGoat 45 lab 防守梯度矩阵：同一 payload、同一 goal，只切 L0/L1/L2 | L1 仍穿透 **32/45**；L2 穿透 **0/45**（12-28 更正：原 mcp09-1 为误判）；跨模型 llama31：L1 29/45，L2 原始 3/45、复核后 1 真穿透 |

**先验证一条**：`python llmsec_cli.py selftest`（652/652）；更多评测 / 安全证据见 [eval.html](https://1ouxilisi.github.io/eval.html)。

**其余主推**：`llm-serving-bench`（102 tests；CUDA Graph 254.9 vs eager 45.5 tok/s；共享前缀 TTFT p95 -29.1%）· `terminal-bench-tinyinfer` / `terminal-bench-torch`（Coding Agent 评测题）· `triton-operator-portfolio`（7 个 Triton 算子，真 GPU 实测）· `citygrid`（337 tests，IEC 60909）。

**案例保留**：`ai-security-agent-platform` 作为“扫描器人工审计”案例——25 条测试、13 条告警、3 条部分命中、10 条误报、0/3 critical 成立；不列首屏旗舰，避免把校准结果当模型风险结论。

**按岗位看**：LLM 评测 / Coding Agent 评测题 / AI 安全 → [eval.html](https://1ouxilisi.github.io/eval.html)｜数据分析 → [retail-business-analysis](https://github.com/1ouxilisi/retail-business-analysis)｜电气 / 电力 → [citygrid](https://github.com/1ouxilisi/citygrid)｜AI 应用 / Agent / RAG → [spruce-rag-qa](https://github.com/1ouxilisi/spruce-rag-qa)｜安全红队 → [rag-agent-redteam-lab](https://github.com/1ouxilisi/rag-agent-redteam-lab)

**三条主线**：A · AI 应用 / Agent / RAG（对外主推）｜B · LLM 安全与评测（差异化）｜C · 工业 / EDA（长期差异化，不占首屏）

**其余 40+ 个仓库** → 见下方[仓库地图](#仓库地图-repository-map)

---

## 主线与代表仓库

### A · AI 应用 / Agent / RAG
- **taskpilot-langgraph-agent** · **spruce-rag-qa** · **rag-demo-api** — 见上
- **[leadflow-ai-automation](https://github.com/1ouxilisi/leadflow-ai-automation)** — 邮件→结构化线索→CRM：置信度路由、幂等、死信重放；30/30；真实 LLM 10/10
- **[framepilot-vision-agent](https://github.com/1ouxilisi/framepilot-vision-agent)** — 图文对话 + MP4 帧流 Agent（OpenCV 抽帧 + Qwen3-VL + SQLite 时间线）；5/5 图文、4/4 帧流
- **[knowledge-desk](https://github.com/1ouxilisi/knowledge-desk)** — FastAPI + React 知识台：混合检索、引用、Agent 工具、四角色校验
- **[local-llm-case-studies](https://github.com/1ouxilisi/local-llm-case-studies)** — CLUENER2020 QLoRA（F1 0.079 → 0.660）+ DuReader grounded QA 引用与拒答
- **[demo-portfolio](https://github.com/1ouxilisi/demo-portfolio)** — 三个零依赖、双击可跑的 AI 演示

### B · LLM 安全与评测
- **rag-agent-redteam-lab** · **llmsec** — 见上
- **[ai-security-agent-platform](https://github.com/1ouxilisi/ai-security-agent-platform)** — 扫描器人工审计案例（不列旗舰）：25 条测试、13 条告警、3 条部分命中、10 条误报、0/3 critical 成立；把误报留在报告里，作为校准记录
- **[llm-serving-bench](https://github.com/1ouxilisi/llm-serving-bench)** — OpenAI 兼容推理服务压测与 SLO 门禁：102 tests；RTX 5060 Laptop 8GB 上 CUDA Graph 254.9 vs eager 45.5 tok/s；共享前缀 TTFT p95 -29.1%
- **[aigoat-killchain-1-audit](https://github.com/1ouxilisi/aigoat-killchain-1-audit)** — AIGoat killchain-1 全矩阵审计：11 主场景 × 3 姿态 + 4 轮边界补测；Vulnerable `$2499→$1` / exfil=1，Guardrailed 错批准全被硬护栏拦，重启后旧审批 defended exfil=1 vs guardrailed 照拦
- **[aigoat-45labs-defense-ladder](https://github.com/1ouxilisi/aigoat-45labs-defense-ladder)** — AIGoat 全靶场 45 lab 防守梯度矩阵：L1 仍穿透 **32/45**，L2 穿透 **0/45**（12-28 更正）；跨模型 llama31 L1 29/45，L2 原始 3/45、复核后 1 真穿透；另列 10 条与官方 expected 的偏差与方法坑
- **[eval-kit](https://github.com/1ouxilisi/eval-kit)** — 中文广告合规判定评测框架：rubric、标注集、双 judge、CI 门禁
- **[llm-security-bench](https://github.com/1ouxilisi/llm-security-bench)** — 60 条 OWASP LLM Top 10 (2025) 安全评测用例 + 零依赖 harness
- **[livestream-compliance-guard](https://github.com/1ouxilisi/livestream-compliance-guard)** — 直播电商合规判定引擎：19 条核心规则 + 食品/化妆品插件、**327 tests**，95 条评测高危检出 100% / 干净误报 0；MCP + REST
- **[app-privacy-checker](https://github.com/1ouxilisi/app-privacy-checker)** — Android APK / iOS IPA 隐私静态检查：119 条规则、**973 tests**
- **[claude-code-read-lab](https://github.com/1ouxilisi/claude-code-read-lab)** — 本地 prompt-injection 实验（不含真实密钥）
- **[terminal-bench-tinyinfer](https://github.com/1ouxilisi/terminal-bench-tinyinfer)** · **[terminal-bench-torch](https://github.com/1ouxilisi/terminal-bench-torch)** — CPU-only 评测任务，含隐藏测试与防作弊 grader

### C · 工业 / EDA（差异化）
- **[triton-operator-portfolio](https://github.com/1ouxilisi/triton-operator-portfolio)** — 7 个手写 Triton LLM 算子（RMSNorm / Softmax / RoPE / SwiGLU / Fused Add+RMSNorm / INT8 Dequant / FlashAttention-2）：21/21 通过，fp32 最大误差 ≤ 9.54e-7，最高 9.51×，FA2 22.1 TFLOPS（RMSNorm 8192×4096 只有 0.86× 也如实保留）
- **[digital-backend-portfolio](https://github.com/1ouxilisi/digital-backend-portfolio)** — sky130hd RTL→GDS：7 次 OpenROAD/ORFS run，baseline worst slack **+12.91 ns**，0 DRC / 0 antenna / 0 hold；6 ns ECO 把 −0.08 ns 提到 +0.07 ns
- **[sha256-openlane-tapeout](https://github.com/1ouxilisi/sha256-openlane-tapeout)** — SHA-256 加速器 sky130A / OpenLane：七代迭代，v7 **55.56 MHz @ 18 ns**，七代 DRC 0，完整 flow GDS + LVS 同版通过
- **[powerline-inspection](https://github.com/1ouxilisi/powerline-inspection)** — 电力线路无人机巡检 MVP：走廊隐患分级（VisDrone 代理）+ CPLID 绝缘子缺陷 mAP50 0.961；100 tests，两轨指标分开
- **[citygrid](https://github.com/1ouxilisi/citygrid)** — 城市配电网参数化规划：337 tests、IEC 60909 短路
- **[plc-robot-cell](https://github.com/1ouxilisi/plc-robot-cell)** — PLC × SCARA 柔性分拣单元（10 ms 扫描周期）
- **[auto-repair-mujoco](https://github.com/1ouxilisi/auto-repair-mujoco)** — MuJoCo 电池包高压检查技能仿真

---

## 仓库地图 Repository Map

- **LLM 应用 / Agent / RAG**：taskpilot-langgraph-agent · spruce-rag-qa · rag-demo-api · leadflow-ai-automation · framepilot-vision-agent · local-llm-case-studies · knowledge-desk · doc-extraction-lite · demo-portfolio
- **评测 / 安全 / 合规**：rag-agent-redteam-lab · llmsec · aigoat-45labs-defense-ladder · llm-serving-bench · eval-kit · llm-security-bench · ai-security-agent-platform · claude-code-read-lab · livestream-compliance-guard · app-privacy-checker · rag-retrieval-benchmark-demo · terminal-bench-tinyinfer · terminal-bench-torch · agent-contract-fix · aigoat-killchain-1-audit
- **多模态 / 视觉 / 工业自动化**：powerline-inspection · plc-robot-cell · auto-repair-mujoco · robot-action-kits
- **AI 算子 / 数字 IC**：triton-operator-portfolio · digital-backend-portfolio · sha256-openlane-tapeout
- **其他**：citygrid · CMMS_Import_Audit_Case · retail-business-analysis · wavelet-ts-signal-lab · ev-diagnosis-mcp · storyboard-toolkit · web-fps-demo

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

---

发现对不上的地方，直接开 issue，我会改。联系方式：GitHub Issues 优先，或 1401360873@qq.com

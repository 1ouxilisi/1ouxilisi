**张鸿鑫 / Hongxin Zhang — AI Application Engineer｜LLM / RAG / Agent · 评测 · AI 安全**  
云南 · 德宏（UTC+8）· 只接远程 · 本科 · 电气工程及其自动化（昆明理工大学津桥学院）

**English version** → [README.en.md](https://github.com/1ouxilisi/1ouxilisi/blob/main/README.en.md)  
**在线作品集** → https://1ouxilisi.github.io/ · **简历** → https://1ouxilisi.github.io/resume.pdf · **服务与报价** → https://1ouxilisi.github.io/services.html · **链接索引** → https://1ouxilisi.github.io/portfolio-links.pdf

> 每个数字都能在仓库里复跑：有验收命令、results JSON 或运行日志；不利结果也留在报告里。

---

## 先看这 5 个

| # | 仓库 | 是什么 | 一个硬数字 |
|---|---|---|---|
| 1 | [rag-agent-redteam-lab](https://github.com/1ouxilisi/rag-agent-redteam-lab) | RAG + Agent 间接注入红队靶场 + 可接入的 `rag-guard` 防护包（24 变体 × 8 档防御 × 18 轮 × 4 个本地模型） | 无防御 **117/240 = 48.8%** → 白名单 / 叠层 / 读侧脱敏 **0%**；每格 Wilson 95% CI + Fisher 检验 |
| 2 | [llmsec](https://github.com/1ouxilisi/llmsec) | LLM / Agent 安全护栏 + 运行时代理 + 哈希链审计（纯标准库） | **652** 项 selftest；13 轮留出集 A/B，第 13 轮裸模型攻破 **14/16 → 0/16** |
| 3 | [llm-serving-bench](https://github.com/1ouxilisi/llm-serving-bench) | OpenAI 兼容 LLM 推理服务的流式压测与回归门禁：TTFT / TPOT / ITL / 吞吐 / SLO goodput / 重试 / 截断 | **102** tests；CUDA Graph 峰值 **254.9** vs eager **45.5 output tok/s**（RTX 5060 Laptop 8GB / Qwen2.5-0.5B） |
| 4 | [spruce-rag-qa](https://github.com/1ouxilisi/spruce-rag-qa) | 文档问答：Qdrant + BM25 + bge-small-zh + RRF、引用、LLM 前拒答 | 60 题 Recall@5 **46/46**、MRR@5 **0.989**、13 tests |
| 5 | [ai-security-agent-platform](https://github.com/1ouxilisi/ai-security-agent-platform) | AI 安全评测平台：LLM 7 类攻击 / APK 3 类检查 / Solidity 静态分析 | 7 个路由模块、**46** 条路由装饰器；**6 star / 2 fork** |

**按岗位看**：LLM 评测 / Coding Agent 评测题 / AI 安全 → [eval.html](https://1ouxilisi.github.io/eval.html)｜数据分析 → [retail-business-analysis](https://github.com/1ouxilisi/retail-business-analysis)｜电气 / 电力 → [citygrid](https://github.com/1ouxilisi/citygrid)｜AI 应用 / Agent / RAG → [spruce-rag-qa](https://github.com/1ouxilisi/spruce-rag-qa)｜安全红队 → [rag-agent-redteam-lab](https://github.com/1ouxilisi/rag-agent-redteam-lab)

**三条主线**：A · AI 应用 / Agent / RAG（对外主推）｜B · LLM 安全与评测（差异化）｜C · 工业 / EDA（长期差异化）

---

## 主线仓库

### A · AI 应用 / Agent / RAG
- **[spruce-rag-qa](https://github.com/1ouxilisi/spruce-rag-qa)** · **[taskpilot-langgraph-agent](https://github.com/1ouxilisi/taskpilot-langgraph-agent)** — 文档问答 / 多工具 Agent：引用与拒答、只读 SQL、邮件审批门、SQLite 断点
- **[leadflow-ai-automation](https://github.com/1ouxilisi/leadflow-ai-automation)** — 邮件 → 结构化线索 → CRM：置信度路由、幂等、死信重放；30/30
- **[framepilot-vision-agent](https://github.com/1ouxilisi/framepilot-vision-agent)** — 图文对话 + MP4 帧流 Agent（OpenCV 抽帧 + Qwen3-VL + SQLite 时间线）
- **[rag-demo-api](https://github.com/1ouxilisi/rag-demo-api)** — FastAPI RAG 内核：BM25 + bge-m3、两级拒答、引用支持检查、32 tests + CI 检索门禁
- **[knowledge-desk](https://github.com/1ouxilisi/knowledge-desk)** — FastAPI + React 知识台：混合检索、引用、Agent 工具、四角色校验

### B · LLM 安全与评测
- **rag-agent-redteam-lab** · **llmsec** · **ai-security-agent-platform** — 见上
- **[terminal-bench-tinyinfer](https://github.com/1ouxilisi/terminal-bench-tinyinfer)** · **[terminal-bench-torch](https://github.com/1ouxilisi/terminal-bench-torch)** — CPU-only 评测题：可见 / 隐藏测试、防作弊判卷器、baseline → golden
- **[livestream-compliance-guard](https://github.com/1ouxilisi/livestream-compliance-guard)** — 直播电商合规判定引擎：25 条规则、327 tests、95 条评测高危召回 100% / 干净误报 0%；MCP + REST
- **[aigoat-45labs-defense-ladder](https://github.com/1ouxilisi/aigoat-45labs-defense-ladder)** — AIGoat 45 lab 防守梯度矩阵：同一 payload 只切 L0/L1/L2；L2 仅 **1/45** 漏网
- **[app-privacy-checker](https://github.com/1ouxilisi/app-privacy-checker)** — Android APK / iOS IPA 隐私静态检查：119 条规则、973 tests

### C · 工业 / EDA
- **[triton-operator-portfolio](https://github.com/1ouxilisi/triton-operator-portfolio)** — 7 个手写 Triton LLM 算子；21/21 通过，fp32 最大误差 ≤ 9.54e-7
- **[sha256-openlane-tapeout](https://github.com/1ouxilisi/sha256-openlane-tapeout)** — SHA-256 加速器 sky130A / OpenLane 流片 v1–v4；218 类 DRC 为 0
- **[citygrid](https://github.com/1ouxilisi/citygrid)** — 城市配电网参数化规划：337 tests、IEC 60909 短路
- **[powerline-inspection](https://github.com/1ouxilisi/powerline-inspection)** — 电力线路无人机巡检 MVP：YOLO11n mAP50 0.961，77 tests
- **[plc-robot-cell](https://github.com/1ouxilisi/plc-robot-cell)** — PLC × SCARA 柔性分拣单元（10 ms 扫描周期）

> 完整仓库列表见 GitHub Repositories；旧 demo 与探索性项目不在首页展开。

---

## 我能接什么 What I take on

- **RAG / Agent 交付**：入库切分、引用溯源、拒答阈值、审批门、验收用例、使用说明。
- **评测集 / 题集**：真实场景出题、参考答案、Rubric / GSB 分层、对抗样本与回归基线。
- **红队与边界测试**：拒答失败坏例单独成组，正负对照，不只报通过率。
- **多模态 / 视觉**：Qwen3-VL 图文问答、OpenCV 抽帧、YOLO11n 目标检测、ONNX 部署。
- **全栈落地**：FastAPI 后端 + React / Vue 前端、SQLite / MySQL / Redis、Docker 部署。
- **AI 算子 / 推理内核**：Triton kernel 实现、数值对齐、GPU 性能分析与调优。

## 技术与边界 Stack & boundaries

**会**：Python / PyTorch / Triton / CUDA、FastAPI、LangGraph / LangChain、MCP、RAG（BM25 + bge-m3 + RRF / Qdrant）、评测体系（rubric / 双 judge / CI 门禁）、Prompt Injection / OWASP LLM Top 10、QLoRA 微调、ONNX / OpenCV / YOLO11n / Qwen3-VL、React / TypeScript / Vue3 / Node / MySQL / SQLite / Redis、Docker / Linux / GitHub Actions CI、MuJoCo / IEC 60909、OpenLane / OpenROAD。  
**不做**：模型训练与算法研究（微调可做，训练不做）；不承诺“过审 / 合规 / 准确率 100%”，只交付风险提示、改写建议与可复核的分项结论。

---

发现对不上的地方，直接开 issue，我会改。联系方式：GitHub Issues 优先，或 1401360873@qq.com

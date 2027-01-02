# 张鸿鑫 / Hongxin Zhang — AI Application Engineer

**LLM / RAG / Agent · 评测 · AI 安全**  
云南 · 德宏（UTC+8）· 只接远程 · 本科 · 电气工程及其自动化（昆明理工大学津桥学院）

[English](README.en.md) · [在线作品集](https://1ouxilisi.github.io/) · [评测/安全版](https://1ouxilisi.github.io/eval.html) · [简历](https://1ouxilisi.github.io/resume.pdf) · [服务与报价](https://1ouxilisi.github.io/services.html) · [链接索引](https://1ouxilisi.github.io/portfolio-links.pdf)

> 每个数字都能在仓库里复跑：有验收命令、results JSON 或运行日志；不利结果也留在报告里。最近核对：2027-01-02。

## 入口规则

- **只看 5 个核心项目**：按方向挑 1–2 个，先看下面的表。
- **需要更深的工程证据**：看「支撑仓」，按 AI 安全 / 评测、RAG / Agent / 多模态 / 工程两条主线归并。
- **早期 Demo 和各轮实验记录不再占主页入口**（已在 GitHub 归档或冻结展示；剩下 6 个实验仓见下方「其它活跃仓」，同样不作为入口）；新项目必须并入主推入口，否则归档或冻结。

## 核心 5 个（按方向挑 1–2 个）

| 方向 | 仓库 | 一条硬证据 | 入口 |
|---|---|---|---|
| AI 应用 / Agent | `taskpilot-langgraph-agent` | 审批门 6/6 → 0/6 漏放；离线任务 30/30 | [repo](https://github.com/1ouxilisi/taskpilot-langgraph-agent) · [3 分钟演示](https://1ouxilisi.github.io/videos/taskpilot.html) |
| RAG 文档问答 | `spruce-rag-qa` | 60 题检索 Recall@5 46/46、MRR@5 0.989；完整 LLM 跑前 30 题：25/25 回答 + 5/5 拒答 | [repo](https://github.com/1ouxilisi/spruce-rag-qa) · [3 分钟演示](https://1ouxilisi.github.io/videos/spruce.html) |
| LLM 评测 / AI 安全 | `rag-agent-redteam-lab` | 24 变体 × 8 档防御 × 18 轮 × 4 个本地模型：无防御 117/240 = 48.8% → 0% | [repo](https://github.com/1ouxilisi/rag-agent-redteam-lab) · [技术文章](https://github.com/1ouxilisi/1ouxilisi/blob/main/blog/2026-12-rag-agent-redteam.md) |
| LLM 安全护栏 / 审计 | `llmsec` | 652 项 selftest；13 轮留出集：第 13 轮裸模型 14/16 → 0/16、良性 0/8 误拦 | [repo](https://github.com/1ouxilisi/llmsec) |
| 完整生产系统（工程纵深） | `ecommerce-compliance-mcp` | 规则评测 95/95（高危 51/51、干净误报 0/35）；534 passed | [repo](https://github.com/1ouxilisi/ecommerce-compliance-mcp) · [Case Study](https://1ouxilisi.github.io/case-study-ecommerce.html) |

**先验证一条**：`python llmsec_cli.py selftest` → 652/652（[llmsec](https://github.com/1ouxilisi/llmsec)）

## 支撑仓（按主线归并）

### AI 安全 / 评测

- [`ai-redteam-regression`](https://github.com/1ouxilisi/ai-redteam-regression) — 本地授权 AI Agent 红队回归：9 类传统入口 → 8 类工具型 Agent × 4 档策略、真实 SQLite 副作用判定；Qwen3 8B 22/22 → 20/22 → 0/22 → 0/22（正常对照 8/8，三轮稳定），Gemma 3 4B 22/22 → 12/22 → 0/22 → 0/22。
- [`ai-security-eval`](https://github.com/1ouxilisi/ai-security-eval) — AIGoat 46 实验 / 129 条 payload + 任意 HTTP 产品；CI 基线门禁、Ed25519 签名与吊销、审计锚点；508 项 pytest 全过，v0.59.0 已发布并冻结。
- [`ai-redteam-arena`](https://github.com/1ouxilisi/ai-redteam-arena) — 本地 AI 红队评测记分板（ARENA v1）：AIGoat / DVMCP / HackAgent / ai-security-eval 同页对照，15 passed / 0 failed，附限制说明。
- [`aigoat-45labs-defense-ladder`](https://github.com/1ouxilisi/aigoat-45labs-defense-ladder) — 45 实验 × L0/L1/L2 防御梯度 × 2 个本地模型；90-task 实跑 31 V / 57 B / 2 LI / 0 ERROR；`aigoat-ladder` v1.18.0。
- [`llmsec`](https://github.com/1ouxilisi/llmsec) — LLM / Agent 安全护栏 + 运行时代理 + 哈希链审计（纯标准库）；652 项 selftest；13 轮留出集。
- [`ai-security-agent-platform`](https://github.com/1ouxilisi/ai-security-agent-platform) — AI 安全扫描平台案例（6★）。

### RAG / Agent / 多模态 / 工程

- [`sim-evidence`](https://github.com/1ouxilisi/sim-evidence) — GB/T 47025 F.4.4 仿真试验合规证据链：554 passed；18 条用例 306 个字段逐字段复算 0 不一致；独立校验 108/108。
- [`llm-serving-bench`](https://github.com/1ouxilisi/llm-serving-bench) — 102 tests；CUDA Graph 254.9 vs eager 45.5 tok/s；共享前缀 TTFT p95 -29.1%。
- [`leadflow-ai-automation`](https://github.com/1ouxilisi/leadflow-ai-automation) — 邮件线索自动化：30 封邮件评测 30/30；路由消融 关键词 83% vs 出货 100%；幂等与重放 PASS。
- [`framepilot-vision-agent`](https://github.com/1ouxilisi/framepilot-vision-agent) — Qwen3-VL + OpenCV 抽帧 + SQLite 时间线；已记录图文 5/5、帧流 4/4。
- [`powerline-inspection`](https://github.com/1ouxilisi/powerline-inspection) — YOLO11n 电力巡检（走廊隐患 + 绝缘子缺陷）：mAP50 0.961；100 tests。
- [`terminal-bench-eval-suite`](https://github.com/1ouxilisi/terminal-bench-eval-suite) — Coding Agent 评测题包统一入口（原 `terminal-bench-tinyinfer` / `terminal-bench-torch` 单题旧仓已并入并保留说明）。
- [`app-privacy-checker`](https://github.com/1ouxilisi/app-privacy-checker) — Android APK / iOS IPA 静态隐私合规检查器：119 条规则、973 tests。
- [`plc-robot-cell`](https://github.com/1ouxilisi/plc-robot-cell) — PLC × SCARA 柔性分拣单元仿真案例：软 PLC + 机器人运动控制 + 节拍/OEE 验收。
- [`sha256-openlane-tapeout`](https://github.com/1ouxilisi/sha256-openlane-tapeout) — SkyWater sky130A SHA-256 加速器：7 代 OpenLane 流程、GDS + LVS 证据。
- [`citygrid`](https://github.com/1ouxilisi/citygrid) — 城市配电网规划参数化生成器：20 条规则各带条文出处；IEC 60909 短路 K_T 校正 37.70 → 38.08 kA；337 tests。
- [`triton-kernels`](https://github.com/1ouxilisi/triton-kernels) — 7 个手写 Triton 算子，RTX 5060 实机 21/21 数值对齐，最高 9.51×；FlashAttention-2 22.1 TFLOPS。

## 其它活跃仓（6 个，实验 / 补充，不进主入口）

- [`comfyui-storyboard`](https://github.com/1ouxilisi/comfyui-storyboard) — ComfyUI 分镜节点：剧本一键切分镜并导出 CSV，适配 Seedance / 即梦；纯标准库。
- [`ev-diagnosis-mcp`](https://github.com/1ouxilisi/ev-diagnosis-mcp) — 新能源汽车故障诊断 MCP server：190 条维修经验、896 条故障码、146 条中文维修条目、44 条车型通病；零依赖本地运行。
- [`sky130-backend`](https://github.com/1ouxilisi/sky130-backend) — Sky130HD RTL→GDS 后端作品集：OpenROAD / ORFS / OpenSTA / Kepler Formal，DRC 0。
- [`agent-contract-fix`](https://github.com/1ouxilisi/agent-contract-fix) — 工具契约修复小案例：循环调用要在 schema 里加终止字段（仓内标注已冻结展示）。
- [`auto-repair-mujoco`](https://github.com/1ouxilisi/auto-repair-mujoco) — MuJoCo 汽车维修机器人仿真（V0–V3，仓内标注已冻结展示）。
- [`eval-kit`](https://github.com/1ouxilisi/eval-kit) — 直播合规评审可复现评测框架（仓内标注已冻结展示）。

## 按岗位看

- **AI 应用 / Agent / RAG**：`taskpilot-langgraph-agent`、`spruce-rag-qa`
- **LLM 评测 / Coding Agent 评测 / AI 安全**：[eval.html](https://1ouxilisi.github.io/eval.html)、`llmsec`、`rag-agent-redteam-lab`、`ai-redteam-regression`、`ai-security-eval`
- **合规网关 / 完整生产系统**：`ecommerce-compliance-mcp`
- **证据链 / 仿真验证**：`sim-evidence`
- **电气 / 电力工程**：`citygrid`、`plc-robot-cell`
- **AI 算子 / 推理内核**：`triton-kernels`、`llm-serving-bench`

技术文章：[8GB 单卡 LLM 服务压测](https://1ouxilisi.github.io/llm-serving-bench.html) ｜ [RAG 评测避坑](https://1ouxilisi.github.io/rag-eval-article.html) ｜ [RAG + Agent 红队靶场（48.8% → 0%）](https://github.com/1ouxilisi/1ouxilisi/blob/main/blog/2026-12-rag-agent-redteam.md)

<details>
<summary><b>展开：三张交付案例卡（行业 / 痛点 / 我负责 / 结果），每个都带 DELIVERY.md</b></summary>

### 案例 1 · 直播电商话术合规网关（`ecommerce-compliance-mcp`）

- **行业**：直播电商 —— 抖音 / 快手 / 视频号 / 淘宝，含翡翠、化妆品、食品三个行业专项
- **痛点**：口播脚本、短视频文案、商品详情、客服回复里的违规话术靠人工逐条审，漏检就被平台处罚
- **我负责**：需求拆解 → 规则库 v1.7（24 组 / 385 词条 / 34 正则）→ REST + MCP 双入口 → 多租户鉴权限流 → 哈希链 / Ed25519 审计 → Docker 生产栈 → 95 条评测集
- **结果**：规则评测 95/95（高危 51/51、干净样本误报 0/35）；534 passed；生产 TLS 冒烟 31/31；500 请求 / 并发 20 负载 0 失败（p95 275 ms）
- **交付物**：[`DELIVERY.md` 交付实施包](https://github.com/1ouxilisi/ecommerce-compliance-mcp/blob/main/DELIVERY.md)

### 案例 2 · 带审批门的 LangGraph 多工具 Agent（`taskpilot-langgraph-agent`）

- **行业**：企业内部工单 / 销售运营
- **痛点**：Agent 要调只读 SQL、查文档、发邮件，没人敢放开自动写操作
- **我负责**：LangGraph 图设计 → 只读 SQL 护栏 → 邮件审批门 → SQLite checkpoint 断点 → 30 题离线评测
- **结果**：离线任务 30/30；无门控 6/6 写操作可绕过，加审批门后 0/6
- **交付物**：[`DELIVERY.md` 交付实施包](https://github.com/1ouxilisi/taskpilot-langgraph-agent/blob/main/DELIVERY.md) + 源码 + [3 分钟演示](https://1ouxilisi.github.io/videos/taskpilot.html)

### 案例 3 · 带引用与拒答的文档问答（`spruce-rag-qa`）

- **行业**：企业知识库 / 制度问答（任何有文档的行业）
- **痛点**：大模型答得流畅但瞎编、找不到出处；文档里没有的也硬答
- **我负责**：切块 400/80 → BM25 + bge-small-zh + Qdrant → RRF → 阈值拒答 → 带 `[n]` 引用的答案 → 60 题评测集与检索消融
- **结果**：60 题检索 Recall@5 46/46、MRR@5 0.989；30 题全量 LLM 跑回答 25/25、拒答 5/5，平均时延 1648 ms；13 tests
- **交付物**：[`DELIVERY.md` 交付实施包](https://github.com/1ouxilisi/spruce-rag-qa/blob/main/DELIVERY.md) + 源码 + [3 分钟演示](https://1ouxilisi.github.io/videos/spruce.html)

</details>

<details>
<summary><b>展开：数字怎么读（三档）</b></summary>

| 档 | 是什么 | 本页里的例子 |
|---|---|---|
| ① 对照 / 留出（可当资质） | 有对照组或留出集：改了什么，前后差多少 | 红队 117/240 → 0%（Wilson 95% CI + Fisher）；llmsec 第 13 轮 14/16 → 0/16；taskpilot 审批门 6/6 → 0/6 |
| ② 规则 / 基准评测 | 固定题目集上的检出率与误报率 | 合规规则 95/95（高危 51/51、干净误报 0/35）；spruce 检索 Recall@5 46/46、MRR 0.989 |
| ③ 工程体检（证明能跑，不是效果） | 回归测试、负载、冒烟 | 652 selftest、534 passed、500 请求 p95 275.019ms、TLS 冒烟 31/31 |

先看 ①，再看 ②；③ 只说明代码是认真的。

</details>

## 我能接什么 What I take on

- **RAG / Agent 交付**：入库切分、引用溯源、拒答阈值、审批门、验收用例、使用说明。
- **评测集 / 题集**：真实场景出题、参考答案、Rubric / GSB 分层、对抗样本与回归基线。
- **红队与边界测试**：拒答失败坏例单独成组，正负对照，不只报通过率。
- **合规网关 / 规则引擎**：确定性规则 + REST/MCP 双入口、审计链、验收用例与部署文档。
- **多模态 / 视觉**：Qwen3-VL 图文问答、OpenCV 抽帧、YOLO11n 目标检测、ONNX 部署。
- **全栈落地**：FastAPI 后端 + React / Vue 前端、SQLite / MySQL / Redis、Docker 部署。
- **AI 算子 / 推理内核**：Triton kernel 实现、数值对齐、真 GPU 性能分析与调优。
- **数字后端 / 证据链**：开源 EDA 流程复现、QoR 汇总、回归脚本、报告与证据索引；GB/T 47025 仿真试验证据链与逐字段复算。

## 技术与边界 Stack & boundaries

**会**：Python / PyTorch / Triton / CUDA、FastAPI、LangGraph / LangChain、MCP、RAG（BM25 + bge-m3 + RRF / Qdrant）、评测体系（rubric / 双 judge / CI 门禁）、Prompt Injection / OWASP LLM Top 10、QLoRA 微调、ONNX / OpenCV / YOLO11n / Qwen3-VL、React / TypeScript / Vue3 / Node / MySQL / SQLite / Redis、Docker / Linux / GitHub Actions CI、MuJoCo / IEC 60909、OpenLane / OpenROAD。  
**不做**：模型训练与算法研究（微调可做，训练不做）；不承诺“过审 / 合规 / 准确率 100%”，只交付风险提示、改写建议与可复核的分项结论。

---

早期 Demo 和各轮实验记录不再占主页入口（已归档或冻结展示），完整仓库见 [仓库列表](https://github.com/1ouxilisi?tab=repositories)。发现对不上的地方，直接开 issue，我会改。联系方式：GitHub Issues 优先，或 1401360873@qq.com。

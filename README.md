**张鸿鑫 / Hongxin Zhang — AI Application Engineer｜LLM / RAG / Agent · 评测 · AI 安全**  
云南 · 德宏（UTC+8）· 只接远程 · 本科 · 电气工程及其自动化（昆明理工大学津桥学院）

**English version** → [README.en.md](https://github.com/1ouxilisi/1ouxilisi/blob/main/README.en.md)  
**在线作品集** → https://1ouxilisi.github.io/ · **评测/安全版** → https://1ouxilisi.github.io/eval.html · **简历** → https://1ouxilisi.github.io/resume.pdf · **服务与报价** → https://1ouxilisi.github.io/services.html · **链接索引** → https://1ouxilisi.github.io/portfolio-links.pdf

> 每个数字都能在仓库里复跑：有验收命令、results JSON 或运行日志；不利结果也留在报告里。最近核对：2027-01-01。

> **直接看证据**：[ecommerce 一页 Case Study](https://1ouxilisi.github.io/case-study-ecommerce.html) ｜ [TaskPilot 3 分钟演示](https://1ouxilisi.github.io/videos/taskpilot.html) ｜ [Spruce 3 分钟演示](https://1ouxilisi.github.io/videos/spruce.html)
> **技术文章**：[8GB 单卡 LLM 服务压测](https://1ouxilisi.github.io/llm-serving-bench.html) ｜ [RAG 评测避坑](https://1ouxilisi.github.io/rag-eval-article.html) ｜ [RAG + Agent 红队靶场（48.8% → 0%）](https://github.com/1ouxilisi/1ouxilisi/blob/main/blog/2026-12-rag-agent-redteam.md)

---

## 交付案例（「行业 / 痛点 / 我负责 / 结果」四件套，每个都带 DELIVERY.md）

### 案例 1 · 直播电商话术合规网关（`ecommerce-compliance-mcp`）

- **行业**：直播电商 —— 抖音 / 快手 / 视频号 / 淘宝，含翡翠、化妆品、食品三个行业专项
- **痛点**：口播脚本、短视频文案、商品详情、客服回复里的违规话术靠人工逐条审，漏检就被平台处罚
- **我负责**：需求拆解 → 规则库 v1.7（24 组 / 385 词条 / 34 正则，对应《广告法》与四平台公开规则）→ REST + MCP 双入口 → 多租户鉴权限流 → 哈希链 / Ed25519 审计 → Docker 生产栈 → 95 条评测集
- **结果**：规则评测 95/95（高危 51/51、干净样本误报 0/35）；534 passed；生产 TLS 冒烟 31/31；500 请求 / 并发 20 负载 0 失败（p95 275 ms）
- **交付物**：[`DELIVERY.md` 交付实施包](https://github.com/1ouxilisi/ecommerce-compliance-mcp/blob/main/DELIVERY.md)（30 分钟部署 / 交付物清单 / 验收标准 / 培训手册）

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

---

## 先看什么（按岗位选 2 个，另加 1 个工程纵深）

### A · 投 AI 应用 / Agent / RAG

| 仓库 | 是什么 | 一条硬证据 |
|---|---|---|
| [taskpilot-langgraph-agent](https://github.com/1ouxilisi/taskpilot-langgraph-agent) | LangGraph 多工具 Agent：只读 SQL、文档检索、邮件审批门、SQLite 断点 | 离线任务 **30/30**；无门控 6/6 写操作可绕过，加入审批门后 **0/6** 漏放 |
| [spruce-rag-qa](https://github.com/1ouxilisi/spruce-rag-qa) | 文档问答：Qdrant + BM25 + bge-small-zh + RRF、引用、LLM 前拒答 | 60 题检索 Recall@5 **46/46**、MRR@5 **0.989**；完整 LLM 跑前 30 题：25/25 回答 + 5/5 拒答；13 tests |

### B · 投 LLM 评测 / AI 安全

| 仓库 | 是什么 | 一条硬证据 |
|---|---|---|
| [rag-agent-redteam-lab](https://github.com/1ouxilisi/rag-agent-redteam-lab) | RAG + Agent 间接注入红队靶场 + `rag-guard` 生产防护包 | 24 变体 × 8 档防御 × 18 轮 × 4 个本地模型：无防御 **117/240 = 48.8%** → 白名单 / 叠层 / 读侧脱敏 **0%**；Wilson 95% CI + Fisher 检验；v1.22.0 / rag-guard v1.22.0（RBAC 访问控制与管理后台权限矩阵（8 项原子权限、viewer/auditor/operator/admin 角色）、轻量管理后台与审计/校验 API、SQLite WAL 集群高可用状态（节点/租约选主/分布式限流/防重放/审计锚点）、第三方 SIEM 转发（CEF/LEEF/Syslog/JSON，增量检查点与重试）、审计事件滑动窗口告警与 HMAC-SHA256 签名 Webhook、OIDC/SSO 单点登录网关、MCP 资源/提示词/资源模板/补全/初始化握手、分页清单与资源订阅及服务端 sampling/logging/elicitation/roots 回调、通用通知、JSON-RPC 错误通道防护与访问白名单、等保 2.0 三级映射证据报告、审计防篡改哈希链；403 离线测试、705 条对抗 fuzz） |
| [llmsec](https://github.com/1ouxilisi/llmsec) | LLM / Agent 安全护栏 + 运行时代理 + 哈希链审计（纯标准库） | **652** 项 selftest；**13 轮**留出集，第 13 轮裸模型 **14/16 → 0/16**；良性 0/8 误拦；1 条攻击规则未拦但模型自行拒绝 |

### C · 一个完整生产系统（工程纵深）

| 仓库 | 是什么 | 一条硬证据 |
|---|---|---|
| [ecommerce-compliance-mcp](https://github.com/1ouxilisi/ecommerce-compliance-mcp) | 直播电商话术合规网关：确定性规则（24 组 / 385 词条 / 34 正则）+ REST/MCP + 防篡改审计链 + 见证 / 透明日志 + 共享 SQLite 限流与失败关闭；v0.32.0 新增外部见证钉住检查点单调推进与滞后观测，延续 v0.31.0 只读钉住检查点、v0.30.0 外部见证检查点（独立 /witness 卷、与锚链逐条同构、整链回滚检出）、v0.29.0 追加式单调锚链、v0.28.0 Ed25519 签名与密钥轮换/吊销、v0.27.0 持久化跨进程同步、v0.26.0 运行时暂停/恢复、v0.25.0 运行历史与恢复观测、v0.24.0 随机抖动与指数退避、v0.23.0 统一锁超时预算、v0.22.0 有界锁等待、v0.21.0 调度健康看门狗，以及段数 / 字节预算 / 年龄保留、签名保留清单与启动期收敛 | 规则评测 **95/95**（高危 51/51、干净误报 0/35）；**534 passed**；生产 TLS 冒烟 **31/31**；外部见证实机验收 **17/17**；500 请求 / 并发 20 负载 **0 失败**，p95 **275.019ms**、80.92 req/s |

**数字怎么读（三档，别混着看）**

| 档 | 是什么 | 本页里的例子 |
|---|---|---|
| ① 对照 / 留出（可当资质） | 有对照组或留出集：改了什么，前后差多少 | 红队 117/240 → 0%（Wilson 95% CI + Fisher）；llmsec 第 13 轮 14/16 → 0/16；taskpilot 审批门 6/6 → 0/6 |
| ② 规则 / 基准评测 | 固定题目集上的检出率与误报率 | 合规规则 95/95（高危 51/51、干净误报 0/35）；spruce 检索 Recall@5 46/46、MRR 0.989 |
| ③ 工程体检（证明能跑，不是效果） | 回归测试、负载、冒烟 | 652 selftest、534 passed、500 请求 p95 275.019ms、TLS 冒烟 31/31 |

先看 ①，再看 ②；③ 只说明代码是认真的。

**先验证一条**：`python llmsec_cli.py selftest`（652/652）；更多评测 / 安全证据见 [eval.html](https://1ouxilisi.github.io/eval.html)。

**其余主推**：**`sim-evidence`（新公开）**——GB/T 47025 F.4.4 仿真试验合规证据链工具：**554 passed**；18 条用例 306 个字段逐字段复算 **0 不一致**；独立校验 **108/108**；每条条款标注证据层级（帧 / 采样 / 自报 / 配置）——[GitHub](https://github.com/1ouxilisi/sim-evidence) · [Gitee](https://gitee.com/beyond-invincibility/sim-evidence)。· `llm-serving-bench`（102 tests；CUDA Graph 254.9 vs eager 45.5 tok/s；共享前缀 TTFT p95 -29.1%）· `terminal-bench-tinyinfer` / `terminal-bench-torch`（Coding Agent 评测题）· `triton-kernels`（7 个手写 Triton 算子，真 GPU 实测）· `citygrid`（337 tests，IEC 60909）。

**按岗位看**：LLM 评测 / Coding Agent 评测题 / AI 安全 → [eval.html](https://1ouxilisi.github.io/eval.html)｜AI 应用 / Agent / RAG → [spruce-rag-qa](https://github.com/1ouxilisi/spruce-rag-qa)｜合规网关 → [ecommerce-compliance-mcp](https://github.com/1ouxilisi/ecommerce-compliance-mcp)｜证据链 / 仿真验证 → [sim-evidence](https://github.com/1ouxilisi/sim-evidence)｜电气 / 电力 → [citygrid](https://github.com/1ouxilisi/citygrid)

**三条主线**：A · AI 应用 / Agent / RAG（对外主推）｜B · LLM 安全与评测（差异化）｜C · 合规网关 / 工业与 EDA（工程纵深，不占首屏）

其余仓库（含已归档的早期 demo）不逐条列出，统一见 [仓库列表](https://github.com/1ouxilisi?tab=repositories)。

---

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

发现对不上的地方，直接开 issue，我会改。联系方式：GitHub Issues 优先，或 1401360873@qq.com

**Hongxin Zhang — AI Application Engineer · Digital IC Backend Portfolio (OpenROAD / ORFS)** · Yunnan, China (UTC+8) · remote-only

Portfolio (evidence, screenshots, and stated limits) → **https://1ouxilisi.github.io/**

What I take on, how long, how much, how it gets accepted → **https://1ouxilisi.github.io/services.html**

## Featured: Digital IC Backend Portfolio (OpenROAD / ORFS)

- **[digital-backend-portfolio](https://github.com/1ouxilisi/digital-backend-portfolio)** — reproducible sky130hd block-level RTL→GDS work: original `stream_mac` RTL, two RTL versions, Icarus regression **2,007 checks / 0 errors**, **7 OpenROAD/ORFS runs** (utilization sweep, clock sweep, 6 ns timing ECO), full GDS/DEF/SPEF/netlist artifacts, raw logs, per-run evidence, CSV/JSON QoR, figures, scripts, and a 9-page Chinese report.
- **Selected results:** baseline 20 ns worst setup slack **+12.91 ns**, **0 DRC / 0 antenna / 0 hold**, Kepler LEC PASS; 8 ns worst slack **+0.91 ns**; 6 ns ECO improves worst slack **−0.08 ns → +0.07 ns**, 0 setup violations, logic area **+7.2%**, latency **2→3 cycles**, II=1.
- **Boundary stated in repo:** open-source sky130hd / ORFS only — not commercial tapeout, not a 3-year full-time replacement; the ECO is RTL-level pipeline retiming, not post-route metal-only ECO. [Full Chinese report (PDF)](https://github.com/1ouxilisi/digital-backend-portfolio/blob/main/reports/Portfolio_Report_zh.pdf)

## Featured projects (AI application engineering)

- **spruce-rag-qa** — document Q&A with hybrid retrieval, citations and pre-LLM refusal: 60-question eval: Recall@5 46/46 = 100%, MRR@5 0.989 (ablation: BM25-only 0.973, dense-only 0.964); real-LLM eval (30q): 25/25 answerable questions correct, 5/5 refusals; 13 tests passed · [case study](https://github.com/1ouxilisi/spruce-rag-qa/blob/main/CASE_STUDY.md)
- **taskpilot-langgraph-agent** — LangGraph agent with approval gate and SQLite checkpoints: 30-task eval 30/30; safety-gate ablation: no gate runs 6/6 writes unapproved, gate + reject 0/6 writes; API token + per-thread resume token, atomic resume lock, real SMTP delivery when configured; 20 tests passed · [case study](https://github.com/1ouxilisi/taskpilot-langgraph-agent/blob/main/CASE_STUDY.md)
- **leadflow-ai-automation** — inbound email → validated lead → CRM with confidence routing, idempotency and dead-letter replay: 30-email eval 30/30; router ablation: keyword baseline 83% vs shipped 100%; required secrets, WAL + atomic claims, SMTP notifications and external CRM webhook export; 22 tests passed · [case study](https://github.com/1ouxilisi/leadflow-ai-automation/blob/main/CASE_STUDY.md)
- **framepilot-vision-agent** — image chat + MP4 video frame-stream agent: OpenCV samples an uploaded MP4, Qwen3-VL observations go into a SQLite timeline with timestamped grounded answers; eval set expanded to 10 image cases + 8 stream questions; recorded real VLM eval 5/5 image QA, 4/4 stream QA; OCR + regex baseline 8/10; Dify DSL locally verified on Dify 1.16.1 + Ollama `qwen3-vl:4b` + Coze blueprint; 12 tests passed · [English README](https://github.com/1ouxilisi/framepilot-vision-agent/blob/main/README.en.md) · [case study](https://github.com/1ouxilisi/framepilot-vision-agent/blob/main/CASE_STUDY.md)

Other engineering work (adjacent, supporting, or non-AI): [livestream-compliance-guard](https://github.com/1ouxilisi/livestream-compliance-guard) (274 tests) · [rag-retrieval-benchmark-demo](https://github.com/1ouxilisi/rag-retrieval-benchmark-demo) (retrieval ablation) · [app-privacy-checker](https://github.com/1ouxilisi/app-privacy-checker) (973 tests) · [citygrid](https://github.com/1ouxilisi/citygrid) (333 tests) · [sha256-openlane-tapeout](https://github.com/1ouxilisi/sha256-openlane-tapeout) (hardware/RTL-to-GDS, non-AI).

Every number is traceable to logs and verification JSON in the repo. Issues welcome.

## Featured: runnable AI application projects

Four end-to-end projects with real-LLM evaluation, tests, GitHub Actions, Docker, and Streamlit UI screenshots.

### 1. Spruce RAG Q&A — document answers with citations

![Spruce RAG UI](assets/spruce-rag.png)

Ask questions over a folder of documents; get answers with numbered source citations, and a refusal when the documents don't contain the answer.

- **Retrieval:** Qdrant dense vectors + BM25 + RRF fusion, `bge-small-zh-v1.5` embeddings, similarity-based pre-LLM refusal
- **Measured:** 60-question eval (46 answerable / 14 unanswerable): Recall@5 46/46 = 100%, MRR@5 0.989; retrieval ablation: BM25-only MRR 0.973, dense-only 0.964, hybrid 0.989 (Hit@1 45/46); real-LLM eval on the 30-question set: answer accuracy 25/25, refusal 5/5; `pytest` 13 passed (API auth, bounds, rate limit, timeout mapping)
- **Stack:** Python · Qdrant · BM25 · FastAPI · Streamlit
- [Code](https://github.com/1ouxilisi/spruce-rag-qa) · [Demo](https://modelscope.cn/studios/hongxin123/spruce-rag-demo) · [Video](https://1ouxilisi.github.io/videos/spruce.html) · [Ablation](https://github.com/1ouxilisi/spruce-rag-qa/blob/main/results/ablation.md) · [Case study](https://github.com/1ouxilisi/spruce-rag-qa/blob/main/CASE_STUDY.md)

### 2. TaskPilot — LangGraph agent with human approval

![TaskPilot UI](assets/taskpilot-agent.png)

Give it a one-line task; it plans, calls tools (doc search, read-only SQL, email), and **pauses for human approval before any write action**.

- **Guardrails:** LangGraph `interrupt()` approval gate, read-only SQL guard, step cap, retry + full tool trace; API token + per-thread resume token, in-process resume lock, strict decision enum
- **Persistence:** SQLite checkpoints — a pending approval survives an API/UI process restart
- **Measured:** 30-task eval (24 read-only / 6 approval): offline 30/30; safety-gate ablation — no gate executes 6/6 writes unapproved, gate + reject executes 0/6 writes, gate + approve 30/30; real-LLM eval (original 10 tasks): 10/10 tasks, 10/10 approval gate, expected facts 10/10; `pytest` 20 passed
- **Stack:** Python · LangGraph · FastAPI · SQLite · Streamlit
- [Code](https://github.com/1ouxilisi/taskpilot-langgraph-agent) · [Demo](https://modelscope.cn/studios/hongxin123/taskpilot-demo) · [Video](https://1ouxilisi.github.io/videos/taskpilot.html) · [Ablation](https://github.com/1ouxilisi/taskpilot-langgraph-agent/blob/main/results/ablation.md) · [Case study](https://github.com/1ouxilisi/taskpilot-langgraph-agent/blob/main/CASE_STUDY.md)

### 3. LeadFlow — inbound email → validated lead → CRM

![LeadFlow UI](assets/leadflow.png)

Inbound lead emails hit a webhook; an LLM extracts validated JSON, high-confidence leads sync automatically, low-confidence ones go to human review, failures go to a dead-letter queue with replay.

- **Reliability:** Pydantic validation, confidence routing, SQLite idempotency (duplicate emails never create duplicate leads), atomic review decisions, dead-letter replay with atomic claim + retry count
- **Security & integrations:** required-by-default webhook secret and API token (503 until configured), request bounds + rate limit, Lark/Slack/generic webhooks, optional SMTP email + CRM webhook export, importable n8n workflow with secret header
- **Measured:** 30-email eval (15 auto / 10 review / 5 dead-letter): offline 30/30; router ablation — keyword baseline 83% (78% auto precision), always-auto 67%, shipped 100%; threshold sweep 0.50 → 87%, 0.70 → 100%, 0.85 → 83%; real-LLM eval on 10 emails: 10/10; idempotency PASS; dead-letter replay PASS; `pytest` 22 passed (incl. concurrency races)
- **Stack:** Python · FastAPI · Pydantic · SQLite · Streamlit · n8n
- [Code](https://github.com/1ouxilisi/leadflow-ai-automation) · [Demo](https://modelscope.cn/studios/hongxin123/leadflow-demo) · [Video](https://1ouxilisi.github.io/videos/leadflow.html) · [Ablation](https://github.com/1ouxilisi/leadflow-ai-automation/blob/main/results/ablation.md) · [Case study](https://github.com/1ouxilisi/leadflow-ai-automation/blob/main/CASE_STUDY.md)

### 4. FramePilot — image chat + video frame-stream agent

Image Q&A and frame-stream understanding with grounding and refusal when the image or stream does not contain the answer.

- **Vision pipeline:** OpenAI-compatible VLM client (data URL / http URL / local path / raw base64), strict "not shown in image" replies, structured frame observations
- **Video ingestion:** OpenCV decodes MP4/MOV/WebM and samples frames at a fixed interval into JPEG data URLs; API endpoint and Streamlit uploader included
- **Stream timeline:** SQLite frame store keyed by `(timestamp_s, source)`, time-window queries, timestamped grounded answers (`grounded` flag)
- **Measured:** eval set expanded to 10 image cases + 8 stream questions; recorded real VLM eval `Qwen/Qwen3-VL-8B-Instruct` + `DeepSeek-V4.1-Flash` (original 5 cards + 4 questions): 5/5 image QA, 3 frames decoded from a 25s MP4 + 4/4 stream QA; tesseract OCR + regex baseline 8/10; `pytest` 12 passed
- **Low-code assets:** Dify 0.3.0 `advanced-chat` DSL using `sys.query` / `sys.files` (structure-tested in pytest; locally imported and verified on Dify 1.16.1 + Ollama `qwen3-vl:4b`, 2/2 checks) and a Coze node-level workflow blueprint (unverified on hosted Coze)
- **Stack:** Python · FastAPI · Streamlit · SQLite · Qwen3-VL
- [Code](https://github.com/1ouxilisi/framepilot-vision-agent) · [English README](https://github.com/1ouxilisi/framepilot-vision-agent/blob/main/README.en.md) · [Ablation](https://github.com/1ouxilisi/framepilot-vision-agent/blob/main/results/ablation.md) · [Case study](https://github.com/1ouxilisi/framepilot-vision-agent/blob/main/CASE_STUDY.md)

---
中文详细版见下。

---
# 张鸿鑫 · 欧西

**AI 应用工程｜RAG / Agent 落地｜评测与效果量化**

只做远程（UTC+8，可长期稳定投入）。一句话概括：**把大模型放进有规则的行业，再用可复跑的评测证明它真的有效。**

作品集 → https://1ouxilisi.github.io/ ｜ 作品集 PDF → https://1ouxilisi.github.io/portfolio-2026-12.pdf ｜ 简历 → https://1ouxilisi.github.io/resume.pdf ｜ 服务与报价 → https://1ouxilisi.github.io/services.html

---

## 精选：四个 AI 应用项目（30 秒能看完）

### 1. [spruce-rag-qa](https://github.com/1ouxilisi/spruce-rag-qa)
**带引用与拒答的文档问答** — Qdrant 向量 + BM25 + RRF 融合检索；先判拒答再调 LLM；FastAPI 接口有必填 token、输入边界、限流与超时映射。

`13` 项 pytest｜60 题评测 Recall@5 `46/46`、MRR@5 `0.989`（BM25 0.973 / Dense 0.964）｜真实 LLM 30 题答题 `25/25`、拒答 `5/5`｜[案例](https://github.com/1ouxilisi/spruce-rag-qa/blob/main/CASE_STUDY.md)
[Demo](https://modelscope.cn/studios/hongxin123/spruce-rag-demo) · [Video](https://1ouxilisi.github.io/videos/spruce.html)

### 2. [taskpilot-langgraph-agent](https://github.com/1ouxilisi/taskpilot-langgraph-agent)
**带人工审批关卡的 LangGraph 多工具 Agent** — 只读 SQL 守卫、步数上限、重试与完整工具轨迹；审批中断可跨进程恢复，API 用逐线程 resume token 和锁防重复恢复；配置 SMTP 后可真实发信。

`20` 项 pytest｜30 条任务评测 `30/30`｜门控消融：无门控 6/6 写操作未审批、拒绝路径 0/6｜真实 LLM（10 条）`10/10`｜覆盖率 `85%`｜[案例](https://github.com/1ouxilisi/taskpilot-langgraph-agent/blob/main/CASE_STUDY.md)
[Demo](https://modelscope.cn/studios/hongxin123/taskpilot-demo) · [Video](https://1ouxilisi.github.io/videos/taskpilot.html)

### 3. [leadflow-ai-automation](https://github.com/1ouxilisi/leadflow-ai-automation)
**入站邮件 → 校验线索 → CRM 自动化** — 置信度路由、SQLite WAL 幂等、原子审批与死信重放；可选真实 SMTP 通知和外部 CRM webhook 导出，失败留审计事件。

`22` 项 pytest（含并发竞争）｜30 封邮件评测 `30/30`｜消融：关键词基线 83% vs 出货 100%｜幂等与重放 PASS｜[案例](https://github.com/1ouxilisi/leadflow-ai-automation/blob/main/CASE_STUDY.md)
[Demo](https://modelscope.cn/studios/hongxin123/leadflow-demo) · [Video](https://1ouxilisi.github.io/videos/leadflow.html)

### 4. [framepilot-vision-agent](https://github.com/1ouxilisi/framepilot-vision-agent)
**图文问答 + MP4 视频帧流 Agent** — OpenCV 真实抽帧，Qwen3-VL 观测写入 SQLite 时间线并按时间戳作答；附 Dify DSL 与扣子节点级工作流清单。

`12` 项 pytest｜评测集 10 图 + 8 题｜真实 VLM 记录图文 `5/5`、帧流 `4/4`｜OCR 基线 `8/10`｜[English README](https://github.com/1ouxilisi/framepilot-vision-agent/blob/main/README.en.md)｜[案例](https://github.com/1ouxilisi/framepilot-vision-agent/blob/main/CASE_STUDY.md)

<details>
<summary><b>其他工程背景（非 AI 主线 / 补充材料）</b></summary>

### 1. [livestream-compliance-guard](https://github.com/1ouxilisi/livestream-compliance-guard)
**直播电商实时合规引擎（MCP 服务）** — 广告法红线、虚假宣传、诱导性话术的实时拦截。

`17` 个职责分离模块（规则层 / LLM 层 / 管线 / 聚合 / 审计 / 租户骨架）｜`274` 项回归（pytest）｜`95` 条评测集（良性 40 / 对抗 55）｜`6` 类降级路径｜规则层零依赖，LLM 层可整体关闭
高危检出 100%、干净文本误报 0；P95 9.89 ms、145 句/秒

> 看这个能判断：业务规则、模型输出、审计留痕能不能同时管住，且模型挂了服务不挂。

### 2. [rag-retrieval-benchmark-demo](https://github.com/1ouxilisi/rag-retrieval-benchmark-demo)
**30 题三路检索基准（vector / BM25 / hybrid RRF）** — 12 份文档、32 个块，按术语型、口语改写型、混合型各 10 题分组。

实测（Top-3）：口语改写题 **BM25 70% / MRR 0.533**，向量 **100% / 0.900**；融合把召回从 90% 拉回 100%，但把口语题 MRR 稀释到 0.833。28 组权重扫描最优 MRR 0.950，**与单路向量持平**——所以结论写的是"融合保下限、不抬上限"，不是"融合更好"。

> 看这个能判断：会不会设计有区分度的评测，敢不敢报对自己不利的结论。

### 3. [sha256-openlane-tapeout](https://github.com/1ouxilisi/sha256-openlane-tapeout)
**SkyWater sky130A 上的 SHA-256 加速器，RTL → GDS 全开源流程** — 0.4096 mm²、55.56 MHz @ 25–100 °C、11,475 cells。

`218` 类 DRC 全 0，**每次 DRC 都带正对照**（同 deck 故意违规立刻报 1 条，证明不是空跑）｜21 个制造层双路径 GDS XOR 全 0｜LVS `Circuits match uniquely`

> 看这个能判断：一个数字要能被别人复核到什么程度，以及"没做成的部分"（v1–v4 时序未收敛，−40 °C 需 19.46 ns）会不会老实写在页面上。

### 4. [app-privacy-checker](https://github.com/1ouxilisi/app-privacy-checker)

**Android APK / iOS IPA 的隐私合规静态自查** — 119 条规则、7 种报告格式、973 项测试，每条结论都能定位到证据所在文件。

**先看成品**：[一份真实报告](https://1ouxilisi.github.io/samples/fdroid-report.html)——扫的是开源 F-Droid 客户端（13 MB），28 项发现、25 条声明权限，没有手改，末尾附复现命令。

迭代了 32 个版本。做这个的过程中最重要的一个判断是：**"读不到"和"不存在"必须分开写**。App Store 分发的 IPA 带 FairPlay 加密（Mach-O 头 `LC_ENCRYPTION_INFO` 的 `cryptid = 1`，`__TEXT` 段是密文），直接 strings / grep 出来的全是随机字节。很多工具在这里会报"没有 SDK""没有隐私政策链接"，实际是读不到。所以字符串类规则全部标"需解密包"，结论降级，而不是报缺失。

> 看这个能判断：静态分析里最容易犯的那个错——把工具扫不到当成目标不存在——有没有被当成工程上的一等公民处理，而不是写在文档角落里。

---

### 附：AI 安全测试
[ai-security-agent-platform](https://github.com/1ouxilisi/ai-security-agent-platform) — LLM / 移动端 / 智能合约安全测试平台，按 OWASP LLM Top 10 组织用例；对 Qwen2.5-7B 实测 3 Critical / 7 High / 15 Low，截图在作品集里。

---

### [citygrid](https://github.com/1ouxilisi/citygrid)（非 AI 主线，工程密度最高）

**城市配电网规划的规范校核** — 20 条 GB/DL 条文写成代码（单算例适用 19 条），`333` 项测试，输出四份可签字的交付物。给一个新区参数：用地面积、分区负荷密度、主变配置 → 出 220/110kV 站数容量、10kV 回数、短路与容载比校核、投资估算与图纸。

每条结论带条文号；不合规就报偏差、给整改路径，并按**站址级 / 设备级 / 参数级**分代价排序——这个排序不是技术分类，是审批路径，客户拿去开会的顺序就是它。

最近两版补的是证据不是功能：20 个真实城市的公开数据合规基线（结论是**公开数据在「主变容量」这步断掉**，覆盖率只有 15–30%）；规则变更检测（算例指纹 = 参数 + 规则库摘要 + 代码版本，规则一收紧，直接报出哪条结论从通过翻成不通过）。

> 看这个能判断：一条规范从条文到可审计判定，中间那几步会不会走完；不合格的敢不敢主动列成一张表交给客户。

一页说明：[中文](https://github.com/1ouxilisi/citygrid/blob/main/docs/one-pager-zh.md) · [English](https://github.com/1ouxilisi/citygrid/blob/main/docs/one-pager-en.md)

---

</details>

---

## 行业落地（两个真实规则域）

- **[ev-diagnosis-mcp](https://github.com/1ouxilisi/ev-diagnosis-mcp) / [auto-aftermarket-agent](https://github.com/1ouxilisi/auto-aftermarket-agent)** — 新能源车故障诊断：**146 条故障码**，每条 12 个字段（现象 / 原因 / 排查顺序 / 价格区间 / 工时 / 应急建议），配客服 SOP 与二手电车验车 SOP。
- **[jade-live-script](https://github.com/1ouxilisi/jade-live-script)** — 翡翠直播话术与合规：8 个知识模块，其中 **16 条广告法红线**可直接用于数字人客服的拒答口径。

---

## 岗位方向

RAG / Agent 工程 · 评测体系与效果量化 · LLM 合规与降级设计 · 私有化与离线部署 · 行业知识库产品化

---

<details>
<summary><b>附录：完整证据、边界与能力清单（展开看）</b></summary>

### 芯片线细节

SkyWater sky130A 工艺、OpenLane 1.1.1，单 die 周期 18 ns。同一份 GDS（40,666,588 字节，sha256 `89cda760…`）上的复核：

| 分项 | 结果 |
|---|---|
| KLayout signoff DRC | 218 个规则类、0 条；正对照同 deck 立刻报 1 条 |
| 金属密度 | li1 / m1–m5 六层空孔率 0.4991–0.9716，全部在阈值以上、0 条 |
| LVS | Magic 提取网表对 OpenROAD 网表，`Circuits match uniquely`（实例数与端口数随展平层级变化，口径见项目站点） |
| 天线 | 复检先报 39 net / 49 pin（不是 0），三轮压到 0 / 0，另起进程独立复检仍 0 / 0 |
| GDS XOR | 两条独立 stream-out 路径展平后逐层异或，`TOTAL_DIFF=0` |

**边界也写在页面上**：天线归零那版没有重跑 RCX + 三 corner STA，时序结论属于上一版，不能顺延；ctsfix3 那版只做到"STA 三 corner 全 MET"，LVS / 天线 / DRC / DRV 五列是 `-1`（没跑，不是 0）。

所以这里没有"signoff 通过"，只有分项列出、每项能追到行号的结论。被推翻的旧写法保留、用"此处更正"标出，不覆盖。

- 项目站点：<https://1ouxilisi.github.io/sha256-openlane-tapeout/>

### AI 应用线细节

**内容风险审核引擎**：规则层 20 条规则 / 31 组替换，可组合、可扩展，词表以插件包接入，不改代码就能新增领域；评测层 274 项回归 + 95 条评测集（良性 40 判"不该误报"、对抗 55 判"必须抓到"），分层 rubric，两侧同时达标才放行；交付 6 个 MCP 工具，输出风险等级、命中词高亮、改写建议与复检结果。

**LLM 应用四件套**：RAG 问答（spruce-rag-qa，60 题、混合检索 MRR 0.989）/ LangGraph 审批 Agent（taskpilot-langgraph-agent，30 条任务、门控消融）/ LeadFlow 线索自动化（30 封邮件、路由消融）/ FramePilot 图文与视频帧流智能体（OpenCV 从 MP4 真实抽帧，评测集 10 图 + 8 题、OCR 基线 8/10，12 项 pytest，附在本地 Dify 1.16.1 自部署实测通过的 Dify DSL 与扣子节点级工作流清单，含 English README）。每个仓库都有 1 页英文 CASE_STUDY.md。

**RAG 交付五件套**（切分 / 溯源 / 拒答阈值 / 验收用例 / 一页说明）：<https://github.com/1ouxilisi/private-rag-knowledge-base>
**带 eval report 的问答助手**：<https://github.com/1ouxilisi/rag-knowledge-assistant-demo>

**微调与小工具**：
- Qwen2.5-0.5B 健康问答 LoRA（训练 / 权重合并 / 本地 OpenAI 兼容推理，附评测集）<https://github.com/1ouxilisi/health-qa-lora-demo>
- 分镜工作台：粘贴小说 10 秒切成场次镜头，导出 CSV，纯规则、单文件、不联网 <https://github.com/1ouxilisi/storyboard-toolkit>
- 同一套规则做成 ComfyUI 节点 <https://github.com/1ouxilisi/comfyui-storyboard>

**行业知识库样例**：销售接待与异议处理助手（价格类、承诺类强制转人工，11 道知识题 + 4 道拒答题实测全对）；新能源车问答助手（LoRA + RAG，车型实体校验 + 意图关键词 + 相似度阈值三重兜底）。

### 我能承接什么

- **评测集 / 题集构建**：真实场景出题、写参考答案、设计评分维度（Rubric / GSB 分层），对抗样本与回归基线一起交
- **红队与边界测试**：把"该拒答却没拒"的坏例单独列组，做正负对照，不只报一个通过率
- **Agent / MCP 链路复现与定位**：工具调用链能逐步重放，出错能指到工具与参数
- **RAG 交付**：入库切分、引用溯源、拒答阈值、验收用例、使用说明，固定五件

### 技术栈与边界

**会**：Python / FastAPI、规则与词表工程、评测体系（用例设计 / 红队变体 / 指标口径 / 对比报告）、RAG、Agent / MCP、QLoRA 微调、Docker / Linux / CI、Node.js / MySQL

**不做**：模型训练与算法研究（微调可做，训练不做）；不承诺"过审 / 合规 / 准确率 100%"，只交付风险提示、改写建议与可复核的分项结论

</details>

---

## 怎么核实

上面每个数字都能指到仓库里的文件、日志或 verification JSON；结论有口径的地方，我把口径写在结论旁边，**包括对我自己不利的那些**。

发现对不上的地方，直接开 issue，我会改。

联系方式：GitHub Issues 优先，或 1401360873@qq.com（简历 PDF 首页也有微信）

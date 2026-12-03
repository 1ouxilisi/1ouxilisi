# 张鸿鑫 · 欧西

**AI 应用工程 · 评测集构建 · Rubric 评分设计 · Agent 工具链路**

把"好不好"拆成可判分的规则和用例——我做的是可复跑的评测工程：有判分口径、有对抗样本、有回归基线，交付时附回溯凭证，不留"看着挺像"的半成品。

只做远程，UTC+8，可长期稳定投入。
邮箱：1401360873@qq.com｜作品集：<https://1ouxilisi.github.io/sha256-openlane-tapeout/portfolio.pdf>

---

## 一、两条线，用同一套方法

一条是**硬件**：一个人、一台笔记本、零成本，把一颗芯片从 RTL 走到 GDS，然后要求页面上的每个数字都能指到证据文件的某一行。

一条是**AI 应用**：把大模型做成能离线跑、能复现、能交付的东西——评测集、RAG、Agent / Skill 编排、QLoRA 微调、私有化部署。

两条线的共同点不是技术栈，是**结论必须能被别人独立复核**。

### 按需求直接看

| 对方关心什么 | 直接给哪个证据 |
|---|---|
| 评测集 / 出题 / Rubric 设计 | [rag-retrieval-benchmark-demo](https://github.com/1ouxilisi/rag-retrieval-benchmark-demo)：同一批查询、同一套标注，vector / BM25 / hybrid RRF 三路比 Recall@3、MRR@3 |
| 企业级交付与验收文档 | [private-rag-knowledge-base](https://github.com/1ouxilisi/private-rag-knowledge-base)：部署脚本、健康检查、部署手册、SOW、交接清单五件套 |
| 工程软件 · 系统仿真与物理验证 | [sha256-openlane-tapeout](https://github.com/1ouxilisi/sha256-openlane-tapeout)：218 类 DRC 全 0、LVS 34,289 实例 / 94 端口、GDS XOR `TOTAL_DIFF=0` |
| Agent / MCP 工具链路 | [ev-diagnosis-mcp](https://github.com/1ouxilisi/ev-diagnosis-mcp)：故障码查询、结构化诊断、经验检索，出错能定位到工具与参数 |
| 内容风控与拒答口径 | [livestream-compliance-guard](https://github.com/1ouxilisi/livestream-compliance-guard)：232 项回归 + 95 条评测集，双侧达标才放行 |

---

## 二、芯片线：SHA-256 加速器（RTL → GDS 全开源流程）

SkyWater sky130A 工艺、OpenLane 1.1.1，单 die 周期 18 ns。同一份 GDS（40,666,588 字节，sha256 `89cda760…`）上完成的复核：

| 分项 | 结果 |
|---|---|
| KLayout signoff DRC | 218 个规则类、0 条；正对照同 deck 立刻报 1 条，证明不是空跑 |
| 金属密度 | li1 / m1–m5 六层空孔率 0.4991–0.9716，全部在阈值之上、0 条 |
| LVS | Magic 提取网表对 OpenROAD 网表，`Circuits match uniquely`，两侧 34,289 实例、94 端口 |
| 天线 | 复检先报 39 net / 49 pin（不是 0），三轮压到 0 / 0，另起进程独立复检仍 0 / 0 |
| GDS XOR | 两条独立 stream-out 路径展平后逐层异或，`TOTAL_DIFF=0` |

- 项目站点：<https://1ouxilisi.github.io/sha256-openlane-tapeout/>
- 仓库：<https://github.com/1ouxilisi/sha256-openlane-tapeout>

**边界也写在页面上**：天线归零那版没有重跑 RCX + 三 corner STA，时序结论属于上一版，不能顺延；ctsfix3 那版只做到"STA 三 corner 全 MET"，LVS / 天线 / DRC / DRV 五列是 `-1`（没跑，不是 0）；LVS 实例数比上一版 +107，未逐条追到单元级，照写不抹平。

所以这里没有"signoff 通过"，只有分项列出、每项能追到行号的结论。被推翻的旧写法保留、用"此处更正"标出，不覆盖。

---

## 三、AI 应用线：评测工程 + RAG + Agent 链路

### 1. 内容风险审核引擎（评测集与拒答口径的主证据）

- 规则层：20 条规则 / 31 组替换，可组合、可扩展，词表以插件包接入，不改代码就能新增一个领域
- 评测层：**232 项回归用例 + 95 条评测集**（良性 40 判"不该误报"、对抗 55 判"必须抓到"），分层 rubric，两侧同时达标才算过
- 指标：高危检出 100%、干净文本误报 0；P95 9.89 ms、145 句/秒；pytest 232 项全绿，可当场复跑
- 交付：6 个 MCP 工具，Agent 可直接调用；输出风险等级、命中词高亮、改写建议与复检结果
- 仓库：<https://github.com/1ouxilisi/livestream-compliance-guard>

### 2. RAG 检索评测：vector / BM25 / hybrid RRF 对比

同一批查询、同一套标注，三种检索策略横向比 Recall@3 与 MRR@3，输出可复现的对比报告——不是"感觉混合检索更好"，是给出数字和坏例。

- 仓库：<https://github.com/1ouxilisi/rag-retrieval-benchmark-demo>
- 配套交付模板（切分 / 溯源 / 拒答阈值 / 验收用例 / 一页说明五件套）：<https://github.com/1ouxilisi/private-rag-knowledge-base>
- 带 eval report 的问答助手：<https://github.com/1ouxilisi/rag-knowledge-assistant-demo>

### 3. MCP / Agent 链路

- **新能源汽车故障诊断 MCP server**：故障码查询、结构化诊断、车型通病与维修经验检索，零依赖、本地可跑 —— 链路里哪一步出错能定位到具体工具与参数　<https://github.com/1ouxilisi/ev-diagnosis-mcp>
- **Agent 编排**：工具调用含重试、降级、失败可回溯；OpenAI 兼容接口接入；本地模型推理与调用成本的核算口径

### 4. 微调与小工具

- **Qwen2.5-0.5B 健康问答 LoRA**：训练、权重合并、本地 OpenAI 兼容推理，附评测集　<https://github.com/1ouxilisi/health-qa-lora-demo>
- **分镜工作台**：粘贴一段小说，10 秒切成场次和镜头（景别 / 运镜 / 时长 / 画面描述 / 中文提示词 / 台词），导出 CSV 喂给出图模型，纯规则引擎、单文件 HTML、不联网、不上传　<https://github.com/1ouxilisi/storyboard-toolkit>
- **ComfyUI-Storyboard**：同一套规则做成 ComfyUI 节点，纯标准库零依赖　<https://github.com/1ouxilisi/comfyui-storyboard>

### 5. 垂直行业知识库落地样例

同一套 RAG 骨架换成行业语料就能用，区别在口径约束和拒答边界：

- **销售接待与异议处理话术助手**：接待流程、报价规范、异议应对入库，价格类与承诺类问题强制转人工，11 道知识题 + 4 道拒答题实测全对　<https://github.com/1ouxilisi/sales-script-rag-demo>
- **新能源汽车问答助手（LoRA + RAG）**：基座 LoRA 对齐语气与术语，RAG 供知识，车型实体校验 + 意图关键词 + 相似度阈值三重兜底；52 次提交，A10 24G 实测跑通　<https://gitee.com/beyond-invincibility/ev-car-rag-bot>

---

## 四、我能承接什么

- **评测集 / 题集构建**：真实场景出题、写参考答案、设计评分维度（Rubric / GSB 分层），对抗样本与回归基线一起交
- **红队与边界测试**：把"该拒答却没拒"的坏例单独列成组，做正负对照，不只报一个通过率
- **Agent / MCP 链路复现与定位**：把工具调用链写到能逐步重放，出错能指到工具与参数
- **RAG 交付**：文档入库切分、引用溯源、拒答阈值、验收用例、使用说明，固定五件交付物

## 五、技术栈与边界

**会**：Python / FastAPI、规则与词表工程、评测体系（用例设计 / 红队变体 / 指标口径 / 对比报告）、RAG、Agent / MCP、QLoRA 微调、Docker / Linux / CI、Node.js / MySQL

**不做**：模型训练与算法研究（微调可做，训练不做）；不承诺"过审 / 合规 / 准确率 100%"，只交付风险提示、改写建议与可复核的分项结论

---

联系方式：GitHub Issues 优先，或邮件 1401360873@qq.com

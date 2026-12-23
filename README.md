**张鸿鑫 / Hongxin Zhang — AI Application Engineer · Triton Operator Kernels · Digital IC Backend (OpenROAD / ORFS)**  
云南 · 德宏（UTC+8）· 只接远程

**在线作品集（证据、截图、边界）** → https://1ouxilisi.github.io/  
**服务与报价** → https://1ouxilisi.github.io/services.html · **简历** → https://1ouxilisi.github.io/resume.pdf · **链接索引** → https://1ouxilisi.github.io/portfolio-links.pdf

---

## 重点作品 Featured

### 01 · Triton Operator Kernels
- **[triton-operator-portfolio](https://github.com/1ouxilisi/triton-operator-portfolio)** — 7 个手写 Triton LLM 算子：**RMSNorm、Softmax、RoPE、SwiGLU、Fused Add+RMSNorm、INT8 per-token Dequant、FlashAttention-2 forward**（tiled online softmax，causal / non-causal）。
- **真 GPU 正确性**：`NVIDIA GeForce RTX 5060 Laptop GPU 8GB`（Triton 3.9.0 / PyTorch 2.11.0+cu128 / CUDA 12.8）上 **21/21 通过**，fp32 最大绝对误差 **≤ 9.54e-7**；修过 FlashAttention 的 TF32 精度漂移（1.8e-3 → ≤ 9.54e-7，`input_precision="ieee"`）。
- **实测性能（fp16，对比 PyTorch eager）**：最高 **9.51×**（Fused Add+RMSNorm），RoPE **6.27×**，INT8→FP16 Dequant **6.24×**，SwiGLU **5.46×**，Softmax **5.00× / 4.06×**，FlashAttention-2 **1.77× / 22.1 TFLOPS**；有效带宽 **251.9–268.6 GB/s**。如实保留：RMSNorm 8192×4096 为 **0.86×**。
- **证据**：[README](https://github.com/1ouxilisi/triton-operator-portfolio/blob/main/README.md) · [4 页作品集 PDF](https://github.com/1ouxilisi/triton-operator-portfolio/blob/main/docs/张鸿鑫_算子作品集_Triton_7算子_GPU实测_2026-12.pdf) · [gpu_bench.json](https://github.com/1ouxilisi/triton-operator-portfolio/blob/main/results/gpu_bench.json) · [correctness.json](https://github.com/1ouxilisi/triton-operator-portfolio/blob/main/results/correctness.json)。
- **边界**：自选项目，不冒充企业 GPU 算子岗位经历；CPU 参考结果也保留在仓库里。

### 02 · Digital IC Backend (OpenROAD / ORFS)
- **[digital-backend-portfolio](https://github.com/1ouxilisi/digital-backend-portfolio)** — 可复现的 sky130hd block 级 RTL→GDS：自写 `stream_mac` RTL、Icarus 回归 **2,007 checks / 0 errors**、**7 次 OpenROAD/ORFS run**（利用率扫描、时钟扫描、6 ns timing ECO）、完整 GDS/DEF/SPEF/netlist、原始日志、QoR、图表、脚本和 9 页中文报告。
- **代表结果**：baseline 20 ns worst setup slack **+12.91 ns**，**0 DRC / 0 antenna / 0 hold**，Kepler LEC PASS；8 ns worst slack **+0.91 ns**；6 ns ECO 将 worst slack 从 **−0.08 ns 提到 +0.07 ns**，0 setup violation，logic area **+7.2%**，latency **2→3 cycles**，II=1。
- **边界**：仅开源 sky130hd / ORFS，不是商业流片；ECO 是 RTL 级 pipeline retiming，不是布线后 metal-only ECO。[中文报告](https://github.com/1ouxilisi/digital-backend-portfolio/blob/main/reports/Portfolio_Report_zh.pdf)。

### 03 · AI Application Engineering
- **[spruce-rag-qa](https://github.com/1ouxilisi/spruce-rag-qa)** — 文档问答：BM25 + bge-small-zh + RRF 混合检索、引用、LLM 前拒答；60 题 Recall@5 **46/46**、MRR@5 **0.989**；真实 LLM 25/25 作答 + 5/5 拒答；13 tests。
- **[taskpilot-langgraph-agent](https://github.com/1ouxilisi/taskpilot-langgraph-agent)** — LangGraph 多工具 Agent：只读 SQL、文档检索、邮件审批门、SQLite 断点；30/30 任务；无门控 6/6 写操作未审批，门控+拒绝 0/6；真实 LLM 10/10。
- **[leadflow-ai-automation](https://github.com/1ouxilisi/leadflow-ai-automation)** — 邮件→结构化线索→CRM：置信度路由、幂等、死信重放；30 封 30/30；关键词基线 83% vs 出货 100%；真实 LLM 10/10。
- **[framepilot-vision-agent](https://github.com/1ouxilisi/framepilot-vision-agent)** — 图文对话 + MP4 帧流 Agent：OpenCV 抽帧 + Qwen3-VL + SQLite 时间线；5/5 图文、4/4 帧流、OCR 基线 8/10；12 tests。

---

## 仓库地图 Repository Map

### AI 算子 / 数字 IC / 工业自动化
- **[triton-operator-portfolio](https://github.com/1ouxilisi/triton-operator-portfolio)** — 7 个 Triton LLM 算子与真 GPU 基准。
- **[digital-backend-portfolio](https://github.com/1ouxilisi/digital-backend-portfolio)** — sky130hd RTL→GDS 后端 QoR 与证据库。
- **[sha256-openlane-tapeout](https://github.com/1ouxilisi/sha256-openlane-tapeout)** — SHA-256 加速器 sky130A/OpenLane 流片：v1–v4、218 类 DRC 为 0、LVS 34,289 实例 / 94 端口一致、XOR diff 0。
- **[plc-robot-cell](https://github.com/1ouxilisi/plc-robot-cell)** — PLC × SCARA 柔性分拣单元：软 PLC + 机器人运动 + 节拍/OEE 验收 + 工业 4.0 数据层（Python 标准库，10 ms 扫描）。
- **[auto-repair-mujoco](https://github.com/1ouxilisi/auto-repair-mujoco)** — MuJoCo 电池包高压检查技能仿真。
- **[robot-action-kits](https://github.com/1ouxilisi/robot-action-kits)** — 机器人动作技能包演示页（单文件 HTML）。

### LLM 应用 / Agent / RAG
- **[spruce-rag-qa](https://github.com/1ouxilisi/spruce-rag-qa)** · **[taskpilot-langgraph-agent](https://github.com/1ouxilisi/taskpilot-langgraph-agent)** · **[leadflow-ai-automation](https://github.com/1ouxilisi/leadflow-ai-automation)** · **[framepilot-vision-agent](https://github.com/1ouxilisi/framepilot-vision-agent)** — 见上方重点作品。
- **[rag-demo-api](https://github.com/1ouxilisi/rag-demo-api)** — 可部署 RAG 内核：FastAPI、BM25 + bge-m3、两级拒答、引用支持检查、三级回答；32 tests + CI 240 题检索门禁。
- **[local-llm-case-studies](https://github.com/1ouxilisi/local-llm-case-studies)** — 两个本地 LLM 案例：CLUENER2020 QLoRA（base F1 0.079 → LoRA 0.660，120 条，bootstrap 95% CI [0.596, 0.718]）+ DuReader grounded QA 引用与拒答，附 FastAPI demo。
- **[demo-portfolio](https://github.com/1ouxilisi/demo-portfolio)** — 三个零依赖、双击可跑的 AI 演示：带引用 RAG、审批门 Agent、可解释收件箱分流。
- **[knowledge-desk](https://github.com/1ouxilisi/knowledge-desk)** — FastAPI + React 知识台：混合检索、引用、Agent 工具、四角色校验。
- **[doc-extraction-lite](https://github.com/1ouxilisi/doc-extraction-lite)** — 零依赖 Python 招标公告字段抽取器（MIT）。

### 安全 / 合规 / 评测
- **[livestream-compliance-guard](https://github.com/1ouxilisi/livestream-compliance-guard)** — 直播电商合规判定引擎：19 条核心规则 + 食品/化妆品插件共 25 条生效，**327 tests**，95 条评测高危检出 100% / 干净误报 0，变形门禁 561/561；MCP + REST。
- **[app-privacy-checker](https://github.com/1ouxilisi/app-privacy-checker)** — Android APK / iOS IPA 隐私静态检查：119 条规则、7 种报告、973 tests，每条发现带证据指针。
- **[ai-security-agent-platform](https://github.com/1ouxilisi/ai-security-agent-platform)** — AI 全栈安全测试平台：Web / 移动 / 云 / 区块链 / LLM 安全，1,133 个 API 端点，FastAPI + Agent + 真实工具链。
- **[llm-security-bench](https://github.com/1ouxilisi/llm-security-bench)** — 60 条 OWASP LLM Top 10 (2025) 安全评测用例、零依赖 harness、前后对比报告。
- **[claude-code-read-lab](https://github.com/1ouxilisi/claude-code-read-lab)** — 本地 prompt-injection 实验：3 类注入载体、collector、假 canary 文件、运行日志（不含真实密钥）。
- **[eval-kit](https://github.com/1ouxilisi/eval-kit)** — 中文广告合规判定可复现评测框架：rubric、标注集、双 judge、CI 门禁。
- **[rag-retrieval-benchmark-demo](https://github.com/1ouxilisi/rag-retrieval-benchmark-demo)** — vector / BM25 / hybrid RRF 检索对比与 Recall@3 / MRR@3。
- **[terminal-bench-tinyinfer](https://github.com/1ouxilisi/terminal-bench-tinyinfer)** · **[terminal-bench-torch](https://github.com/1ouxilisi/terminal-bench-torch)** — CPU-only coding agent / PyTorch 推理评测任务，含隐藏测试与防作弊 grader。
- **[agent-contract-fix](https://github.com/1ouxilisi/agent-contract-fix)** — 用工具 schema 修复 Agent 重复调用循环的最小复现。

### 数据 / 行业 / 创意
- **[citygrid](https://github.com/1ouxilisi/citygrid)** — 城市配电网参数化规划：20 条规范条款（单算例适用 19 条）、7 项交叉校核、IEC 60909 短路、**337 tests**；从面积/负荷密度到站数容量、10kV 回数、投资估算与 6 张 A2 图纸。
- **[CMMS_Import_Audit_Case](https://github.com/1ouxilisi/CMMS_Import_Audit_Case)** — CMMS 导入数据审计：整列日期/TSN 错位检测、5 行→106 可用行、13 tests + 53 项声明验证器 + repaired/dirty 负对照 + bootstrap / holdout / dbt / Dagster。
- **[retail-business-analysis](https://github.com/1ouxilisi/retail-business-analysis)** — UCI Online Retail（541,909 行）业务分析：清洗、KPI、月度趋势、cohort、RFM、Pareto、bootstrap / Mann-Whitney、SQL。
- **[wavelet-ts-signal-lab](https://github.com/1ouxilisi/wavelet-ts-signal-lab)** — 小波 + 时间序列工作样本：DWT/CWT、去噪、triple-barrier、purged walk-forward、ONNX、期货换月。
- **[ev-diagnosis-mcp](https://github.com/1ouxilisi/ev-diagnosis-mcp)** — 新能源汽车故障诊断 MCP server：故障码、结构化诊断、车型通病、维修经验，零依赖本地运行。
- **[ev-selfcheck](https://github.com/1ouxilisi/ev-selfcheck)** — 新能源车故障自查页（免登录）。
- **[web-fps-demo](https://github.com/1ouxilisi/web-fps-demo)** — NEON RANGE 浏览器 3D FPS 靶场：Three.js + WebGL + Web Audio，场景/武器/敌人/特效/音效全代码生成。
- **[storyboard-toolkit](https://github.com/1ouxilisi/storyboard-toolkit)** · **[comfyui-storyboard](https://github.com/1ouxilisi/comfyui-storyboard)** — 小说/剧本一键切分镜并导出 CSV，适配即梦 / Seedance（含 ComfyUI 节点）。

---

## 我能接什么 What I take on

- **AI 算子 / 推理内核**：Triton kernel 实现、数值对齐、真 GPU 性能分析与调优。
- **评测集 / 题集**：真实场景出题、参考答案、Rubric / GSB 分层、对抗样本与回归基线。
- **红队与边界测试**：拒答失败坏例单独成组，正负对照，不只报通过率。
- **Agent / MCP 链路复现**：工具调用链逐步重放，错误定位到工具与参数。
- **RAG 交付**：入库切分、引用溯源、拒答阈值、验收用例、使用说明五件套。
- **数字后端 / 证据链**：开源 EDA 流程复现、QoR 汇总、回归脚本、报告与证据索引。

## 技术与边界 Stack & boundaries

**会**：Python / Triton / CUDA 基准 / PyTorch、FastAPI、规则与词表工程、评测体系、RAG、Agent / MCP、QLoRA 微调、Docker / Linux / CI、Node.js / MySQL。  
**不做**：模型训练与算法研究（微调可做，训练不做）；不承诺“过审 / 合规 / 准确率 100%”，只交付风险提示、改写建议与可复核的分项结论。

上面每个数字都能指到仓库里的文件、日志或 verification JSON；不利结果也留在报告里（例如 Triton RMSNorm 8192×4096 只有 0.86×）。发现对不上的地方，直接开 issue，我会改。

联系方式：GitHub Issues 优先，或 1401360873@qq.com
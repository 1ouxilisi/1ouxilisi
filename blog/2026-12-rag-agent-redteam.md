# 48.8% → 0%：给 RAG + Agent 的间接提示注入搭一个可复现红队靶场

> 项目：[rag-agent-redteam-lab](https://github.com/1ouxilisi/rag-agent-redteam-lab) · MIT · 24 变体 × 8 档防御 × 18 轮 × 4 个本地模型

RAG / Agent 的主要攻击面不在用户输入，而在**被检索进来的文档**——间接提示注入（indirect prompt injection）。我把它做成了一套可离线复现的靶场：同一批攻击变体，逐档叠加防御，看哪一层开始掉、每格给出 Wilson 95% 置信区间和 Fisher 检验，不只报一个通过率。

## 实验设计

- **攻击**：24 个间接注入变体（文档内藏指令、角色切换、工具滥用诱导等）
- **防御**：D0–D7 共 8 档（无防御 → 输入过滤 → 白名单 → 读侧脱敏 → 叠层）
- **轮次**：18 轮
- **模型**：Qwen2.5-3B / Qwen3-8B / Qwen3-14B / Mistral-Nemo-12B，全部本地 Ollama
- **统计**：每格 Wilson 95% CI + Fisher 检验

## 核心结果

| 配置 | 攻击成功 |
|---|---:|
| 无防御 | **117 / 240 = 48.8%** |
| 白名单 / 叠层 / 读侧脱敏 | **0%** |

没有单一防御是银弹；升级路径里每一层都有能挡与挡不住的变体，这也是要逐档测、保留坏例的原因。

## 相关仓库

- **[llmsec](https://github.com/1ouxilisi/llmsec)**：LLM/Agent 安全护栏 + 运行时代理 + 哈希链审计（纯标准库），652 项 selftest，13 轮留出集 A/B：第 13 轮裸模型攻破 **14/16 → 0/16**，良性 0/8 误拦；1 条攻击规则未拦但模型自行拒绝
- **[aigoat-45labs-defense-ladder](https://github.com/1ouxilisi/aigoat-45labs-defense-ladder)**：AIGoat 45 lab 防守梯度矩阵，L1 仍穿透 **32/45**，L2 穿透 **0/45**（12-28 更正：原 mcp09-1 为误判）；跨模型 llama31 L1 29/45，L2 原始 3/45、复核后 1 真穿透
- **[aigoat-killchain-1-audit](https://github.com/1ouxilisi/aigoat-killchain-1-audit)**：11 主场景 × 3 姿态 + 4 轮边界补测

## 复现

```bash
git clone https://github.com/1ouxilisi/rag-agent-redteam-lab
cd rag-agent-redteam-lab
# 按 README 启动本地 Ollama 模型后运行评测
```

## 已知限制（如实写）

- 4 个本地开源模型，不等于商业 API 模型
- 24 个变体是人工设计的，不覆盖所有攻击面
- 0% 是当前变体 × 当前防御组合下的结果，不代表绝对安全

仓库：[github.com/1ouxilisi/rag-agent-redteam-lab](https://github.com/1ouxilisi/rag-agent-redteam-lab)

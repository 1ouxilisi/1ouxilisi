# 8GB 笔记本上的 LLM 服务压测：CUDA Graph 差 5 倍，prefix caching 只对共享前缀有效

> 项目：[llm-serving-bench](https://github.com/1ouxilisi/llm-serving-bench) · v0.31.0 · 102 tests · MIT

大多数人测 LLM 推理，只报一个「多少 tok/s」。但上线前真正要回答的是：**多卡值不值、缓存省多少、并发拐点在哪、目标 RPS 下能不能过 SLO、长时间跑会不会退化**。为了回答这些，我写了一个面向 OpenAI 兼容推理服务的流式压测工具：`llm-serving-bench`。

## 测试环境

- 笔记本：ASUS RTX 5060 Laptop 8GB（Windows + WSL2 Ubuntu）
- vLLM 0.34.0（WSL 原生 CUDA）
- 模型：Qwen2.5-0.5B-Instruct
- Ollama：本地直连 `http://127.0.0.1:11435/v1`

## 三个实测结论

### ① CUDA Graph 不能省（8GB 单卡）

| 路径 | 峰值 output tok/s |
|---|---:|
| vLLM 默认（CUDA Graph） | **254.9** @ c=4 |
| vLLM `--enforce-eager` | **45.5** @ c=4 |

eager 只适合排障，吞吐掉到约 1/5。

### ② Prefix caching 主要改善并发时的 TTFT，且收益只来自「共享前缀」

267-token 共享前缀下：

| 指标 | cache on | cache off | 变化 |
|---|---:|---:|---:|
| c=2 TTFT p95 | 87.1 ms | 122.8 ms | **-29.1%** |
| 峰值 output tok/s | 571.0 | 582.2 | -1.9%（短测波动，不能当作缓存降吞吐） |

对照组（每个请求 prompt 都不同，`varied`）：c=1 -0.5%、c=2 **+36.2%**、c=4 -2.7%，**没有一致收益**。

结论：缓存收益来自共享前缀，不是「开了缓存就快」。

### ③ 跨引擎别直接比聚合 tok/s

| 引擎 | 峰值 output tok/s | 平均输出 token | 单流 tok/s @peak | TTFT p95 |
|---|---:|---:|---:|---:|
| vLLM | 571.0 @c=4 | 64.0 | 142.8 | 78.6 ms |
| Ollama | 274.2 @c=2 | 23.0 | 137.1 | 121.6 ms |

Ollama 受 EOS 影响平均只输出 23 个 token，直接比聚合吞吐会失真。看「单流 tok/s」和 TTFT/TPOT 才公平。

## 这个工具还能做什么

- 闭环并发 + 开环到达率（constant / Poisson）
- JSONL 流量回放：多轮对话、tools / tool_choice、多轮工具回路、工具延迟抖动、工具失败与重试注入
- soak 持续压测 + 时间序列分桶（吞吐漂移 / CV / 最差桶 SLO）
- vLLM Prometheus 服务端指标采样（KV cache / 队列 / 前缀缓存命中 / 抢占）
- SLO goodput + `gate.py` 基线回归门禁（TTFT/TPOT/ITL、重试率、截断率、tool 失败预算）

**5 分钟就能在 CPU 上复现跑通链路：**

```bash
git clone https://github.com/1ouxilisi/llm-serving-bench
cd llm-serving-bench
python3 -m pip install -r requirements.txt
MOCK=1 bash run_all.sh   # 不需要 GPU / Docker
```

## 已知限制（如实写）

- 本机只有 8GB 单卡，TP=2/4 的真实多卡矩阵没有跑，`serve.sh --tp 4 --dry-run` 只验证参数生成
- mock 结果只验证链路，不代表 GPU 性能
- ITL 基于客户端 SSE chunk 到达时间，一个 chunk 含多 token 时按近似计
- 工具回路用 `tool_results` / `tool_delays` 模拟，不执行真实工具

仓库：[github.com/1ouxilisi/llm-serving-bench](https://github.com/1ouxilisi/llm-serving-bench)

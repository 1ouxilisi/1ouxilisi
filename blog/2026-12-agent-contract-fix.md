# Agent 把同一个工具调了八次：该修的是 schema，不是 prompt

> 项目：[agent-contract-fix](https://github.com/1ouxilisi/agent-contract-fix) · MIT · 纯标准库，无依赖、无网络

一个客服 Agent 在同一个订单上反复调 `query_order` 八次，然后超时。用户端看到的是一个转圈，日志里是同一个 order id、同一组参数，被查了八遍。

大多数人的第一反应是改 prompt：加一句「不要重复调用工具」，升温，换模型。**都不起作用。因为问题不在模型，在工具返回的东西里根本没有「结束了」这个信息。**

## 故障长什么样

`query_order` 返回订单正文——id、金额、状态——就这些。没有一个字段告诉模型「这条已经拿完了」。

于是每一轮，模型拿到的都是一份**没法分支**的返回值：它没法判断接下来该继续查还是该停，唯一能做的是再调一次。

告诉它「不要重复调用」没用，因为循环里根本没有一个可以求值为真的终止判断。prompt 是自然语言，循环靠的是布尔值。

## 修法：三处改动，没有一处动 prompt

1. **返回体加两个必填字段**：`status`（业务状态枚举）和 `terminal`（布尔）。改前改后的 schema 都在仓库里：`schema_before.json` / `schema_after.json`。
2. **缺字段时以 `contract_violation` 终止循环**，而不是继续重试。工具破坏契约是一个需要暴露出来的 bug，不是一种要靠重试吸收的瞬时错误。
3. **工具超时单独计数**，给它自己的重试上限（`MAX_TOOL_RETRIES = 2`），不再藏在轮次上限后面。`max_turns_exceeded` 不再是个什么都往里装的兜底原因。

参数一个没动——忽略这两个新字段的旧调用方保持兼容。

## 回归对照

八个用例、四个场景，**每个场景都同时跑修复版和缺陷版**——缺陷版的行为本身就是证据：它说明根因在契约里，不在模型里。

| 场景 | 修复版 | 缺陷版 |
|---|---|---|
| 正常退款 | 2 轮内结束，`status=refunded` | 烧掉全部 8 轮，报成超时 |
| 工具超时 | 重试 2 次后放弃，`reason=tool_timeout` | 烧掉全部 8 轮，不做区分 |
| 返回缺字段 | 第 1 轮就 `contract_violation` | 一直重试到轮次上限 |
| 参数非法 | 第 1 轮终止，`invalid_argument` | 抛异常，永不收敛 |

结果：**8 passed**。

## 这个模式能迁移到哪

任何「模型一直在调同一个工具」的故障，排查顺序都一样：

1. 先看返回体：有没有一个能让模型判断「可以停了」的终态字段；
2. 再看循环：有没有一条契约违约的分支，而不是只有重试和轮次上限。

改 prompt、调温度、换模型都修不了这一类 bug——因为循环需要的那个信息，从头到尾就没出现在 payload 里。

再往上一层：**任何给模型调用的函数，都必须返回足够让模型判断「做完了」的信息。** 这是一个 schema 决定，由工程师来做，不是由 prompt 来做。

## 复现

```bash
git clone https://github.com/1ouxilisi/agent-contract-fix
cd agent-contract-fix
python3 test_regression.py   # 8 passed
```

## 已知限制

- 四个场景是构造的最小复现，不是线上真实工单的抽样
- 缺陷版与修复版用的是同一套循环骨架，只换契约与终止分支——对照组的设计如此，不代表其他循环实现没有额外问题
- 只覆盖「重复调用同一工具」这一类失败，不涉及多工具并发或规划错误

仓库：[github.com/1ouxilisi/agent-contract-fix](https://github.com/1ouxilisi/agent-contract-fix)
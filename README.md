# pairwise-weigh-billing-budget

## 场景

称了半斤车厘子，价签按整斤算，多收一倍

## 说明

这是一个业务项目，入口在 fullstack/pipeline.py。请根据需求修复现有实现，并保持现有目录结构与接口约定。

## 接口

- prepare(items)：可选的批量预处理。
- process(batch, options=None)：处理一批业务记录，返回与 batch 等长的结果列表。
- reset()：清理跨批状态。

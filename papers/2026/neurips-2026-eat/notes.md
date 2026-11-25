# EAT: Eviction-Aware Training for Long-Context LLM Inference on Edge Devices

## 基本信息

| 项 | 内容 |
|----|------|
| 标题 | EAT: Eviction-Aware Training for Long-Context LLM Inference on Edge Devices |
| 会议 / 年份 | NeurIPS 2026（Poster，悉尼会场 2026-12-09） |
| 作者 / 单位 | Ke Chen, Xiaohui Song, Chi Xie, ZhiGuang Zhu, Zixian Li, Chen Chen, Haonan Lu（OPPO AI Center）；Hao-Yun Chen, Peng-Wen Chen（MediaTek Inc.） |
| 官方页面 | <https://neurips.cc/virtual/2026/poster/155582> |
| OpenReview | <https://openreview.net/forum?id=4YJpkRqrAO> |
| 论文链接 | 待公开 |
| 代码链接 | 待公开 |
| 关键词 / 标签 | KV Cache, Edge LLM, QAT, 量化+驱逐联合优化 |
| 状态 | **暂缓（原文未公开）** |
| 阅读日期 | 待定 |

## 获取计划

NeurIPS 2026 会议于 2026-12-08 开幕，proceedings 与 OpenReview 全文预计届时公开。
公开后精读并补全本笔记，当前只记录官方已公开信息。

## 官方摘要（来源：NeurIPS 虚拟站点）

> Deploying large language models on edge devices requires mitigating two major bottlenecks: the computational cost of the model and the memory overhead of the KV cache. While combining model quantization and KV-cache eviction seems like a natural solution, we reveal that this naive pipeline suffers from a critical failure mode. The issue stems from a hidden conflict: modern eviction methods rely on attention scores to identify important tokens, yet quantization inherently adds noise to these exact scores. Consequently, quantization does not merely degrade the numerical precision of the KV cache—it actively alters the eviction decisions, often causing the model to discard crucial context. To overcome this non-orthogonal degradation, we propose EAT, a training framework that integrates discrete eviction behavior into quantization-aware training. EAT computes eviction from quantized attention, applies the resulting mask in the forward pass, and uses a masked straight-through estimator in the backward pass. The method requires no architectural changes and adds no inference-time parameters. Systematic evaluations show that EAT mitigates the failure mode of naive quantization-plus-eviction pipelines. Under W4A16 + KV-INT8 with 50% KV eviction, eviction-unaware composition reduces the five-task average from 38.37 to 29.04, whereas EAT recovers it to 39.44 under the same cache budget. Real-world deployment on the MediaTek Dimensity 9500 demonstrates that, under a 50% KV-eviction budget, EAT improves decoding throughput by 64.1% and reduces total memory traffic by 20.4% compared to quantized full-KV inference. Mechanistic analyses suggest that the improvement is associated with reduced attention sink behavior rather than with sharper attention.

## 一句话总结

待原文公开后精读补充

## 背景与动机

- 部署场景 / 目标硬件：端侧设备上的长上下文 LLM 推理（KV Cache 管理）
- 现有方法的瓶颈：待精读补充
- 本文要解决的问题：待精读补充

## 核心方法

待精读补充

## 实验与结论

| 基线 | 指标提升 | 代价 |
|------|----------|------|
| | | |

- 关键数据：待精读补充
- 消融结论：待精读补充

## 与端侧部署的关联

待精读补充

## 局限与批判性思考

待精读补充

## 延伸阅读

- 关键相关工作：待精读补充

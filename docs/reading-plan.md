# 阅读计划

节奏：每周精读 2 篇论文（一篇算法 / 方法向，一篇系统 / 部署向），
笔记落在 `papers/<年份>/<会议-论文>/notes.md`，按 [模板](../templates/paper-notes-template.md) 填写。

## 选文规则

只读**能获取原文**的论文：arXiv 全文、OpenReview 公开 PDF、或官方 proceedings 已上线的论文。
尚未公开原文的新一届会议论文（如 NeurIPS 2026 会议开幕前）不进当前计划，放入「待公开」名单，出版后解锁。

## 本周计划（W1 · 2026-11-12 起）

| 篇目 | 论文 | 会议 | 原文 | 状态 |
|------|------|------|------|------|
| 1 | UniQL: Unified Quantization and Low-rank Compression for Adaptive Edge LLMs | ICLR 2026 | arXiv 2512.03383 | 已完成 |
| 2 | Sim-LLM: Optimizing LLM Inference at the Edge through Inter-Task KV Reuse | NeurIPS 2025 | 官方 proceedings | 未开始 |

## 候选池（原文可获取）

2026-12-15 登记，主题：边缘 NPU 资源约束下的轻量感知模型与推理优化。共 20 篇（精读 11 / 泛读 9），
等级按 CCF 第七版；除注明外均有 arXiv 原文。精读按每周 2 篇排入周计划，泛读只读摘要、图表与结论。

### A 组｜轻量检测与注意力（精读 4 / 泛读 2）

| 论文 | 出处 / 等级 | 原文 | 精/泛 | 方向与理由 |
|------|-------------|------|-------|------------|
| YOLOv7: Trainable Bag-of-Freebies Sets New State-of-the-Art for Real-Time Object Detectors | CVPR 2023 / A | [arXiv:2207.02696](https://arxiv.org/abs/2207.02696) | 精 | 实时检测架构锚点；重参数化与辅助头设计关系部署友好性 |
| DETRs Beat YOLOs on Real-time Object Detection (RT-DETR) | CVPR 2024 / A | [arXiv:2304.08069](https://arxiv.org/abs/2304.08069) | 精 | 实时检测另一路线；DETR 类算子在 NPU 上的支持度本身是部署问题 |
| RepVGG: Making VGG-style ConvNets Great Again | CVPR 2021 / A | [arXiv:2101.03697](https://arxiv.org/abs/2101.03697) | 精 | 训练-推理解耦的重参数化，算法设计服务于推理硬件的典型案例 |
| Coordinate Attention for Efficient Mobile Network Design | CVPR 2021 / A | [arXiv:2103.02907](https://arxiv.org/abs/2103.02907) | 精 | 轻量注意力模块候选，含移动端开销分析 |
| MobileViT: Light-weight, General-purpose, Mobile-friendly Vision Transformer | ICLR 2022 / A | [arXiv:2110.02178](https://arxiv.org/abs/2110.02178) | 泛 | CNN+Transformer 混合轻量化代表 |
| MobileNetV4: Universal Models for the Mobile Ecosystem | ECCV 2024 / B | [arXiv:2404.10518](https://arxiv.org/abs/2404.10518) | 泛 | 含多硬件实测延时分析，与基准测试方法论同构 |

### B 组｜量化与压缩（精读 4 / 泛读 1）

| 论文 | 出处 / 等级 | 原文 | 精/泛 | 方向与理由 |
|------|-------------|------|-------|------------|
| Learned Step Size Quantization (LSQ) | ICLR 2020 / A | [arXiv:1902.08153](https://arxiv.org/abs/1902.08153) | 精 | QAT 可学习步长奠基工作，PTQ/QAT 对比的理论基础 |
| BRECQ: Pushing the Limit of Post-Training Quantization | ICLR 2021 / A | [arXiv:2102.05426](https://arxiv.org/abs/2102.05426) | 精 | 块重建 PTQ，低比特掉点问题的学术解法 |
| QDrop: Randomly Dropping Quantization for Extremely Low-bit Post-Training Quantization | CVPR 2022 / A | [arXiv:2203.05740](https://arxiv.org/abs/2203.05740) | 精 | 检测任务 PTQ 代表作，与 YOLO 系 INT8 场景对口 |
| HAQ: Hardware-Aware Automated Quantization with Mixed Precision | CVPR 2019 / A | [arXiv:1811.08886](https://arxiv.org/abs/1811.08886) | 精 | 硬件反馈驱动的混合精度搜索，资源预算作为量化约束 |
| Learning Efficient Convolutional Networks through Network Slimming | ICCV 2017 / A | [arXiv:1708.06519](https://arxiv.org/abs/1708.06519) | 泛 | 结构化剪枝经典，与量化组合的备选手段 |

### C 组｜端侧系统与基准（精读 2 / 泛读 4）

| 论文 | 出处 / 等级 | 原文 | 精/泛 | 方向与理由 |
|------|-------------|------|-------|------------|
| MCUNet: Tiny Deep Learning on IoT Devices | NeurIPS 2020 / A | [arXiv:2007.10319](https://arxiv.org/abs/2007.10319) | 精 | 算法-系统协同设计范本（TinyNAS + TinyEngine） |
| TVM: An Automated End-to-End Optimizing Compiler for Deep Learning | OSDI 2018 / A | [arXiv:1802.04799](https://arxiv.org/abs/1802.04799) | 精 | 图优化 / 算子融合 / 内存复用的系统框架 |
| Once-for-All: Train One Network and Specialize it for Efficient Deployment | ICLR 2020 / A | [arXiv:1908.09791](https://arxiv.org/abs/1908.09791) | 泛 | 一次训练、多硬件特化，跨平台部署支撑 |
| ProxylessNAS: Direct Neural Architecture Search on Target Task and Hardware | ICLR 2019 / A | [arXiv:1812.00332](https://arxiv.org/abs/1812.00332) | 泛 | 目标硬件延时直接纳入搜索目标 |
| MLPerf Inference Benchmark | ISCA 2020 / A | [arXiv:1911.02549](https://arxiv.org/abs/1911.02549) | 泛 | 延时 / 吞吐 / 功耗 / 精度的基准指标口径 |

### D 组｜综述与中文文献（泛读 3）+ 注意力融合（精读 1）

| 论文 | 出处 / 等级 | 原文 | 精/泛 | 方向与理由 |
|------|-------------|------|-------|------------|
| Efficient Processing of Deep Neural Networks: A Tutorial and Survey | Proceedings of the IEEE 2017 / CCF-A 期刊 | [arXiv:1703.09039](https://arxiv.org/abs/1703.09039) | 泛 | 能耗 / 延时 / 内存开销的分析框架 |
| Edge Intelligence: Paving the Last Mile of Artificial Intelligence with Edge Computing | Proceedings of the IEEE 2019 / CCF-A 期刊 | [arXiv:1905.10083](https://arxiv.org/abs/1905.10083) | 泛 | 边缘智能训练 / 推理全景综述 |
| 高晗, 田育龙, 许封元, 等. 深度学习模型压缩与加速综述 | 软件学报 2021, 32(1): 68-92 / CCF-A 中文期刊 | [官方全文](https://www.jos.org.cn/jos/article/abstract/6096) | 泛 | 剪枝 / 量化 / 蒸馏 / 低秩的中文术语体系 |
| CAF-ODNN: Complementary Attention Fusion with Optimized Deep Neural Network for Multimodal Fake News Detection | Information Processing & Management 2024, 61(3): 103653 / CCF-B、中科院 1 区 | [ScienceDirect](https://www.sciencedirect.com/science/article/abs/pii/S030645732400013X)（需机构权限，未见 arXiv 版） | 精 | 互补注意力融合机制；注意其任务为多模态 misinformation 检测而非目标检测 |

> 注：《深度神经网络模型量化方法综述》（工程科学学报 2023）经核实不满足中文选文标准（非 CCF-A / 非 1 区），未纳入。

## 待公开名单（proceedings 上线后解锁）

| 论文 | 会议 | 方向 | 预计公开时间 |
|------|------|------|------|
| EAT: Eviction-Aware Training for Long-Context LLM Inference on Edge Devices | NeurIPS 2026 | 量化 + KV 驱逐联合训练 | 2026-12 会议开幕后 |
| CECAR: Cache & Expert Co-Aware Routing Accelerates On-Device Inference of MoE LLMs | NeurIPS 2026 | 端侧 MoE 推理 | 2026-12 会议开幕后 |
| Dancing in Fetters: Pareto-Optimal On-Device LLMs under Hardware Constraints | NeurIPS 2026 | 硬件约束架构搜索 | 2026-12 会议开幕后 |
| BMAttn: Block-Aligned Mixed-Precision Attention Quantization for LLM Inference | NeurIPS 2026 | 注意力量化 | 2026-12 会议开幕后 |

## 进度记录

| 周次 | 日期 | 论文 | 会议 | 笔记 |
|------|------|------|------|------|
| W1-1 | 2026-11-12 | UniQL | ICLR 2026 | [notes](../papers/2026/iclr-2026-uniql/notes.md) |
| W1-2 | 2026-11-12 | Sim-LLM | NeurIPS 2025 | [notes](../papers/2025/neurips-2025-simllm/notes.md) |
| 暂缓 | 2026-11-09 | EAT | NeurIPS 2026 | [notes](../papers/2026/neurips-2026-eat/notes.md)（原文未公开） |

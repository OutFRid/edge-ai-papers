# UniQL: Unified Quantization and Low-rank Compression for Adaptive Edge LLMs

## 基本信息

| 项 | 内容 |
|----|------|
| 标题 | UniQL: Unified Quantization and Low-rank Compression for Adaptive Edge LLMs |
| 作者 / 单位 | Hung-Yueh Chiang, Diana Marculescu（UT Austin）；Chi-Chih Chang, Mohamed S. Abdelfattah（Cornell）；Yu-Chen Lu, Kai-Chiang Wu（NYCU）；Chien-Yu Lin（UW） |
| 会议 / 年份 | ICLR 2026 |
| 论文链接 | <https://openreview.net/forum?id=iOGu4wtDTF> |
| arXiv | <https://arxiv.org/abs/2512.03383>（精读基于 v3，2026-02-26） |
| 官方 proceedings | <https://proceedings.iclr.cc/paper_files/paper/2026/file/370fa2e691f57eb319bc263a07dad4a5-Paper-Conference.pdf> |
| 代码链接 | <https://github.com/enyac-group/UniQL> |
| 关键词 / 标签 | Edge LLM, PTQ, 结构化剪枝, 自适应部署 |
| 状态 | 已精读 |
| 阅读日期 | 2026-11-12 |

## 一句话总结

UniQL 提出"云端一次压缩（量化 + 低秩结构化剪枝联合排序）+ 端侧按负载自适应剪枝"的框架：
云端用无伪逆的权重排序 + 量化感知 SVD 把各通道按重要性排好，端侧运行时只需"切掉尾部通道"就能在同一份
INT4 模型上得到 0%~35% 任意剪枝率，从而适应内存动态变化的边端环境。

## 背景与动机

- **部署场景 / 目标硬件**：移动端 / 边端 LLM（VR/AR 眼镜问答等），目标平台实测为 Jetson Orin Nano 8G + A6000 云端
- **痛点**：端侧资源（统一内存）由操作系统动态调度，可用内存随系统负载波动 → 固定尺寸的预压缩模型在
  高负载下可能跑不起来；现成办法都不好用：
  - 重新压缩 / 重量化：云 GPU 上要数小时，不现实
  - 存多份不同压缩率的模型副本：存储和时间开销大
  - 弹性训练（Flextron / LLaMaFlex）：需要 GPU + 训练数据，且只针对单一模型，泛化差
- **本文要解决的问题**：一次云端压缩后，端侧能在推理时按当前资源动态选择剪枝率

## 核心方法

### 整体心智模型（一图流）

```
云端 one-shot（单张 A6000，每个模型只跑一次）
┌──────────────────────────────────────────────────────────┐
│ ① 结构化权重排序（分组联合分解，伪逆-free）                │
│    校准集激活 → 相关矩阵 / ridge leverage score / SVD      │
│    → 排序矩阵 S：把权重通道按"重要性"从高到低重排          │
│ ② Masked LoRA 微调（Alpaca 指令数据 5 epochs）             │
│    每步随机采样全局剪枝率 Pt ∈ {15%,20%,...}              │
│    → 按层 Block Influence 分数分配 r_l，mask 掉尾部通道    │
│ ③ GPTQ 量化（W4A16，group size 128，Hadamard 旋转融合）    │
└───────────────────────────┬──────────────────────────────┘
                            ▼  一份 INT4 模型（如 Llama-3.1-8B → 4.1GB）
端侧运行时（按当前可用内存自适应）
┌──────────────────────────────────────────────────────────┐
│ 选剪枝率 p（0~35%）→ INT4 权重 online unpack               │
│ → 按排序砍掉尾部通道（MLP 中间维 / 注意力头维 / SSM 状态维）│
│ → repackage 成 INT32 交给 kernel；fused RoPE 按索引收集位置 │
└──────────────────────────────────────────────────────────┘
```

### 关键设计点

1. **分组联合排序（§3.2）**：同一个组内的矩阵共享一个排序矩阵 S，保证剪枝后数学上仍然等价：
   - MLP：`up/gate` 右乘 S，`down` 左乘 Sᵀ；排序分数用 ridge leverage score
     `diag(C(C+λI)⁻¹)`（λ=1），**不用伪逆**（伪逆 O(n³) 且需要 FP64，Llama-3-8B 的
     D_int=14336 时伪逆要 20.58 分钟，且换剪枝率要重算）；分解仅 0h19m
   - MHSA-QK：每个 head 独立算 Q/K 激活相关矩阵范数分数，**对称排序**
     （s₁+s₂ 成对重排），保证 RoPE 位置编码的"成对旋转"结构不被破坏，kernel 才能融合
   - MHSA-VO：量化感知 SVD（QSVD）——把奇异值 σ 融合进 U（W=UΣV → (UΣ)V），
     让 σ 充当量化组的 per-column 缩放因子，避免长尾奇异值在 INT4 下被量化噪声淹没
   - Mamba：B-C 组排序用 ΔB 外积相关矩阵（状态感知），z-x-o 用 SSM 隐状态 H 的相关矩阵
2. **Masked LoRA 微调（§3.3）**：对"未剪枝的已排序模型"微调（而非对某个固定剪枝率微调），
   训练时随机采样剪枝率、mask 尾部通道，让模型一次性学会"被砍任何一档"；每层剪枝率由
   Block Influence 分数（1 - 层输入输出余弦相似度期望）按全局剪枝率分配
3. **量化与端侧自适应剪枝（§3.4）**：group-wise 对称均匀 INT4（W4A16），group 128，
   基于 GPTQ；embedding/output 也做 4-bit（Hadamard 融合）；归一化层参数融合进权重。
   端侧剪枝时隐藏维 D_h 不变，只切 MLP 的 D_int、MHSA 的 D_hd、Mamba 的 D_s 和 D_hd；
   硬件上 INT4 unpack → 剪 → repackage INT32 在线完成

## 实验与结论

模型：Llama-2-7B / Llama-3.1-8B / Qwen-2.5-7B（Transformer）、Nemotron-H-8B / Bamba-v2-9B（混合）、
Mamba2-8B（SSM）。评测：5 个 zero-shot 任务平均（WinoGrande, PIQA, ARC-e, HellaSwag, ARC-c）。

| 对比 | 结论 |
|------|------|
| vs 结构化剪枝（MoDeGPT, SVD-LLM）FP16 | 15% 剪枝无微调：Llama-2-7B 66.7 vs 66.2/56.3；25% 剪枝：63.7 vs 63.4/50.8；MoDeGPT 在 Qwen-2.5-7B（D_int=18944 病态相关矩阵）暴跌到 40.8 |
| vs PTQ（TRT-AWQ, TAO-HQQ, GPTQ） | 4-bit 打平或略超 GPTQ（Llama-3.1-8B 72.3 vs 71.3）；TAO-HQQ 个别模型略优，但 UniQL 通用性更强且带自适应剪枝 |
| one-pass 多档剪枝（4-bit，0/15/25/35%） | Llama-3.1-8B：73.6 → 71.4 → 67.7 → 62.7；同档全面优于 SVD-LLM（其一次只能出一个剪枝率） |
| 压缩时间（A6000） | 分解 0h19m vs MoDeGPT 7h03m（22×）、SVD-LLM 0h35m（1.8×）；含微调+量化 7h43m vs SVD-LLM 16h46m；支持多剪枝率 O(1) |
| 模型大小 | Llama-3.1-8B：16GB → 4.1GB（4×, 0% 剪枝）→ 2.8GB（5.7×, 35% 剪枝）；Qwen-2.5-7B 3.9GB |
| 端侧延迟（Orin Nano 8G, 512+512） | FP16 直接 OOM；Qwen-2.5-7B TPOT 77.2ms（0%）→ 57.7ms（35%）；TTLT 39.8s → 28.2s；Mamba2-8B 类似（55.3ms） |
| 图 1 端侧速度收益 | Nano 8G 上不同剪枝率 2.7×–3.4× 延迟加速（vs 对应基准），同时保持精度 |

消融（Table 9/10）：
- fused RoPE kernel：1.1× 延迟下降（TPOT 19.3→… 等），因为它把"排序打乱位置后按索引收集旋转编码"融合进一个 kernel
- Masked LoRA FT：+2.6%~+3.7%（FP16 25% 剪枝），4-bit 下 +2.7%~+3.3%
- QSVD：4-bit 25% 剪枝下 Llama-3.1-8B +7.5%（60.2→67.7）、Qwen-2.5-7B +3%（61.0→64.0）——最大单项收益

## 与端侧部署的关联

- **和你的工作直接对口**：这就是"一套权重、多档部署"的端侧范式，与昇腾/寒武纪 NPU 的
  W4A16/INT4 量化链路（GPTQ 类）兼容；结构化剪枝 = 通道裁剪，比非结构化剪枝对 NPU 友好得多
- **可借鉴**：①"排序 + 切尾部"让端侧剪枝零开销（不需要重新量化）；②QSVD 把奇异值当
  per-column scale 的思路对 NPU 的 per-channel/per-group 量化同样适用；③RoPE 融合 kernel 是
  排序型剪枝的必备配套，否则位置编码会错乱
- **迁移成本**：kernel 基于 MARLIN（4-bit）和 Liger 生态（CUDA），迁移到昇腾 CANN /
  寒武纪 BANG 需要重写算子；端侧实测只在 Jetson Orin Nano（GPU），**手机 NPU 没有实测**
- **工程注意**：端侧每次切换剪枝率都要 online unpack/prune/repackage，这个预处理开销论文未报告

## 局限与批判性思考

1. 只做 W4A16（weight-only），激活未量化；量化部分基本是 GPTQ 的适配，增量主要在剪枝侧
2. 剪枝率上限 35%，再高会掉太多（35% 时 Llama-3.1-8B 掉到 62.7）
3. 精度评测是 5 个 zero-shot 常识任务（附录有 MMLU/PPL 补充），未测长上下文、生成质量、指令跟随的细粒度退化
4. 微调数据只有 Alpaca 5 epochs，对特定领域（如代码/数学）模型的效果未验证
5. 声称"first post-training framework combining quantization and structured pruning"——SLiM（ICML 2025）
   也是 PTQ+低秩组合，UniQL 的差异主要在于"on-device 可配置剪枝率"这个部署形态，定位上要更精确
6. "内存动态变化"的动机（OS 调度的统一内存）与评测（固定 512+512 单负载）之间存在 gap，没有真正模拟动态负载场景

## 延伸阅读

- MoDeGPT（ICLR 2025）：模块化分解压缩，UniQL 的主要对比基线（伪逆路线）
- SVD-LLM（ICLR 2025）：SVD 结构化剪枝，UniQL 的另一个基线
- GPTQ（ICLR 2023）/ AWQ（MLSys 2024）/ QServe：W4A16 量化主线
- Flextron（ICML 2024）/ LLaMaFlex（ICLR 2025）：弹性训练 many-in-one 路线
- Quamba（ICLR 2025）/ Quamba2（ICML 2025）：SSM 的 PTQ（同组作者）
- SliceGPT（ICLR 2024）/ ShortGPT：结构化剪枝与层冗余

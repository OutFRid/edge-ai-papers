# edge-ai-papers

> 端侧 AI 与模型部署方向的论文阅读笔记

聚焦方向：高效推理、模型压缩（量化 / 剪枝 / 蒸馏 / 低秩）、KV Cache、端侧大模型（Edge LLM）、
软硬件协同设计、AI 编译器与运行时。

## 目录结构

| 路径 | 说明 |
|------|------|
| `papers/` | 按年份归档的论文笔记，每篇一个目录 |
| `docs/venues.md` | 关注的会议清单（等级与方向说明） |
| `docs/reading-plan.md` | 阅读计划与进度记录 |
| `templates/` | 论文笔记模板 |

## 论文清单

| 日期 | 会议 | 论文 | 方向 | 笔记 |
|------|------|------|------|------|
| 2026-11 | ICLR 2026 | UniQL: Unified Quantization and Low-rank Compression for Adaptive Edge LLMs | 量化 + 低秩压缩 | [notes](papers/2026/iclr-2026-uniql/notes.md) |
| 2026-11 | NeurIPS 2025 | Sim-LLM: Optimizing LLM Inference at the Edge through Inter-Task KV Reuse | Edge LLM / KV Cache | [notes](papers/2025/neurips-2025-simllm/notes.md) |
| 待公开 | NeurIPS 2026 | EAT: Eviction-Aware Training for Long-Context LLM Inference on Edge Devices | 量化 + KV 驱逐 | [notes](papers/2026/neurips-2026-eat/notes.md) |

## 阅读节奏

每周精读 2 篇论文（只读原文可获取的论文），进度与候选池记录在 [docs/reading-plan.md](docs/reading-plan.md)。

---
type: project
name: GeminiFS
linked_people:
  - "university/上海交通大学/张一鸣 Yiming Zhang"
  - "university/厦门大学/Shi Qiu"
layer: storage
open_source: true
repository: https://github.com/nicexlab/GeminiFS
areas: ["gpu-storage", "filesystem", "nvme", "direct-storage", "ml-systems", "llm-storage"]
people:
  - "university/厦门大学/Shi Qiu"
  - "university/上海交通大学/张一鸣 Yiming Zhang"
governance: NICE Lab research project; upstream repository is deprecated in favor of Tutti
last_verified: "2026-09"
linked_companies: []
code_availability: public
---
# GeminiFS

GeminiFS 是面向 GPU 的 companion file system，发表于 USENIX FAST 2025。它让 GPU 程序以文件抽象直接访问 NVMe storage，同时由 host file system 负责存储管理，并通过 GPU-friendly page cache、并行 CPU/GPU control plane 与 `libGemini` 降低 GPU storage 编程复杂度。

## 与 Tutti 的技术血缘

官方 `nicexlab/GeminiFS` README 已明确标记仓库 deprecated，并指出新的 GPU-centric KV Storage [[community/xPU-IO/Tutti/Tutti|Tutti]] 基于 GeminiFS 的思想演进。因此这里记录 **GeminiFS → Tutti** 为直接 research / technical lineage，而不是仅仅“相似项目”。

作者网络也存在连续性：[[university/厦门大学/Shi Qiu|Shi Qiu]]、Yifan Hu、Jianqin Yan 与 [[university/上海交通大学/张一鸣 Yiming Zhang|张一鸣（Yiming Zhang）]] 同时出现在 GeminiFS 与 Tutti 作者列表中。

## 机构

FAST 2025 官方页面将 Shi Qiu、Weinan Liu、Yifan Hu、Jianqin Yan、Zhirong Shen 标为 NICE Lab, Xiamen University；Yiming Zhang 的 affiliation 同时包含 NICE Lab, Xiamen University 与 Shanghai Jiao Tong University。这里不因为共同论文 affiliation 自动推断所有作者当前任职状态。

## Phoenix 研究谱系

[[community/xPU-IO/Phoenix/Phoenix|Phoenix]]（SC 2025）与 GeminiFS、Tutti 共享多位论文作者；Phoenix 为通用直通 I/O 中间件，GeminiFS 官方明确的后续项目是 Tutti，不推断 Phoenix 直接依赖 GeminiFS。

## Sources
- https://github.com/xPU-IO/Phoenix
- https://www.usenix.org/conference/fast25/presentation/qiu
- https://github.com/nicexlab/GeminiFS
- https://arxiv.org/abs/2605.03375

<!-- BEGIN AUTO PROJECT PEOPLE -->
## 关联人物（自动汇总）

以下人物由其 `projects:` / `communities:`（含兼容旧字段）反向汇总，只表示公开可核验的项目或社区参与，不自动推断雇佣、同事或治理关系。

- [[university/上海交通大学/张一鸣 Yiming Zhang|张一鸣（Yiming Zhang）]]：[[university/厦门大学/GeminiFS|GeminiFS]]：FAST 2025 作者；上海交大官方页面将其列为 corresponding author。
- [[university/厦门大学/Shi Qiu|Shi Qiu]]：[[university/厦门大学/GeminiFS|GeminiFS]]：FAST 2025 第一作者之一，GPU-centric companion file system。

<!-- END AUTO PROJECT PEOPLE -->

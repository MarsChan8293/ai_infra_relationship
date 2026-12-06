---
type: project
name: Phoenix
linked_people:
  - "university/上海交通大学/张一鸣 Yiming Zhang"
  - "university/厦门大学/Shi Qiu"
linked_concepts:
  - "concept/storage/Direct Storage IO"
layer: storage
open_source: true
repository: https://github.com/xPU-IO/Phoenix
areas: [gpu-storage, direct-storage-io, nvme, p2p-dma, kv-cache, weight-loading, multi-vendor-gpu]
hardware: [NVIDIA GPU, MetaX GPU, AMD GPU, Iluvatar GPU]
people:
  - "university/厦门大学/Shi Qiu"
  - "university/上海交通大学/张一鸣 Yiming Zhang"
integrations: [LMCache, vLLM]
governance: xPU-IO hosted project; formal maintainer roster not publicly specified
last_verified: "2026-12"
code_availability: public
linked_companies: []
---
# Phoenix

Phoenix 是 SC 2025 论文衍生的 Apache-2.0 开源直通存储 I/O 中间件。通过 phxfs 内核模块、ZONE_DEVICE/P2P mapping、libphoenix 和 io_uring，将 SSD/storage 与加速器内存之间的数据移动从 CPU bounce buffer 中解耦。DMA 提交仍由 host 控制，区别于 Tutti 的 GPU-side NVMe submission。

## 技术与生态

- [[community/xPU-IO/xPU-IO|xPU-IO]]：同一开源组织，官方网站明确为腾讯 DCPD 发起的社区。
- [[community/xPU-IO/Tutti/Tutti|Tutti]]：同一研究网络与社区的互补项目；Phoenix 是通用直通 I/O 层，Tutti 是 GPU-centric SSD-backed KV object store。共同作者不等于直接代码依赖。
- [[university/厦门大学/GeminiFS|GeminiFS]]：共享 GPU-centric storage 研究网络；GeminiFS 是 Tutti 明示的技术前身，不将其写成 Phoenix 的直接代码依赖。
- [[community/LMCache/LMCache/LMCache|LMCache]]：Phoenix README 记录 2026-08-27 upstream GDS backend 已合入；2026-11-09 LMCache 官方文章描述直通 KV cache 路径及测试。
- [[community/vllm-project/vLLM/vLLM|vLLM]]：phxloader adapter 支持 safetensors 权重直通加载，区别于 Tutti 的 KV connector。

## 论文作者与研究关系

Phoenix SC'25 第一作者 Jianqin Yan，第二作者 [[university/厦门大学/Shi Qiu|Shi Qiu]]，末位作者 [[university/上海交通大学/张一鸣 Yiming Zhang|Yiming Zhang]]。与 Tutti 的共同作者为 Jianqin Yan、Shi Qiu、Yifan Hu、Hao Chen、Yiming Zhang（5 人）。此处只确认论文署名，不将所有共同作者自动标为 maintainer 或当前雇员。

## 硬件与昇腾边界

官方 README 记录 NVIDIA、MetaX、AMD MI308X 验证及 2026-11-03 Iluvatar 支持公告；GB10 在 P2P/BAR mapping 不可用时可退回 host staging，不能统一视为 direct DMA。NPU 路径仍标为研究、未进入当前代码；不标记 Ascend 生产支持。适配需独立验证 accelerator memory mapping、P2P DMA、IOMMU/PCIe 拓扑与内核接口。

## Sources
- https://github.com/xPU-IO/Phoenix
- https://github.com/xPU-IO/Tutti
- https://xpu-io.com/
- https://blog.lmcache.ai/en/2026/11/09/lmcache-xpu-io-lmcache-meets-gpu-direct-storage/
- https://github.com/nicexlab/GeminiFS

<!-- BEGIN AUTO PROJECT PEOPLE -->
## 关联人物（自动汇总）

以下人物由其 `projects:` / `communities:`（含兼容旧字段）反向汇总，只表示公开可核验的项目或社区参与，不自动推断雇佣、同事或治理关系。

- [[university/上海交通大学/张一鸣 Yiming Zhang|张一鸣（Yiming Zhang）]]：[[community/xPU-IO/Phoenix/Phoenix|Phoenix]]：SC 2025 论文末位作者，与 Shi Qiu 等延续 GPU storage 研究合作。
- [[university/厦门大学/Shi Qiu|Shi Qiu]]：[[community/xPU-IO/Phoenix/Phoenix|Phoenix]]：SC 2025 论文第二作者；2026-11-09 在 LMCache 官方博客署名介绍 Phoenix 集成。论文署名与文章贡献不等于正式 maintainer。

<!-- END AUTO PROJECT PEOPLE -->

<!-- BEGIN AUTO PROJECT CONCEPTS -->
## 关联概念（自动汇总）

以下概念由 canonical Concept 节点的 `projects:` 反向汇总。它表示该 Concept 页面已有直接公开证据将本项目列为实现/支持者；本区块是派生视图，不应手工维护，也不会从 `areas` 或关键词自动推断。

- [[concept/storage/Direct Storage IO|Direct Storage I/O]]

<!-- END AUTO PROJECT CONCEPTS -->

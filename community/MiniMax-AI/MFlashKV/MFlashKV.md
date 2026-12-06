---
type: project
name: MFlashKV
linked_people: []
linked_concepts:
  - "concept/storage/Direct Storage IO"
  - "concept/inference/kv-cache/KV Cache Offloading"
  - "concept/storage/SSD-Backed KV Cache"
  - "concept/memory/SSD-NVMe Tier"
  - "concept/inference/kv-cache/Tiered KV Cache"
layer: kv-cache
status: active
repository: https://github.com/MiniMax-AI/MFlashKV
docs: https://github.com/MiniMax-AI/MFlashKV/blob/main/API_IOLINK.md
areas: [kv-cache, gpu-storage, nvme, ssd-offload, storage-runtime, llm-serving]
hardware: [NVIDIA GPU, Ascend 950]
maturity: unknown
code_availability: public
last_verified: "2026-12"
linked_companies: []
---
# MFlashKV

MiniMax-AI 于 2026-12-07 公开的 accelerator-initiated NVMe I/O 引擎，MIT License。为 SSD-backed KV Cache 提供 4 KiB raw block read/write；不是完整 KV object store 或分布式 KV Pool。MiniMax M4 的 MSA2 与其协同设计，将大部分冷 KV 放入 SSD，HBM 保存热块与索引；两层 lookahead 争取隐藏 Decode 实时读的延迟。

## 实现与边界

- 每个 IoLink 对应一个 NVMe I/O queue pair；应用持有 payload、块映射和请求分配权。IoBatch 包含设备端请求数、地址、块号及逐请求状态；submit/finish 分离，支持 graph replay 和计算重叠。
- CUDA：Hopper+、x86-64、DOCA 3.4 GPUNetIO、RoCEv2 RC、GPUDirect RDMA；支持远端 SSD host，默认示例为 DRAM-backed target，另有 CUDA HBM target。
- Ascend：950 AIV 驱动 UDMA 到同机 CPU URMA endpoint；AArch64、CANN/Bisheng、ACLSHMEM、HCCP、libRA、liburma、UBCORE；上游验证 CANN 9.2.0、hcomm 9.2.2 headers。公开示例是 DRAM-backed target，并非保证 SSD→NPU HBM 无中转。950DT 在 M4 官方介绍中被点名；950PR、910B/C、x86 host 仍需验证。
- Linux target 独占 NVMe controller，要求匹配内核构建树、4 KiB host page、专用离线盘。原生 NVMe 驱动解绑后文件系统不可用，raw write 有数据破坏风险。
- 暂无已核实的 vLLM/vLLM-Ascend/SGLang 正式 connector；无证据证明与下列项目存在代码依赖。公开 I/O 示例不等于开放完整 M4 serving stack。

## 相关项目与概念

- [[community/xPU-IO/Tutti/Tutti|Tutti]]：同类 accelerator-driven NVMe 小块 I/O；Tutti 另有 KV object store/connector。
- [[community/xPU-IO/Phoenix/Phoenix|Phoenix]]：对照路线，host-driven DMA 与通用文件系统路径。
- [[community/kvcache-ai/Mooncake/Mooncake|Mooncake]]：互补的分布式 KV Pool / transfer layer；潜在数据面组合，不代表已集成。
- [[community/LMCache/LMCache/LMCache|LMCache]]、[[community/Ascend/MemCache/MemCache|MemCache]]：上层 KV 生命周期、分层缓存的对照或潜在集成方。
- [[community/vllm-project/vLLM/vLLM|vLLM]]、[[community/vllm-project/vLLM-Ascend/vLLM-Ascend|vLLM-Ascend]]、[[community/sgl-project/SGLang/SGLang|SGLang]]：候选适配引擎，未确认直接集成。
- [[concept/kernel/attention/Sparse Attention|Sparse Attention]]：MSA2 的模型侧前提；MFlashKV 自身并非 attention kernel。

## Sources

- https://github.com/MiniMax-AI/MFlashKV
- https://github.com/MiniMax-AI/MFlashKV/blob/main/DESIGN.md
- https://github.com/MiniMax-AI/MFlashKV/blob/main/API_IOLINK.md
- https://www.minimax.io/blog/m4
- https://github.com/MarsChan8293/ai_infra_summary/blob/main/docs/mflashkv-architecture-and-storage-comparison.md

<!-- BEGIN AUTO PROJECT CONCEPTS -->
## 关联概念（自动汇总）

以下概念由 canonical Concept 节点的 `projects:` 反向汇总。它表示该 Concept 页面已有直接公开证据将本项目列为实现/支持者；本区块是派生视图，不应手工维护，也不会从 `areas` 或关键词自动推断。

- [[concept/storage/Direct Storage IO|Direct Storage I/O]]
- [[concept/inference/kv-cache/KV Cache Offloading|KV Cache Offloading]]
- [[concept/storage/SSD-Backed KV Cache|SSD-Backed KV Cache]]
- [[concept/memory/SSD-NVMe Tier|SSD/NVMe Tier]]
- [[concept/inference/kv-cache/Tiered KV Cache|Tiered KV Cache]]

<!-- END AUTO PROJECT CONCEPTS -->

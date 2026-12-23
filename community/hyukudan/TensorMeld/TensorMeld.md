---
type: project
name: TensorMeld
linked_people: []
layer: distributed-serving
status: active
maturity: research-prototype
repository: https://github.com/hyukudan/tensormeld
areas: [heterogeneous-inference, pd-disaggregation, placement-planning, kv-transfer, topology-aware-scheduling]
hardware: [nvidia, amd]
companies: []
integrations: []
code_availability: public
last_verified: "2026-12"
linked_companies: []
---
# TensorMeld

## 项目简介

面向异构本地推理的规划与路由层，显式建模计算能力、物理内存池、互连成本及执行状态兼容性。AMD-first，编排核心以硬件中立为目标。当前为 pre-alpha，原生引擎尚未成为完整验收的 TensorMeld 后端。

## 架构与工程价值

- 根据模型、内存和链路约束决定 Prefill/Decode 放置，支持远程 Prefill 路由与状态交接。
- 官方实验：RTX PRO 6000 工作站经 1 GbE 向 AMD Strix Halo 节点交接状态；两个 AMD 节点间采用双 USB4。Qwen 实验逐层传输、双连接及无损 codec。
- DeepSeek V4.1 Flash 1017 的 2048-token 导出状态为 4.72 MB；作者报告 2K/8K/32K 异构 TTFT 为 3.64/4.39/12.20 s。采用特定量化及专用引擎，不能外推到通用 vLLM KV 格式。
- CUDA Prefill 对 AMD 参考路径进行数值一致性验证。Qwen 实验报告 64 个生成 token 一致；MiniMax 实验通过特定 FP32 参考状态门禁，但整体质量门禁尚未通过。
- 未验证通用跨引擎 KV layout 转换、RDMA zero-copy、Ascend/CANN 或生产级规模部署。

## 生态关系

- [[Mooncake]]、[[NIXL]]：数据传输与状态放置的技术邻接，未确认直接集成。
- [[LMCache]]：KV 状态管理的技术邻接。
- [[llm-d]]：分布式路由与 PD 编排的技术邻接。
- 同所有者的 [Strix Halo Engine Lab](https://github.com/hyukudan/strix-halo-engine-lab) 承担 C++/HIP 原生执行；[Hyperloom](https://github.com/hyukudan/hyperloom) 承担集成与生命周期控制。后者不是图谱已有 AMD-AGI/Hyperloom，不能合并或推断共同治理。此次不另建这两个项目节点。

## 主要维护者 / 组织

GitHub namespace hyukudan；官方 README 明确描述三个关联项目的职责。个人真实身份及组织归属未核实。

## Sources

- https://github.com/hyukudan/tensormeld
- https://github.com/hyukudan/tensormeld/blob/main/src/tensormeld/prefill_offload.py
- https://github.com/hyukudan/strix-halo-engine-lab

审核：2026-12-17 用户决定收录。

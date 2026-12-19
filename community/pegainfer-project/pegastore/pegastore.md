---
type: project
name: pegastore
layer: storage
status: active
maturity: research-prototype
repository: https://github.com/pegainfer-project/pegastore
areas: [topology-aware-storage, numa, gpu-memory, rdma, kv-cache, weight-distribution]
hardware: [nvidia]
linked_people: []
linked_companies: []
code_availability: public
license: Apache-2.0
last_verified: "2026-12"
---
# pegastore

面向 AI 数据的拓扑感知不可变对象存储。以 slot、device placement 和最近副本读取统一权重、KV Cache、Hidden States 的访问。Rust Store/raw::Access 接口，Local backend 使用 NUMA pinned DRAM、CUDA copy engine 与 NVLink；publish 借用 GPU 内存作为副本。

## 工程价值与证据

官方 README 报告 GB300 四卡、4 GiB 权重分片聚合读取：单 NUMA 253 GB/s、双 NUMA 693 GB/s、增加 GPU 副本 794 GB/s。单主机双 100GbE bond 的 GPU RDMA READ 为 22.9 GiB/s，逐字节校验。均为作者报告，非独立复测，不能外推为跨节点服务吞吐。

Remote backend 尚待实现；不提供 prefix matching、lease、pin、migration、quota 或持久化保证，这些部分是明确非目标而非承诺路线图。尚未确认昇腾支持及首次公开日期。

## 生态关系

- [[community/pegainfer-project/kern/kern|Kern]]：同 GitHub 组织，技术邻接，未确认个人维护者重合或直接集成。
- [[community/novitalabs/pegaflow/pegaflow|PegaFlow]]：README 明确部分 CUDA backend 派生自 pegaflow；具体代码谱系待进一步核验。
- [[Mooncake]]、[[NIXL]]：数据传输与存储技术邻接，区别在于对象语义和拓扑感知副本放置；非已验证集成。

## Sources

- https://github.com/pegainfer-project/pegastore
- https://github.com/pegainfer-project/pegastore/blob/main/docs/INTERFACE.md
- https://github.com/pegainfer-project/pegastore/blob/main/LICENSE

审核：2026-12-19 用户决定收录。

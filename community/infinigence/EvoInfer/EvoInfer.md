---
type: project
name: EvoInfer
aliases: [EvoInf-EvoInfer]
linked_people: []
linked_concepts:
  - "concept/inference/optimization/Agentic Inference Optimization"
layer: optimization
status: active
maturity: research-prototype
repository: https://github.com/infinigence/EvoInf-EvoInfer
areas: [agentic-inference-optimization, workload-capture, kernel-fusion, layer-optimization, serving-plugin, correctness-gate, performance-evidence]
hardware: [nvidia]
integrations: [EvoKernel, SGLang]
companies: ["无问芯穹"]
linked_companies:
  - "company/无问芯穹/无问芯穹"
code_availability: public
license: Apache-2.0
last_verified: "2026-12"
---
# EvoInfer

## 项目简介

无问芯穹 EvoInf 社区的端到端 LLM 推理优化 reference harness（README v0.0.1），以及可独立安装的优化成果 Achievement。2026-12-17 发布。将真实 workload capture、算子/层级优化、插件集成与独立端到端验收组织为可复用工作流。

## 工程机制

- staged DAG：discover → baseline → capture → block.* → layer → integrate → round → e2e；另有 autonomous 简化循环。
- 默认使用 [[EvoKernel]] hiker adapter，也可使用 generic 或自定义 optimizer plugin；控制面冻结 workload/precision 合约，强制 block 到 layer 的 seed inheritance，并负责交错 A/B 验收。
- 目标 model.repo 必须预先提供可加载 serving plugin 或 editable engine checkout；各阶段使用隔离 snapshot，优化成果通过默认关闭的 feature flags 集成。不是从零生成任意引擎的工具。
- 外部 experiment workspace 保存模型、权重、站点配置、设备池、并行布局及评测配置；权重只读。支持单机设备组及 TP/DP/EP/DCP/PP 配置表达，不等同于集群级自治调度或在线热更。
- Achievement 将优化后的 forward/fused decode kernels 作为独立插件交付，公开成果无需修改 SGLang 核心源码、无需运行 Harness 即可安装。

## 公开成果与性能边界

官方 Achievement README：2026-12-07/08，NVIDIA SM103，SGLang 0.5.23，同硬件同 flags。

| 插件 | 场景 | 原始 → 优化 | 比例 |
| --- | --- | --- | --- |
| NV-GLM-5.3-TP8 | 单并发 mixed node | 7.83 → 5.11 ms/round | 1.53× |
| NV-GLM-5.3-DP4TP4 | 多并发 PD decode，fake KV | 41.88 → 26.19 ms/step | 1.60× |
| NV-Kimi-K3-TP8DCP8EP8 | 多并发 PD decode，fake KV | 69.25 → 45.89 ms/step | 1.51× |

上述为作者报告，非独立复现；step/round 不直接等于真实服务 TPOT 或吞吐。发布消息中的 GLM/Kimi 吞吐 +38%/+59% 属不同口径，未在本次独立复现。当前公开插件仅 SM103，vLLM 是 Harness 可适配目标，不能标为已验证 Achievement 插件。社区宣布国产芯片 Day 0，不等于已公开 Ascend、沐曦、海光、摩尔线程的优化插件；具体型号/量化/复现数据待核实。

## 生态关系

- [[EvoKernel]]：默认算子优化器，明确软件集成。
- [[SGLang]]：公开 Achievement 插件运行目标；[[vLLM]]：可适配目标，未核实已交付插件。
- [[InferRSI]]：优化实验与独立门禁技术邻接；EvoInfer 侧重算子到 layer 到 E2E 的继承与插件交付。
- [[RSInfer]]：运行时事务式变更和状态保留互补，未发现直接集成。
- [[RedRSI-Serve]]、[[MindIE-Motor]]：运行期更新及集群编排的技术邻接，未证实直接集成。
- [[EngineTailor|EvoEngine（EngineTailor）]]：同社区的专属引擎路线，非必选依赖。

## 主要维护者 / 组织

上游 namespace infinigence（无问芯穹）。尚未核实个人核心维护者。主仓 LICENSE 核实 Apache-2.0。

## Sources

- https://github.com/infinigence/EvoInf-EvoInfer
- https://github.com/infinigence/EvoInf-EvoInfer/blob/main/docs/CONFIGURATION.md
- https://github.com/infinigence/EvoInf-EvoInfer/blob/main/achievement/README.md
- https://github.com/infinigence/EvoInf-EvoInfer/blob/main/LICENSE

审核：2026-12-17 用户决定收录。

<!-- BEGIN AUTO PROJECT CONCEPTS -->
## 关联概念（自动汇总）

以下概念由 canonical Concept 节点的 `projects:` 反向汇总。它表示该 Concept 页面已有直接公开证据将本项目列为实现/支持者；本区块是派生视图，不应手工维护，也不会从 `areas` 或关键词自动推断。

- [[concept/inference/optimization/Agentic Inference Optimization|Agentic Inference Optimization]]

<!-- END AUTO PROJECT CONCEPTS -->

<!-- BEGIN AUTO COMMUNITY COMPANY LINKS -->
## 关联公司（自动汇总）

以下关系由公司页与本社区/项目页的显式元数据双向汇总。仅表示可核验的组织级关联，不因员工个人贡献自动推断公司治理或所有权。

- [[company/无问芯穹/无问芯穹|无问芯穹]]：公司页与社区/项目页均有显式记录。

<!-- END AUTO COMMUNITY COMPANY LINKS -->

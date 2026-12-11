---
type: project
name: "AscendRoad"
linked_people: []
linked_concepts:
  - "concept/inference/agent/Agent Skill"
  - "concept/inference/optimization/Agentic Inference Optimization"
layer: optimization
status: active
maturity: unknown
code_availability: public
repository: https://gitcode.com/cxs0507/AscendRoad
docs: https://gitcode.com/cxs0507/AscendRoad
areas:
  - serving-autotuning
  - pd-disaggregation
  - distributed-deployment
  - serving-simulation
  - agent-skill
  - ascend-inference
hardware:
  - ascend
last_verified: "2026-12"
linked_companies: []
---

# AscendRoad

## 项目简介
面向昇腾 NPU 的模型适配、部署与调优 Skill 集合。公开 README 声明自动部署、压测、参数寻优及仿真；是集群配置优化流程的候选参考，而非已经证明成熟的生产集群控制器。

## 核心机制与证据边界
- `automatic-model-installation` / `automatic-model-performance-test`：部署和性能测试。
- `ascend-vllm-collector`：多机配置、日志及性能信息收集。
- `model-oob-perf-optimize`：工作负载建模、参数配置、测试与结果分析，README 列出 PD 分离、阶梯、智能和集群加速模式。
- `model-oob-perf-simulation`：PD 混部与分离的仿真入口。

README 级证据；尚未逐文件核实 `competition` / `vllm_cluster` 插件、跨主机租约、持续生产监控、灰度发布、回滚或具体型号支持。不能将支持多机实验描述成已完成在线 Cluster RSI。

## 技术关系
[[concept/inference/optimization/Agentic Inference Optimization|Agentic Inference Optimization]]、[[concept/inference/agent/Agent Skill|Agent Skill]]；与 [[community/Ascend/msmodeling/msModeling|msModeling]] 的仿真搜索、[[community/Ascend/msserviceprofiler/msServiceProfiler|msServiceProfiler]] 的真机调参及 [[community/Ascend/MindIE-Motor/MindIE-Motor|MindIE-Motor]] 的分布式执行在架构上互补，未核实存在直接集成。

## 来源
- https://gitcode.com/cxs0507/AscendRoad

上游仓库命名空间为 `cxs0507`，README 提及 Ascend-SACT；不据此推断个人雇佣或公司治理。

<!-- BEGIN AUTO PROJECT CONCEPTS -->
## 关联概念（自动汇总）

以下概念由 canonical Concept 节点的 `projects:` 反向汇总。它表示该 Concept 页面已有直接公开证据将本项目列为实现/支持者；本区块是派生视图，不应手工维护，也不会从 `areas` 或关键词自动推断。

- [[concept/inference/agent/Agent Skill|Agent Skill]]
- [[concept/inference/optimization/Agentic Inference Optimization|Agentic Inference Optimization]]

<!-- END AUTO PROJECT CONCEPTS -->

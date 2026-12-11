---
type: project
name: "msModeling"
linked_people: []
linked_concepts:
  - "concept/inference/optimization/Agentic Inference Optimization"
layer: optimization
status: active
maturity: research-prototype
code_availability: public
repository: https://github.com/Ascend/msmodeling
docs: https://github.com/Ascend/msmodeling/blob/main/docs/en/user_guide/msmodeling_optix_user_guide.md
areas:
  - ascend-performance-modeling
  - serving-autotuning
  - agent-closed-loop-optimization
  - parallelism-search
  - serving-simulation
  - pso-search
hardware:
  - ascend
last_verified: "2026-12"
linked_companies: []
---

# msModeling

## 项目简介

昇腾官方开源的建模与服务性能优化项目。除 TensorCast / Serving 仿真外，内置 OptiX 面向真实 Serving 环境的自动寻优，是昇腾推理系统 RSI 的配置搜索基础。

## 核心机制

Serving 模拟在延迟/SLO 约束下搜索 PP、PD 及 Batch/并行策略；OptiX 通过 PSO、Early Rejection 和 AI Agent 闭环探索实际 vLLM、MindIE Serving 参数，提供优化器、插件与可恢复配置。仓库代码包含 optix/optimizer、plugins、serve_plan 等模块。

## 昇腾适配与限制

原生面向 Ascend，但主要是参数、部署计划与并行配置优化，并未核实能够任意自主改写 vLLM-Ascend Scheduler/KV 源码。910B/910C 的性能结果仍须真机校准。官方提及 MindIE 引擎支持不应自动等价为已集成 MindIE-Motor 控制面。

## 技术关系

[[concept/inference/optimization/Agentic Inference Optimization|Agentic Inference Optimization]]、[[concept/compiler/Autotuning|Autotuning]]、[[community/vllm-project/vLLM-Ascend/vLLM-Ascend|vLLM-Ascend]]。与 [[community/Ascend/msModelSlim/msModelSlim|msModelSlim]] 是不同仓库/目标。

## 维护组织与来源

上游组织：`Ascend`（以公开仓库治理与贡献证据为准，未确认个人维护者身份）。

- https://github.com/Ascend/msmodeling
- https://github.com/Ascend/msmodeling/blob/main/docs/en/user_guide/msmodeling_optix_user_guide.md
- https://github.com/Ascend/msmodeling/blob/main/README_EN.md

## 集群配置寻优（2026-12）
Throughput Optimizer 在给定设备数量、输入输出长度和 TTFT/TPOT SLO 下搜索 TP/EP/PP、P/D 配比等候选。OptiX 是实测参数寻优，官方指南另提供 Docker + SSH 的 custom_vllm 示例；应区分仿真筛选与真机评测，不能将模型预测当作实测。Agent 指南提供 throughput-optimizer-executor。与 [[community/Ascend/msserviceprofiler/msServiceProfiler|msServiceProfiler]] 的实测寻优能力有重叠，[[community/cxs0507/AscendRoad/AscendRoad|AscendRoad]] 提供互补工作流，[[community/Ascend/MindIE-Motor/MindIE-Motor|MindIE-Motor]] 是候选部署执行层；尚未验证三者直接联动或在线回滚。

- https://github.com/Ascend/msmodeling/blob/master/docs/zh/user_guide/msmodeling_throughput_optimizer_user_guide.md
- https://github.com/Ascend/msmodeling/blob/master/docs/zh/user_guide/msmodeling_optix_user_guide.md
- https://github.com/Ascend/msmodeling/blob/master/AGENTS.md

<!-- BEGIN AUTO PROJECT CONCEPTS -->
## 关联概念（自动汇总）

以下概念由 canonical Concept 节点的 `projects:` 反向汇总。它表示该 Concept 页面已有直接公开证据将本项目列为实现/支持者；本区块是派生视图，不应手工维护，也不会从 `areas` 或关键词自动推断。

- [[concept/inference/optimization/Agentic Inference Optimization|Agentic Inference Optimization]]

<!-- END AUTO PROJECT CONCEPTS -->

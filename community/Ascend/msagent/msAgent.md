---
type: project
name: "msAgent"
linked_people: []
linked_concepts:
  - "concept/inference/agent/Agent Skill"
layer: optimization
status: active
maturity: unknown
code_availability: public
repository: https://github.com/Ascend/msagent
docs: https://github.com/Ascend/msagent/blob/master/skills/README.md
areas:
  - agent-skill
  - cluster-profiling
  - slow-rank-detection
  - communication-diagnostics
  - computation-diagnostics
  - ascend-performance-analysis
hardware:
  - ascend
last_verified: "2026-12"
linked_companies: []
---

# msAgent

## 项目简介
MindStudio-Agent 是昇腾开发、调试、调优 Agent 工作台。集群级核心价值是 profiling 证据分析、快慢 Rank、通信和计算瓶颈归因。

## 集群诊断能力
公开 Skill 列表和集群 profiler 目录包含 `ascend-cluster-fast-slow-rank-detector` 等分析技能；可作为控制面触发 profiling 后的诊断工具。诊断结论仍需绑定 workload、rank、模型、引擎与 CANN 版本。

## 边界
已公开集群诊断能力不等于全局性能参数搜索、自动资源分配、在线发布和回滚。没有核实 msAgent 与 Motor/InferRSI 的自动执行闭环。

## 技术关系
[[concept/inference/agent/Agent Skill|Agent Skill]]；[[community/Ascend/MindIE-Motor/MindIE-Motor|MindIE-Motor]] 的 profiling 与 [[community/Ascend/msserviceprofiler/msServiceProfiler|msServiceProfiler]] 性能数据是拟议的诊断输入；[[community/mindie-agent/mindie-agent/MindIE Agent|MindIE Agent]] 知识文档明确覆盖来自 msAgent 的量化与精度工作流。

## 来源
- https://github.com/Ascend/msagent
- https://github.com/Ascend/msagent/blob/master/skills/README.md
- https://gitcode.com/Ascend/msagent/tree/master/skills/profiler
- https://github.com/mindie-agent/mindie-agent/blob/main/docs/knowledge-system.en.md

<!-- BEGIN AUTO PROJECT CONCEPTS -->
## 关联概念（自动汇总）

以下概念由 canonical Concept 节点的 `projects:` 反向汇总。它表示该 Concept 页面已有直接公开证据将本项目列为实现/支持者；本区块是派生视图，不应手工维护，也不会从 `areas` 或关键词自动推断。

- [[concept/inference/agent/Agent Skill|Agent Skill]]

<!-- END AUTO PROJECT CONCEPTS -->

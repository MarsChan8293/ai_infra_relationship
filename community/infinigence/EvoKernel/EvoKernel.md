---
type: project
name: EvoKernel
aliases: [EvoInf-EvoKernel]
linked_people: []
linked_concepts:
  - "concept/kernel/optimization/Agentic Kernel Optimization"
layer: optimization
status: active
maturity: research-prototype
repository: https://github.com/infinigence/EvoInf-EvoKernel
areas: [agentic-kernel-optimization, multi-agent, gpu-resource-pooling, correctness-gate, asynchronous-evaluation, recipe-reuse]
hardware: [nvidia]
companies: ["无问芯穹"]
linked_companies:
  - "company/无问芯穹/无问芯穹"
code_availability: public
license: Apache-2.0
last_verified: "2026-12"
---
# EvoKernel

## 项目简介

无问芯穹 EvoInf 社区的算子优化 Harness，使用 Coding Agent 优化 GPU kernel，并通过独立宿主机评估提交的 Git snapshot。2026-12-17 发布；首期社区成员之一。

## 工程机制

- hiker CLI 与 Flow SDK 支持单 Agent、多模型接力、并行 worktree 合并、Writer/Advisor、DSL 到 CUDA/PTX lowering 等 18 种 flow。
- hiker-gpud 管理 GPU lease；Agent workspace 无直接 GPU 或 Docker socket，短生命周期容器执行 GPU 任务。
- Submission Broker 接收 snapshot、异步评测并记录 ledger；Agent 不能修改官方测量逻辑和结果，Gate 基于独立评测及 flow exit reason 决定验收。
- 跨轮 state handoff、可选跨任务 shared memory（当前文档明确 Claude Code 的共享目录）；不能推断所有 Agent 自动共享统一知识库。
- SOL-ExecBench 使用预记录 baseline 与 SOL 估计；reference kernel 并不等于计分 baseline。公开 README 报告 42 次单 L2 算子实验、18 种 flow、每次 8 小时预算；发布宣传的 9 组测试几何平均 27.1× 尚未独立复现，不混用统计口径。

## 生态关系

- [[EvoInfer]]：官方默认算子优化后端（hiker adapter），明确集成。
- [[EngineTailor|EvoEngine（EngineTailor）]]：同社区专属引擎优化路线。
- [[Atrex Kernel Agent]]：独立评估与算子性能优化技术邻接；EvoKernel 增加多 Agent flow、GPU broker 和异步候选评估。
- [[Agentic Kernel Optimization]]：算子级自主优化闭环。

## 主要维护者 / 组织

上游 namespace infinigence（无问芯穹）。尚未核实个人核心维护者，不新建人物节点。

## 证据边界

公开安装说明面向 Linux NVIDIA GPU。四大国产芯片 Day 0 为社区发布声明，不等于本仓已具备各芯片完整后端；尚未核实 Ascend 等适配源码及实测。主仓 LICENSE 核实 Apache-2.0，第三方子模块另查。

## Sources

- https://github.com/infinigence/EvoInf-EvoKernel
- https://github.com/infinigence/EvoInf-EvoKernel/blob/main/DESIGN.md
- https://github.com/infinigence/EvoInf-EvoKernel/blob/main/src/hiker/submit/broker.py
- https://github.com/infinigence/EvoInf-EvoKernel/blob/main/LICENSE

审核：2026-12-17 用户决定收录。

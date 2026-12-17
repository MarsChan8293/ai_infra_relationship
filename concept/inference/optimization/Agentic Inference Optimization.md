---
type: concept
name: Agentic Inference Optimization
aliases:
  - AI Infra Optimization Agent
  - Autonomous Inference Optimization
  - Agentic AI Infra Optimization
  - 智能体推理优化
domain: inference
topic: optimization
related_concepts:
  - Agentic Kernel Optimization
  - Agent Harness
  - Agent Skill
  - Inference Scheduling
  - Parallelism
  - KV Cache Management
  - Autotuning
projects:
  - "EvoInfer"
  - "RSInfer"
  - "Crit"
  - "kern-rsi-demo"
  - "MetaInfer"
  - "Kern"
  - "VibeSys"
  - "RoofLang"
  - "GEAK"
  - "Hyperloom"
  - "CANNBot"
  - "FlashInfer-Bench"
  - "EAT"
  - "InferRSI"
  - "SEIS"
  - "msModeling"
  - "xLLM Workflow"
  - "community/qhy991/EngineTailor/EngineTailor"
  - "AscendRoad"
  - "MindIE-SD"
  - "RedRSI-Serve"
last_verified: "2026-12"
---

# Agentic Inference Optimization

## 一句话定义

Agentic Inference Optimization 把推理性能工程从一次性的人工分析，转化为由 AI agent 在可验证控制环中持续执行的自动优化过程：先建立 baseline 和性能证据，再诊断瓶颈、修改框架配置或源码、重新运行 correctness 与 benchmark，并只保留被真实测量证明有效的候选。

## 核心闭环

典型工作流不是“让模型给出优化建议”，而是：

```text
Baseline
  ↓
Profile / Observe
  ↓
Diagnose
  ↓
Plan
  ↓
Modify Config / Source
  ↓
Build / Restart
  ↓
Correctness
  ↓
Benchmark
  ↓
Keep / Revert
  ↓
Memory / Next Iteration
```

其中 Agent 适合承担诊断、规划、代码修改和候选生成；Harness / Evaluator 则负责 baseline、执行、正确性、性能测量、promotion 和 rollback。性能结论必须来自真实评测，而不是模型自我判断。

## 优化对象

Agentic Inference Optimization 的搜索空间可以覆盖多个层级：

- **Framework configuration**：batch、并发、并行度、cache、graph mode、attention backend 等。
- **Framework source**：scheduler、model runner、KV path、通信 overlap、host/runtime overhead。
- **System architecture**：TP / DP / EP / PP、P/D disaggregation、placement、routing、cache lifecycle。
- **Kernel / operator**：当瓶颈下沉到算子层时进入 [[Agentic Kernel Optimization]]。
- **Hardware-specific backend**：根据 NVIDIA CUDA 或 Ascend CANN / AscendC 的 profiler、compiler 与 runtime 反馈选择不同优化动作。

## Agent Harness 与 Agent Skill 在闭环中的位置

[[concept/inference/agent/Agent Harness|Agent Harness]] 提供 session、tool、permission、sandbox、model backend 和 durable execution 等运行时能力；[[concept/inference/agent/Agent Skill|Agent Skill]] 提供 profiler guide、benchmark procedure、capacity rule、incident recipe 等领域知识。二者都可以成为优化系统的组成部分，但单独存在时都不等于完整的 agentic optimization：是否属于本概念，关键看是否具备可测量、可验证、可 promotion / rollback 的优化闭环。

## 与传统 Autotuning 的区别

传统 [[Autotuning]] 往往在预定义参数空间内做搜索，例如 tile size、block size、并行度或 batch 参数。Agentic Inference Optimization 的动作空间更开放，可以同时修改配置、源码、算法结构与 kernel，并使用 profiling、compiler diagnostics、历史实验和代码上下文形成新的假设。

因此两者不是替代关系：Autotuning 可以作为 Agentic Optimization 内部的一个确定性搜索器。

## 与 Agentic Kernel Optimization 的关系

[[Agentic Kernel Optimization]] 是更底层的代码优化闭环。Inference Agent 应先判断性能瓶颈是否真的来自 kernel，再决定是否下钻；kernel microbenchmark 的局部提升也必须回到真实 serving workload 做端到端验证。

## 项目实现

[[community/infinigence/EvoInfer/EvoInfer|EvoInfer]] 以 workload capture、block/layer 优化、插件集成和独立 E2E 验收组织闭环，默认调用 [[community/infinigence/EvoKernel/EvoKernel|EvoKernel]]；公开 Achievement 面向 NVIDIA SM103/SGLang，不等同于国产芯片完整开源或生产集群自治。

[[community/UC Berkeley/EAT/EAT|EAT（Evolving Agent Teams）]] 通过 Supervisor 反思评测与迭代记录，自主修改优化任务的 agent 团队配置；除了 kernel 任务，官方公开了 Apple M4 Pro 上 Qwen3.8-Flash-Next 本地推理引擎的优化实验。它提供了面向 inference code 的 agent-team 自演化控制层参考，但不等于直接兼容现有 vLLM 或 Ascend 后端。

[[community/MetaInfer/MetaInfer|MetaInfer]] 直接把 LLM 用于 inference framework generation、model porting 与 kernel optimize → benchmark 循环，是当前仓库中最直接的 AI-for-AI-Infra 实现之一。

[[community/pegainfer-project/kern/kern|Kern]] 将模型执行定义为 Agent 可修改的 Manifest 和编译 Kernel，并提供验证/对照机制；其 Runtime 不必随模型更新而修改。

[[community/uw-syfi/vibesys/VibeSys|VibeSys / VibeServe]] 让 Agent 从需求、硬件和 workload 出发生成或改写完整 Serving Stack，使用跨轮设计、独立 Judge 及正式 Benchmark 控制优化闭环。两者都连接 [[concept/inference/optimization/Model-Specialized Inference Engine|Model-Specialized Inference Engine]]。

[[community/yzygitzh/RoofLang/RoofLang|RoofLang]] 把 workload、hardware、placement、parallelism、KV lifecycle 与 graph transformation 暴露给 persistent optimizer agent，并通过 analytical simulation 搜索 throughput / interactivity 的系统设计空间。它更偏 architecture search，而不是直接修改现有 serving engine，但属于同一类“让 agent 闭环优化推理系统”的机制。

[[community/flashinfer-ai/FlashInfer-Bench/FlashInfer-Bench|FlashInfer-Bench]] 连接 AI-generated kernel 与真实 serving engine：先用 FlashInfer Trace 和 benchmark harness 做 correctness / performance evaluation，再通过 `apply()` 把最佳实现动态替换进 SGLang / vLLM。它因此是 kernel-level agent optimization 向 production inference validation 过渡的关键桥梁。

[[community/crit-labs/Crit/Crit|Crit]] 将 Core、可组合 Plugin、模型模板、Kernel 模板和独立 crit-eval 组织为 Coding Agent 的引擎开发 SDK；候选固定源码与评测记录，支持插件级 reference test、消融及物理性能上限分析。当前公开定位为单模型单机；不能据此推定 Ascend 或分布式集群自优化。

[[community/open-agent-infra/RSInfer/RSInfer|RSInfer]] 将可变 Logic Unit 与长期驻留 State Unit 解耦，以依赖图推导最小安全变更范围，再通过多 rank 事务、CUDA Graph guard、Identity 和独立冷启动验收支持在线代码演进。其外层 RSI 优化插件与 serving core 解耦；普通代码热更新可能需要 drain，修改微内核本身仍需重启。有限状态模型检查不等于完整生产故障恢复证明。

## 设计原则

- **Measurement is ground truth**：性能晋级由 Harness 决定。
- **Correctness before performance**：任何候选先过正确性 gate。
- **Deterministic control plane**：预算、超时、状态机、rollback 和 promotion 不交给 LLM 自由决定。
- **Evidence compounding**：成功与失败实验都应进入 Recipe / Memory。
- **Hierarchical optimization**：先定位 framework / communication / scheduler / kernel 哪一层是瓶颈，再进入对应 optimizer。
- **Hardware-aware but interface-stable**：上层保留统一 TaskSpec / Evaluator，底层由 NVIDIA / Ascend adapter 提供 profiler、compiler 与 benchmark 能力。

[[community/qhy991/EngineTailor/EngineTailor|EvoEngine（原 EngineTailor）]] 以 target-scoped minimal complete engine 为优化对象，隔离 Agent 提案与受保护的独立验收，跨 target 复用条件化 recipes，重新 qualification；直接支持 Humanize flow。

[[community/pegainfer-project/kern-rsi-demo/kern-rsi-demo|kern-rsi-demo]] 以 Kern Manifest 上真实 workload 加权 GPU seconds 为优化目标，通过 Coordinator、隔离 Worker、单 GPU lease、ABBA 与独立门禁控制晋级；是可运行的单 GPU 研究示例，不代表分布式生产优化。

## Sources

- https://github.com/infinigence/EvoInf-EvoInfer
- https://github.com/infinigence/EvoInf-EvoEngine

- https://github.com/open-agent-infra/RSInfer
- https://arxiv.org/abs/2612.05815v3
- https://github.com/open-agent-infra/RSInfer/blob/master/tests/framework/formal/README.md

- https://github.com/crit-labs/crit/blob/main/docs/CHARTER.md
- https://github.com/crit-labs/crit/blob/main/docs/PLUGINS.md
- https://github.com/crit-labs/crit-eval

- https://github.com/pegainfer-project/kern-rsi-demo/blob/main/loop/README.md

- https://github.com/qhy991/EngineTailor
- https://arxiv.org/html/2611.37129v1

- https://github.com/MetaInfer/MetaInfer
- https://github.com/pegainfer-project/kern
- https://github.com/uw-syfi/vibesys
- https://github.com/caoshiyi/EAT
- https://github.com/yzygitzh/rooflang
- https://github.com/NVlabs/kda
- https://github.com/LancerLab/croqtile
- https://github.com/flashinfer-ai/flashinfer-bench
- https://arxiv.org/abs/2601.00227

## 新增推理系统 RSI 工程项目（2026-11）

- [[community/InferMatrixLab/InferRSI/InferRSI|InferRSI]]：以固定正确性/性能门禁和历史实验知识支撑推理优化。
- [[community/smth-fun/SEIS/SEIS|SEIS]]：Coding Agent 多轮修改完整推理引擎源码，当前以 NVIDIA/CUDA 和 mini-SGLang 为研究基线。
- [[community/Ascend/msmodeling/msModeling|msModeling / OptiX]]：昇腾 Serving 实测参数及并行计划自动搜索，不等同于任意源码进化。
- [[community/xLLM-AI/xllm-workflow/xLLM Workflow|xLLM Workflow]]：昇腾 xLLM 的 Research/Code/Validate/Record 工程优化闭环。
- [[community/OpenRSI-Foundation/RSI-Harness/RSI-Harness|RSI-Harness]]、[[community/mindie-agent/mindie-agent/MindIE Agent|MindIE Agent]]、[[community/mindie-agent/mindie-bench/mindie-bench|mindie-bench]] 分别提供长周期隔离实验、NPU Agent 工具/知识、独立 Judge；单独存在不等于已完成全栈自动优化。
- [[community/SakanaAI/ShinkaEvolve/ShinkaEvolve|ShinkaEvolve]] 提供可迁移的程序种群进化算法，但原生 Ascend 推理适配尚未确认。

## 集群级推理自优化（2026-12）
集群层优化以固定资源和业务负载下的 SLO goodput 为目标，联合选择 P/D 配比、并行度、批处理、缓存和放置策略。需区分仿真、真机搜索、诊断、资源执行、实验验收与生产发布。[[community/cxs0507/AscendRoad/AscendRoad|AscendRoad]] 的 README 声明 PD 分离与集群加速寻优流程；[[community/Ascend/MindIE-SD/MindIE-SD|MindIE-SD]] 的公开 Agent 工作流是多模态领域的优化实现。[[community/Ascend/msmodeling/msModeling|msModeling]] 负责 SLO 仿真与 OptiX 实测寻优；[[community/Ascend/msserviceprofiler/msServiceProfiler|msServiceProfiler]] 是确定性参数搜索/采集组件（不是独立 Agent）；[[community/Ascend/msagent/msAgent|msAgent]] 是诊断工具；[[community/Ascend/MindIE-Motor/MindIE-Motor|MindIE-Motor]] 是候选集群执行底座；[[community/InferMatrixLab/InferRSI/InferRSI|InferRSI]] 提供本地多卡及可扩展实验验收。该组合是架构参考，不是已集成的产品或已实测的生产自治闭环。

- https://gitcode.com/cxs0507/AscendRoad
- https://github.com/Ascend/MindIE-SD/blob/dev/.agents/README.md
- https://github.com/Ascend/msmodeling/blob/master/docs/zh/user_guide/msmodeling_throughput_optimizer_user_guide.md
- https://github.com/Ascend/msserviceprofiler/blob/master/docs/zh/user_guide/serviceparam_optimizer_instruct.md


## RedRSI-Serve（2026-12）
[[community/redai-studio/RedRSI-Serve/RedRSI-Serve|RedRSI-Serve]] 提供双层多 Agent 自进化、引擎热更新及独立正确性/性能门禁，公开 SGLang、vLLM、vLLM-Ascend 三类适配补丁。官方 README 报告 16×950DT 四节点 12P:4D 多模态推理从 0.50 到 9.60 QPS（未独立复测）；不能据此推定通用生产集群自治或已集成 MindIE-Motor。

- https://github.com/redai-studio/RedRSI-Serve/blob/main/README.md

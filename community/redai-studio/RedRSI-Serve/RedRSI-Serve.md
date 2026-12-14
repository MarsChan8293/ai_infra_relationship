---
type: project
name: RedRSI-Serve
linked_people: []
linked_concepts:
  - "concept/inference/optimization/Agentic Inference Optimization"
layer: optimization
status: active
maturity: research-prototype
code_availability: public
repository: https://github.com/redai-studio/RedRSI-Serve
docs: https://github.com/redai-studio/RedRSI-Serve/blob/main/docs/ARCHITECTURE.md
hardware: [nvidia, ascend]
integrations: [SGLang, vLLM, vLLM-Ascend]
areas:
  - agentic-inference-optimization
  - multi-agent
  - correctness-gate
  - controlled-benchmark
  - kernel-optimization
  - hot-swap-runtime
  - distributed-serving
  - collective-communication
  - workflow-evolution
last_verified: "2026-12"
linked_companies: []
---

# RedRSI-Serve

## 项目简介

面向异构 GPU/NPU 推理服务的 Infra RSI 系统，以多 Agent 双层自进化工作流、隔离候选修改、低开销热更新运行时及独立验证实现推理引擎持续优化。Apache-2.0；控制面基于 Python 标准库，包含 CLI、TUI、Web Observatory。公开三种引擎热更新适配及八组场景补丁。收录优先级：P0（研究关注，非生产成熟度评级）。

## 核心机制

- 内环：算子、计算图/投机解码、调度、模型层、集合通信 Agent 并行生成候选；按瓶颈增减角色。
- 外环：审计历史实验轨迹，演化工作流及硬件范围限定的经验记忆，使用 Pareto 晋级/回滚。
- 隔离 Git worktree、保护模型权重与验收基准，异步 CPU 编译，SJF + aging 调度验证任务。
- Tier 1 策略刷新约 1s；Tier 2 代码/图热更新约 10s；Tier 3 权重/编译图常驻缓存约 30s。官方报告单轮验证周转 188.3s → 23.9s；不是所有环境的保证。
- 精度门禁：host/scheduler/routing 修改要求 bit-exact；低精度 kernel 允许校准噪声阈值，不能概括为所有 logits/KV 逐位一致。
- 优化后输出 engine.patch、启动配置及实验记录；不直接修改全局 site-packages。

## 引擎与硬件

[[community/sgl-project/SGLang/SGLang|SGLang]]：ZMQ 全 rank 热更新、CUDA IPC 权重缓存、显存池扩展。[[community/vllm-project/vLLM/vLLM|vLLM]]：collective RPC、WorkerExtension、自定义算子重绑定与 CUDA Graph 重捕获。[[community/vllm-project/vLLM-Ascend/vLLM-Ascend|vLLM-Ascend]]：ACL Graph pool 再生成、Triton-Ascend 重绑定、CANN StaticKernel cache。公开 patch 是项目自身适配，不表示已合入上游。

## 性能证据（项目 README 自报，未独立复测）

| 场景 | 指标 | 相对基线 |
|---|---|---|
| 16×950DT Qwen-VL，四节点 12P:4D | 在线 0.50→9.60 QPS | 19.2×；相对人工专家 3.0× |
| 8×H800 Qwen-27B SGLang | 在线 1069.6→5059.3 tok/s | 4.73× |
| 16×910C DS-V4.1 vLLM-Ascend | 在线 85.1→228.8 tok/s | 2.69×；24h 3.01× |
| 16×910C DS-V4.1 | Batch 96.3→429.7 tok/s | 4.46× |
| 8×H20 DS-V4.1 SGLang | 在线 709.5→898.6 tok/s | 1.27× |

950DT 长周期真实多模态负载与开源单池 synthetic reproduction 不等价；各场景基线、负载、SLO 不同，不能横向比较。建议对照 minimal / vanilla-engine / full 三组隔离配置区分部署调优和源码收益。

## 集群自优化与技术关系

[[concept/inference/optimization/Agentic Inference Optimization|Agentic Inference Optimization]] 的全栈闭环实例。与 [[community/InferMatrixLab/InferRSI/InferRSI|InferRSI]] 的受控实验、[[community/qhy991/EngineTailor/EngineTailor|EngineTailor]] 的引擎特化及 [[community/smth-fun/SEIS/SEIS|SEIS]] 的源码进化具有技术关联；与 [[community/OpenRSI-Foundation/RSI-Harness/RSI-Harness|RSI-Harness]] 的长周期隔离实验可互补；未确认直接集成或共同作者。

四节点 PD 实验支持集群级优化研究价值，但未核实通用集群资源租约、Kubernetes 动态扩缩容、异构 KV 共享、生产灰度和故障自愈。[[community/Ascend/MindIE-Motor/MindIE-Motor|MindIE-Motor]] 是拟议执行底座，需另行实现集群 Adapter、资源隔离、跨实例指标、分布式一致性门禁、候选发布和回滚，不是现有依赖。

## 维护组织与来源

GitHub 上游命名空间 redai-studio；官方 README 技术报告署名包含 RedRSI Team 及 12 名个人作者。暂不从署名推断个人维护权限、雇佣关系或公司主导关系。

- https://github.com/redai-studio/RedRSI-Serve
- https://github.com/redai-studio/RedRSI-Serve/blob/main/README.md
- https://github.com/redai-studio/RedRSI-Serve/blob/main/docs/ARCHITECTURE.md
- https://github.com/redai-studio/RedRSI-Serve/tree/main/engines
- https://github.com/redai-studio/RedRSI-Serve/tree/main/engines/releases/vllm-ascend-16xAscend950DT-Qwen-VL

<!-- BEGIN AUTO PROJECT CONCEPTS -->
## 关联概念（自动汇总）

以下概念由 canonical Concept 节点的 `projects:` 反向汇总。它表示该 Concept 页面已有直接公开证据将本项目列为实现/支持者；本区块是派生视图，不应手工维护，也不会从 `areas` 或关键词自动推断。

- [[concept/inference/optimization/Agentic Inference Optimization|Agentic Inference Optimization]]

<!-- END AUTO PROJECT CONCEPTS -->

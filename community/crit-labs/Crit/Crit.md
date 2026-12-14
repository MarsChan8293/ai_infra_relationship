---
type: project
name: Crit
linked_people: []
linked_concepts:
  - "concept/inference/optimization/Agentic Inference Optimization"
  - "concept/inference/optimization/Model-Specialized Inference Engine"
layer: optimization
status: active
maturity: research-prototype
repository: https://github.com/crit-labs/crit
docs: https://github.com/crit-labs/crit/blob/main/docs/CHARTER.md
areas: [inference-framework-generation, agentic-inference-optimization, model-specialized-inference-engine, agent-harness, kernel-optimization, performance-evaluation, plugin-architecture]
hardware: [nvidia]
integrations: []
companies: []
code_availability: public
last_verified: "2026-12"
linked_companies: []
---
# Crit

Crit（上游写作 `crit`）是面向 Coding Agent 的专用推理引擎开发与优化 SDK：针对指定 LLM、机器及业务目标，从已有引擎出发优化，或构建新的可服务引擎。Core 本身没有模型层计算，不是可独立运行的完整推理引擎。仓库创建于 2026-10-06；2026-12-14 的主仓提交 3f1f1e26 为 crit 0.30.0。Apache-2.0（第三方派生组件应另核许可证）。

## 架构

- **Core**：请求、session、admission、并发 step scheduler、停止规则、sampling 控制、chat template、state cache 与设备内存账本、服务及 Eval 契约；不包含具体模型算术。
- **Inference / Plugins**：model、placement、projections、attention、kv_cache、sampler、drafter 等 slot。manifest 定义 fills / needs / provides / conflicts / devices / requires 等；加载时检查依赖与内存预算，插件可以融合多个 slot，运行期直接调用，不必逐 token 动态分派。插件具有独立 reference test、配置和消融工具。
- **Kernels**：可针对设备和 shape 构建与 sweep 的 kernel 模板，以及共享低层构件；不是预编译 kernel 分发平台。
- **Models**：model-template、模型机制组件和已完成的模型插件缓存；Agent 可以组合已有机制或编写新的模型插件。
- **CLI / MCP**：crit run 管理 recon、plan、candidate、build、check、Eval、ablation 等记录；crit serve 提供服务；crit mcp 暴露相关工具。Agent 负责提出和实现候选，工具链负责记录与测量。
- **Eval**：独立仓库 crit-eval，统一 OpenAI-compatible API、质量参考、性能度量及设备物理上限估计；候选封存源码、模型身份与测量证据，便于比较和复查。

## 性能与工程边界

官方 README 报告单 RTX 5090（32 GB）上 Qwen4-35B-A3B NVFP4 的 Agent 构建耗时 8h19m、五个候选，sampled decode 442.1 tok/s，prefill 9824 tok/s。另一次同 checkpoint、同设备的 Eval 对比，crit 439.8 tok/s、llama.cpp 232.8 tok/s（1.89×）；两者量化执行路径不完全相同，采用 speed / relaxed exactness。Qwen3.8-27B speed / preserve 分别为 199.5 / 177.2 tok/s sampled decode，7552 / 2371 tok/s prefill；mean KL 0.087 / 0.018。以上为项目报告而非独立复测；preserve 也不能直接等同于端到端 logits/KV 逐位一致。200K 是评测上下文覆盖范围，不应将总体 decode 数据直接写成 200K 点实测值。官方单独报告上述 MoE 在 200K 下 380 tok/s（对比测试）。

公开验证主要是 NVIDIA CUDA 单机案例。插件 manifest 的设备枚举包括 CUDA、ROCm、Metal、Vulkan、CPU、host，但枚举不是实测支持矩阵。尚未确认 Ascend/CANN 原生后端、跨节点 TP/EP、PD 分离或生产集群自治。expert-offload 的专家权重分层并不证明支持分布式 KV Cache 卸载。

## 生态关系

- [crit-eval](https://github.com/crit-labs/crit-eval)：同组织独立评测组件，官方明确集成。
- [crit-hub](https://github.com/crit-labs/crit-hub)：按模型及 GPU 登记引擎、固定 checkpoint 与源码；非排行榜。官方 charter 同时列出 [crit-engines](https://github.com/crit-labs/crit-engines) 作为封存引擎源码仓；本次尚未独立检查其代码，不单独创建节点。
- [[community/MetaInfer/MetaInfer|MetaInfer]]：同为 Agent 驱动生成，Crit 增加具体 Core / plugin contract、可复用机制与 Eval 工具链；属于技术对照。
- [[community/qhy991/EngineTailor/EngineTailor|EngineTailor]]：同为目标专用引擎优化与候选验证，Crit 更强调可复用 SDK 和 plugin slot 组合；未确认直接集成。
- [[community/pegainfer-project/kern/kern|Kern]]、[[community/NVIDIA/Flare/Flare|Flare / Hyperflare]]：专用模型执行与通用 runtime 解耦的相邻路线。
- [[concept/inference/optimization/Agentic Inference Optimization|Agentic Inference Optimization]]、[[concept/inference/optimization/Model-Specialized Inference Engine|Model-Specialized Inference Engine]]：核心技术概念。

## 主导组织与证据

GitHub 主仓归属 crit-labs；最近三个版本提交（0.28.0、0.29.0、0.30.0）关联 GitHub handle yafitzdev，可确认版本提交贡献，个人身份、正式治理角色和公司归属尚未核实，不据此建立人物或公司节点。

## Sources

- https://github.com/crit-labs/crit
- https://github.com/crit-labs/crit/commit/3f1f1e26fcc07ef344bf497b57339a52d0752654
- https://github.com/crit-labs/crit/blob/main/LICENSE
- https://github.com/crit-labs/crit/blob/main/docs/CHARTER.md
- https://github.com/crit-labs/crit/blob/main/docs/PLUGINS.md
- https://github.com/crit-labs/crit/blob/main/docs/BUILDING_ENGINES.md
- https://github.com/crit-labs/crit-eval
- https://github.com/crit-labs/crit-hub

<!-- BEGIN AUTO PROJECT CONCEPTS -->
## 关联概念（自动汇总）

以下概念由 canonical Concept 节点的 `projects:` 反向汇总。它表示该 Concept 页面已有直接公开证据将本项目列为实现/支持者；本区块是派生视图，不应手工维护，也不会从 `areas` 或关键词自动推断。

- [[concept/inference/optimization/Agentic Inference Optimization|Agentic Inference Optimization]]
- [[concept/inference/optimization/Model-Specialized Inference Engine|Model-Specialized Inference Engine]]

<!-- END AUTO PROJECT CONCEPTS -->

---
type: project
name: RSInfer
linked_people: []
linked_concepts:
  - "concept/inference/optimization/Agentic Inference Optimization"
  - "concept/inference/optimization/Model-Specialized Inference Engine"
layer: inference-engine
status: active
maturity: research-prototype
repository: https://github.com/open-agent-infra/RSInfer
docs: https://github.com/open-agent-infra/RSInfer/blob/master/README.md
areas: [llm-inference, agentic-inference-optimization, model-specialized-inference-engine, transactional-hot-reload, modular-runtime, correctness-gate, distributed-serving, kv-cache]
hardware: [nvidia]
integrations: [Mooncake]
companies: []
code_availability: public
last_verified: "2026-12"
linked_companies: []
---
# RSInfer

RSI-native LLM serving engine：将推理引擎设计为可组合、可审计、可事务式修改的运行时，使 Coding Agent 能反复优化调度、模型与 kernel 而不必每次冷启动。主仓提供 OpenAI-compatible serving bare core，外层自优化流程可作为可拆卸插件。不是 [[community/InferMatrixLab/InferRSI/InferRSI|InferRSI]] 的别名或已确认 fork。

## 架构与关键机制

- **Stable microkernel**：统一 Unit 生命周期、进程拓扑、控制面与 IPC；framework.toml 明确列出不能热重载的 core 模块，修改它们仍需重启。
- **Logic Units / State Units**：调度、模型、算子、前端逻辑可重载；权重、KV pool、GDN/SWA state、NCCL communicator、expert placement 可在满足变更契约时驻留。不能推断所有变更都保留所有 KV 或无需停止接收请求。
- **Dependency planner**：六类依赖边、Live / By-Address / By-Value binding 与 0–6 级 Action Ladder；planner 根据源码、配置、拓扑与运行状态计算最小安全行动，不执行变更本身；不确定时升级到更保守动作。代码说明除 live config 等情形外，持有请求的 Unit 通常需要 drain；涉及底层框架模块时 restart_engine。
- **Transactional change**：Prepare / Pause / Execute / Commit / Resume / Abort 等阶段，跨 GPU worker 的提交与回滚屏障；原生扩展可在 Prepare 阶段编译，按依赖重新捕获 CUDA Graph，并对 graph replay 做 guard。Identity 记录准确版本，promotion 依靠独立冷启动验收，减少 warm-state 污染。
- **Formal verification**：TLA+ 有限状态模型及 Python 轨迹回放/契约测试。README 报告 4 个模型、43 组 TLC 配置、17 个错误变体及 14 个见证；未证明完整 Python 代码、任意规模集群、协调者崩溃恢复、实际网络分区、KV/GPU 数据一致性或活性，不能写成生产级故障自愈证明。

## 模块包生态

同组织 [rsinfer-packages](https://github.com/open-agent-infra/rsinfer-packages) 是官方组件库。当前 README 列出 23 个包：3 model、1 feature、4 state、2 layer、3 policy、10 kernel。通过 rsinfer pkg 安装到隔离 workspace，以 rsinfer.lock.toml 锁定，package.toml 声明依赖和版本；registry 文档说明发布版本不可变，支持本地/HTTP registry 与 CI 检查。

- Model：qwen38、ds1017、ergo。
- State / policy：paged KV、GDN、SWA、expert placement、FCFS、prefill-first、EPLB。
- Kernel：CUDA、Triton、FlashInfer、TileLang、DeepInfer 相关包等；包名不代表完整上游引擎集成。
- hicache：CPU L2 prefix cache + [[community/kvcache-ai/Mooncake/Mooncake|Mooncake]] L3 store；已核实官方包目录及 mooncake_store.py，属于明确软件连接。尚未验证异构 GPU/NPU cache 共享、PD 分离或 Ascend 原生支持。

组件库此次只记录为主项目的直接关联组件，不另建节点；独立许可证尚未核实。

## 性能与证据边界

- Qwen3.8-27B / 1×SM100：配置及代码变更约 1.00–2.22 s，典型 scheduler/model/kernel 修改 1.41–1.54 s；对照 SGLang/vLLM warm restart 约 67–104 s。换权重约 26.62 s，与对照相近。
- DeepSeek-V4.1-Flash-1017 / 4×SM100：6 小时 95 次 live apply、零整机引擎重启，代码重载中位数 5.18 s；官方报告 131K sweep 对比 DeepInfer/Local Engram，256K AgentX holdout 输出吞吐提升 19.0–31.8%。
- 论文 v3 报告 1–4 GPU 上的自主优化实验，并通过独立冷启动门禁发现错误候选。上述数据均为作者报告，非独立复现，不能据此断言无中断、所有 workload 更快或已达到通用生产级自治。
- 主仓 2026-12-10 提交 0643d65 增加 BlockDrafter、GreedyVerifyModel、两步异步投机重叠；2026-12-11 更新技术报告。公开实测为 NVIDIA SM100；Ascend/CANN、跨节点多机生产运行、分布式故障恢复尚未核实。

## 生态关系

- [[community/qhy991/EngineTailor/EngineTailor|EngineTailor]]：受保护的候选验收与目标专用引擎优化；RSInfer 新增运行时状态/逻辑隔离和事务式变更。
- [[community/crit-labs/Crit/Crit|Crit]]：可组合 Engine SDK 与独立 Eval；RSInfer 将组件边界扩展至运行期 Unit 生命周期和热更新。
- [[community/redai-studio/RedRSI-Serve/RedRSI-Serve|RedRSI-Serve]]：均关注自优化与热更新，RSInfer 将事务、依赖和身份机制内建于引擎；未确认双方直接集成。
- [[community/InferMatrixLab/InferRSI/InferRSI|InferRSI]]：外层优化与验收工具链技术邻接；不同项目。
- [[community/deepseek-ai/DeepInfer/DeepInfer|DeepInfer]]：论文性能对照、组件库含相关 kernel package；不等同于完整引擎直接集成。
- [[concept/inference/optimization/Agentic Inference Optimization|Agentic Inference Optimization]] 与 [[concept/inference/optimization/Model-Specialized Inference Engine|Model-Specialized Inference Engine]]：自进化与模块化专用执行路线。

## 作者与治理

主仓归属 open-agent-infra，创建于 2026-11-20，最近实质提交 2026-12-10。论文 arXiv:2612.05815 初版 2026-12-03，v3 2026-12-11；署名 Tianyuan Wu、Wei Gao、Ruibo Fan、Chaokun Chang、Hanfeng Lu、Yuechen Tao、Yinghao Yu、Wei Wang。GitHub handle wutianyuan1 参与近期功能及报告提交。未独立核实完整身份映射、公司雇佣关系及治理职责，暂不另建人物或公司节点。

## License

主仓 Apache-2.0（LICENSE 与 GitHub metadata 一致）。组件及第三方代码许可证需分别核验。

## Sources

- https://github.com/open-agent-infra/RSInfer
- https://arxiv.org/abs/2612.05815v3
- https://github.com/open-agent-infra/RSInfer/blob/master/engine/framework.toml
- https://github.com/open-agent-infra/RSInfer/blob/master/engine/core/deps/planner.py
- https://github.com/open-agent-infra/RSInfer/blob/master/tests/framework/unit_runtime/test_reload.py
- https://github.com/open-agent-infra/RSInfer/blob/master/tests/framework/formal/README.md
- https://github.com/open-agent-infra/RSInfer/commit/0643d65a39dc89478ac17f50224a77c5070d8b01
- https://github.com/open-agent-infra/RSInfer/blob/master/LICENSE
- https://github.com/open-agent-infra/rsinfer-packages

<!-- BEGIN AUTO PROJECT CONCEPTS -->
## 关联概念（自动汇总）

以下概念由 canonical Concept 节点的 `projects:` 反向汇总。它表示该 Concept 页面已有直接公开证据将本项目列为实现/支持者；本区块是派生视图，不应手工维护，也不会从 `areas` 或关键词自动推断。

- [[concept/inference/optimization/Agentic Inference Optimization|Agentic Inference Optimization]]
- [[concept/inference/optimization/Model-Specialized Inference Engine|Model-Specialized Inference Engine]]

<!-- END AUTO PROJECT CONCEPTS -->

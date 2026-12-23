---
type: project
name: EvoEngine
aliases: [EngineTailor, EvoInf-EvoEngine]
linked_people:
  - "community/qhy991/EngineTailor/Haiyan Qin"
  - "community/qhy991/EngineTailor/Jinchen Han"
  - "community/qhy991/EngineTailor/Rui Wan"
  - "community/qhy991/EngineTailor/Shulin Zeng"
  - "community/qhy991/EngineTailor/Wang Kang"
  - "company/无问芯穹/戴国浩 Guohao Dai"
  - "company/无问芯穹/汪玉 Yu Wang"
linked_concepts:
  - "concept/inference/optimization/Agentic Inference Optimization"
  - "concept/inference/optimization/Model-Specialized Inference Engine"
layer: optimization
status: active
maturity: research-prototype
repository: https://github.com/infinigence/EvoInf-EvoEngine
docs: https://github.com/infinigence/EvoInf-EvoEngine/blob/main/docs/README.md
areas: [agentic-inference-optimization, model-specialized-inference-engine, kernel-optimization, agent-harness, correctness-gate, performance-optimization, recipe-reuse, edge-inference]
hardware: [nvidia, apple-silicon]
integrations: [Humanize, CUTLASS]
code_availability: public
last_verified: "2026-12"
license: Apache-2.0
companies: ["无问芯穹"]
linked_companies:
  - "company/无问芯穹/无问芯穹"
---
# EvoEngine（原 EngineTailor）

2026-12-17：EvoInf 社区发布后，上游 canonical project name 为 EvoEngine，官方仓库迁至 infinigence/EvoInf-EvoEngine（官方 docs/NAMING.md 明确为同一论文项目的更名）。Python package、CLI、运行时目录与 artifact contracts 仍为 enginetailor；原论文引用仍使用 EngineTailor。为保留已有图谱路径、人物和概念反链，本节点暂不迁移文件路径，不新建第二个项目实体。

面向单一 Model × Device × Workload × Precision target 的 minimal but complete inference engine 与 Agent 优化闭环。DAI 2026 论文 arXiv:2611.37129 v1 于 2026-11-27 提交。

## 架构与边界

- Manager Agent 基于实测 profile 将瓶颈分解为 bounded tasks；fresh Worker 在隔离 Git worktree 中提出候选，支持 Codex、Claude Code、Antigravity CLI 及混合 agent pool。
- Protected acceptance plane 独立运行 guard、冻结 oracle correctness gate、negative control、独立 E2E rerun；WIN 或符合预注册非回退契约的 ENABLE 才晋级，REJECT/STOP 不修改已接受引擎。晋级后其他候选 rebase + reverify。
- Ledger、可运行 variants、conditional recipes 保存成功与失败证据；README 本次核验为 139 recipes，跨 target 必须重新 qualification。
- Qwen3-4B 初始引擎 28 个 Python 文件、3.3K 行；论文按同一计数规则比较 SGLang runtime 416K、vLLM package 684K。不是功能等价的通用服务替代。
- 新 target 必须先具备正确 baseline、gate、benchmark、固定权重与环境、adapter 等；不是从零自动生成任意模型或任意芯片的生产引擎。

## 实验与硬件

论文覆盖 7 个 LLM/VLA/world-model targets；后续 Apple M5 Ultra 案例增加 MiniMax-H3 与 Inkling-2-Mini。Qwen3-4B/SM100 BF16 同 agent 对照中，短 prefill 3.1–4.1×（匹配 token generation latency 后），c16 throughput 3078.6 → 4654.8 tok/s（+51.2%）；Pi0.5/Jetson Orin strict BF16 相对 PhyAI action latency 333.9 → 190.3 ms。M5 Ultra MiniMax-H3 相对 h3.c 1.40×，Inkling-2-Mini 相对 oMLX 2.31×，均为项目报告的特定 workload，非普遍 SGLang/vLLM 优势。暂未确认 Ascend backend、分布式 serving 或大规模 MoE 生产支持。

## 技术关系

- [[community/infinigence/EvoKernel/EvoKernel|EvoKernel]]、[[community/infinigence/EvoInfer/EvoInfer|EvoInfer]]：同属 EvoInf 社区，分别承担算子和端到端推理优化；EvoEngine 是独立的模型专用引擎路线，尚未确认直接运行时集成。
- [[company/无问芯穹/无问芯穹|无问芯穹]]：新上游官方 namespace 与社区发布关系；不推断每位历史作者的雇佣关系。

- [[community/humanfia/humanize/Humanize|Humanize]]：原生可选 executor，文档固定 humanfia/humanize revision e70fdb1242ffc4ed6bf049644456e5b6712287c9；多角色 flow 不拥有最终 gate/promotion。
- SGLang、DeepGEMM：NOTICE 明确部分 kernel 源码派生；CUTLASS/CuTe 是直接 header dependency。LeRobot/openpi、h3.c、oMLX 也有明确代码来源。代码派生不等于集成完整 upstream runtime。
- [[community/infinigence/ApxInf/ApxInf|ApxInf]]：README 记录优化机制移植到 qhy991/apxinf-metal 的 standalone Metal runtime，并以 apxinf-mario-demo 展示；不能据此断言所有机制已进入 infinigence/ApxInf 主仓。
- [[community/uw-syfi/vibesys/VibeSys|VibeSys / VibeServe]]：论文明确列为最近的相关工作及对照；其 service-level validation 与 EngineTailor registered model trajectory admission 不同。
- [[community/MetaInfer/MetaInfer|MetaInfer]]、[[community/pegainfer-project/kern/kern|Kern]]、[[community/NVIDIA/Flare/Flare|Flare]]、[[community/smth-fun/SEIS/SEIS|SEIS]]：技术邻接，非已确认集成。

## 作者与研究网络

论文 v1 署名：[[community/qhy991/EngineTailor/Haiyan Qin|Haiyan Qin]]（北航）、[[community/qhy991/EngineTailor/Rui Wan|Rui Wan]]（复旦）、[[community/qhy991/EngineTailor/Jinchen Han|Jinchen Han]]、[[community/qhy991/EngineTailor/Shulin Zeng|Shulin Zeng]]（均无问芯穹）、[[company/无问芯穹/戴国浩 Guohao Dai|Guohao Dai]]（论文署名上海交大）、[[company/无问芯穹/汪玉 Yu Wang|Yu Wang]]（清华）、[[community/qhy991/EngineTailor/Wang Kang|Wang Kang]]（北航）。Haiyan Qin 个人主页与 GitHub 核实 qhy991 身份及 ApxInf core developer。署名 affiliation 不是当前雇佣证明；历史仓库治理不因论文署名推断；新上游由 infinigence namespace 发布，个人维护职责仍待核实。

## License

新上游 infinigence/EvoInf-EvoEngine 的 LICENSE 已核实为 Apache-2.0。旧 qhy991/EngineTailor 版本曾使用 PolyForm Noncommercial 1.0.0；历史版本及第三方派生代码仍按其适用许可证和 NOTICE 单独核验，不推定所有历史提交均已重新授权。

## Sources

- https://github.com/infinigence/EvoInf-EvoEngine
- https://github.com/infinigence/EvoInf-EvoEngine/blob/main/docs/NAMING.md
- https://github.com/infinigence/EvoInf-EvoEngine/blob/main/LICENSE

- https://github.com/qhy991/EngineTailor
- https://github.com/qhy991/EngineTailor/blob/main/NOTICE
- https://github.com/qhy991/EngineTailor/blob/main/docs/HUMANIZE-EXECUTOR.md
- https://arxiv.org/html/2611.37129v1
- https://arxiv.org/abs/2611.37129
- https://www.adai.ai/dai/2026/accepted-papers.html
- https://qhy991.github.io/
- https://github.com/qhy991/apxinf-metal
- https://github.com/qhy991/apxinf-mario-demo

<!-- BEGIN AUTO PROJECT PEOPLE -->
## 关联人物（自动汇总）

以下人物由其 `projects:` / `communities:`（含兼容旧字段）反向汇总，只表示公开可核验的项目或社区参与，不自动推断雇佣、同事或治理关系。

- [[community/qhy991/EngineTailor/Haiyan Qin|Haiyan Qin]]：项目关联；人物页已明确记录该项目。
- [[community/qhy991/EngineTailor/Jinchen Han|Jinchen Han]]：项目关联；人物页已明确记录该项目。
- [[community/qhy991/EngineTailor/Rui Wan|Rui Wan]]：项目关联；人物页已明确记录该项目。
- [[community/qhy991/EngineTailor/Shulin Zeng|Shulin Zeng]]：项目关联；人物页已明确记录该项目。
- [[community/qhy991/EngineTailor/Wang Kang|Wang Kang]]：项目关联；人物页已明确记录该项目。
- [[company/无问芯穹/戴国浩 Guohao Dai|戴国浩（Guohao Dai）]]：项目关联；人物页已明确记录该项目。
- [[company/无问芯穹/汪玉 Yu Wang|汪玉（Yu Wang）]]：项目关联；人物页已明确记录该项目。

<!-- END AUTO PROJECT PEOPLE -->

<!-- BEGIN AUTO PROJECT CONCEPTS -->
## 关联概念（自动汇总）

以下概念由 canonical Concept 节点的 `projects:` 反向汇总。它表示该 Concept 页面已有直接公开证据将本项目列为实现/支持者；本区块是派生视图，不应手工维护，也不会从 `areas` 或关键词自动推断。

- [[concept/inference/optimization/Agentic Inference Optimization|Agentic Inference Optimization]]
- [[concept/inference/optimization/Model-Specialized Inference Engine|Model-Specialized Inference Engine]]

<!-- END AUTO PROJECT CONCEPTS -->

审核：2026-12-17 用户决定更新 EngineTailor 既有节点，不重复收录 EvoEngine。

<!-- BEGIN AUTO COMMUNITY COMPANY LINKS -->
## 关联公司（自动汇总）

以下关系由公司页与本社区/项目页的显式元数据双向汇总。仅表示可核验的组织级关联，不因员工个人贡献自动推断公司治理或所有权。

- [[company/无问芯穹/无问芯穹|无问芯穹]]：公司页与社区/项目页均有显式记录。

<!-- END AUTO COMMUNITY COMPANY LINKS -->

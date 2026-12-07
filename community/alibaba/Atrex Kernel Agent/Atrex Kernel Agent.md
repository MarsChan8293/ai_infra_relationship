---
type: project
name: "Atrex Kernel Agent"
linked_people: []
linked_concepts:
  - "concept/kernel/optimization/Agentic Kernel Optimization"
layer: optimization
status: active
repository: https://github.com/alibaba/atrex-kernel-agent
areas: ["agentic-kernel-optimization", "measurement-supervisor", "profiling", "correctness-gate", "performance-evaluation", "git-isolation", "production-kernel"]
hardware: ["nvidia", "amd", "t-head-ppu"]
companies: ["阿里巴巴"]
last_verified: "2026-12"
linked_companies:
  - "company/阿里巴巴/阿里巴巴"
code_availability: public
---

# Atrex Kernel Agent

Atrex Kernel Agent（AKA）是 [[company/阿里巴巴/阿里巴巴|阿里巴巴]] 开源的生产导向 GPU kernel optimization Agent，围绕 research → implementation → profiling → evaluation 迭代优化算子。2026-06 初次开源；2026-11 发布 v0.4.1。本页按 2026-12-07 核验的官方 README 和 v0.4.1 release notes 更新。

## 核心架构（v0.4.1）

- **Persistent Session / Agent-owned Git**：Agent 自主管理源码、分支、提交和评测时机，跨 Episode 延续对话、工作区及未提交修改。
- **Supervisor / Measurement Store**：固定 evaluator 输入，记录源码快照、正确性、逐 Shape 性能和执行证据；支持独立的 ABBA 对比及故障恢复。
- **Exact-commit review**：submit-kernel 必须引用对应 commit 已通过 correctness 且性能结果完整的 full Evaluate；Fast 允许声明且可复现的计算库，Performance 要求核心计算自主实现，Ultra 还要求指定 DSL。提交本身没有最低加速门槛。
- **Pooled trajectories**：多条优化轨迹可交换不可变 Git refs 与实验记录，依据已接受提交统计各 lineage/global best，不覆盖其他 Agent 的 HEAD。
- **Plugin providers**：可替换 Agent、workspace、evaluation、execution、knowledge providers；GPU Wiki 提供优化知识，Atrex-Bench 提供测评，Agate/OpenSSH 提供执行后端。
- 与早期机械式 promotion/rollback 模式不同，v0.4.1 Supervisor 不自动安装最佳候选、不强制轨迹跟随、不执行自动回滚。

## 硬件、DSL 与 Agent

- 官方列出 CUDA、Triton、CuTeDSL、FlyDSL、TileLang 工具链，以及受支持的 NVIDIA、AMD、T-Head PPU 环境；不能由此推断各 DSL 与各硬件的全组合支持，也未确认 Ascend 910/950 后端。
- Agent CLI 支持 Claude、Qoder、Codex、Pi 和 DeepSeek Harness（DSH headless adapter）。
- 2026-09 项目报告 Qwen3.8-Max 三类核心算子、60 个真实 Shape 上相对生产/官方基线最高 1.55× 加速；2026-10 v0.4.0 报告平均 token 消耗降低 20–30%。均为作者报告，未独立复现，不代表端到端推理吞吐提升。

## 技术关系

- [[community/deepseek-ai/DeepSeek-Harness/DeepSeek-Harness|DeepSeek Harness]]：官方 DSH adapter，属于已确认的 Agent backend 集成。
- [[community/triton-lang/Triton/Triton|Triton]]、[[community/tile-ai/TileLang/TileLang|TileLang]]：官方列出的 kernel 工具链；不推断其所有硬件后端均获支持。
- [[community/qhy991/EngineTailor/EngineTailor|EngineTailor]]：技术邻接。EngineTailor 面向特定模型与设备的完整推理引擎优化及独立晋级控制；AKA 聚焦算子级优化与 exact-commit 测量证据，v0.4.1 保留 Agent 对 Git 轨迹的控制权。未确认共同作者、直接集成或共同治理。
- [[community/NVIDIA/KDA/KDA|KDA]]、[[community/humanfia/humanize/Humanize|Humanize]]：官方 README 致谢相关工作；不等于运行时依赖或共同主导。

## 作者 / License

官方组织为 alibaba；论文署名 Lingyun Yang、Yuxiao Wang、Shenghao Liang、Linfeng Yang、Daocheng Ying、Chunbo You、Rui Zhang、Luping Wang、Yinghao Yu、Guodong Yang、Liping Zhang。仅确认论文合著，不据同名或署名推断 GitHub 身份、任职或仓库维护职责。

Apache-2.0（官方 README 与 LICENSE 链接）；具体依赖许可仍需分别核验。

## Sources

- https://github.com/alibaba/atrex-kernel-agent
- https://github.com/alibaba/atrex-kernel-agent/blob/main/docs/releases/v0.4.1.md
- https://github.com/alibaba/atrex-kernel-agent/blob/main/docs/design.md
- https://github.com/alibaba/atrex-kernel-agent/blob/main/docs/dsh-harness-adapter.md
- https://github.com/alibaba/atrex-kernel-agent/blob/main/LICENSE
- https://arxiv.org/abs/2607.14541

<!-- BEGIN AUTO PROJECT CONCEPTS -->
## 关联概念（自动汇总）

以下概念由 canonical Concept 节点的 `projects:` 反向汇总。它表示该 Concept 页面已有直接公开证据将本项目列为实现/支持者；本区块是派生视图，不应手工维护，也不会从 `areas` 或关键词自动推断。

- [[concept/kernel/optimization/Agentic Kernel Optimization|Agentic Kernel Optimization]]

<!-- END AUTO PROJECT CONCEPTS -->

<!-- BEGIN AUTO COMMUNITY COMPANY LINKS -->
## 关联公司（自动汇总）

以下关系由公司页与本社区/项目页的显式元数据双向汇总。仅表示可核验的组织级关联，不因员工个人贡献自动推断公司治理或所有权。

- [[company/阿里巴巴/阿里巴巴|阿里巴巴]]：公司页与社区/项目页均有显式记录。

<!-- END AUTO COMMUNITY COMPANY LINKS -->

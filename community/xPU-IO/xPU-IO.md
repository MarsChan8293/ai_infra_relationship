---
type: community
name: xPU-IO
linked_people:
  - "university/厦门大学/Shi Qiu"
category: gpu-storage
areas: [gpu-storage, nvme, kv-cache, storage-runtime, multi-vendor-gpu]
governance: Tencent DCPD initiated open-source community; formal maintainer roster not publicly specified
last_verified: "2026-12"
linked_companies:
  - "company/腾讯/腾讯"
---
# xPU-IO

xPU-IO 官方网站明确说明该开源社区由腾讯 DCPD 发起，面向 AI 加速器直通存储；承载 Tutti 和 Phoenix。研究团队与厦门大学 NICE Lab、上海交大等存在论文合作关系，不能据此推定公司所有权或正式维护者名单。

## 当前图谱定位

- [[community/xPU-IO/Phoenix/Phoenix|Phoenix]]：通用 accelerator direct storage I/O；LMCache GDS 后端和 vLLM 权重加载适配。
- [[company/腾讯/腾讯|腾讯]]：DCPD 官方发起关系，不等同于所有权或独占治理。

- [[community/xPU-IO/Tutti/Tutti|Tutti]]：GPU-centric、SSD-backed KV cache storage 项目。
- [[university/厦门大学/Shi Qiu|Shi Qiu]]：Tutti 论文作者、活跃贡献者与 README 公布的社区联系入口。
- 组织层面记录官方发起关系及公开仓库归属，不因为贡献者邮箱、论文 affiliation 或硬件适配自动推断公司所有权。

## Sources
- https://xpu-io.com/
- https://github.com/xPU-IO/Phoenix
- https://blog.lmcache.ai/en/2026/11/09/lmcache-xpu-io-lmcache-meets-gpu-direct-storage/
- https://github.com/xPU-IO
- https://github.com/xPU-IO/Tutti

<!-- BEGIN AUTO PROJECT PEOPLE -->
## 关联人物（自动汇总）

以下人物由其 `projects:` / `communities:`（含兼容旧字段）反向汇总，只表示公开可核验的项目或社区参与，不自动推断雇佣、同事或治理关系。

- [[university/厦门大学/Shi Qiu|Shi Qiu]]：[[community/xPU-IO/Tutti/Tutti|Tutti]]：2026 论文第一作者；项目将 GPU-centric storage 继续推进到 SSD-backed KV cache / long-context LLM serving。

<!-- END AUTO PROJECT PEOPLE -->

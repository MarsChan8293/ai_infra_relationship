---
type: person
name: Shi Qiu
aliases: ["Qiu Shi", "qq502233945", "@qq502233945"]
current_affiliations: ["厦门大学","NICE Lab"]
public_email: ryeqiu@tencent.com
schools:
  - "上海交通大学"
  - "厦门大学"
communities: [xPU-IO]
email_affiliations:
  - "腾讯"
linked_companies:
  - "company/腾讯/腾讯"
projects: [Tutti, GeminiFS, Phoenix]
areas: [gpu-storage, filesystem, nvme, kv-cache, llm-serving, storage-systems, virtualization]
roles: [Ph.D. Student, Tutti Paper Author, GeminiFS Paper Author, Phoenix Paper Author, Tutti Community Contact]
confidence: verified
last_verified: "2026-12"
relations:
  - '{"target":"university/上海交通大学/张一鸣 Yiming Zhang","type":["advisor","paper-coauthor","research-collaboration"],"project":"Tutti / GeminiFS","confidence":"high","evidence":["https://www.qiushi.host/","https://www.usenix.org/conference/fast25/presentation/qiu","https://arxiv.org/abs/2605.03375"]}'
---
# Shi Qiu

Shi Qiu 是厦门大学计算机方向博士生、NICE Lab 成员，个人主页明确写明由 [[university/上海交通大学/张一鸣 Yiming Zhang|张一鸣（Yiming Zhang）]] 指导。研究兴趣集中在 virtualization、filesystem / storage、cloud storage 与 GPU storage。

## AI Infra / GPU Storage 主线

- [[community/xPU-IO/Phoenix/Phoenix|Phoenix]]：SC 2025 论文第二作者；2026-11-09 在 LMCache 官方博客署名介绍 Phoenix 集成。论文署名与文章贡献不等于正式 maintainer。

- [[university/厦门大学/GeminiFS|GeminiFS]]：FAST 2025 第一作者之一，GPU-centric companion file system。
- [[community/xPU-IO/Tutti/Tutti|Tutti]]：2026 论文第一作者；项目将 GPU-centric storage 继续推进到 SSD-backed KV cache / long-context LLM serving。
- Tutti 仓库中 GitHub 账号 `qq502233945` 直接提交了 vLLM KV connector baseline，因此这里可以建立“论文作者 + 直接工程贡献”双重项目关系，但不自动写成 formal maintainer。

## 导师 / 合作关系

[[university/上海交通大学/张一鸣 Yiming Zhang|张一鸣（Yiming Zhang）]] 是其公开导师；两人共同署名 GeminiFS、Tutti，并在 RosenBridge 等存储系统研究中持续合作，因此建立 `advisor`、`paper-coauthor`、`research-collaboration` 强边。

## 联系方式边界

Tutti README 公开给出 `ryeqiu@tencent.com` 作为社区联系邮箱。该邮箱可记录为公开 professional contact，但邮箱域名本身不用于推断当前腾讯雇佣关系；当前学术 affiliation 以个人主页的厦门大学 / NICE Lab 信息为准。


## 学校关联
- [[university/上海交通大学/上海交通大学|上海交通大学]]：已存在可核验的教育、任职或访问研究关联；具体阶段以正文与 Sources 为准。
- [[university/厦门大学/厦门大学|厦门大学]]：已存在可核验的教育、任职或访问研究关联；具体阶段以正文与 Sources 为准。

## Sources
- https://github.com/xPU-IO/Phoenix
- https://blog.lmcache.ai/en/2026/11/09/lmcache-xpu-io-lmcache-meets-gpu-direct-storage/
- https://www.qiushi.host/
- https://www.usenix.org/conference/fast25/speaker-or-organizer/shi-qiu-nice-lab-xiamen-university
- https://www.usenix.org/conference/fast25/presentation/qiu
- https://arxiv.org/abs/2605.03375
- https://github.com/xPU-IO/Tutti
- https://github.com/xPU-IO/Tutti/commit/8ffd81f294b85dadc80e40aa04a58b56d010bec7

<!-- BEGIN AUTO PERSON COMPANIES -->
## 关联公司（自动汇总）

以下公司由 `current_affiliations:` 与/或 `public_email` 企业域名规则生成。邮箱域名只证明公开上下文中的组织关联，不单独证明当前任职或职级。

- [[company/腾讯/腾讯|腾讯]]：公开职业邮箱域名证据；表示组织关联，不单独证明当前任职。

<!-- END AUTO PERSON COMPANIES -->

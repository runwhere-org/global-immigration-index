<div align="center">

# RunWhere · 全球官方移民与签证开放数据索引

基于各国政府公开来源整理的 32 个国家/地区政府官方入口、政策变更记录、身份路线图与 890 个跨国紧缺职业索引

**中文** | [English](README.en.md)

![Destinations](https://img.shields.io/badge/%E8%A6%86%E7%9B%96%E7%9B%AE%E7%9A%84%E5%9C%B0-32_%E5%9B%BD%2F%E5%9C%B0%E5%8C%BA-0D47A1?style=for-the-badge) ![Agencies](https://img.shields.io/badge/%E6%94%BF%E5%BA%9C%E5%AE%98%E6%96%B9%E5%85%A5%E5%8F%A3-297_%E4%B8%AA-C68A1E?style=for-the-badge) ![Policies](https://img.shields.io/badge/%E5%AE%98%E6%96%B9%E5%88%B6%E5%BA%A6-1%2C166_%E4%BB%BD-0D47A1?style=for-the-badge) ![Occupations](https://img.shields.io/badge/%E7%B4%A7%E7%BC%BA%E8%81%8C%E4%B8%9A-890_%E4%B8%AA-6A9BCC?style=for-the-badge) ![Updated](https://img.shields.io/badge/%E6%9C%80%E8%BF%91%E6%9B%B4%E6%96%B0-2026--12--23-141413?style=for-the-badge)

[主站 runwhere.org](https://runwhere.org/) · [32 国永居/入籍对比](https://runwhere.org/compare/pr-citizenship/) · [工签与蓝卡薪资表](https://runwhere.org/compare/work-visa-salary/) · [新政生效日历 (.ics)](https://runwhere.org/calendar/) · [32 国身份路线图](https://runwhere.org/roadmaps/)

</div>

> [!NOTE]
> 本仓库由 [RunWhere（润哪儿）](https://runwhere.org/) 基于各国政府公开信源自动导出，提供**结构化开放数据**（JSON / CSV）与**可回查官方原文的目录导航**，每条记录直连对应政府官网与 RunWhere 完整规则页。

## 1. 近期官方政策变动（最新 6 条）

精选近期各国已核验的政策变动与动态；全部 **105 条**记录（28 条结构化变更 + 77 篇政策动态）请查看 [`changes/README.md`](changes/README.md)、[`CHANGELOG.md`](CHANGELOG.md) 或 [`data/policy-changes.json`](data/policy-changes.json)，实时订阅请使用 [RSS Feed](https://runwhere.org/news/rss.xml)。

| 日期 | 国家/地区 | 状态 | 生效时间 | 政策变动要点 | 官方来源 | RunWhere 完整解读 |
| --- | --- | --- | --- | --- | --- | --- |
| `2026-12-13` | 新加坡 (SG) | 已公告 | 2028-01-01 | 新加坡2028年起增加带薪育儿假，合资格家长每年可休8至12天 | [官方原文](https://www.mom.gov.sg/employment-practices/leave/childcare-leave/eligibility-and-entitlement) | [政策动态](https://runwhere.org/news/sg-childcare-leave-2028/) |
| `2026-12-13` | 美国 (US) | 已公告 | 2027-02-12 | 美国将于2027年2月12日终止黎巴嫩 TPS，符合条件的工卡延至同日 | [官方原文](https://www.dhs.gov/news/2026/12/10/dhs-terminates-temporary-protected-status-lebanon) | [政策动态](https://runwhere.org/news/us-lebanon-tps-termination-2027/) |
| `2026-12-13` | 马来西亚 (MY) | 已公告 | 2027-01-01 | 马来西亚将停止受理四类线上准证申请被拒后的退款请求 | [官方原文](https://esd.imi.gov.my/portal/latest-news/announcement/) | [政策动态](https://runwhere.org/news/my-rejected-application-refund-2027/) |
| `2026-12-13` | 丹麦 (DK) | 已公告 | 2027-01-01 | 丹麦移民局奥登塞服务点停止新预约，2027年1月1日关闭 | [官方原文](https://www.nyidanmark.dk/en-GB/News-Front-Page/2026/12/The-Danish-Immigration-Service%E2%80%99s-Citizen-Service-in-Odense-is-closing) | [政策动态](https://runwhere.org/news/dk-odense-immigration-service-closure-2027/) |
| `2026-12-13` | 韩国 (KR) | 已生效 | 2026-12-09 | 韩国 E-7-2 外籍医疗协调员增聘门槛降至近一年招徕700名外国患者 | [官方原文](https://www.immigration.go.kr/bbs/immigration/214/503014/download.do) | [制度页](https://runwhere.org/kr/policies/kr-specific-activities/) |
| `2026-12-13` | 新西兰 (NZ) | 已生效 | 2026-12-07 | 新西兰积极投资者 Plus 签证：2026年12月7日起，Growth 类别接受获批的长租住房管理基金 | [官方原文](https://www.immigration.govt.nz/about-us/news-centre/investor-visa-changes-take-effect-on-7-december/) | [制度页](https://runwhere.org/nz/policies/nz-active-investor-plus/) |

## 2. 六大场景快速入口

按真实规划阶段直达对应国家政策、交互路线图与本仓库开放数据：

| 场景 | 适用人群 | RunWhere 交互直达 | 本仓库索引 |
| --- | --- | --- | --- |
| **1. 留学转工签** | 在读或拟赴海外留学，关注毕业工签与永居衔接 | [德国路线](https://runwhere.org/roadmaps/de/) · [加拿大 PGWP](https://runwhere.org/ca/policies/ca-post-graduation-work-permit/) · [澳洲 485](https://runwhere.org/au/policies/au-temporary-graduate/) · [日本毕业求职](https://runwhere.org/jp/policies/employment-for-international-students/) · [英国 Graduate](https://runwhere.org/gb/policies/gb-graduate/) | [`roadmaps/README.md`](roadmaps/README.md) |
| **2. 技术工签直申** | 已获海外雇主 Offer，对比薪资门槛与雇主担保要求 | [德国蓝卡](https://runwhere.org/de/policies/de-eu-blue-card/) · [英国 Skilled Worker](https://runwhere.org/gb/policies/gb-skilled-worker/) · [澳洲 482 SID](https://runwhere.org/au/policies/au-skills-in-demand/) · [新加坡 EP](https://runwhere.org/sg/policies/sg-employment-pass/) · [荷兰 HSM](https://runwhere.org/nl/policies/nl-highly-skilled-migrant/) | [`agencies/README.md`](agencies/README.md) |
| **3. 无 Offer / 求职 / 数字游民** | 暂未拿本地录用，评估求职签、高才或远程工作居留 | [德国机会卡](https://runwhere.org/de/policies/de-opportunity-card/) · [日本 J-Find](https://runwhere.org/jp/policies/j-find/) · [荷兰求职年](https://runwhere.org/nl/policies/nl-orientation-year/) · [西班牙数字游民](https://runwhere.org/es/policies/es-international-telework/) · [葡萄牙数字游民](https://runwhere.org/pt/policies/pt-digital-nomad/) | [`roadmaps/README.md`](roadmaps/README.md) |
| **4. 紧缺职业反查** | 按自身职业反查 31 国免劳测、降薪资或定向邀请优待 | [全部 890 职业目录](https://runwhere.org/occupations/) · [注册护士](https://runwhere.org/occupations/registered-nurse/) · [软件工程师](https://runwhere.org/occupations/software-engineer/) · [土木工程师](https://runwhere.org/occupations/civil-engineer/) | [`occupations/README.md`](occupations/README.md) |
| **5. 32 国交互身份路线图** | 一屏看清从入境、工签到永居/入籍的衔接条件与计时规则 | [路线图总览](https://runwhere.org/roadmaps/) · [日本](https://runwhere.org/roadmaps/jp/) · [德国](https://runwhere.org/roadmaps/de/) · [加拿大](https://runwhere.org/roadmaps/ca/) · [澳大利亚](https://runwhere.org/roadmaps/au/) · [美国](https://runwhere.org/roadmaps/us/) | [`data/roadmaps-index.csv`](data/roadmaps-index.csv) |
| **6. 近期新政追踪** | 跟踪各国官方新政发布、生效节点与现行规则影响 | [新政生效日历 (.ics)](https://runwhere.org/calendar/) · [政策动态页](https://runwhere.org/news/) · [RSS 订阅](https://runwhere.org/news/rss.xml) | [`feeds/immigration-policy-calendar.ics`](feeds/immigration-policy-calendar.ics) · [`CHANGELOG.md`](CHANGELOG.md) |

## 3. 收录规模一览

### 32 个国家/地区政策与政府官网入口一览

![32 个国家/地区收录一览](assets/country-coverage.svg)

### 跨国紧缺职业与行业优待分布

![跨国紧缺职业优待覆盖总览](assets/shortage-occupations-overview.svg)

## 4. 开放数据集下载（JSON & CSV）

所有 CSV 文件均采用 UTF-8 编码，多值列表字段统一使用英文分号 `;` 分隔。

| 数据集 | JSON | CSV | 记录数 | 核心字段 |
| --- | --- | --- | --: | --- |
| **各国政府官方入口清单** | [`official-agencies.json`](data/official-agencies.json) | [`official-agencies.csv`](data/official-agencies.csv) | 297 | `country`, `name_zh`, `name_original`, `base_url`, `source_language`, `policy_categories`, `runwhere_country_url` |
| **政策变更与动态索引** | [`policy-changes.json`](data/policy-changes.json) | [`policy-changes.csv`](data/policy-changes.csv) | 105 | `record_type`, `country`, `date`, `effective_date`, `status`, `title_zh`, `summary_zh`, `official_urls`, `runwhere_url` |
| **32 国身份路线图索引** | [`roadmaps-index.json`](data/roadmaps-index.json) | [`roadmaps-index.csv`](data/roadmaps-index.csv) | 32 | `country`, `main_nodes`, `supplementary_paths`, `total_paths`, `published_policies`, `runwhere_roadmap_url` |
| **跨国紧缺职业索引** | [`occupations-index.json`](data/occupations-index.json) | [`occupations-index.csv`](data/occupations-index.csv) | 890 | `occupation_id`, `title_zh`, `title_en`, `category`, `country_count`, `countries`, `runwhere_url` |
| **全球新政生效日历** | [`policy-calendar.json`](data/policy-calendar.json) | [`policy-calendar.csv`](data/policy-calendar.csv) | 75 | `date`, `country`, `event_kind`, `status`, `title_zh`, `official_url`, `runwhere_url`（另含 [`.ics` 日历订阅](feeds/immigration-policy-calendar.ics)） |
| **工签与蓝卡法定薪资门槛** | [`salary-thresholds.json`](data/salary-thresholds.json) | [`salary-thresholds.csv`](data/salary-thresholds.csv) | 111 | `country`, `visa_code`, `category`, `year`, `effective_date`, `status`, `amount`, `currency`, `annualized_amount`（完整适用条件见 [RunWhere 薪资对比页](https://runwhere.org/compare/work-visa-salary/)） |
| **32 国永居与入籍年限索引** | [`pr-citizenship-index.json`](data/pr-citizenship-index.json) | [`pr-citizenship-index.csv`](data/pr-citizenship-index.csv) | 32 | `country`, `has_pr_pathway`, `pr_standard_years`, `pr_fastest_years`, `citizenship_standard_years`, `dual_citizenship`, `reform_stage`（加速/语言/维持细则见 [RunWhere 对比页](https://runwhere.org/compare/pr-citizenship/)） |
| **仓库统计清单** | [`summary.json`](data/summary.json) | — | 1 | `counts`, `countries`, `datasets`, `latest_update_date` |

### 快速调用示例

```bash
# 使用 curl + jq 查询德国官方移民机构
curl -sL https://raw.githubusercontent.com/runwhere-org/global-immigration-index/main/data/official-agencies.json \
  | jq '.[] | select(.country == "DE") | {name_zh, base_url}'
```

```python
import pandas as pd
df = pd.read_csv("https://raw.githubusercontent.com/runwhere-org/global-immigration-index/main/data/occupations-index.csv")
print(df[df["country_count"] >= 6][["occupation_id", "title_zh", "country_count", "countries"]].head(10))
```

- 如需在 AI Agent 中查询上述 JSON/CSV 数据，可参考 [`skills/runwhere-policy-lookup/SKILL.md`](skills/runwhere-policy-lookup/SKILL.md)。

## 5. 按目录在线浏览

- **[`agencies/README.md`](agencies/README.md)** — 按 32 个国家/地区分文件浏览 297 个官方政府机构入口（`agencies/<cc>.md`）；如需完整 6 职能分类、官方域名防钓鱼白名单（`official-domains.json`）及官方新闻 RSS 合集（`OPML`），可直达 [`runwhere-org/official-immigration-sources`](https://github.com/runwhere-org/official-immigration-sources)
- **[`changes/README.md`](changes/README.md)** & **[`CHANGELOG.md`](CHANGELOG.md)** — 按国家与年月整理的 105 条政策变动与动态日志
- **[`roadmaps/README.md`](roadmaps/README.md)** — 32 地身份路线图总览（共 1,019 条主线与补充路径）
- **[`occupations/README.md`](occupations/README.md)** — 890 个紧缺职业高频多国榜、12 行业分布与 31 地入口

## 6. 数据范围、免责声明与开源协议

- **数据边界**：本仓库仅公开政府官方入口清单、政策变更摘要、路线图与紧缺职业索引等结构化元数据；完整的证据绑定制度条款与交互式路线图请访问 [runwhere.org](https://runwhere.org/)。
- **免责声明**：本仓库所有信息仅供参考，不构成法律意见或个案申请建议。签证门槛、审理规则与有效期限可能随时调整，请务必以文中所附各国政府官网原文为准。
- **开源协议**：开放数据（`data/`）与文档采用 **[CC-BY-4.0](LICENSE)** 协议（欢迎引用、二次开发并保留 RunWhere 来源署名与链接）；辅助脚本与工具代码采用 **[MIT](LICENSE)** 协议。
- **参与纠错**：发现失效政府链接、新增官方门户或最新政策公告？欢迎参阅 [`CONTRIBUTING.md`](CONTRIBUTING.md) 提交 Issue 或 PR。

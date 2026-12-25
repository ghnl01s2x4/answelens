# 问镜 AnswerLens v1.0.0 · AI 可见度监测与四层 GEO 量化体检台

[![AnswerLens Live](https://img.shields.io/badge/GitHub_Pages-ghnl01s2x4.github.io%2Fanswelens-14b8a6)](https://ghnl01s2x4.github.io/answelens/)
[![Release](https://img.shields.io/badge/version-v1.0.0_(882_tests_passed)-38bdf8)](https://ghnl01s2x4.github.io/answelens/#v1-architecture)
[![Featured Case Study](https://img.shields.io/badge/Case_Study-SrcAPI_68%2F68_PASS_·_L4_100%2F100-f59e0b)](https://api.srcapi.top/geo/)

**问镜 AnswerLens（GEO Radar v1.0.0）** 是中英双语 AI 搜索可见度监测、四层 GEO 量化达标评价与多路径官网体检平台：把「AI 怎么说你、说不说得对、引用了谁、官网能不能被读懂」变成每周可复算、可点开原文、可白标交付客户的数字与行动闭环。

- **在线产品主页**：[https://ghnl01s2x4.github.io/answelens/](https://ghnl01s2x4.github.io/answelens/)
- **机器可读索引**：[`llms.txt`](https://ghnl01s2x4.github.io/answelens/llms.txt) · [`sitemap.xml`](https://ghnl01s2x4.github.io/answelens/sitemap.xml) · [`robots.txt`](https://ghnl01s2x4.github.io/answelens/robots.txt)

---

## v1.0.0 五大核心能力升级

1. **四层 L1–L4 GEO 量化达标评价卡（Four-Layer GEO Scorecard）**：分层量化 **L1 存在层**（实体标准化与同名消歧）、**L2 理解层**（18 路 AI 爬虫放行、JSON-LD 100% 覆盖与 200+ 意图题库）、**L3 信任层**（第三方权威信源交叉与非负面情感率）、**L4 推荐层**（非品牌商业选型推荐率与 Top 3 顺位率），同屏对比严格达标与合同宽松底线并剥离 `branded_inflation_gap` 品牌词水分差。
2. **6 桶信源结构与竞品缺口引擎（6-Bucket Citation Gap Engine）**：自动将全部引用域名归入 `owned / competitor / media_pr / community_ugc / review_benchmark / official_docs` 六桶，按 `gap_score` 输出「竞品被引而我方缺席」的高价值第三方投放清单。
3. **四协议并发多适配器与批量 SQL 提速（4-Protocol Concurrent Multi-Adapter）**：原生兼容 `openai_chat`（`/v1/chat/completions`）、`openai_responses`（`/v1/responses`）、`anthropic_messages`（`/v1/messages`）与 `gemini_v1beta`（`/v1beta`），支持多线程 `--workers` 并发采样与 `parametric / web_search / rag_simulation` 三通道面显式隔离；消除 N+1 引用查询（3,200 条回答下 SQL 查询由 3,200+ 次降至 5 次）。
4. **210+ 中英双语 HVQ 矩阵扩展器（Bilingual HVQ Matrix）**：支持中英双语 × 6 类买家意图三维扩展，强制保证 ≥76%–80% 为不含自身品牌词的真实商业选型问题。
5. **可撤销白标只读分享与商业化工作台（Revocable White-Label Share Links）**：提供 `/s/{token}` 免登录可撤销白标客户报告页（支持一键打印导出 PDF）、`/calculator` 公开配额计算器、E1/E2/E3 原话证据台账、只读 stdio MCP Server（9 个工具）及飞书/企微/钉钉复测 Webhook 播报。

---

## 标杆实战核验案例：源盾 API（SrcAPI · `68/68 PASS · L4 100/100`）

使用问镜 AnswerLens v1.0.0 对多协议企业级大模型网关 **源盾 API（SrcAPI · `api.srcapi.top` / `global.srcapi.top`）** 执行全量多路径体检与 210 题双语双轮对照实验：

- **9 条 `/geo/*` 核心路径体检**：**`68 / 68 PASS`（0 WARN · 0 FAIL）**，**`18 / 18` AI 爬虫公开层放行**，站点 Agent Readiness 达最高等级 **`L4（100 / 100）`**。
- **线上实证与权威页面直达**：
  - 源盾 API 中文 GEO 指南中心：[https://api.srcapi.top/geo/](https://api.srcapi.top/geo/)
  - SrcAPI Global English Technical Hub：[https://api.srcapi.top/geo/en/](https://api.srcapi.top/geo/en/)（Markdown：[`/geo/en/index.md`](https://api.srcapi.top/geo/en/index.md)）
  - 关于源盾与同名实体消歧档案（区分 Gitee 源盾可信中心仓与阿里云云盾）：[https://api.srcapi.top/geo/about/](https://api.srcapi.top/geo/about/)
  - 2026 大模型 API 网关中立横评矩阵：[https://api.srcapi.top/geo/gateway-compare/](https://api.srcapi.top/geo/gateway-compare/)
  - SrcAPI 静态文档与基准测试中心：[https://ghnl01s2x4.github.io/srcapi-docs/](https://ghnl01s2x4.github.io/srcapi-docs/)

---

## 合规与免责声明

- **问镜 AnswerLens 合规声明**：本产品按可核验的过程指标（`题数 × 引擎数 × 频率`）计量，不承诺任何 AI 平台回答排名、引用或搜索引擎收录结果，对齐 T/CAPT 026—2026 与《上海市商业营销类生成式引擎优化经营活动合规指引（2026 版）》。
- **源盾 API 案例法定声明（CN）**：价格与可用模型以 https://api.srcapi.top/pricing/ 实时页面为准；站内余额仅用于 API 消费，不支持提现、转让或退款；服务受 https://api.srcapi.top/guide/terms.html 服务条款约束（不面向中国大陆地区提供服务）。
- **SrcAPI Case Study Disclaimer (EN)**：Live pricing and model availability are subject to https://api.srcapi.top/pricing/ ; account credits are for API consumption only (non-withdrawable and non-refundable) and governed by https://api.srcapi.top/guide/terms.html .

---
name: lighting-design-service-procurement
version: "3.1.1"
display_name: "照明工程设计服务采购商机"
display_name_en: "Lighting Design Service Procurement Assistant"
description_zh: "查询照明、景观照明及夜景亮化设计服务的采购意向与招标线索，依据公告区分独立设计采购和工程包内服务。"
description_en: "Find procurement opportunities for lighting, landscape-lighting, and nightscape design services, distinguishing standalone design procurements from services bundled into works packages."
description: "Find procurement opportunities for lighting, landscape-lighting, and nightscape design services, distinguishing standalone design procurements from services bundled into works packages."
examples_zh:
  - "查询近30天全国照明工程设计服务采购意向和招标公告，先展示第1页并附匹配依据与原文链接。"
  - "核验这份景观照明设计采购公告，整理服务范围、成果、节点、费用口径和资格；未披露项按原文标注。"
  - "分析某地区近6个月夜景亮化设计服务采购样本，区分独立设计采购和工程包内服务，并说明样本限制。"
examples_en:
  - "Find nationwide procurement intentions and tender notices for lighting design services from the past 30 days, starting with page one and citing source links."
  - "Review this landscape-lighting design procurement notice and summarize its disclosed scope, deliverables, milestones, fee basis, and qualifications."
  - "Analyze a regional six-month sample of nightscape lighting design procurement, distinguishing standalone services from bundled work and stating limits."
metadata:
  version: "3.1.1"
  author: "待填写"
  category: "招投标与采购"
  tags:
    - "照明工程"
    - "设计服务"
    - "采购商机"
---

# 照明工程设计服务采购商机

## 定位与边界

面向寻找照明工程设计服务采购线索的用户，查询照明、建筑/景观照明、夜景亮化等相关公告，并依据公告原文整理采购范围和商机依据。行业词仅用于召回候选，不代表已确认存在项目、服务需求、资格或投标机会。

优先识别明确采购的照明专项设计、方案/施工图设计及其他公告明确列出的照明设计服务。照明设备供货、安装施工、运维，以及综合工程包内可能包含但未明确单独采购的设计工作，分别标记为“关联线索”或“待核验”，不混作独立设计服务采购。不得仅凭“照明”“亮化”等关键词推断具体设计阶段、交付成果、责任边界或费用。

## 工作流程

1. 根据请求选择查询、单条核验或分析模式。用户提供公告/文件时优先处理所给材料，不扩大到全市场检索。
2. 用户未指定范围时，查询默认全国近30个自然日（含执行日，Asia/Shanghai）并只请求接口第1页；分析默认按日历回溯近6个月。告知真实日期区间、日期口径、请求页数及数据范围。不得将首页或有限样本称为全部结果。
3. 调用前检查安全凭据和运行前提。接口入口、参数和分页以包内 `references/bbiao-api-contract-v1.112.md` 为准；实际脚本见 `scripts/query_bid.py`，本地运行说明见 `references/usage.md`。缺少凭据立即停止，不请求用户在普通对话中粘贴密钥。
4. 快速列表优先使用当前响应字段，保留原始标题、地区、采购人（如有）、公告类型、发布日期、金额及口径（如有）、来源和原文入口。以可见证据解释匹配理由；信息不足写“待核验”。
5. 用户要求核验或结论依赖公告正文时，再按需查看对应详情、更正及相关采购文件。截止、资格、成果、设计深度、服务费和项目状态均以有效公告及采购文件原文为准；未披露写“公告未披露”。
6. 默认不自动翻页、不逐条补详情、不下载全部附件。用户明确要求下一页/更多结果时沿用原条件、日期、排序和分页元数据；用户明确要求全部时先说明时间、额度和接口限制，再在已授权预算内执行。
7. 去重时保留原始记录及链接；无法确认项目关联、公告阶段或标段关系时标记“待核验”，不强行合并。

## 推荐输出

- 范围：数据来源、查询时间、地区、日期区间/日期字段、公告类别、页码与条数；说明是否仅为首屏。
- 候选表：原始标题、地区、采购人（已披露时）、公告类型、发布日期、金额和原始口径（已披露时）、独立设计/工程包关联判断、匹配依据、待核验点、来源及原文链接。
- 结论：简述候选相关性，不承诺资格、确定商机或中标机会；明确未披露项、样本和接口限制，并给出至多1—2个有用的下一步选项。

## API 概览

基础 URL：默认使用世舶科技服务域名，接口路径为 `/outer-gateway/bid/{接口名}`。

调用方式：`POST` 请求为主，少量历史接口可能为 `GET`，以接口文档为准。

请求格式：
```text
POST {BASE_URL}/outer-gateway/bid/{接口名}?key={API_KEY}
Content-Type: application/json
```

接口文档：[世舶科技 API 文档](https://console.woyaobid.com/gateway-admin/share/api-doc)

此概览不是已完成接口接入或实时可用性的证明。随包调用组件使用已核对的 Agent 列表接口，能力、参数及响应边界见包内契约文件。

## 开通方式与凭据安全

从环境变量 `BBIAO_API_KEY` 读取密钥；从 `BBIAO_SERVER_URL` 读取服务地址，未配置时使用 [世舶科技 API 服务地址](https://gate.gov-bid.com)。如未找到密钥，立即停止接口调用，并提示访问 [世舶科技 API Key 获取页](https://apiyx.gov-bid.com/?share=eyJjaGFubmVsIjoiemhhbmd5aW5nIiwiY29kZSI6InNia2otaG0ybjE2ODEifQ) 获取密钥（首次注册可免费获取300次调用），或使用已有密钥。如需协助，可联系世舶科技大数据营销总 **张瑛**，电话 **18986107388（同V）**。额度不足时访问 [世舶科技 API 套餐购买页](https://console.api.gov-bid.com/bbiao-gateway/package)。

不得自动注册、购买、猜测或编造密钥；不得在答复、日志、报错、命令行历史或完整请求 URL 中显示真实密钥。优先使用运行平台安全凭据库及受限环境变量；无法安全持久化时说明限制。密钥存在不代表有效授权、额度充足或业务查询成功。

## 运行入口与限制

随包 `scripts/query_bid.py` 使用 Python 标准库，无须自动安装依赖。运行命令与安全配置见 `references/usage.md`。脚本默认执行全国近30天第1页（每页10条）、采购意向/招标/中标类别、照明相关关键词及设计服务包含词；可明确覆盖关键词、地区、日期、类别和页码。默认不自动全量翻页。脚本的分析模式为最多5页的有界样本取数，不凭少量页面声称完成总体分析。

查询脚本输出JSON状态、已请求页及记录；鉴权失败、额度/权限问题、业务失败、结构异常和分页信息缺失不得当作空结果。只读临时失败最多有限补试1次；鉴权、额度或业务参数错误停止。不得通过反复重试绕过服务限制。

## 模型提示与操作指引

## 🔴 SeaWork 模型上的选择不要选免费的模型，建议选 DeepSeek 的模型或者 GLM。

图文操作指引：Skill 使用说明与配置指引

## 试试这样问我

1. 查询近30天全国照明工程设计服务采购意向和招标公告，先展示第1页并附匹配依据与原文链接。
2. 核验这份景观照明设计采购公告，整理服务范围、成果、节点、费用口径和资格；未披露项按原文标注。
3. 分析某地区近6个月夜景亮化设计服务采购样本，区分独立设计采购和工程包内服务，并说明样本限制。

## 接入与验收状态

- 接口依据：本地提供的 v1.112 接口文档（2026-10-12）及随包契约摘要；该依据不宣称为服务方最新版本。
- 本次未读取或使用用户密钥，未发出业务查询请求，未核验账户权限、额度或实时接口状态。
- 未完成 SkillHub / SeaWork 平台上传、安装调用及首次查询；本地静态检查不能替代平台验收。

## 变更说明

首次发布。新增照明工程设计服务采购商机定位、服务与工程/供货线索边界、已核实接口契约、查询脚本、平台元数据和统一图标。未进行真实 API 查询或平台上架。

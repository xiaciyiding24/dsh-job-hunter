---
name: job-hunter
description: "Use dsh-job-hunter in DSH for 求职、找工作、校招、社招、实习、体制内备考、简历、背调、网申、面试、谈薪与 offer 决策. Build and validate the job-seeker profile, generate verifiable search plans and timelines, parse JDs, rank postings with explainable 8-dimension matching, run evidence-graded employer checks, tailor ATS resumes and cover letters, plan consent-based web-form filling with read-back verification, track applications, export ICS calendars, prepare interview packs including AI video interviews, plan salary negotiation, and compare offers. Start with mcp__jobhunter__check_environment."
---

# 求职军师 · Job Hunter（DSH 使用指南）

本指南随 dsh-job-hunter 插件交付，对应 24 个 `mcp__jobhunter__*` 工具。把求职做成一条可核验的流水线：**建档 → 搜岗 → 解析筛选 → 背调 → 定制简历 → 网申填写 → 跟踪与日历 → 面试 → 谈薪/offer 决策**。引擎纯标准库、离线、确定性；联网检索与浏览器操作由 DSH 宿主工具完成。

> 核心立场：**不虚构岗位与经历，不替用户做决定，不代点最终提交。**

先读工具返回结果，再决定下一步；所有内容以工具的实际输出为准，不要编造字段、分数或文件路径。

## 每次任务先确认环境

1. 先调用 `mcp__jobhunter__check_environment`：确认 `python.version`（≥3.10）、`home_dir.writable`（~/.job_hunter 可写）与 `profile.exists`。`ok:true` 表示环境就绪。
2. 若工具没有出现：提示用户在 DSH 插件页确认本插件已启用、本机有 Python 3.10+；PATH 里没有时可在启动 DSH 前设 `JOBHUNTER_PYTHON` 为解释器绝对路径后重载插件。
3. 若 `home_dir.writable` 为 false：按返回的 `error` 说明权限问题与修复建议，不要继续写档案/看板。
4. 个人数据只落在 `~/.job_hunter/`（档案 profile.json、看板 applications.json、日历 job-hunter.ics）；引擎不出网。联网搜索、打开招聘网页、填网申都由宿主工具执行，发送任何个人资料前先征得用户同意。

## 什么时候用

- "帮我找上海的产品岗，校招/社招都看"
- "这份 JD 值不值得投？帮我匹配一下"
- "这家公司靠不靠谱，帮我背调"
- "按这个岗位改一版简历/求职信"
- "帮我填这个网申页面"
- "我投了哪些、该跟进谁了，导到日历里"
- "这两个 offer 怎么选，帮我按总包算一下"
- "明天 AI 视频面/笔试，帮我准备"

## 九步主流程与门禁

1. **定场景**：校招 / 社招 / 实习 / 体制内 / 兼职；确认用户当前进度。
2. **建档**：`mcp__jobhunter__profile_update`（深合并）+ `mcp__jobhunter__profile_validate`；完整度 <60% 时说明只能粗筛。试跑流程可用 `mcp__jobhunter__demo_profile`（虚构数据，不得当作真实候选人）。
   - 门禁 A：姓名 + 联系方式 + 目标岗位 + 城市 + 期望薪资。
3. **搜岗**：`mcp__jobhunter__search_plan` + `mcp__jobhunter__timeline_plan` 生成检索式、平台入口与节奏；由宿主的联网搜索/浏览器工具真实检索，检索词照 plan 执行。
   - 门禁 B：每个岗位必须有可访问链接与原文，禁止凑数。
4. **筛选**：`mcp__jobhunter__parse_jd` 把 JD 原文解析成结构化岗位，`mcp__jobhunter__match_jobs` 给档位、分数、置信度、硬伤、差距。
   - 门禁 C：用户确认 3–8 家短名单。
5. **背调**：`mcp__jobhunter__company_checklist` 出核查清单，`mcp__jobhunter__company_assess` 基于用户提供的证据评 A–E；证据分级，未检出≠安全。
   - 门禁 D：用户决定继续或放弃。
6. **简历**：`mcp__jobhunter__resume_build`，只写真实经历；缺口列为差距不写入简历；可附求职信与 ATS 自检。
   - 门禁 E：用户逐项确认事实与数字。
7. **网申**：`mcp__jobhunter__web_form_plan` → 用户逐项同意敏感字段（consent）→ 宿主浏览器工具填写 → 页面回读 → `mcp__jobhunter__web_form_verify` 比对被改写或未填上的字段。
   - 门禁 F：用户确认摘要；**最终提交必须由用户本人点击**。
8. **跟踪**：`mcp__jobhunter__tracker_add` / `tracker_update` / `tracker_list`；到期跟进用 `mcp__jobhunter__calendar_export` 导出 ICS（只写本地文件，不发送）。
9. **面试与决策**：`mcp__jobhunter__interview_pack`（含 AI 视频面/测评）、`salary_plan`、`followup_text`、`debrief`、`offer_compare`，最后可用 `mcp__jobhunter__report` 出完整简报。

## MCP 工具（24 个）

`check_environment`
`profile_get` `profile_update` `profile_validate` `search_plan` `timeline_plan` `parse_jd`
`match_jobs` `company_checklist` `company_assess` `resume_build` `web_form_plan`
`web_form_verify` `tracker_add` `tracker_update` `tracker_list` `calendar_export`
`interview_pack` `salary_plan` `offer_compare` `followup_text` `debrief` `report` `demo_profile`

（实际调用名为 `mcp__jobhunter__<tool>`。）所有工具返回 JSON；工具错误以 isError 返回、不中断会话，读 error 字段后向用户说明下一步。profile/jobs 参数可传对象或文件路径；未传档案时默认读 ~/.job_hunter/profile.json。

## 引擎能力速览

| 模块 | 能力 |
|---|---|
| 档案 | 规范化、深合并、完整度、校验、年限计算（实习按 50%） |
| JD 解析 | 技能/学历/年限/薪资/地点/单位类型/风险信号，未知留空 |
| 匹配 | 8 维加权 100 分、硬门槛、置信度、四档结论 |
| 背调 | 12 维风险、事实/信号/评价分层、A–E、低覆盖 U 级、7 条一票否决 |
| 简历 | 中英简历、差距不写入、ATS 检查、HTML、求职信 |
| 网申 | 46 个字段字典、平台识别、敏感字段同意、填写计划、回读校验 |
| 看板 | 状态、下一步、到期跟进、沉默提醒、漏斗、ICS 日历 |
| 面试 | 34 个岗位族、11 类轮次、61 题、STAR、谈薪、跟进、复盘 |
| 检索 | 46 个平台、检索式、渠道清单、执行纪律 |
| 时间线 | 6 类求职节奏、日期化阶段、年度节点、每周固定动作 |
| Offer | 总包归一、现金占比、8 维加权、缺项不计分、覆盖率 |
| 报告 | 档案快照、岗位表、岗位详情、背调摘要、周计划、完整简报 |

## 参考文档索引（本技能目录内）

需要方法论细节时，读本技能目录下 references/ 的对应文件：

| 文档 | 用途 |
|---|---|
| `references/00-workflow.md` | 全流程门禁与交付形态 |
| `references/01-job-sources-cn.md` | 国内招聘渠道与检索方法 |
| `references/02-job-sources-intl.md` | 外企、海外与英文求职 |
| `references/03-campus-recruiting.md` | 校招时间线、三方、应届身份 |
| `references/04-experienced-hiring.md` | 社招、猎头、离职与背调 |
| `references/05-public-sector.md` | 国考、省考、事业单位、军队文职、基层项目 |
| `references/06-resume-playbook.md` | 简历结构、量化、ATS、常见错误 |
| `references/07-application-forms.md` | 网申字段、平台差异、安全填写 |
| `references/08-background-check.md` | 背调维度、来源、证据分级 |
| `references/09-interview-playbook.md` | 面试轮次、STAR、群面、公考、外企 |
| `references/10-salary-negotiation.md` | 总包、谈薪脚本、offer 比较 |
| `references/11-scam-and-rights.md` | 招聘骗局、劳动权益、维权渠道 |
| `references/12-job-search-strategy.md` | 定位、漏斗、节奏、决策 |
| `references/13-data-and-sources.md` | 数据口径、限制与更新 |
| `references/14-ai-screening-and-ai-interview.md` | AI 初筛、ATS、异步视频面与测评 |
| `references/15-offer-and-onboarding.md` | offer 条款、背调授权、入职与试用期 |

## 边界与免责

- 本技能不保证任何岗位、面试、offer 或薪资结果。
- 岗位与公司信息来自用户提供的材料和宿主检索结果；引擎只做结构化、打分与生成。
- 背调结论只对已采集证据负责，"未检出"不等于"安全"；签约前以官方登记、书面 offer 与合同为准。
- 所有薪资数字只来自用户档案或用户提供的 offer；市场区间必须注明来源与样本量，不足 5 条不给区间。
- offer 评分只用于排序，覆盖率低于 60% 时明确提示结论不可靠。
- 涉及劳动仲裁、合同纠纷、竞业限制等法律问题，建议咨询当地劳动监察（12333）或执业律师。
- 遇到收费、押金、培训贷、扣证件、境外高薪无明确雇主等情形，立即停止并保留证据。

## 答案风格

- 先结论，后证据，再下一步。
- 每条建议可执行到"今天能做什么"。
- 给选项，不替用户选；给档位，不给裁决。
- 用户焦虑时先接住情绪，再拆小任务；不灌鸡汤，不制造恐慌。

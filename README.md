# dsh-job-hunter · 求职军师 / Job Hunter

**Project links / 项目入口**: [Star this repository / 点 Star](https://github.com/xiaciyiding24/dsh-job-hunter/stargazers) · [Download source ZIP / 下载源码 ZIP](https://github.com/xiaciyiding24/dsh-job-hunter/archive/refs/heads/main.zip)

> This is a source archive, not a prebuilt plugin package. Use the DSH marketplace installation instructions below. / 此链接为源码归档，不是预构建插件包；安装请按下文 DSH 插件市场说明操作。


[English](#english) | [中文](#中文)

## English

**Job hunter** is an offline, explainable job-hunting toolkit for DeepSeek Harness (DSH). It turns job searching into a verifiable pipeline: **profile → search plan → JD parsing & matching → employer check → tailored resume → web-form fill plan → tracking & calendar → interview → salary / offer decision**.

The engine is pure Python standard library — deterministic, offline, and it never invents a job posting or a candidate fact. Online searching and browser form filling are performed by DSH host tools, not by this plugin.

### What you get

- **24 MCP tools** exposed as `mcp__jobhunter__*` (23 workflow tools + `check_environment`):
  `check_environment` `profile_get` `profile_update` `profile_validate` `search_plan` `timeline_plan` `parse_jd` `match_jobs` `company_checklist` `company_assess` `resume_build` `web_form_plan` `web_form_verify` `tracker_add` `tracker_update` `tracker_list` `calendar_export` `interview_pack` `salary_plan` `offer_compare` `followup_text` `debrief` `report` `demo_profile`
- A bundled usage guide (skill) with the nine-step workflow, gates, and a 16-document reference library (job sources, campus/public-sector recruiting, resume & interview playbooks, salary negotiation, scam & labour rights).

### Requirements

- A local **Python 3.10+** interpreter. **No pip packages, no API key** — the engine uses only the standard library.
- If Python 3.10+ is not on PATH, set the environment variable `JOBHUNTER_PYTHON` to the absolute path of `python.exe` **before starting DSH**, then reload the plugin.
- Start any session with `mcp__jobhunter__check_environment` to verify the interpreter, data-dir writability and profile presence.

### Install

- From **dsh-market**: search “job hunter” and install, or
- Manually: place this package into your DSH profile plugins (e.g. via `npm pack` + plugin install) and enable it. DSH reads `cordis.patch.yml`, launches the stdio MCP server through `scripts/dsh_mcp_launcher.cjs`, and mounts the bundled guide.

### Data & privacy

- All personal data — job-seeker profile (`profile.json`), application board (`applications.json`), exported calendar (`job-hunter.ics`) — is stored **only** in `~/.job_hunter/` on your machine. Override with `JOB_HUNTER_HOME`; the bundled read-only reference data lives in `data/` inside the package and can be overridden with `JOB_HUNTER_DATA_DIR`.
- The engine never sends data anywhere. Nothing leaves your machine unless you yourself use host tools (web search / browser) to do so.
- **Disabling or uninstalling the plugin** removes its tools and guide but **does not delete** the data in `~/.job_hunter/`.

### Disclaimer

The plugin provides workflow support and information organisation. It does not guarantee any job, interview, offer or salary outcome, and it is not legal or labour-dispute advice. Demo data is fictional and marked as such.

### License

MIT — see [LICENSE](LICENSE).

## 中文

**求职军师（Job Hunter）** 是 DeepSeek Harness（DSH）的离线、可解释全流程求职工具，把求职做成一条可核验的流水线：**建档 → 搜岗 → 解析筛选 → 背调 → 定制简历 → 网申填写 → 跟踪与日历 → 面试 → 谈薪/offer 决策**。

引擎为纯 Python 标准库实现——离线、确定性、不虚构岗位与候选人事实。联网检索与浏览器网申填写由 DSH 宿主工具完成，本插件不出网。

### 提供什么

- **24 个 MCP 工具**（`mcp__jobhunter__*`，23 个流程工具 + `check_environment`）：档案、检索计划、时间线、JD 解析、8 维可解释匹配、雇主背调、ATS 简历与求职信、逐项同意的网申填写计划与回读校验、投递看板、ICS 日历导出、面试题包（含 AI 视频面）、谈薪、offer 对比、复盘与完整简报。
- 随包使用指南（skill）：九步主流程与门禁，以及 16 篇参考手册（国内外招聘渠道、校招/体制内、简历与面试手册、谈薪、防骗与劳动权益）。

### 环境要求

- 本机 **Python 3.10+**。**无需 pip 安装任何依赖、无需 API Key**（纯标准库）。
- 若 PATH 中没有 Python 3.10+，请在**启动 DSH 前**把环境变量 `JOBHUNTER_PYTHON` 设为 `python.exe` 的绝对路径，再重新加载插件。
- 建议每次任务先调用 `mcp__jobhunter__check_environment` 检查解释器、数据目录可写性与档案是否存在。

### 安装

- **dsh-market**：搜索 “job hunter / 求职军师” 一键安装；或
- 手动：将本包放入 DSH profile 插件目录并启用。DSH 会读取 `cordis.patch.yml`，通过 `scripts/dsh_mcp_launcher.cjs` 启动 stdio MCP server，并挂载随包指南。

### 数据与隐私

- 所有个人数据——求职档案（`profile.json`）、投递看板（`applications.json`）、导出日历（`job-hunter.ics`）——**只**保存在本机 `~/.job_hunter/`。可用 `JOB_HUNTER_HOME` 覆盖；包内 `data/` 为只读参考数据（词表、平台、题库等），可用 `JOB_HUNTER_DATA_DIR` 覆盖。
- 引擎不发送任何数据；除非你自己使用宿主工具（联网搜索/浏览器）主动出网。
- **停用或卸载插件**只移除工具与指南，**不会删除** `~/.job_hunter/` 中的数据。

### 免责

本插件只提供流程支持与信息组织，不保证任何岗位、面试、offer 或薪资结果，不构成法律或劳动争议意见。演示数据均为虚构并已标注。

### 许可

MIT —— 见 [LICENSE](LICENSE)。

[English](README.md) · [简体中文](README.zh-CN.md)

<div align="center"><img src=".github/banner.svg" width="100%" alt="banner"></div>

# Awesome AI 求职

**一份逐个核验过的中英双语求职工具清单——覆盖简历、JD 匹配、面试准备与投递追踪，写给应届生、跳槽者和转行者。**

[![GitHub stars](https://img.shields.io/github/stars/Serennity007/awesome-ai-job-search?style=flat-square)](https://github.com/Serennity007/awesome-ai-job-search)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square)](CONTRIBUTING.md)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)
![Updated](https://img.shields.io/badge/updated-2026--12--12-blue?style=flat-square)
![Entries](https://img.shields.io/badge/entries-47-blueviolet?style=flat-square)
[![link check](https://img.shields.io/github/actions/workflow/status/Serennity007/awesome-ai-job-search/link-check.yml?style=flat-square&label=link-check)](https://github.com/Serennity007/awesome-ai-job-search/actions/workflows/link-check.yml)

现在的难处早已不是"没有工具"，而是开了 40 个标签页、改了三版简历，仍然没有回复。这份清单只留 47 个真能省下时间、提高判断质量的工具，兼顾国内市场与英文求职，全部链接在 **2026-12-12** 实测可访问。没有付费收录，也没有"保 offer"。

## 目录

- [为什么是这份清单](#为什么是这份清单)
- [从这里开始](#从这里开始)
- [1. 简历制作与排版](#1-简历制作与排版)
- [2. 简历诊断与 ATS](#2-简历诊断与-ats)
- [3. JD 匹配与职位发现](#3-jd-匹配与职位发现)
- [4. 面试准备与模拟](#4-面试准备与模拟)
- [5. 求职自动化与追踪](#5-求职自动化与追踪)
- [6. 技能、作品集与学习](#6-技能作品集与学习)
- [链接是怎么核验的](#链接是怎么核验的)
- [避坑](#避坑)
- [提示词](#提示词)
- [Serennity007 的其他清单](#serennity007-的其他清单)
- [参与贡献](#参与贡献)
- [许可证](#许可证)

## 为什么是这份清单

1. **每一条都打得开。** 所有链接都在 2026-12-12 实际请求过，打不开、已下线、已转型的条目直接删除，而不是留在表里当装饰。
2. **国内和海外放在一张表里。** 中文校招社招平台与英文工具并列，因为这里的读者大多两边都会投。
3. **按"这周要干什么"分类，而不是按融资轮次。** 自动投递、爬虫这类有风险的品类会明确标注，不悄悄推荐。

**如何看 `免费档` 列：** `free` 指核心功能可免费使用；`limited` 指有免费版或试用但有限制；`paid` 指没有可用的免费档；`unknown` 指无法核实（通常是学校/机构开通）。`OSS` 表示开源项目，链接指向 GitHub。

## 从这里开始

| 你的处境 | 先用这些 | 再补这些 |
| --- | --- | --- |
| 两周内要改好简历、投 50 家 | [Jobscan](https://www.jobscan.co/) 找差距，[FlowCV](https://flowcv.com/) 或 [超级简历](https://www.wondercv.com/) 重写 | [Teal](https://www.tealhq.com/) 或 [Huntr](https://huntr.co/) 记录投递 |
| 零基础转行 | [roadmap.sh](https://roadmap.sh/) 看目标岗位的真实技能树，[freeCodeCamp](https://www.freecodecamp.org/) 补项目 | [Peerlist](https://peerlist.io/) 做作品集，再用[转行提示词](docs/prompts.md) |
| 要面英文面试 | [Huru](https://huru.ai/) 免费 AI 模拟，[Aced](https://www.aced.io/) 找同伴对练 | 想要真人专家反馈再上 [interviewing.io](https://interviewing.io/) |
| 走国内校招/实习 | [实习僧](https://www.shixiseng.com/)、[牛客](https://www.nowcoder.com/)、[应届生求职网](https://www.yingjiesheng.com/) | [超级简历](https://www.wondercv.com/) 或 [职徒简历](https://www.52cv.com/) 做中文格式简历 |
| 海投一直没有回音 | [SkillSyncer](https://skillsyncer.com/) 逐岗位对齐关键词，[Simplify](https://simplify.jobs/) 省掉填表时间 | 想要自己的岗位数据就用 [JobSpy](https://github.com/speedyapply/JobSpy) |
| 面试前想摸清这家公司 | [看准网](https://www.kanzhun.com/)、[Built In](https://builtin.com/)、[Welcome to the Jungle](https://www.welcometothejungle.com/) | 用[面试模拟提示词](docs/prompts.md)预演 |
| 只想用免费工具 | [FlowCV](https://flowcv.com/)、[Reactive Resume](https://github.com/reactive-resume/reactive-resume)、[OpenResume](https://github.com/xitanggg/open-resume)、[Huru](https://huru.ai/) | [freeCodeCamp](https://www.freecodecamp.org/) 和 [Microsoft Learn](https://learn.microsoft.com/en-us/training/) |

## 1. 简历制作与排版

| 名称 | 作用 | 免费档 | 形态 |
| --- | --- | --- | --- |
| [超级简历 WonderCV](https://www.wondercv.com/) | 中文 AI 简历工具：生成与润色措辞、中英文模板、PDF 导出、多端云同步。 | limited | Web |
| [职徒简历 52CV](https://www.52cv.com/) | 中文一站式平台：简历制作、AI 评分、AI 模拟面试、校招岗位投递。 | limited | Web + 小程序 |
| [智灵简历](https://cv.mianlingai.com/) | 17 套模板的 AI 简历工具：可导入 PDF / Word 简历，按岗位 JD 改写措辞，提供简历评分与 ATS 检测，导出无水印 PDF。 | free | Web |
| [Rezi](https://www.rezi.ai/) | 主打 ATS 安全排版与按关键词改写要点的 AI 简历工具。 | limited | Web |
| [Kickresume](https://www.kickresume.com/) | 简历 + 求职信制作，带 AI 写作与大模板库。 | limited | Web |
| [Enhancv](https://enhancv.com/) | ATS 友好，强调量化、简洁的条目；免费试用后转订阅。 | limited | Web |
| [FlowCV](https://flowcv.com/) | 免费简历工具：无限 PDF 下载、无水印、无隐藏收费，可选 Pro。 | free | Web |
| [Novoresume](https://novoresume.com/) | 模板优先的简历工具，免信用卡即可用免费版，版式对 ATS 友好。 | limited | Web |
| [Resume.io](https://resume.io/) | 引导式简历制作，模板多；编辑免费，完整导出需要付费。 | limited | Web |
| [Reactive Resume](https://github.com/reactive-resume/reactive-resume) `OSS` | 开源简历工具，可直接用 [rxresu.me](https://rxresu.me/) 或自建，无广告、无付费墙。 | free | 开源 / 自建 |

## 2. 简历诊断与 ATS

| 名称 | 作用 | 免费档 | 形态 |
| --- | --- | --- | --- |
| [Jobscan](https://www.jobscan.co/) | 把简历和具体 JD 逐项比对，给出关键词与排版层面的 ATS 缺口。 | limited | Web |
| [Resume Worded](https://resumeworded.com/) | 简历与 LinkedIn 即时打分、逐行反馈；免费看分数，深度建议付费。 | limited | Web |
| [SkillSyncer](https://skillsyncer.com/) | ATS 扫描器，指出 JD 里缺失的关键词，并提示该改哪几条经历。 | limited | Web |
| [VMock](https://www.vmock.com/) | AI 简历与职业反馈平台，通常由学校或雇主项目开通账号。 | unknown | Web |
| [OpenResume](https://github.com/xitanggg/open-resume) `OSS` | 开源简历工具 + 解析器，能看出现有简历被 ATS 读成什么样。 | free | 开源 / 自建 |
| [Resume-Matcher](https://github.com/srbhr/Resume-Matcher) `OSS` | 本地运行的大模型简历—JD 匹配与打分工具，数据不出本机。 | free | 开源 / 本地 |

## 3. JD 匹配与职位发现

| 名称 | 作用 | 免费档 | 形态 |
| --- | --- | --- | --- |
| [LinkedIn](https://www.linkedin.com/) | 多数猎头和 HR 的第一搜索入口：职位提醒、open to work、内推联系；AI 功能视账号而定。 | limited | Web + App |
| [Jobright](https://jobright.ai/) | AI 求职副驾：按背景匹配岗位、定制简历、自动填写部分申请。 | limited | Web |
| [Welcome to the Jungle](https://www.welcometothejungle.com/) | 先讲公司文化与技术栈的招聘站，欧洲岗位尤其全。 | free | Web |
| [Built In](https://builtin.com/) | 科技岗位搜索 + 公司调研、薪资数据和城市分站。 | free | Web |
| [Himalayas](https://himalayas.app/) | 远程岗位板，附带免费的 AI 求职工具与公司档案。 | free | Web |
| [BOSS直聘](https://www.zhipin.com/) | 国内直聊式招聘 App，直接和用人方沟通，不用等邮件。 | free | Web + App |
| [实习僧](https://www.shixiseng.com/) | 面向大学生的实习与校招平台。 | free | Web + App |
| [牛客 Nowcoder](https://www.nowcoder.com/) | 国内校招信息、笔试题库、面经与岗位汇总。 | free | Web + App |
| [猎聘 Liepin](https://www.liepin.com/) | 国内中高端招聘平台，有几年经验后更好用。 | free | Web + App |
| [应届生求职网](https://www.yingjiesheng.com/) | 老牌应届生招聘信息站：宣讲会、招聘会、管培生项目。 | free | Web |

## 4. 面试准备与模拟

| 名称 | 作用 | 免费档 | 形态 |
| --- | --- | --- | --- |
| [面试鸭 Mianshiya](https://www.mianshiya.com/) | 中文技术面试题库，带详细题解与 AI 辅助练习，有免费与付费题库。 | limited | Web |
| [Aced](https://www.aced.io/) | 同伴或 AI 模拟面试 + 公司专项课程；原 Exponent，Pramp 的承接方。 | limited | Web |
| [interviewing.io](https://interviewing.io/) | 匿名真人模拟面试与 AI 面试官；模拟场次需付费。 | paid | Web |
| [Big Interview](https://www.biginterview.com/) | 结构化面试训练与练习题，很多高校提供免费账号。 | limited | Web |
| [Huru](https://huru.ai/) | 免费 AI 模拟面试 App，覆盖 240+ 岗位，答完即给反馈。 | free | Web + App |
| [看准网 Kanzhun](https://www.kanzhun.com/) | 中文公司点评站，可查面试经验与工资爆料，投递前先做功课。 | free | Web + App |

## 5. 求职自动化与追踪

| 名称 | 作用 | 免费档 | 形态 |
| --- | --- | --- | --- |
| [Teal](https://www.tealhq.com/) | 投递追踪 + 浏览器插件，可按 JD 用 AI 定制简历，有免费版。 | limited | Web + 插件 |
| [Huntr](https://huntr.co/) | 看板式投递追踪，AI 定制简历与求职信，一键填写申请表。 | limited | Web + 插件 |
| [Simplify](https://simplify.jobs/) | AI 求职代理：匹配岗位、自动填表，只投你确认过的职位。 | free | Web + 插件 |
| [Careerflow](https://www.careerflow.ai/) | 求职副驾：ATS 简历工具、LinkedIn 优化、投递追踪、AI 模拟面试。 | limited | Web |
| [LoopCV](https://www.loopcv.pro/) ⚠️ | 自动向匹配岗位批量投递；规模化操作可能违反平台条款，注意账号安全。 | limited | Web |
| [AIHawk](https://github.com/feder-cr/Jobs_Applier_AI_Agent) `OSS` ⚠️ | 开源自动投递机器人（LinkedIn 等），账号被限制的风险较高。 | free | 开源 / 本地 |
| [JobSpy](https://github.com/speedyapply/JobSpy) `OSS` ⚠️ | Python 岗位爬虫，覆盖 LinkedIn、Indeed、Glassdoor 等；自建数据前先看站点条款。 | free | 开源 / 命令行 |

## 6. 技能、作品集与学习

| 名称 | 作用 | 免费档 | 形态 |
| --- | --- | --- | --- |
| [freeCodeCamp](https://www.freecodecamp.org/) | 免费编程课程与认证，求职期间攒作品项目很实用。 | free | Web |
| [roadmap.sh](https://roadmap.sh/) | 社区维护的技能路线图，告诉你目标岗位到底要学什么、按什么顺序学。 | free | Web |
| [Kaggle](https://www.kaggle.com/) | 竞赛与公开 Notebook，可以直接当作数据/AI 方向的作品集证据。 | free | Web |
| [DeepLearning.AI](https://www.deeplearning.ai/) | 吴恩达团队的 AI/机器学习课程，免费短课与付费专项并存。 | limited | Web |
| [Google Career Certificates](https://grow.google/certificates/) | 面向就业的 Google 证书项目，含 AI 内容，通过 Coursera 订阅学习。 | limited | Web |
| [Microsoft Learn](https://learn.microsoft.com/en-us/training/) | 免费的云、数据、AI 方向学习路径与模块。 | free | Web |
| [Peerlist](https://peerlist.io/) | 以"作品"为核心的专业社交网络：项目、作品集和求职状态。 | free | Web |
| [Exercism](https://exercism.org/) | 免费编程练习 + 真人导师反馈，换技术栈时很好用。 | free | Web |

## 链接是怎么核验的

- **方法：** 2026-12-12（Asia/Shanghai）用 `curl -sS -L --max-time 25` 逐条请求，GitHub 项目另用 GitHub API 复核；结果逐行记录在 [link-check.tsv](link-check.tsv)。
- **删掉了什么：** 官网打不开的、已下线或已转型的条目不收录。例如 Google Interview Warmup 现在跳转到一篇泛泛的面试技巧文章，练习功能已不在，所以没有列入；几个反爬严格、无法读取内容的美国招聘站也直接放弃，而不是靠名气收录。
- **局限：** HTTP 200 只能证明页面还在，不能证明功能没变、免费档还在、价格没涨。`免费档` 只是粗粒度标签，付费前请以官网价格页为准。
- **不收什么：** 付费收录、返佣/affiliate 链接、收费"内推"中介、任何"保 offer"服务。出现在清单里不等于背书。

- **本页会自检。** [`link-check`](.github/workflows/link-check.yml) GitHub Action 每周一和 README 变更时重新请求所有链接；变红说明有链接失效、等待修复。

## 避坑

1. **AI 简历会趋同。** 同一批模板、同一套"结果导向、善于沟通"，会让简历彻底失去辨识度。AI 用来调结构和压缩表达，具体的指标、工具、项目名必须是你自己的。
2. **夸大经历的风险是真的。** 背景调查、背调电话、让你讲项目细节的追问都是常规操作，offer 可以因为经历造假被撤销。写你能在面试里扛住追问的版本。
3. **别把公司数据喂给简历工具。** 内部看板、客户名单、未公开数字不该出现在第三方 AI 工具里；上传含手机号、身份证号、住址的简历前，先看隐私条款和数据保留说明。
4. **批量自动投递会反噬。** LoopCV、AIHawk 这类工具可能触发平台风控、导致账号被限制，也会把你的档案淹没在大量低匹配申请里。控制数量、保留定制，接入账号前先读条款。
5. **守住账号，别信"保 offer"。** 没有任何正规服务需要你的招聘网站密码或短信验证码。收费内推、"包过"、买 star，卖的都是风险而不是机会。

## 提示词

10 条可直接复制的原创提示词，覆盖全流程——简历改写、JD 拆解、STAR 故事库、技术面/HR 面模拟、薪资谈判、英文面试、投递追踪和面试后复盘：

**[docs/prompts.md](docs/prompts.md)**

提示词适配任意通用对话模型，每条都写了"不许编造"约束，请保留。

## Serennity007 的其他清单

- [awesome-ai-slides](https://github.com/Serennity007/awesome-ai-slides) — AI 生成与打磨演示文稿的工具。
- [awesome-ai-excel](https://github.com/Serennity007/awesome-ai-excel) — 表格、公式与数据清理的 AI 助手。
- [awesome-ai-browser-automation](https://github.com/Serennity007/awesome-ai-browser-automation) — 浏览器智能体与自动化工具。
- [awesome-agent-interview](https://github.com/Serennity007/awesome-agent-interview) — Agent 八股文题库，本清单的技术面补充，两边不重复出题。
- [awesome-video-creation](https://github.com/Serennity007/awesome-video-creation) — AI 视频生成与剪辑工具。
- [awesome-mcp-servers](https://github.com/Serennity007/awesome-mcp-servers) — Model Context Protocol 服务器与集成。

## 参与贡献

发现该收录的工具，或者有链接失效？先读 [CONTRIBUTING.md](CONTRIBUTING.md) 再提 PR。要求很简单：链接必须打得开、描述必须属实、付费收录一律不接受。

## 许可证

[MIT](LICENSE) © 2026 Serennity007

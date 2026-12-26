[English](README.md) · [简体中文](README.zh-CN.md)

<div align="center"><img src=".github/banner.svg" width="100%" alt="banner"></div>

# Awesome AI Job Search

**A verified, bilingual field guide to AI tools for resumes, JD matching, interviews and applications — written for new grads, job switchers and career changers.**

[![GitHub stars](https://img.shields.io/github/stars/Serennity007/awesome-ai-job-search?style=flat-square)](https://github.com/Serennity007/awesome-ai-job-search)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square)](CONTRIBUTING.md)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)
![Updated](https://img.shields.io/badge/updated-2026--12--12-blue?style=flat-square)
![Entries](https://img.shields.io/badge/entries-47-blueviolet?style=flat-square)
[![link check](https://img.shields.io/github/actions/workflow/status/Serennity007/awesome-ai-job-search/link-check.yml?style=flat-square&label=link-check)](https://github.com/Serennity007/awesome-ai-job-search/actions/workflows/link-check.yml)

The problem is no longer a shortage of job-search tools — it is 40 open tabs, three rewritten resumes and zero replies. This list keeps only 47 tools that do a job you can actually feel, for the Chinese and English markets, with every link checked on **2026-12-12**. Nothing here is pay-to-play, and nothing here promises an offer.

## Contents

- [Why this list](#why-this-list)
- [Start here](#start-here)
- [1. Resume building and formatting](#1-resume-building-and-formatting)
- [2. Resume diagnosis and ATS](#2-resume-diagnosis-and-ats)
- [3. JD matching and job discovery](#3-jd-matching-and-job-discovery)
- [4. Interview prep and simulation](#4-interview-prep-and-simulation)
- [5. Job search automation and tracking](#5-job-search-automation-and-tracking)
- [6. Skills, portfolio and learning](#6-skills-portfolio-and-learning)
- [How links were checked](#how-links-were-checked)
- [Pitfalls](#pitfalls)
- [Prompts](#prompts)
- [More from Serennity007](#more-from-serennity007)
- [Contributing](#contributing)
- [License](#license)

## Why this list

1. **Every entry resolves.** Each link was requested on 2026-12-12 and kept only if it loaded; tools that had shut down, moved, or blocked verification were removed rather than left as dead rows.
2. **Both job markets, one table.** Chinese campus/社招 platforms and English-language tools sit side by side, because most readers here job-hunt across both.
3. **Organised by what you are doing this week** — not by funding round. Riskier categories (auto-apply, scraping) are labelled instead of quietly promoted.

**Reading the `Free tier` column:** `free` = core use without paying; `limited` = free plan or trial with caps; `paid` = no usable free tier; `unknown` = could not verify (often institution-gated). `OSS` marks open-source projects linking to GitHub.

## Start here

| If you… | Start with | Then |
| --- | --- | --- |
| Need a better resume and 50 applications within two weeks | [Jobscan](https://www.jobscan.co/) to find gaps, [FlowCV](https://flowcv.com/) or [超级简历](https://www.wondercv.com/) to rewrite | [Teal](https://www.tealhq.com/) or [Huntr](https://huntr.co/) to track what you sent |
| Are switching careers with no direct experience | [roadmap.sh](https://roadmap.sh/) for the target role's real skill map, [freeCodeCamp](https://www.freecodecamp.org/) for projects | [Peerlist](https://peerlist.io/) as a proof-of-work portfolio, then the [career-change prompts](docs/prompts.md) |
| Face an English-language interview | [Huru](https://huru.ai/) for free AI reps, [Aced](https://www.aced.io/) for peer mocks | [interviewing.io](https://interviewing.io/) when you want a paid expert mock |
| Are chasing Chinese campus recruiting or internships | [实习僧](https://www.shixiseng.com/), [牛客](https://www.nowcoder.com/), [应届生求职网](https://www.yingjiesheng.com/) | [超级简历](https://www.wondercv.com/) or [职徒简历](https://www.52cv.com/) for the Chinese-format resume |
| Get no replies from mass applications | [SkillSyncer](https://skillsyncer.com/) to align each resume to the JD, [Simplify](https://simplify.jobs/) to cut autofill time | [JobSpy](https://github.com/speedyapply/JobSpy) if you want your own job data |
| Want to research a company before an interview | [看准网](https://www.kanzhun.com/), [Built In](https://builtin.com/), [Welcome to the Jungle](https://www.welcometothejungle.com/) | [docs/prompts.md](docs/prompts.md) for the mock-interview prompts |
| Want the free-only route | [FlowCV](https://flowcv.com/), [Reactive Resume](https://github.com/reactive-resume/reactive-resume), [OpenResume](https://github.com/xitanggg/open-resume), [Huru](https://huru.ai/) | [freeCodeCamp](https://www.freecodecamp.org/) and [Microsoft Learn](https://learn.microsoft.com/en-us/training/) |

## 1. Resume building and formatting

| Name | What it does | Free tier | Form |
| --- | --- | --- | --- |
| [超级简历 WonderCV](https://www.wondercv.com/) | Chinese AI resume builder: generates and rewrites bullet content, bilingual templates, PDF export, cloud sync. | limited | Web |
| [职徒简历 52CV](https://www.52cv.com/) | Chinese all-in-one platform: resume building, AI scoring, AI mock interviews and campus job delivery. | limited | Web + mobile |
| [智灵简历](https://cv.mianlingai.com/) | AI resume builder with 17 templates: imports PDF/Word resumes, rewrites wording for a pasted job description, scores and runs ATS checks, exports watermark-free PDF. | free | Web |
| [Rezi](https://www.rezi.ai/) | AI resume builder focused on ATS-safe formatting and keyword-driven bullet rewriting. | limited | Web |
| [Kickresume](https://www.kickresume.com/) | Resume and cover-letter builder with an AI writer and a large library of recruiter-oriented templates. | limited | Web |
| [Enhancv](https://enhancv.com/) | ATS-friendly builder that pushes concise, quantified bullets; free trial, then subscription. | limited | Web |
| [FlowCV](https://flowcv.com/) | Free builder with unlimited PDF downloads, no watermark and no hidden fees; optional Pro extras. | free | Web |
| [Novoresume](https://novoresume.com/) | Template-first resume builder with a no-credit-card free plan and ATS-aware layouts. | limited | Web |
| [Resume.io](https://resume.io/) | Guided resume builder with a big template library; editing is free, full export is gated. | limited | Web |
| [Reactive Resume](https://github.com/reactive-resume/reactive-resume) `OSS` | Open-source resume builder; use the hosted [rxresu.me](https://rxresu.me/) or self-host — no ads, no paywall. | free | OSS / self-host |

## 2. Resume diagnosis and ATS

| Name | What it does | Free tier | Form |
| --- | --- | --- | --- |
| [Jobscan](https://www.jobscan.co/) | Compares your resume with a specific job description and reports keyword and formatting gaps for ATS. | limited | Web |
| [Resume Worded](https://resumeworded.com/) | Instant scoring and line-level feedback on resumes and LinkedIn profiles; free score, paid depth. | limited | Web |
| [SkillSyncer](https://skillsyncer.com/) | ATS scanner that surfaces missing JD keywords and suggests which bullets to rewrite. | limited | Web |
| [VMock](https://www.vmock.com/) | AI resume and career feedback platform, usually accessed through a university or employer program. | unknown | Web |
| [OpenResume](https://github.com/xitanggg/open-resume) `OSS` | Open-source resume builder plus parser that shows how an ATS reads your existing file. | free | OSS / self-host |
| [Resume-Matcher](https://github.com/srbhr/Resume-Matcher) `OSS` | Local LLM-powered resume-to-JD matcher and scorer; run it with your own model and data. | free | OSS / local |

## 3. JD matching and job discovery

| Name | What it does | Free tier | Form |
| --- | --- | --- | --- |
| [LinkedIn](https://www.linkedin.com/) | Where most recruiters search first: job alerts, open-to-work and referral outreach; AI extras vary by account. | limited | Web + mobile |
| [Jobright](https://jobright.ai/) | AI job copilot that matches roles to your background, tailors resumes and autofills some applications. | limited | Web |
| [Welcome to the Jungle](https://www.welcometothejungle.com/) | Culture-first job board with salary and stack context for tech roles; strongest in Europe. | free | Web |
| [Built In](https://builtin.com/) | Tech job search plus company research, salary data and city-specific boards. | free | Web |
| [Himalayas](https://himalayas.app/) | Remote job board with free AI job-search tools and structured company profiles. | free | Web |
| [BOSS直聘](https://www.zhipin.com/) | China's direct-chat recruiting app: you message hiring managers instead of emailing resumes. | free | Web + app |
| [实习僧](https://www.shixiseng.com/) | Chinese campus platform focused on internships and new-graduate hiring. | free | Web + app |
| [牛客 Nowcoder](https://www.nowcoder.com/) | Chinese campus hub with written-test practice, interview reports and campus job postings. | free | Web + app |
| [猎聘 Liepin](https://www.liepin.com/) | Chinese mid-to-senior recruitment platform; most useful after a few years of experience. | free | Web + app |
| [应届生求职网](https://www.yingjiesheng.com/) | Long-running Chinese graduate recruitment board: campus talks, fairs and management-trainee programs. | free | Web |

## 4. Interview prep and simulation

| Name | What it does | Free tier | Form |
| --- | --- | --- | --- |
| [面试鸭 Mianshiya](https://www.mianshiya.com/) | Chinese tech interview question bank with detailed answers and AI-assisted practice; free and paid sets. | limited | Web |
| [Aced](https://www.aced.io/) | Mock interviews with peers or AI plus company-specific courses; formerly Exponent and home of Pramp. | limited | Web |
| [interviewing.io](https://interviewing.io/) | Anonymous mock interviews with experienced engineers and an AI interviewer; mock sessions are paid. | paid | Web |
| [Big Interview](https://www.biginterview.com/) | Structured interview training and practice questions; many universities provide free access. | limited | Web |
| [Huru](https://huru.ai/) | Free AI mock-interview app covering 240+ roles with instant feedback on your answers. | free | Web + mobile |
| [看准网 Kanzhun](https://www.kanzhun.com/) | Chinese company-review site with interview reports and salary posts — read it before you apply. | free | Web + app |

## 5. Job search automation and tracking

| Name | What it does | Free tier | Form |
| --- | --- | --- | --- |
| [Teal](https://www.tealhq.com/) | Job tracker with a browser extension, AI resume tailoring per JD and a free plan. | limited | Web + extension |
| [Huntr](https://huntr.co/) | Kanban-style application tracker with AI resume and cover-letter tailoring plus one-click autofill. | limited | Web + extension |
| [Simplify](https://simplify.jobs/) | AI job-search agent: matches roles, autofills applications and submits only ones you approve. | free | Web + extension |
| [Careerflow](https://www.careerflow.ai/) | Career copilot bundling ATS resume tools, LinkedIn optimisation, application tracking and AI mock interviews. | limited | Web |
| [LoopCV](https://www.loopcv.pro/) ⚠️ | Auto-applies to matching jobs on major boards; bulk automation can breach platform terms — monitor your account. | limited | Web |
| [AIHawk](https://github.com/feder-cr/Jobs_Applier_AI_Agent) `OSS` ⚠️ | Open-source auto-apply bot for LinkedIn and other boards; high risk of platform action against your account. | free | OSS / local |
| [JobSpy](https://github.com/speedyapply/JobSpy) `OSS` ⚠️ | Python scraper for LinkedIn, Indeed, Glassdoor and more; useful for your own job data, but respect site terms. | free | OSS / CLI |

## 6. Skills, portfolio and learning

| Name | What it does | Free tier | Form |
| --- | --- | --- | --- |
| [freeCodeCamp](https://www.freecodecamp.org/) | Free coding curriculum and certifications; a practical way to build portfolio projects while job hunting. | free | Web |
| [roadmap.sh](https://roadmap.sh/) | Community roadmaps that show which skills a target role really requires, in study order. | free | Web |
| [Kaggle](https://www.kaggle.com/) | Competitions and public notebooks that double as data/AI portfolio evidence. | free | Web |
| [DeepLearning.AI](https://www.deeplearning.ai/) | AI and machine-learning courses from Andrew Ng's team, spanning free short courses and paid specialisations. | limited | Web |
| [Google Career Certificates](https://grow.google/certificates/) | Job-ready certificate programs with AI content, delivered through Coursera on a subscription. | limited | Web |
| [Microsoft Learn](https://learn.microsoft.com/en-us/training/) | Free structured training paths for cloud, data and AI roles. | free | Web |
| [Peerlist](https://peerlist.io/) | Professional network built around proof of work: projects, portfolio and open-to-work signals. | free | Web |
| [Exercism](https://exercism.org/) | Free coding exercises with human mentor feedback, useful when switching stacks. | free | Web |

## How links were checked

- **Method:** every listed URL was requested with `curl -sS -L --max-time 25` on **2026-12-12** (Asia/Shanghai); GitHub projects were additionally confirmed through the GitHub API. Results are recorded row by row in [link-check.tsv](link-check.tsv).
- **What we removed:** entries whose official site would not load, had moved to a different product, or was retired. Google Interview Warmup, for example, now redirects to a generic interview-tips article instead of the practice tool, so it is not listed. Sites behind aggressive anti-bot checks that we could not read (several US job boards) were also left out rather than included on reputation.
- **Limits:** HTTP 200 proves a page still loads, not that every feature works, that a free tier still exists, or that a price is current. Treat `Free tier` as a coarse label and confirm on the official pricing page before paying.
- **Independence:** no paid placement, no affiliate or referral links, no paid "referral" middlemen and no "guaranteed offer" services. A listing is not an endorsement.

- **This page re-checks itself.** The [`link-check`](.github/workflows/link-check.yml) GitHub Action re-requests every link here every Monday and on README changes; a red run means a link died and is queued for repair.

## Pitfalls

1. **AI resumes all converge.** The same templates and the same "results-driven professional" phrasing make you invisible. Use AI to restructure and tighten; keep your own metrics, tools and project names in the text.
2. **Stretched experience gets caught.** Background checks, reference calls and referenceable project details are routine. An offer can be revoked for misrepresentation; write the version you can defend in an interview.
3. **Don't paste company data into resume tools.** Internal dashboards, client names and unreleased numbers do not belong in a third-party AI tool. Read the privacy and data-retention terms before uploading a resume with your phone, ID or address on it.
4. **Mass auto-apply backfires.** LoopCV, AIHawk and their peers can trigger platform risk controls, get accounts restricted, and bury your profile in low-fit applications. Keep volume modest, keep applications tailored, and read the terms before connecting an account.
5. **Protect the account, ignore "guaranteed offer" sellers.** No legitimate service needs your recruiting-site password or SMS code. Anyone selling paid internal referrals, "pass guarantees" or bought stars is selling risk, not access.

## Prompts

Ten copy-paste prompts that cover the full loop — resume rewrite, JD teardown, STAR story bank, technical and HR mock interviews, salary negotiation, English interviews, application tracking and post-interview review:

**[docs/prompts.md](docs/prompts.md)**

They are written to work with any general-purpose chat model. Every prompt includes a no-fabrication rule; keep it.

## More from Serennity007

- [awesome-ai-slides](https://github.com/Serennity007/awesome-ai-slides) — AI tools for building and polishing slide decks.
- [awesome-ai-excel](https://github.com/Serennity007/awesome-ai-excel) — AI assistants for spreadsheets, formulas and data cleanup.
- [awesome-ai-browser-automation](https://github.com/Serennity007/awesome-ai-browser-automation) — browser agents and automation tooling.
- [awesome-agent-interview](https://github.com/Serennity007/awesome-agent-interview) — Agent 八股文 question bank; the technical-interview companion to this list. This repo deliberately does not repeat its question sets.
- [awesome-video-creation](https://github.com/Serennity007/awesome-video-creation) — AI video generation and editing tools.
- [awesome-mcp-servers](https://github.com/Serennity007/awesome-mcp-servers) — Model Context Protocol servers and integrations.

## Contributing

Found a tool that belongs here — or a link that rotted? Read [CONTRIBUTING.md](CONTRIBUTING.md) and open a PR. Requirements are simple: the link must load, the description must be factual, and paid placement is not accepted.

## License

[MIT](LICENSE) © 2026 Serennity007

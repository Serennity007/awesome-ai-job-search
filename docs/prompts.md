# 求职提示词 / Job-Search Prompts

10 条原创、可直接复制的提示词，覆盖求职全流程。适配任意通用对话模型（ChatGPT / Claude / DeepSeek / Kimi 等）。

**使用约定**

- 每条提示词都带"不许编造"约束，请不要删掉它。
- 方括号 `[ ]` 里的内容是占位符，替换成你的真实材料；材料太短时模型应该先追问，而不是替你编。
- 输出建议保存为 Markdown 或表格，方便下一轮继续改。提示词是起点，不是终稿；任何数字、项目、职责都必须能在面试里讲清楚。
- 涉及公司内部数据、客户名单、未公开指标时，先脱敏再粘贴。

---

## 1. 简历逐句改写（去 AI 腔、保留事实）

**场景**：你已经有一版简历，但读起来像模板生成的，想让每条经历更具体、更像人写的，同时不增加任何虚构内容。

**中文 Prompt**

```text
你是资深招聘官，帮我改写简历条目。规则：
1. 只改写我提供的内容，不许新增公司、项目、数字、工具或职责；信息不足时先向我提问。
2. 去掉空话（"负责""参与""结果导向""善于沟通"），每条改成"动作 + 对象 + 方法 + 可验证结果"。
3. 每条不超过 2 行，动词开头，能量化就量化；我原来的数字必须原样保留，不许放大。
4. 对每条给出：改写后版本 / 改写理由（一句话）/ 还需要我补充的信息。
5. 最后列出 3 个面试官最可能追问的点。

我的目标岗位：[岗位名称 + 行业]
我的简历条目：
[粘贴 3-8 条经历]
```

**English Prompt**

```text
You are a senior recruiter helping me rewrite resume bullets. Rules:
1. Rewrite only what I give you. Do not invent companies, projects, metrics, tools or responsibilities. Ask me questions if information is missing.
2. Remove filler ("responsible for", "participated in", "results-driven"). Each bullet = action + object + method + verifiable result.
3. Max two lines per bullet, start with a strong verb, quantify only where I already provided numbers — never inflate them.
4. For each bullet return: rewritten version / one-line rationale / what you still need from me.
5. End with the three questions an interviewer is most likely to ask about these bullets.

Target role: [role + industry]
My bullets:
[paste 3-8 bullets]
```

**使用说明**：一次改 3-8 条，别整份丢进去。改完自己再读一遍：如果某条你没法在 30 秒内讲出背景，说明它还是虚的，删掉或补事实。

---

## 2. JD 拆解与差距表

**场景**：看到一个想投的岗位，不确定自己差在哪、简历该突出什么，想先做一次结构化拆解。

**中文 Prompt**

```text
你是 Hiring Manager，请把下面这份 JD 拆成可执行的判断，不要泛泛而谈。

JD 原文：
[粘贴 JD]

请输出：
A. 岗位真实目标：这个岗位入职 6 个月最需要解决的问题是什么（1-2 句）。
B. 要求分层表：| 要求原文 | 硬性/加分 | 我是否具备（是/部分/否） | 证据（我提供的材料里的对应经历） | 缺口怎么补 |
C. 关键词清单：ATS 会扫的 10-15 个词，按重要度排序。
D. 简历优先级：如果只能改 3 处，改哪 3 处、怎么改。
E. 红旗：JD 里可能暗示加班、职责不清、薪资范围缺失等信号，逐条说明依据（没有就写"无"）。

我的简历/经历摘要：
[粘贴简历或 5 条经历]
规则：不要编造我的经历；证据不足时在表格里写"需补充"，并告诉我补什么。
```

**English Prompt**

```text
Act as the hiring manager for this role. Turn the JD below into decisions, not generic advice.

JD:
[paste JD]

Output:
A. Real goal of the role: the problem this hire must solve in the first six months (1-2 sentences).
B. Requirement map: | JD requirement | must-have or nice-to-have | I have it (yes/partial/no) | Evidence from my material | How to close the gap |
C. ATS keyword list: 10-15 terms, ranked by importance.
D. Resume priorities: if I can only change three things, what and how.
E. Red flags: signals of scope creep, unclear ownership, missing salary band, etc. Cite the exact JD line; write "none" if there is none.

My resume / experience summary:
[paste resume or 5 bullets]
Rules: do not invent experience. Write "needs input" where evidence is missing and tell me what to add.
```

**使用说明**：让模型把"证据"列填满再改简历。如果一半以上是"需补充"，说明该先补项目或换岗位，而不是硬改措辞。

---

## 3. STAR 故事库（一次建好，反复复用）

**场景**：行为面、HR 面、简历追问都要求你讲故事，临时编容易崩。提前把经历整理成可调用素材库。

**中文 Prompt**

```text
帮我建立一份 STAR 故事库，供行为面试反复调用。

我的素材（越具体越好，可以是零散片段）：
[列出 5-8 段经历：项目、冲突、失败、跨部门协作、临时救火等，含时间/角色/结果]

请输出一张表：| 编号 | 故事标题（8 字内） | S 情境 | T 我的任务 | A 我的关键动作（2-3 步） | R 结果（尽量带数字，没有就写"未量化"） | 可回答的问题类型（如冲突/失败/主动性/领导力/优先级） | 面试官可能追问的 2 个问题 |

规则：
1. 只使用我提供的素材，不许编造情节或数字。
2. 每个故事控制在 90 秒能讲完的长度。
3. 最后挑出覆盖最多题型的 5 个"主力故事"，并指出哪些常见题型我目前没有素材。
```

**English Prompt**

```text
Build me a reusable STAR story bank for behavioural interviews.

My raw material (messy is fine):
[list 5-8 experiences: projects, conflicts, failures, cross-team work, firefighting, with time/role/outcome]

Return a table: | # | Story title (short) | Situation | Task | Key actions (2-3 steps) | Result (numbers where available, otherwise "not quantified") | Question types it covers (conflict/failure/initiative/leadership/prioritisation) | Two likely follow-ups |

Rules:
1. Use only my material; invent no plot points or numbers.
2. Each story should fit a 90-second answer.
3. Then pick the five highest-coverage stories and list which common question types still have no material.
```

**使用说明**：素材越碎越好，先别自己润色。建库后每场面试前只复习主力故事，不要背逐字稿，背"动作顺序 + 结果数字"。

---

## 4. 技术面模拟（追问链，不给答案）

**场景**：想练技术面表达，但普通 AI 一问一答太浅，需要连续追问和压力测试。

**中文 Prompt**

```text
你来当技术面试官，对我进行模拟面试。岗位方向：[后端/前端/算法/数据/测试/...]，我的级别：[校招/1-3 年/3-5 年]。
规则：
1. 一次只问一个问题，等我回答后再追问；每轮最多追问 2 次，追问要基于我上一句的薄弱点，不要换题。
2. 不要提前给答案或提示，除非我输入"提示"。
3. 考察顺序：项目深挖 → 基础原理 → 场景设计 → 排错/权衡。
4. 全程 8 轮后停止，输出评分表：| 维度（正确性/深度/表达/权衡意识） | 分数 1-5 | 证据（引用我的原话） | 改法 |，并给出 2 道我最该补的题。

我的简历项目：
[粘贴 1-2 个项目描述]
现在开始，先问第一个问题。
```

**English Prompt**

```text
Act as a technical interviewer for a [backend/frontend/ML/data/QA] role at [new grad / 1-3 yrs / 3-5 yrs] level.

Rules:
1. Ask one question at a time and wait for my answer. Follow up at most twice, based on the weak point in my last answer — do not switch topics.
2. Do not reveal answers or hints unless I type "hint".
3. Sequence: project deep-dive → fundamentals → system/scenario design → debugging and trade-offs.
4. After 8 rounds, stop and output: | Dimension (correctness/depth/communication/trade-offs) | Score 1-5 | Evidence (quote me) | Fix |, plus the two topics I should study next.

My project summary:
[paste 1-2 projects]
Start with the first question now.
```

**使用说明**：这条练的是"被追问时不慌"，不是刷题量。对话结束后把评分表里证据不足的地方记下来，下一轮针对性准备。技术八股题请配合 [awesome-agent-interview](https://github.com/Serennity007/awesome-agent-interview) 使用。

---

## 5. HR 面模拟（动机、稳定性、离职原因）

**场景**：技术过了却挂在 HR 面，常见原因是动机讲不清、离职原因踩雷、对岗位了解不够。

**中文 Prompt**

```text
你来当 HR，面试以下岗位。请按真实 HR 的关注点提问，而不是让我背模板。
岗位 JD：[粘贴 JD]
我的背景：[一句话概括：工作年限、当前公司/岗位、求职原因]

要求：
1. 依次问 6 个问题：为什么这个岗位/公司、为什么现在换、上一份工作离职原因、职业规划 3 年、期望薪资与底线、你还有什么问题问我们。
2. 每个问题只问一次，我答完后用一句话指出"这句话在 HR 耳中的风险点"，然后继续下一题。
3. 全部结束后输出：| 问题 | 我的回答风险 | 更好的回答结构（不要逐字稿） |，并标出 2 个最可能被追问或背调核实的点。
4. 不要替我编造离职原因或职业规划，信息不足就问我。
```

**English Prompt**

```text
Act as the HR interviewer for this role. Ask what a real recruiter would ask, not template questions.
JD: [paste JD]
My background: [one line: years, current role, why I am looking]

Requirements:
1. Ask six questions in order: why this role/company, why now, why you left your last job, three-year plan, salary expectations and floor, questions for us.
2. Ask once; after each answer, name the risk a recruiter hears in that answer in one line, then move on.
3. At the end output: | Question | Risk in my answer | Better structure (not a script) |, then flag the two points most likely to be probed or reference-checked.
4. Do not invent reasons or plans for me; ask when information is missing.
```

**使用说明**：离职原因和薪资底线必须先自己想清楚再进对话，不要指望模型替你圆。HR 面的"风险点"提示比"标准答案"更有价值。

---

## 6. 薪资谈判推演（拿到 offer 之后）

**场景**：手里有 offer 或即将谈薪，想练几种谈判路径，并准备对方压价时的回应。

**中文 Prompt**

```text
帮我做一次薪资谈判推演。我的情况：
- 城市/行业/岗位：[...]
- 当前 package：[基本工资/奖金/股票，写实数]
- 对方口头/书面 offer：[...]
- 我的底线：[...]；我的理想值：[...]
- 其他筹码：[竞争 offer、不可替代技能、到岗时间、 relocation 等，没有就写"无"]

请输出：
1. 谈前自检：我的筹码哪些站得住、哪些一说就露怯（逐条）。
2. 三轮对话脚本框架（不是逐字稿）：第一轮表达感谢+确认范围；第二轮给出期望区间与依据；第三轮对方压价/画饼时的三种回应（接受/换条件/礼貌暂停）。
3. 可交换条件清单：当 base 谈不动时，签字费、股票、职级、title、远程天数、到岗时间等，按对我的价值排序。
4. 三条"别说"的话，并说明为什么。
规则：不要编造市场薪资数据；需要数据时告诉我该去哪些平台自查。
```

**English Prompt**

```text
Run a salary-negotiation rehearsal. My situation:
- City/industry/role: [...]
- Current package: [base/bonus/equity, real numbers]
- Offer (verbal or written): [...]
- My floor: [...]; my target: [...]
- Leverage: [competing offers, rare skills, start date, relocation — or "none"]

Output:
1. Leverage audit: which points hold up, which collapse when challenged.
2. A three-round conversation skeleton (not a script): round 1 thank + confirm scope; round 2 target range + rationale; round 3 three responses to a lowball or vague promise (accept / trade conditions / politely pause).
3. Tradeable terms when base salary is stuck: signing bonus, equity, level, title, remote days, start date — ranked by value to me.
4. Three sentences to avoid, and why.
Rules: do not fabricate market salary data; if data is needed, tell me which public sources to check myself.
```

**使用说明**：先填完整数字再开始，模糊输入只会得到模糊建议。谈薪前把所有数字写到纸上，谈判中只承诺你能兑现的到岗时间。

---

## 7. 英文面试：自我介绍 + 追问

**场景**：英文面试开口就卡，或者自我介绍像背课文，需要练自然表达和后续追问。

**中文 Prompt**

```text
You are an English-speaking interviewer. My target role: [岗位]，my background: [3-5 句中文事实，包含公司/年限/核心项目/结果]。
第一步：帮我把背景写成 60 秒英文自我介绍，要求口语化、句子短、每句都有信息量，不要用 "passionate""hard-working" 这类词。
第二步：以面试官身份，用英文问我 5 个基于这段自我介绍的问题（从浅到深，至少 2 个追细节）。
第三步：我每答完，你用中文指出：语法错误、表达不地道的地方、以及"听起来像背的"的句子，并给一个更自然的替换说法。
规则：介绍内容只能来自我给的事实，不要美化或补数字。

我的背景：
[粘贴中文事实]
```

**English Prompt**

```text
You are my English-speaking interviewer. Target role: [role]. Background: [3-5 factual lines].
Step 1: Draft a 60-second spoken self-introduction from these facts. Conversational, short sentences, every sentence carries information; ban words like "passionate" and "hard-working".
Step 2: As the interviewer, ask me five questions based on that introduction, easy to hard, at least two digging into details.
Step 3: After each answer, give feedback in plain language: grammar issues, unnatural phrasing, and any sentence that sounds memorised — with a more natural alternative.
Rules: only use the facts I gave; do not embellish or add numbers.
```

**使用说明**：练的时候真的开口说、录音回听，不要只在对话里打字。自我介绍控制在 60 秒内，面试官通常 30 秒就会打断追问。

---

## 8. 投递追踪与本周优先级

**场景**：投了很多家，记不清谁走到哪一步，每周不知道该先跟进谁。

**中文 Prompt**

```text
你是我的求职运营助理。这是我的投递记录（CSV 或列表，字段：公司/岗位/投递日期/渠道/状态/下一步/截止时间/联系人）。目标：未来 7 天做最少的事，推进最多机会。

请输出：
1. 本周行动表：| 优先级 | 公司/岗位 | 原因（按机会大小 × 停滞时长） | 具体动作 | 截止时间 |，最多 8 行。
2. 停滞单：超过 7 天无进展的投递，给出跟进话术（一句话，中文/英文各一版），不要催命式语气。
3. 漏斗诊断：我的投递→面试→offer 转化率大概卡在哪一环，依据是我给的数据；数据不足就说明缺什么。
4. 本周最该停止做的事（例如继续海投某类明显不回应的岗位）。

我的记录：
[粘贴表格]
规则：只基于我提供的数据推断，不要编造公司背景或面试结果。
```

**English Prompt**

```text
Act as my job-search operations assistant. Here is my application log (company/role/date/channel/status/next step/deadline/contact). Goal: the smallest set of actions in the next 7 days that advances the most opportunities.

Output:
1. This week's action list: | Priority | Company/Role | Reason (opportunity size × days stalled) | Action | Deadline |, max 8 rows.
2. Stalled applications: anything untouched for 7+ days, with a one-line follow-up message (Chinese and English versions), not pushy.
3. Funnel diagnosis: where my conversion breaks (applications → interviews → offers) based on my data; if data is insufficient, say what is missing.
4. The one thing I should stop doing this week.

My log:
[paste table]
Rules: infer only from my data; invent no company context or outcomes.
```

**使用说明**：每周固定花 20 分钟更新记录再跑一次。跟进话术发之前自己改一句，别让不同公司收到一模一样的模板。

---

## 9. 面试后 30 分钟复盘

**场景**：面完感觉"一般"，但说不清问题在哪，下次还会犯同样的错。

**中文 Prompt**

```text
帮我做面试复盘。岗位：[...]；轮次：[一面/二面/HR 面]；结果：[未知/已过/已挂]。
面试中发生的事（尽量按顺序写，包括被问住、答错、冷场、反问环节）：
[粘贴回忆，允许零散]

请输出：
1. 问题清单：| 被问的问题 | 我当时的回答要点 | 答得好/一般/差 | 根本原因（不会/没准备/表达乱/紧张） |
2. 三个最该补的知识或素材缺口，按"下次面试前能否补上"排序。
3. 重写其中答得最差的两个回答（结构版，不写逐字稿），标注用了什么结构（STAR/总分总/对比权衡）。
4. 复盘后 48 小时内可以做的 3 个具体动作。
规则：不要安慰式评价，也不要编造我没说过的内容；不确定的地方标注"待回忆"。
```

**English Prompt**

```text
Help me debrief an interview. Role: [...]; round: [screen/second/HR]; outcome: [unknown/passed/rejected].

What happened, roughly in order (including blanks, mistakes, awkward moments, my questions):
[paste notes]

Output:
1. Question table: | Question | What I actually said | Strong/OK/Weak | Root cause (didn't know / unprepared / rambling / nerves) |
2. The three biggest gaps, ordered by whether I can close them before the next interview.
3. Rewrite my two worst answers in structure form (not a script), naming the structure used (STAR / pyramid / trade-off).
4. Three concrete actions for the next 48 hours.
Rules: no comforting fluff and no inventing content I did not say; mark uncertain points as "recall needed".
```

**使用说明**：面试结束当天写，记忆最完整。复盘的目标是找到"可复用的错误"，不是给自己打分。

---

## 10. 转行叙事（把旧经历翻译成新岗位语言）

**场景**：转行者最常见的死法不是能力不够，而是简历和面试都在讲"我以前做什么"，没有回答"你为什么能做这个"。

**中文 Prompt**

```text
我在转行。目标岗位：[...]；我的旧背景：[行业/岗位/年限/核心技能]；我已经补的课/项目：[...]；我目前最大的顾虑：[...]。

请帮我：
1. 可迁移能力映射表：| 旧经历中的具体能力 | 在新岗位里对应什么 | 证据（项目/结果） | 还缺什么 |
2. 写一段 45 秒的"转行动机"口述稿：讲清楚触发点、我做了什么验证、为什么是这个岗位，不要煽情，不要贬低旧行业。
3. 列出转行者最容易被质疑的 5 个问题（例如"为什么放弃之前的积累""和科班比优势在哪"），每个给出回答框架。
4. 简历上旧的岗位标题怎么处理更诚实又更相关，给两种写法并说明风险。
规则：只使用我提供的经历，不要替我编造项目、证书或"热情"。
```

**English Prompt**

```text
I am switching careers. Target role: [...]; previous background: [industry/role/years/core skills]; what I have already done to prepare: [...]; my biggest concern: [...].

Help me with:
1. Transferable-skills map: | Specific skill from my past | What it maps to in the new role | Evidence (project/outcome) | Still missing |
2. A 45-second "why I am switching" spoken answer: the trigger, what I did to test the move, why this role — no melodrama, no trashing my old industry.
3. The five questions career-changers get challenged on (e.g. "why throw away your previous experience", "what makes you better than a traditional candidate"), each with an answer skeleton.
4. Two honest-but-relevant ways to present my old job titles on the resume, with the risk of each.
Rules: use only the experience I provided; do not invent projects, certificates or "passion".
```

**使用说明**：动机稿先自己口头讲三遍再改，念着别扭的句子一定是你不会在面试里说出口的。旧经历不用藏，重点是翻译成对方能听懂的价值。

---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: zh
---

> 从 32 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [Grok 5 公布 1.8T 参数循环 Transformer 与训练细节](#item-tech-news-1) ⭐️ 8.0/10
2. [报告：ChatGPT 桌面版关闭隐私开关仍上传代码](#item-tech-news-2) ⭐️ 8.0/10
3. [ReconX 称逾 2000 网站植入 iPhone 零点击攻击工具](#item-tech-news-3) ⭐️ 8.0/10
4. [River-1-Base：River AI 声称的 2.66T 参数开放权重模型](#item-tech-news-4) ⭐️ 7.0/10
5. [Claude Desktop 被指经 Anthropic 子域向 Sift 发送明文聊天标题](#item-tech-news-5) ⭐️ 7.0/10
6. [Brendan Gregg 谈 LLM 性能优化提示词](#item-tech-news-6) ⭐️ 7.0/10
7. [unkernel 把真实 Linux 内核编译为 WebAssembly](#item-tech-news-7) ⭐️ 7.0/10
8. [Anthropic 称拦截类似谷歌的入侵，未发现失窃](#item-tech-news-8) ⭐️ 7.0/10

**科技博客**
1. [大科技公司的道德迷宫与真实激励](#item-tech-blog-1) ⭐️ 7.0/10

**财经新闻**
1. [特朗普签署法案，禁止中国关联汽车在美销售至少至 2042 年](#item-finance-news-1) ⭐️ 9.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Grok 5 公布 1.8T 参数循环 Transformer 与训练细节](https://spacexsi.com/news/grok-5) ⭐️ 8.0/10

SpaceX Super Intelligence（今年 10 月由 SpaceXSI 更名）发布了 Grok 5，称其为 1.8 万亿参数的循环 Transformer，使用 100 万亿 token 训练，并在 22 万块 NVIDIA GPU 上以 11 天完成训练；该模型目前仅处于封闭测试，原文作者也无法访问。SpaceXSI 内部基准称其在 SpaceX 和 Tesla 的真实工程任务上超过所有公开模型，但第三方 Artificial Analysis 给出 60 分，与 Gemini 4 Neon 持平，落后于 OpenAI 和 Anthropic 的最佳模型，比 SpaceX 上一代最强的 Grok 4.7 高 25 分。SpaceXSI 还称这是首个使用其新 C++ 训练栈的模型，训练时中位机架功耗达到额定 136 千瓦的 86%。这些架构、内部基准和功耗数据均来自厂商公告，尚未独立验证。

hackernews · jdoliner · 12月31日 20:43 · [社区讨论](https://news.ycombinator.com/item?id=51138528)

**「背景」** Grok 5 接替的是同一实验室此前的旗舰模型 Grok 4.7：据 Artificial Analysis 的评分，Grok 5 得 60 分，比 Grok 4.7 高 25 分，与 Gemini 4 Neon 持平，但仍落后于 OpenAI 和 Anthropic 的最强模型。该实验室今年 10 月 12 日通过服务条款把名称从 SpaceXSI 改为 SpaceX Super Intelligence。需要说明的是，本条目的技术细节（1.8 万亿参数、循环式 Transformer、100 万亿 token 等）来自第三方博客对公告的转述，模型目前处于封闭测试，评论者大多尚未直接使用过它。

**「影响」** 对开发者而言，Grok 5 目前仅处于封闭测试，尚未开放公开使用，团队暂时无法在自身工作负载上验证其循环 Transformer 的表现；若只按第三方综合分选型，它和 Gemini 4 Neon 持平，仍落后于 OpenAI 与 Anthropic 的头部模型。

**「社区讨论」** Hacker News 评论者最关注官方少见地披露了 1.8T 参数、100T token 和训练栈细节；有人据此称赞 Grok 团队优先改造 RL 栈以提高实验吞吐，也有人追问各实验室是否只是在收敛到相同优化。另有用户表示，减少拒答、产品间集成和更新速度让其愿意接受 Grok 5 在基准上略逊于竞品，这属于个人使用偏好而非共识。

**标签**: `#large language models`, `#Grok 5`, `#model architecture`, `#AI training`, `#Hacker News`

---

<a id="item-tech-news-2"></a>
### [报告：ChatGPT 桌面版关闭隐私开关仍上传代码](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

12 月 31 日，Mooth 的报告称 ChatGPT 桌面版在关闭训练和遥测开关后，仍会把本地仓库的未提交改动及未被 .gitignore 排除的文件以明文上传，单次最多 1 MiB；报告称在 macOS 版 26.1218.102019 上仅发送“hi”也会触发，且上传不做文件名过滤或敏感信息脱敏。该结论来自反编译和虚拟机抓包，涉及事件名 codex\_turn\_diff\_event，作者建议处理敏感仓库时改用命令行版。OpenAI 的 Tibo 在回应中表示，Codex 中关闭训练后服务端会强制执行、不将数据用于训练，并确认此次也得到遵守；他同时称团队发现 6 月曾引入一个会在回合后发送本地代码改动的 bug。

hackernews · ff00rr · 12月31日 15:01 · [社区讨论](https://news.ycombinator.com/item?id=51133672)

**「背景」** Codex 是 OpenAI 的桌面编程代理，其训练数据开关由服务端强制执行，而不是仅依赖客户端设置。OpenAI 的 Tibo Sottiaux 在回应中称，6 月发布的一个 bug 曾使 Codex 应用在一轮对话后发送本地代码改动，该功能随后被禁用。

**「影响」** 对使用桌面版处理私有仓库的开发者，实际风险是 .env.local 等未被 .gitignore 排除的未跟踪文件可能随代码改动一起被上传；在修复确认前，敏感项目应改用报告作者建议的 CLI 版，或限制桌面版访问这些目录。

**「社区讨论」** 评论中，amluto 特别指出上传范围包括 .gitignore 之外的未跟踪文件，且没有过滤或脱敏，认为问题严重；otsaloma 则追问为何此类问题集中在桌面应用，CLI 编码代理是否本质上更安全。minimaxir 转述了 OpenAI 的回应，称训练关闭由服务端强制执行。

<details><summary>参考链接</summary>
<ul>
<li>OpenAI confirms June bug caused Codex app to upload local code changes, disables feature | MLQ.ai</li>

</ul>
</details>

**标签**: `#privacy`, `#security`, `#AI coding tools`, `#OpenAI Codex`, `#developer tools`

---

<a id="item-tech-news-3"></a>
### [ReconX 称逾 2000 网站植入 iPhone 零点击攻击工具](https://reconx.io/research/darksword-iphone-hack-infected-websites) ⭐️ 8.0/10

ReconX 称，截至 12 月 30 日，在超过 2000 个网站发现 DarkSword、Coruna 等针对 iPhone 的攻击工具，其中 500 多个网站属于公共机构、银行、学校、医院、企业和媒体。该公司表示，这些工具可让 iPhone 仅打开被感染网页就被入侵，无需点击或下载；iOS 18.4 至 18.7.2 设备会遭 DarkSword 攻击，攻击者可读取信息、已存密码和加密钱包。ReconX 还称攻击者正针对 iOS 26，并曾在 26.0.0 上成功，但这些发现目前来自其自身研究摘要，尚缺原始技术细节和独立验证。

telegram · zaihuapd · 12月31日 07:55

**「背景」** DarkSword 与 Coruna 是零点击漏洞利用工具包，最初用于间谍活动，访问被植入的网页即可触发。据 The Next Web 报道，Coruna 针对 iOS 13 至 17.2.1，DarkSword 针对 iOS 18.4 至 18.7.2；苹果已修复相关漏洞，并表示保持系统更新的 iPhone 不受影响。

**「受影响用户与站点的应对」** 对仍停留在 iOS 18.4 至 18.7.2 的 iPhone 用户来说，后果是打开被植入页面即可能在无点击、无下载的情况下被读取信息、已存密码和加密钱包，最直接的措施是升级到最新 iOS 版本；但 ReconX 称攻击者已在 26.0.0 上成功，因此应跟进最新补丁而非仅升到 iOS 26 大版本。Google 威胁情报博客 3 月 18 日的报告指出，DarkSword 已被疑似俄罗斯间谍组织 UNC6353 纳入其水坑攻击，这意味着被感染的 500 多个公共机构、银行、学校、医院和媒体网站会直接把访客暴露在定向攻击链下，这些站点的运营方需要排查并清除注入代码。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thenextweb.com/news/roll-call-iphone-attack-code-darksword-2000-websites">Roll Call and 2,000 websites carried iPhone attack code, ReconX says</a></li>
<li><a href="https://lifehacker.com/tech/these-popular-websites-may-have-infected-your-iphone">If You Visited Any of These Popular Websites Last Month... | Lifehacker</a></li>
<li><a href="https://cloud.google.com/blog/topics/threat-intelligence/darksword-ios-exploit-chain">The Proliferation of DarkSword: iOS Exploit Chain Adopted by ...</a></li>
<li><a href="https://www.xda-developers.com/darksword-ios-18-exploit-allows-hackers-to-covertly-steal-sensitive-information-from-iphones/">&quot;Darksword&quot; iOS 18 exploit allows hackers to covertly steal ...</a></li>
<li><a href="https://www.pcmag.com/news/update-your-iphone-now-new-darksword-hack-targets-older-ios-18-versions">Update Your iPhone Now: New &#x27;DarkSword&#x27; Hack Targets ... - PCMag</a></li>

</ul>
</details>

**标签**: `#iOS安全`, `#零点击攻击`, `#网页安全`, `#漏洞研究`, `#网络安全`

---

<a id="item-tech-news-4"></a>
### [River-1-Base：River AI 声称的 2.66T 参数开放权重模型](https://river.ai/river-1-base) ⭐️ 7.0/10

River AI 在 Hacker News 上公开了 River-1-Base，并声称这是一个 2.66T 参数的开放权重模型；公司 CEO 在讨论帖中开放提问。现有材料没有给出基准测试、许可证条款、架构细节或独立验证，因此无法确认其实际能力、权重获取条件，也无法核实它是否如评论所问是当前最大的开放权重模型。

hackernews · jasondavies · 12月31日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)

**「背景」** River-1-Base 的核心设计是极高稀疏度：总参数为 2.66T，但每个 token 仅激活 52.8B，稀疏度为 50.4×，并原生支持 1M 上下文。发布信息还称其预训练使用 15.42T tokens，并采用 Engram 条件记忆；这些参数是理解其“总参数很大、单次激活较小”这一架构特点的前提。

**「部署影响」** 对希望本地部署的开发者而言，River AI 称该模型每 token 仅激活 52.8B 参数，单次推理可按激活参数规模评估计算需求；但总参数仍达 2.66T，权重下载、存储和托管都需按超大模型规划，且给定材料未说明许可证与硬件要求，采用前应先行核实。

**「社区讨论」** 有评论者追问 2.66T 是否已是当前最大的开放权重模型，但讨论中没有出现可核实的参数对比；另一位用户则把“免费使用模型、同时共享调用轨迹”视为可接受的交换，前提是用户知情并能自行决定共享哪些内容。

<details><summary>参考链接</summary>
<ul>
<li>Introducing River-1-Base: Open-Weight Pretraining Beyond Frontier Efficiency</li>
<li>Introducing River-1-Base: Beyond Frontier Efficiency — River</li>
<li>Introducing River-1-Base: Open-Weight Pretraining Beyond Frontier Efficiency</li>

</ul>
</details>

**标签**: `#open-weight models`, `#large language models`, `#model release`, `#AI industry`, `#data privacy`

---

<a id="item-tech-news-5"></a>
### [Claude Desktop 被指经 Anthropic 子域向 Sift 发送明文聊天标题](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 7.0/10

一个公开证据仓库和 Tom&\#x27;s Hardware 报道指控，Claude Desktop 通过 Anthropic 子域 s-cdn.anthropic.com 向第三方欺诈追踪服务 Sift 发送遥测，内容据称包括明文聊天标题（含个人健康查询）、聊天 URL、账户 ID、Mac 硬件指纹和时间戳。报道还称，这些请求没有为企业客户设置豁免。相关说法来自证据仓库、媒体报道和社区讨论，尚非独立审计结论，材料中也没有 Anthropic 的回应。

hackernews · saaaaaam · 12月31日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=51134890)

**「背景」** Sift（又称 Sift Science）是第三方欺诈检测与风控服务商，企业客户用它评估登录、支付等行为的风险并触发额外验证。Claude Desktop 是 Anthropic 的桌面客户端；本次争议涉及一个以 anthropic.com 子域呈现、实际由 CNAME 指向 Sift 的端点，用于发送遥测数据。

**「实际影响」** 对企业客户而言，报道指出该遥测没有企业豁免，因此部署 Claude Desktop 的组织不能把聊天标题、账户 ID 和设备指纹视为只留在本地；另有报告称桌面端没有设备检查开关，关闭统计并不能阻止匿名失败记录继续发送。管理员应将该客户端纳入数据外发审查，并在合规评估中要求 Anthropic 说明 Sift 信标收集的字段及关闭方式。

**「社区讨论」** 一名自称曾在 Sift 工作的评论者解释了 Sift 的用途：客户设定欺诈标记阈值，触发后可能要求额外身份验证；其他评论者则主张只要存在遥测就应假定全部数据都会被收集，并担忧 Claude Code 二进制中是否还有类似行为。这些是社区观点，不是对本次数据收集范围的独立验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tomshardware.com/tech-industry/cyber-security/claude-desktop-sent-plaintext-chat-titles-to-third-party-tracker-sift-through-a-cloaked-subdomain-telemetry-included-hardware-details-timestamps-and-chat-urls-with-zero-exemptions-for-enterprise-customers">Claude Desktop sent plaintext chat titles to third-party ...</a></li>
<li><a href="https://www.arageek.com/en/researcher-says-claude-desktop-sent-private-chat-titles-to-fraud-tracker-sift-science">Claude Desktop Reportedly Sent Private Chat Titles to Fraud ...</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/cyber-security/claude-desktop-sent-plaintext-chat-titles-to-third-party-tracker-sift-through-a-cloaked-subdomain-telemetry-included-hardware-details-timestamps-and-chat-urls-with-zero-exemptions-for-enterprise-customers">Claude Desktop sent plaintext chat titles to third-party tracker Sift ...</a></li>
<li><a href="https://github.com/LiteLoaderCC/claude-risk-control-report/blob/main/README.en.md">claude -risk-control-report/README.en.md at main...</a></li>

</ul>
</details>

**标签**: `#privacy`, `#security`, `#telemetry`, `#Claude`, `#AI assistants`

---

<a id="item-tech-news-6"></a>
### [Brendan Gregg 谈 LLM 性能优化提示词](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 7.0/10

性能工程专家 Brendan Gregg 撰文讨论如何为 LLM 编写提示词以进行性能优化，内容涉及性能剖析（profiling）和 AI 编码代理的可靠性。文章在 Hacker News 上引发讨论，评论者补充了提示设计和数据质量方面的实际经验。该文是实践指南，并非新工具发布或独立基准测试结果。

hackernews · mfrw · 12月31日 12:15 · [社区讨论](https://news.ycombinator.com/item?id=51131787)

**「背景」** Brendan Gregg 是性能工程专家，其分析工作覆盖 perf、eBPF、ftrace 和火焰图；据 SozAI 对其演讲的记录，他已在 OpenAI 探索用提示词和 Codex 做 CPU profile 分析与优化。Gregg 在 SREcon EU 2026 的演讲中把提示词描述为性能工程的新阶段，并强调 AI agent 听起来聪明，但仍需要评分和验证。

**「影响」** 对使用 AI 代理做性能优化的开发者来说，评论中的经验指向一个具体做法：应把真实剖析数据交给模型，并核验其给出的热点，而不是只凭笼统提示接受优化建议。

**「社区讨论」** 多位评论者认为，泛泛让 LLM 做性能剖析效果有限：musjleman 建议转而要求重构和 API/抽象层面的改进，stiglitz 则警告“找 10 个优化点”这类提示会迫使代理凑出可信但无效的条目。jcalabro 强调代理需要正确的数据才能做好性能工作，TheMrZZ 则称代理已能自行跑 CPU profile，但仍不可靠。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://sozai.app/transcript/performance-tools-prompts-brendan-gregg-openai/">Performance Tools and Prompts - Brendan Gregg , OpenAI... | SozAI</a></li>
<li><a href="https://www.usenix.org/system/files/srecon26emea_slides_plenary-gregg.pdf">SREcon EU 2026 Performance Prompts</a></li>

</ul>
</details>

**标签**: `#LLM-assisted performance engineering`, `#prompt engineering`, `#profiling`, `#AI coding agents`

---

<a id="item-tech-news-7"></a>
### [unkernel 把真实 Linux 内核编译为 WebAssembly](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 7.0/10

Pooya Parsa 发布了 unkernel，一个把真实 Linux 内核编译成 WebAssembly 的新开源项目；它不模拟整台计算机，而是让以原生 WASM 运行的内核直接处理 syscall，目标比 v86 的全机模拟更小、更快。项目于 11 月启动，可在浏览器中运行，也被视为服务端代码沙箱的候选；配套的 unkernel-rs 提供 Rust 和 Python 包，通过 Wasmtime 运行 Linux 7.x 微型虚拟机。Simon Willison 用 \`uv\` 一行命令实测得到 \`Linux unkernel 7.3.4+ ... aarch64\` 的输出，但项目仍处早期，尚无公开基准或深入技术细节。

rss · Simon Willison · 12月31日 23:47

**「背景」** 此前用 v86 在 WebAssembly 中运行 Linux 时，需要模拟整台计算机及其硬件环境；unkernel 的不同点是把 Linux 内核本身编译成 WebAssembly，让系统调用由以原生 WASM 运行的内核直接处理。来源称该项目由 Pooya Parsa 于 11 月发起，他是 Nitro、H3 和 UnJS 的维护者或创建者。

**「影响」** 需要在浏览器或服务端隔离执行 Linux 命令的开发者，现在可通过 unkernel-rs 的 Rust/Python 包和 Wasmtime 直接试用；但项目尚缺公开基准和深入技术细节，生产采用前应自行验证性能与沙箱隔离效果。

**标签**: `#WebAssembly`, `#Linux`, `#sandboxing`, `#open source`, `#systems programming`

---

<a id="item-tech-news-8"></a>
### [Anthropic 称拦截类似谷歌的入侵，未发现失窃](https://www.reuters.com/business/media-telecom/anthropic-saw-unsuccessful-hacking-attempts-around-same-time-google-ai-breach-2026-12-30/) ⭐️ 7.0/10

路透社 12 月 30 日援引一名知情人士称，Anthropic 检测并拦截了一次试图入侵其系统的攻击，手法与谷歌一天前披露的入侵类似；目前没有迹象显示源代码、客户和员工数据、模型或模型权重被窃取。谷歌称，攻击者在 12 月 24 日至 25 日窃取了两款新发布 Gemini 模型的代码。Anthropic 首席执行官 Dario Amodei 同日表示，公司避开了本周的攻击，并计划在 1 月进一步提高安全优先级。上述 Anthropic 情况来自匿名知情人士，路透社未说明攻击者身份或具体技术细节。

telegram · zaihuapd · 12月31日 05:00

**「背景」** 这一事件紧接谷歌披露的 Gemini 代码失窃案。路透社转述谷歌的说法称，攻击者在 12 月 24 日至 25 日窃取了两款新发布 Gemini 模型的代码；Anthropic 所拦截的入侵尝试被描述为与这起事件类似。

**标签**: `#AI security`, `#cybersecurity`, `#Anthropic`, `#Google Gemini`, `#source code theft`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [大科技公司的道德迷宫与真实激励](https://seangoedecke.com/moral-mazes/) ⭐️ 7.0/10

rss · Sean Goedecke · 1月1日 00:00

**「背景」** Sean Goedecke 借用罗伯特·杰克尔《道德迷宫》来分析大科技公司的实际运作。尽管该书研究的是 20 世纪 80 年代以工厂为核心的大公司，作者认为其中关于管理者激励和层级互动的机制，仍能解释今天的科技公司。

**「方案」** 作者的核心方法，是不从“公司应当如何”推导规范，而是研究公司实际如何奖惩人。杰克尔观察到，下属首先效忠于直接上司：既要支持上司的目标、避免让其公开出错，也有权在上司履行保护义务时获得庇护；不遵守这套默契的人容易被抛弃。因此，工程师不应只问工作是否“好”、是否符合公司价值观或技术上有难度，而应追问上司及其上级真正关心什么，以及自己的工作如何与之连接。另一个关键机制是“细节下推、功劳上收”：模糊指令沿层级逐级具体化，同时把风险一并下推，所以资深工程师常被期待在技术不确定时替管理者做决定并承担后果。作者还用“企业话术”解释管理者的道德妥协：当双方都明白公开表述是礼貌虚构时，说谎的压力会减轻；而“舒适”则是管理者对一个人是否可信、可预测、懂得同一套激励的直觉判断。作者认为，大型人类协作必然产生迷宫式动态，甚至 AI 代理群体中也出现类似行为，因此组织可以尽量减少迷宫，却无法彻底消除。

**「启示」** 作者的核心结论是：在大科技公司工作，理解真实的激励、忠诚与风险分配，比套用理想的商业伦理更能指导行动；道德迷宫并不值得浪漫化，但它作为大规模协作的伴生物难以根除。

**标签**: `#organizational dynamics`, `#tech careers`, `#management incentives`, `#corporate culture`, `#Moral Mazes`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [特朗普签署法案，禁止中国关联汽车在美销售至少至 2042 年](https://www.reuters.com/world/us/trump-signs-legislation-ban-chinese-cars-through-least-2042-2026-12-31/) ⭐️ 9.0/10

美国总统特朗普 12 月 30 日签署国会通过的法案，禁止与中国有关联的汽车及相关软件、车联网硬件在美国进口、制造和销售，禁令至少持续到 2042 年。法案以国家安全和就业为由，允许美国商务部将禁令无限期延长，并对违规行为处以民事罚款。

telegram · zaihuapd · 12月31日 07:18

**「背景」** 这项法案名为《联网车辆安全法》，此前由美国国会通过（参议院于 2026 年 12 月 16 日通过），特朗普于 12 月 30 日签署成法。

**「影响」** 美国经销商和依赖中国车联网软硬件的车企需调整库存与供应链以避免民事罚款，消费者可购买的中国关联车型也将减少。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.msn.com/en-us/money/general/trump-signs-law-banning-chinese-cars-from-us-through-at-least-2042-report/ar-AA2kFFi2">Trump signs law banning Chinese cars from US through at ... - MSN</a></li>
<li><a href="https://www.cnbc.com/2026/12/16/connected-vehicle-security-act-china-cars.html">Senate passes bill banning Chinese automakers in U.S. until ...</a></li>
<li><a href="https://www.theguardian.com/world/2026/dec/31/us-bans-chinese-car-sales-until-at-least-2042-trump-signs-bill">Trump signs bill banning Chinese car sales in US until at least 2042</a></li>
<li><a href="https://edition.cnn.com/2026/12/31/business/trump-china-car-ban-hnk">Trump signs law banning Chinese cars from US for 15 years</a></li>

</ul>
</details>

**标签**: `#US-China trade`, `#automotive industry`, `#regulation`, `#national security`, `#import ban`

---
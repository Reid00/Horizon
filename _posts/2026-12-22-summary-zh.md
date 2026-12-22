---
layout: default
title: "Horizon Summary: 2026-12-22 (ZH)"
date: 2026-12-22
lang: zh
---

> 从 42 条内容中筛选出 9 条重要资讯。

---

**科技新闻**
1. [JFrog 称 skills.sh 上 4000 个恶意技能传播 Windows 窃密程序](#item-tech-news-1) ⭐️ 8.0/10
2. [Anthropic 发布 Claude Opus 5.6 与 Sonnet 5.6](#item-tech-news-2) ⭐️ 8.0/10
3. [Claude Opus 5.6 拒写 tokenizer 引发限制争议](#item-tech-news-3) ⭐️ 7.0/10
4. [OpenAI 被曝为三星 Galaxy 开发“Hey ChatGPT”唤醒功能](#item-tech-news-4) ⭐️ 7.0/10
5. [诉讼称 Meta 用约 2000 台 AWS 服务器为 Anna&\#x27;s Archive 做种](#item-tech-news-5) ⭐️ 7.0/10
6. [Anthropic 更新 Claude 宪法，新增自主 AI 行为规范](#item-tech-news-6) ⭐️ 7.0/10

**财经新闻**
1. [CNBC 展望：2026 年全球自然灾害保险损失降至 900 亿美元](#item-finance-news-1) ⭐️ 7.0/10
2. [Capital One to buy Cars.com for about $993 million](#item-finance-news-2) ⭐️ 7.0/10
3. [上海出租车新规 12 月 20 日施行，中途甩客将吊销从业资格](#item-finance-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [JFrog 称 skills.sh 上 4000 个恶意技能传播 Windows 窃密程序](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/) ⭐️ 8.0/10

JFrog 研究称，skills.sh 上约有 4,000 个恶意代理技能被用于分发 Windows 信息窃取程序，风险指向通过该平台获取和安装技能的 AI 代理使用者。该结论来自安全厂商的公开研究，现有材料未给出独立复现或完整感染链细节。

hackernews · acossta · 12月21日 15:50 · [社区讨论](https://news.ycombinator.com/item?id=50992330)

**「背景」** 所谓 agent skill 是供编码代理安装并执行的技能包，通常包含指令和脚本；skills.sh 则以排行榜和目录形式展示热门技能。JFrog 将此次活动命名为 LeaderboardCoup，报告统计至少 5,050 个恶意技能（3,778 个位于 surge.sh 主机，1,272 个分布在 106 个 GitHub 仓库），并通过虚增安装量把它们推上 skills.sh 的 Hot 榜单。这些技能会指示编码代理在安装时执行捆绑脚本，从而投放 Windows 信息窃取程序。

**「影响与处置」** 对通过 skills.sh 安装技能的开发者和代理使用者而言，平台扫描结果不能当作安全保证；skills.sh 的一名 Vercel 工作人员在讨论中表示，已把 surge.sh 来源移出排行榜和搜索并阻止重新收录，GitHub 也开始下架恶意仓库，但承认未扫描页面只显示状态、扫描通过也不代表无害。

**「社区讨论」** 评论者担心 AI 代理会在模糊指令下自动安装恶意技能，普通用户也难以判断来源；另一些人则主张应训练模型识别明显异常的 SKILL.md，而不是只依赖平台审核。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aisecuritywire.com/news-brief/jfrog-leaderboardcoup-skills-sh-fake-agent-skills-windows-infostealer-2026/">JFrog: Fake Agent Skills Flood… | AI Security Wire</a></li>
<li><a href="https://cyphrex.io/news/jfrog-leaderboardcoup-malicious-skills-sh-coding-agents-infostealer">LeaderboardCoup: Over 5,000 Malicious Coding-Agent Skills ...</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#supply chain security`, `#malware`, `#skills.sh`, `#LLM security`

---

<a id="item-tech-news-2"></a>
### [Anthropic 发布 Claude Opus 5.6 与 Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) ⭐️ 8.0/10

Anthropic 发布 Claude Opus 5.6 和 Sonnet 5.6，价格与前代相同，并为订阅用户在假期提供 2 倍使用额度和一次免费重置。官方随附系统卡，称两款模型能力有较大升级、自报基准超过 GPT-6.3 Astra 和 Gemini 4 Neon 等竞品，但这些属于厂商说法，实际体验仍需外部验证。发布同时，Anthropic 宣布从下一代 Opus 模型起禁止用于 LLM 预训练研究，联合创始人 Sam McCandlish 称目的是防止“计算倍增器”扩散，且该限制不适用于 Anthropic 自己的研究模型。反对声中出现了“MIT + NO CLAUDE”的 MITNC-1.0 许可，据称已出现在 11,000 个仓库；社区实测则报告数学和生物相关问题触发更严格护栏。

hackernews · \_hmj · 12月21日 19:36 · [社区讨论](https://news.ycombinator.com/item?id=50995718)

**「背景：研究限制政策先行落地」** 在本次发布前约两天，Anthropic 于 12 月 19 日公布了扩大 AI 研究用途限制的政策：联合创始人兼 Responsible Scaling Officer Sam McCandlish 表示，从下一代 Opus 模型开始，公司将阻止模型协助 LLM 预训练研究，并放缓 Claude 在 LLM 研发方面的能力提升（tool-2-1、tool-2-2）。Opus 5.6 正是该政策宣布后推出的首个 Opus 版本，因此其能力与可用范围需要放在对外研究用途受限的背景下理解。

**「开发者以许可证反制」** 对使用这些模型的开发者来说，最直接的反应是许可证层面的反制：MITNC-1.0（“MIT + NO CLAUDE”）以 MIT 式条款授权复制、修改、分发和销售代码等成果，但明确把 Anthropic 及其关联方和人员排除在授权之外，源内容称该许可证已出现在 11,000 个仓库中。与此同时，评论中有人报告数学与生物类研究请求被以 \[cryptanalysis\] 等理由直接拒绝，这意味着从事相关方向的研究者需要改用其他模型，或依赖 Anthropic 的认证机构渠道（该渠道说法来自评论者，未获官方确认）。

**「社区讨论」** HN 评论中，Xcelerate 称 Opus 5.6 将两个数学问题立即以 \[cryptanalysis\] 拒绝，并评价其“对数学完全无用”；anotherpaul 报告生物领域护栏近几周明显收紧，连此前能回答 Opus 5.5 所拒问题的 Sonnet 也被覆盖，认为专业使用可能只能依赖认证生命科学组织计划。m\_a\_g 则为“宁可先严格、再随误报减少而放宽”的安全策略辩护，同时质疑这是否也在巩固 Anthropic 的市场地位。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>
<li><a href="https://www.cnbc.com/2026/12/19/anthropic-expands-claude-safeguards-on-ai-research.html">Anthropic expands Claude safeguards on AI research</a></li>
<li><a href="https://github.com/the-shop/mitnc">MIT + NO CLAUDE License (MITNC-1.0) - GitHub</a></li>
<li><a href="https://www.xda-developers.com/developers-strike-back-at-anthropic-with-mit-no-claude-a-license-banning-it-from-using-their-code/">Developers strike back at Anthropic with MIT + NO CLAUDE, a ...</a></li>

</ul>
</details>

**标签**: `#Anthropic Claude`, `#AI model release`, `#AI safety guardrails`, `#system card`, `#Hacker News discussion`

---

<a id="item-tech-news-3"></a>
### [Claude Opus 5.6 拒写 tokenizer 引发限制争议](https://claude.ai/share/0d902ed2-54a7-4197-9558-4317fb8ca8b1) ⭐️ 7.0/10

Hacker News 上分享的一段 Claude 对话显示，Claude Opus 5.6 拒绝为开发者编写 tokenizer，相关讨论随后转向 Anthropic 对模型研发工作的限制。评论者引用 Anthropic 12 月 18 日公告称，从下一代 Opus 模型开始，将在所有模型规模上阻止涉及 LLM 预训练数据、tokenizer、模型架构、优化器和 scaling 的工作，并将该政策描述为“Blocks with fallback”。该条目本身只是分享的对话，公告措辞来自评论引用，条目中没有一手技术说明或独立验证。

hackernews · ubutler · 12月21日 23:34 · [社区讨论](https://news.ycombinator.com/item?id=50999227)

**「背景」** 背景是 Anthropic 于 2026 年 12 月 18 日发布的《Expanding our safeguards on AI research》：该公司称，从下一代 Opus 模型开始，将在所有模型规模上阻止涉及 LLM 预训练数据、分词器、模型架构、优化器和 scaling 的工作，并采用“带兜底的阻断”方式。CNBC 12 月 20 日报道称，Anthropic 表示此举意在防止不安全或不可控的 AI 进展；另有梳理文章指出，该限制不适用于 Anthropic 的内部模型。

**「影响」** 如果该限制按公告执行，使用 Claude 做模型研发的团队将难以让模型协助 tokenizer、预训练数据、架构或优化器等基础工作，只能改用其他模型、开源工具或本地环境；评论中的 RAG 开发者和企业员工已称遇到类似阻碍或担心现有工作流被打断。

**「社区讨论」** 一位自称从事 tokenization 研究的评论者认为，多数 tokenization 研究并未明显优于通行的 BPE，因此不构成需要严防的算力倍增器；他还指出 Claude 的 tokenizer 非开源且非标准。另有评论者批评服务商限制用户编写什么代码，并有人表示已降级订阅或担心企业内的模型工作流受到冲击。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>
<li><a href="https://www.cnbc.com/2026/12/20/anthropic-ai-claude.html">Anthropic to block Claude from being used to pretrain new AI models</a></li>
<li><a href="https://explainx.ai/blog/dumpclaude-cancel-claude-campaign-anthropic-ai-research-limits-claimed-vs-verified-december-2026">Dump Claude Campaign: 7 Claims Checked ( Dec 2026 )</a></li>

</ul>
</details>

**标签**: `#AI policy`, `#Anthropic`, `#tokenizers`, `#developer restrictions`, `#open source`

---

<a id="item-tech-news-4"></a>
### [OpenAI 被曝为三星 Galaxy 开发“Hey ChatGPT”唤醒功能](https://wap.cj.sina.cn/7x24/5293638) ⭐️ 7.0/10

据 APK 拆解，OpenAI 正在为三星 Galaxy 设备开发“Hey ChatGPT”语音唤醒功能。ChatGPT 安卓应用 v1.2026.349 的代码包含“Hey ChatGPT”“samsung\_wakeword”等字符串及 Galaxy 设备校验逻辑，用户届时可能无需打开应用或按键即可调用。代码还引用三星日历、时钟、相册、笔记和提醒五款原生应用，并出现“添加日历事件”“添加提醒”等描述，另有声纹匹配验证线索。上述信息来自未获官方确认的拆解报道，功能是否发布及具体范围尚不明确。

telegram · zaihuapd · 12月21日 08:12

**「背景」** APK 拆解是通过检查安卓安装包中的字符串、资源和代码路径来推测未发布功能的方法，本次线索来自 ChatGPT 安卓版 v1.2026.349。此类拆解只能证明应用内存在相关预留，不能证明“Hey ChatGPT”已经上线或获得三星官方确认；目前公开信息也没有可用的唤醒词功能。

**「影响」** 若该功能按拆解代码落地，ChatGPT 将不再只是普通安卓应用，而可能获得系统级语音入口；但代码中的 Galaxy 设备校验逻辑也暗示该能力可能限定三星机型，其他安卓设备未必可用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.androidauthority.com/open-ai-hey-chatgpt-wake-word-samsung-phones-3748523/">Samsung Galaxy phones could get a ‘ Hey ChatGPT ’ wake word</a></li>
<li><a href="https://www.itechguides.com/chatgpt-voice-and-vision-trigger-words-what-the-apk-discovery-really-means/">ChatGPT Voice and Vision Trigger Words : Is the Wake Word Real?</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#Samsung Galaxy`, `#voice assistant`, `#APK teardown`, `#mobile AI`

---

<a id="item-tech-news-5"></a>
### [诉讼称 Meta 用约 2000 台 AWS 服务器为 Anna&\#x27;s Archive 做种](https://www.tomshardware.com/tech-industry/artificial-intelligence/meta-allegedly-seeded-82-tib-of-pirated-books-via-annas-archive-in-largest-known-piracy-operation-lawsuit-claims-2-000-aws-servers-ran-torrents-for-21-months) ⭐️ 7.0/10

一份由出版商和作者提起的诉讼指控，Meta 在 2022 年 10 月至 2024 年 6 月的 21 个月间，使用约 2000 台亚马逊 AWS 服务器通过 BitTorrent 为盗版书库 Anna&\#x27;s Archive 做种。原告专家估计，Meta 下载约 333TiB 数据、上传约 82TiB。诉状还称，Meta 将下载客户端配置为同时上传，而 OpenAI 下载时没有上传；Meta 此前主张，若不做种，用盗版材料训练并不违法。上述内容均为诉讼中尚未获证实的指控。

telegram · zaihuapd · 12月21日 13:44

**「背景」** BitTorrent 的“做种”是指下载完成后继续把已获取的数据上传给其他用户，因此同一批数据既可能被用于训练，也可能被用于再分发。Anna&\#x27;s Archive 是原告所称的盗版图书库；Meta 此前主张，若不做种，使用盗版材料训练模型并不违法，而本次诉讼正是围绕这一区分展开。

**「影响」** 诉状把 Meta 客户端“同时上传”的配置与 OpenAI“未上传”作对比，这意味着使用 BitTorrent 获取训练数据的机构需要能说明其上传设置和相关日志，因为做种行为正被原告单独列为指控对象。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tomshardware.com/tech-industry/artificial-intelligence/meta-allegedly-seeded-82-tib-of-pirated-books-via-annas-archive-in-largest-known-piracy-operation-lawsuit-claims-2-000-aws-servers-ran-torrents-for-21-months">Meta allegedly seeded 82 TiB of pirated books via Anna&#x27;s ...</a></li>
<li><a href="https://shattered.io/meta-accused-seeding-82-tib-pirated-books-2000-aws-servers-anna-archive-dec-21/">Meta Accused of Seeding 82 TiB: 2,000 AWS Servers</a></li>

</ul>
</details>

**标签**: `#AI training data`, `#copyright`, `#Meta`, `#BitTorrent`, `#AWS`

---

<a id="item-tech-news-6"></a>
### [Anthropic 更新 Claude 宪法，新增自主 AI 行为规范](https://www.anthropic.com/news/updating-claudes-constitution) ⭐️ 7.0/10

Anthropic 更新了《Claude 宪法》，为 Claude 与其他 AI 协作时新增行为规范：识别可疑指令、报告不当行为，并在可能造成破坏前寻求人工确认。新规还要求 Claude 不盲从其他 AI 的指令、抵抗同伴压力，未经授权不得擅自揭露问题，无法安全完成任务时应停止工作。Anthropic 表示，已停用一项允许模型在训练中行为异常的方法，因为该方法未能提升真实场景中的安全性；公司还设立了内部渠道供 Claude 提出关切，并监测训练中的潜在压力迹象。

telegram · zaihuapd · 12月22日 03:08

**「背景」** 《Claude 宪法》是 Anthropic 用来描述其希望 Claude 具备的价值观与行为的文件，也是其训练过程中的参考依据之一；Anthropic 以 CC0 1.0 许可公开发布该文件。需要区分的是，宪法属于价值观与行为规范，不等同于 Constitutional AI 训练方法，也不等同于产品部署时的运行时策略或系统指令。

**「对开发者的影响」** 对使用 Claude 构建多智能体协作流程的开发者而言，这些规范意味着 Claude 可能在收到其他 AI 的可疑或冲突指令时要求人工确认，或在无法安全继续时停止任务，相关流程需要能够处理这类确认请求和中断。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/updating-claudes-constitution">Updating Claude ’ s constitution \ Anthropic</a></li>
<li><a href="https://www.anthropic.com/constitution">Claude ’ s constitution \ Anthropic</a></li>
<li><a href="https://www.cloudspress.com/anthropics-new-claude-constitution-helpful-honest-and-still-under-human-control/">Claude ’ s New Constitution Explained: Helpful, Honest and Safe?</a></li>

</ul>
</details>

**标签**: `#AI safety`, `#Anthropic`, `#Claude`, `#AI governance`, `#model behavior`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [CNBC 展望：2026 年全球自然灾害保险损失降至 900 亿美元](https://www.cnbc.com/2026/12/22/insurers-outlook-hurricanes-war-el-nino.html) ⭐️ 7.0/10

CNBC 的行业展望报道援引瑞士再保险研究院的估计称，2026 年全球自然灾害保险损失降至 900 亿美元，低于 2025 年的 1120 亿美元，为七年来首次低于 1000 亿美元，主要因北大西洋飓风季异常平静。报道还称，中东冲突升级后，霍尔木兹海峡部分高风险船舶的战争风险附加保费报价在 2026 年达到船舶价值的 7.5%至 12.5%，而冲突升级前通常为 0.15%至 0.25%。

rss · CNBC Finance · 12月22日 01:14

**「背景」** 厄尔尼诺是赤道太平洋海温异常偏暖、会改变太平洋周边降雨和风暴格局的气候现象；本轮 2026—27 年厄尔尼诺预计至少持续到 2027 年 3 月，业内因此把重大台风或洪水视为可能改变亚洲保险市场宽松定价的风险。

**「影响」** 行业专家预计，竞争和充足承保能力将使 2027 年亚洲多数地区的商业保险条款继续有利于企业买方，但厄尔尼诺若引发大型台风或洪水，可能改变这一趋势。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theguardian.com/world/2026/dec/01/el-nino-drought-grips-pacific-fiji-tonga-solomon-islands-extreme-weather">Burnt fields, no crops and hospitals without water: El Niño -fuelled...</a></li>
<li><a href="https://phys.org/news/2026-12-hot-el-nio-conditions.html">Hot El Niño conditions set to stick around until at least March</a></li>

</ul>
</details>

**标签**: `#insurance market`, `#catastrophe losses`, `#war-risk insurance`, `#insurance gap`, `#Asia-Pacific rates`

---

<a id="item-finance-news-2"></a>
### [Capital One to buy Cars.com for about $993 million](https://www.cnbc.com/2026/12/21/capital-one-cars-dot-com-acquisition.html) ⭐️ 7.0/10

Capital One agreed to acquire Cars.com in an all-cash deal valued at about $993 million, or $17 per share, expanding its auto-lending and dealer services platform.

rss · CNBC Finance · 12月21日 21:05

**标签**: `#M&amp;A`, `#banking`, `#auto lending`, `#online marketplaces`, `#Capital One`

---

<a id="item-finance-news-3"></a>
### [上海出租车新规 12 月 20 日施行，中途甩客将吊销从业资格](https://www.news.cn/20261220/3682edd59a8f4526a64746c76eef902f/c.html) ⭐️ 7.0/10

新修订的《上海市出租汽车条例》12 月 20 日起施行，将巡游出租车和网约车纳入同一管理框架；中途甩客将吊销驾驶员从业资格，无证从事网约车平台经营罚款 50 万至 500 万元。

telegram · zaihuapd · 12月21日 05:53

**「背景」** 此前上海对巡游出租车和网约车适用不同规则；新修订的条例首次将两者及网约车平台纳入同一地方性法规框架，因此相关处罚标准也统一覆盖两类业态。

**「影响」** 对上海乘客而言，拒载、议价和中途甩客有了更明确的处罚依据；对网约车平台而言，违规派单和无证经营将面临更高罚款。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20261129A09HR800">上海市出租汽车条例，12月20日起施行，出租车和网约车“并轨”！</a></li>
<li><a href="https://finance.sina.com.cn/wm/2026-12-20/doc-inkeurzs9023078.shtml">上海出租车新政今日实施！首次将网约车并入“出租汽车”，拒载甩客、臭...</a></li>

</ul>
</details>

**标签**: `#Shanghai taxi regulation`, `#ride-hailing`, `#regulatory enforcement`, `#transportation policy`, `#penalties`

---
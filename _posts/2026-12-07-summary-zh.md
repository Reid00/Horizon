---
layout: default
title: "Horizon Summary: 2026-12-07 (ZH)"
date: 2026-12-07
lang: zh
---

> 从 31 条内容中筛选出 6 条重要资讯。

---

**科技新闻**
1. [腾讯称开源 Hy4 组合解出 65/140 道开放数学题](#item-tech-news-1) ⭐️ 8.0/10
2. [NSA 拟限制 AI 密码学研究，谷歌 OpenAI Anthropic 暂停相关项目](#item-tech-news-2) ⭐️ 8.0/10
3. [公安部网安局：超六成备案大模型训练数据存问题](#item-tech-news-3) ⭐️ 7.0/10
4. [DeepMind 开源 Formal Papers：近 2.8 万篇 Lean 4 形式化论文](#item-tech-news-4) ⭐️ 7.0/10
5. [古尔曼称苹果内部讨论 AI 智能体应用商店](#item-tech-news-5) ⭐️ 7.0/10

**财经新闻**
1. [奔驰与劳方达成初步协议：保留德国全部工厂，员工每周无偿多工作 2.5 小时](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [腾讯称开源 Hy4 组合解出 65/140 道开放数学题](https://hy.tencent.ai/research/hymath?langVersion=en) ⭐️ 8.0/10

腾讯研究页面称，开源 Hy4 模型与 HyProver 多智能体定理证明系统在 140 道基准开放数学题中解决了 65 道，其中 52 道由 Hy4 单独完成，13 道在接入 HyProver 后完成。该页面还把 Hy4 描述为数学研究的可靠助手，并强调其在 Lean 形式化与定理证明上的表现。上述数字和“可靠”结论均为腾讯自报，尚待独立复现和统计口径核验。

hackernews · iamjs · 12月6日 16:04 · [社区讨论](https://news.ycombinator.com/item?id=50784883)

**「背景：Lean 与可验证定理证明」** Lean 是交互式定理证明器：模型需要把数学命题写成形式化语句，并生成可由 Lean 编译器逐步检查的证明脚本。因此，这类“解题”评测的核心不只是自然语言推理，还包括形式化验证以及搜索和试错流程；这也是比较不同模型定理证明能力时常用的基准方式。

**「影响」** 对打算用开源模型做 Lean 形式化的团队，采用前应把 Hy4 单独能力与 HyProver 多智能体流程分开评估：13 道题依赖组合系统，不能直接归因于模型本身；同时需复现 65/140 的统计口径和 Lean 评测结果。

**「社区讨论」** 评论者 albert\_e 澄清 65 道是总数：52 道由 Hy4 单独解出，13 道需配合 HyProver；coffinbirth 则认为关键在 Lean 的试错反馈循环和可投入的 token/时间，而非模型本身。buildbot 报告在 AutoFormBench 同一 74 题子集上 Hy4-Flash 得 32%，低于 Astra 6.2 的 74%，并提醒核对本地部署；lsb 则指出 Hy4 为 800B 总参数、50B 激活，Artificial Analysis 智能指数为 35，却仍取得这些结果。

**标签**: `#AI for mathematics`, `#theorem proving`, `#Lean`, `#open-source LLMs`, `#benchmark evaluation`

---

<a id="item-tech-news-2"></a>
### [NSA 拟限制 AI 密码学研究，谷歌 OpenAI Anthropic 暂停相关项目](https://www.reuters.com/world/us-nsa-weighing-restrictions-ai-powered-cryptography-work-2026-12-06/) ⭐️ 8.0/10

路透社援引两名知情人士报道，美国国家安全局（NSA）正在考虑限制 AI 公司的密码学研究，方案包括要求研究人员持有安全许可，并让 NSA 优先查看 AI 在破解密码方面的重大发现。谷歌、OpenAI 和 Anthropic 已应 NSA 要求暂停这类研究。报道指出，若安全许可要求实施，将是美国自 1990 年代以来最严格的密码技术限制。OpenAI 和 Anthropic 周六表示，放缓正当研究无法阻止对手取得类似发现。

telegram · zaihuapd · 12月7日 01:24

**「背景」** 据 Axios 报道，Anthropic、OpenAI 以及程度较轻的谷歌曾向 NSA 表示，它们在可能帮助破解加密的数学问题上进展快于预期，随后特朗普政府要求它们暂停相关工作（tool-2-2）。《金融时报》也报道称，NSA 是在 OpenAI 和 Anthropic 作出披露后提出暂停要求的，并称这印证了《纽约时报》此前的报道（tool-2-3）。这为当前限制方案提供了直接前情：相关讨论源于实验室主动披露的 AI 密码分析进展，而非先有正式立法或公开规则。

**「影响」** 对这三家实验室的密码学研究团队而言，暂停已使相关工作中断；若安全许可和优先审阅要求最终实施，研究人员参与此类工作将取决于审查资格，成果也可能先由 NSA 查看。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.zerohedge.com/markets/its-about-keeping-it-you-massie-warns-ai-will-expose-nsas-secret-encryption-backdoors-labs">Amid Encryption Panic, Trump&#x27;s NSA Mulls Lockdown For AI Labs...</a></li>
<li><a href="https://www.ft.com/content/319cf763-44ce-4597-bfd6-518d73038f39?syn-25a6b1a6=1">OpenAI and Anthropic disclosures triggered US encryption warning</a></li>

</ul>
</details>

**标签**: `#AI policy`, `#cryptography`, `#national security`, `#AI research`, `#technology regulation`

---

<a id="item-tech-news-3"></a>
### [公安部网安局：超六成备案大模型训练数据存问题](https://mp.weixin.qq.com/s/fdZUBgsiKn0VWarOst-XnA) ⭐️ 7.0/10

公安部网安局表示，2026 年组织各地公安网安部门对已备案登记的人工智能大模型和服务开展监督检查，发现超六成企业在训练数据来源、标注、使用等环节存在问题。检查还发现 200 余款人工智能服务未落实网络安全等级保护制度。该局强调，底层大模型完成备案不意味着调用方获得合规豁免，应用层面向公众提供服务时须独立完成登记与安全评估。

telegram · zaihuapd · 12月6日 08:43

**「背景：备案与等级保护」** 在中国，面向公众提供生成式人工智能服务需要完成备案登记，并落实网络安全等级保护等基础安全义务。此次通报强调的关键区分是：底层大模型完成备案，并不等于调用方获得合规豁免；应用层在面向公众提供服务时，仍须独立完成登记与安全评估。

**「影响」** 对在中国提供大模型服务的团队而言，面向公众的应用层服务需独立完成登记与安全评估，不能依赖底层模型的备案状态；训练数据来源、标注和使用环节是此次检查发现的主要问题，等保制度落实也是检查关注点。此次检查还发现 200 余款服务未落实网络安全等级保护制度。

**标签**: `#AI regulation`, `#China`, `#LLM compliance`, `#training data`, `#AI services`

---

<a id="item-tech-news-4"></a>
### [DeepMind 开源 Formal Papers：近 2.8 万篇 Lean 4 形式化论文](https://github.com/google-deepmind/formal-papers) ⭐️ 7.0/10

据 Telegram 频道转述，Google DeepMind 已在 GitHub 开源 Formal Papers，包含 43 个仓库，初始版本收录近 2.8 万篇数学与计算机科学论文的 Lean 4 形式化代码；这些形式化由 AI 自主生成，并通过 Lean 4 内核检查。项目将 1,109 篇论文标注为“关键结论被证伪”，DeepMind 预计其中存在错误，定理表述也可能偏离原论文。该消息来自聚合频道，未提供独立验证或更细的技术说明，因此语料规模与标注质量仍需以项目仓库为准。

telegram · zaihuapd · 12月7日 00:19

**「背景」** Lean 4 是开源编程语言兼证明助手，可把数学定义和证明写成机器可检查的形式，并由内核验证。Formal Papers 的仓库说明称，该集合建立在 PaperLib 之上；PaperLib 是由可复用的定义、结构和定理组成的共享库。

**「复用前需核对定理陈述」** 对该语料库的研究者和开发者来说，直接复用这些形式化版本存在把“证明通过 Lean 4 内核”误当成“结论忠实于原论文”的风险：1,109 篇被标注为“关键结论被证伪”，且 DeepMind 预计其中存在错误、定理陈述可能偏离原文。复用前应逐条对照原论文核验形式化陈述，尤其要单独审查这批标记论文，而不能仅凭内核检查通过就引用其结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/google-deepmind/formal-papers">GitHub - google - deepmind / formal - papers : Open collection of...</a></li>
<li><a href="https://lean-lang.org/">Lean Programming Language</a></li>
<li><a href="https://arxiv.org/pdf/2606.14867">Evaluating the Robustness of Proof Autoformalization in Lean 4</a></li>

</ul>
</details>

**标签**: `#formal verification`, `#Lean 4`, `#Google DeepMind`, `#AI for math`, `#open source`

---

<a id="item-tech-news-5"></a>
### [古尔曼称苹果内部讨论 AI 智能体应用商店](https://www.iclarified.com/104130/apple-considers-an-app-store-for-ai-agents-gurman) ⭐️ 7.0/10

彭博社记者马克·古尔曼 12 月 6 日称，苹果内部讨论过为 AI 智能体建立专门的应用商店，其中一种设想是用户下载 iPhone 应用时自动安装配套智能体，类似应用附带 iMessage 扩展。报道还称，iOS 27 已内置一种隐藏机制，可在安装应用时添加“Ask ChatGPT”等 Siri 扩展，苹果能通过配置更新远程封禁扩展，目前白名单中只有 ChatGPT。上述内容属于古尔曼的报道和苹果内部讨论，并非苹果已发布的产品或官方确认；古尔曼估计相关业务年收入超过 200 亿美元，并认为智能体与应用捆绑有助于苹果保留现有 App Store 商业模式。

telegram · zaihuapd · 12月7日 02:01

**「背景：iOS 27 与 Siri AI 的现状」** 据 AppleInsider.ru 和 Wylsacom 的报道，iOS 27 已于 9 月 14 日正式发布，其中 Siri 被改造为具备独立应用的 AI 助手。Siri AI 属于 Apple Intelligence 的一部分，仅支持 iPhone 15 Pro 及更新机型，且功能可用性取决于设备语言与地区，这决定了任何智能体分发机制在初期能够覆盖的设备范围。

**「对开发者的影响」** 若该设想落地，第三方开发者可能被要求为应用提供配套智能体，并受苹果的 Siri 扩展白名单和远程配置开关约束；目前白名单仅列 ChatGPT，其他智能体能否分发、如何审核仍不明确。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://appleinsider.ru/tips-tricks/kak-vklyuchit-novuyu-umnuyu-siri-ai-v-ios-27-ipados-27-i-macos-27.html">Как включить новую умную Siri Ai в iOS 27 , iPadOS 27 и macOS 27</a></li>
<li><a href="https://wylsa.com/siri-ai-overview/">Умная Siri доступна в России: как начать ею... — Wylsacom</a></li>
<li><a href="https://repremium.ru/shhyolkovo/blog/sovety-pokupatelyam/kak-aktivirovat-siri-ai-na-ios-27/">Как активировать Siri AI на iOS 27 и получить доступ к новым...</a></li>

</ul>
</details>

**标签**: `#Apple`, `#AI agents`, `#App Store`, `#Siri`, `#Mark Gurman`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [奔驰与劳方达成初步协议：保留德国全部工厂，员工每周无偿多工作 2.5 小时](https://media.mercedes-benz.com/en/article/60bb540f-35c5-4ce1-9e84-b194aa1b812f) ⭐️ 7.0/10

梅赛德斯-奔驰与劳方代表达成初步协议，将保留德国全部整车组装和零部件工厂；双方联合声明称，公司将对上述工厂投资逾 70 亿欧元（约 76 亿美元），员工则放弃每周 35 小时工作制，每周无偿多工作 2.5 小时且不加薪。

telegram · zaihuapd · 12月6日 13:46

**「背景」** 此前，奔驰因德国制造成本高企，于 2026 年 11 月冻结本土新增投资并研究关厂方案，劳资谈判一度陷入僵局；35 小时工作制是德国汽车业长期实行的每周工时标准。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-05/mercedes-reaches-deal-to-end-35-hour-week-keep-plants-open">Mercedes - Benz to End 35- Hour Week , Invest € 7 Billion ... - Bloomberg</a></li>
<li><a href="https://www.reuters.com/world/mercedes-benz-halts-german-investments-plant-closures-loom-2026-11-12/">Mercedes-Benz halts German investments as plant closures loom</a></li>
<li><a href="https://www.electrive.com/2026/11/13/mercedes-board-threatens-to-close-german-plants-and-stop-investments-in-germany/">Mercedes board threatens to close German plants and stop ...</a></li>

</ul>
</details>

**标签**: `#Mercedes-Benz`, `#德国汽车业`, `#劳资协议`, `#工厂投资`, `#工时制度`

---
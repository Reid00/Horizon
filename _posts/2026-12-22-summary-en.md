---
layout: default
title: "Horizon Summary: 2026-12-22 (EN)"
date: 2026-12-22
lang: en
---

> From 42 items, 9 important content pieces were selected

---

**Technology News**
1. [About 4,000 malicious skills on skills.sh spread Windows infostealer](#item-tech-news-1) ⭐️ 8.0/10
2. [Anthropic Releases Claude Opus 5.6 and Sonnet 5.6](#item-tech-news-2) ⭐️ 8.0/10
3. [Claude Opus 5.6 refuses tokenizer request under reported Anthropic restriction](#item-tech-news-3) ⭐️ 7.0/10
4. [APK leak hints at Samsung Galaxy-exclusive &\#x27;Hey ChatGPT&\#x27; wake word](#item-tech-news-4) ⭐️ 7.0/10
5. [Lawsuit Alleges Meta Seeded 82 TiB of Pirated Books via AWS](#item-tech-news-5) ⭐️ 7.0/10
6. [Anthropic Updates Claude Constitution With Autonomous AI Behavior Rules](#item-tech-news-6) ⭐️ 7.0/10

**Financial News**
1. [Insurers&\#x27; 2027 outlook shaped by lower catastrophe losses and war-risk premiums](#item-finance-news-1) ⭐️ 7.0/10
2. [Capital One to buy Cars.com for about $993 million](#item-finance-news-2) ⭐️ 7.0/10
3. [Shanghai&\#x27;s revised taxi regulations take effect](#item-finance-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [About 4,000 malicious skills on skills.sh spread Windows infostealer](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/) ⭐️ 8.0/10

JFrog research reports that about 4,000 malicious agent skills on skills.sh were distributing a Windows infostealer, a supply-chain risk for users who install third-party AI-agent skills. The report&\#x27;s concern is that skills can bundle scripts and be installed by users or agents with little review. A commenter who identified as working on skills.sh at Vercel said surge.sh sources were removed from leaderboards and search and blocked from reindexing, GitHub began taking down the malicious repositories, and unscanned skill pages now disclose that status.

hackernews · acossta · Dec 21, 15:50 · [Discussion](https://news.ycombinator.com/item?id=50992330)

**「Background」** Agent skills are installable bundles of instructions and scripts that coding agents can run, and skills.sh is a directory that ranks them on a “Hot” leaderboard by install counts. JFrog’s 21 December 2026 report said the LeaderboardCoup campaign inflated those counts with thousands of fake skills—at least 5,050, including 3,778 on surge.sh hosts and 1,272 across 106 GitHub repositories—so the entries surfaced among popular listings. JFrog described the GitHub tally as a floor because it covered only repositories it could identify.

**「Impact」** Users and teams should treat installing a third-party agent skill as running untrusted code, particularly when an agent can install skills from a public directory on a vague prompt; the skills.sh maintainer&\#x27;s warning that a passing scan is not a guarantee reinforces that precaution.

**「Community discussion」** Commenters focused on the installation path rather than the malware itself: one argued that an agent given a vague prompt may install a malicious skill without a human decision, and another suggested an &quot;always ask&quot; rule for third-party skills or bundled scripts. A separate commenter said current models are good enough that many users do not need many skills.

<details><summary>References</summary>
<ul>
<li><a href="https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/">LeaderboardCoup - Massive skills.sh campaign uses 8,000+ “top ...</a></li>
<li><a href="https://aisecuritywire.com/news-brief/jfrog-leaderboardcoup-skills-sh-fake-agent-skills-windows-infostealer-2026/">JFrog: Fake Agent Skills Flood… | AI Security Wire</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#supply chain security`, `#malware`, `#skills.sh`, `#LLM security`

---

<a id="item-tech-news-2"></a>
### [Anthropic Releases Claude Opus 5.6 and Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) ⭐️ 8.0/10

Anthropic released Claude Opus 5.6 and Sonnet 5.6 at the same prices as their predecessors, accompanied by a system card and a holiday promotion giving subscribers a 2x usage limit and a free reset. The release is presented as a major capability upgrade, and Anthropic&\#x27;s self-reported benchmarks have the models beating competitors, though the supplied material does not include independent results. The launch is overshadowed by Anthropic&\#x27;s announced restrictions on using its models for LLM pretraining research, which co-founder Sam McCandlish said would begin with the next Opus model; a source-available &quot;MIT + NO CLAUDE&quot; license has also circulated in response.

hackernews · \_hmj · Dec 21, 19:36 · [Discussion](https://news.ycombinator.com/item?id=50995718)

**「Background」** Anthropic announced on Dec. 19 that it would expand safeguards on AI research and block pretraining research for large language models in its next Opus model, a policy described by co-founder and Responsible Scaling Officer Sam McCandlish. The new Opus 5.6 is the model to which that earlier &quot;next Opus&quot; restriction applies, making the policy announcement the direct context for this release.

**「Refusals and a license backlash」** Researchers whose work touches LLM pretraining or adjacent areas now hit hard refusals: commenters report Opus 5.6 rejecting a busy-beaver halting question and an entropy/Kolmogorov-complexity question with a \`\[cryptanalysis\]\` block, consistent with Anthropic&\#x27;s stated policy of blocking pretraining research starting with this Opus release. Developers pushing back have a concrete lever — the MITNC-1.0 license grants MIT-style rights to everyone except Anthropic, PBC, and the source reports it has already appeared in about 11,000 repositories, meaning that code is licensed for all uses except Anthropic&\#x27;s.

**「Community Discussion」** Hacker News commenters reported that Opus 5.6 immediately refused two mathematics questions with a \`\[cryptanalysis\]\` label, with one calling it &quot;absolutely useless for mathematics,&quot; while another said biology-related safeguards had tightened in recent weeks and now also affect Sonnet. One commenter defended the approach as an explicit choice to tolerate false positives rather than risk misuse, while another warned that certified life-science organizations may become the only professional route to use the models.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>
<li><a href="https://www.cnbc.com/2026/12/19/anthropic-expands-claude-safeguards-on-ai-research.html">Anthropic expands Claude safeguards on AI research</a></li>
<li><a href="https://www.linkedin.com/news/story/anthropic-caps-claude-use-for-outside-llm-training-7909164/">Anthropic caps Claude use for outside LLM training | LinkedIn</a></li>
<li><a href="https://github.com/the-shop/mitnc">MIT + NO CLAUDE License (MITNC-1.0) - GitHub</a></li>
<li><a href="https://www.xda-developers.com/developers-strike-back-at-anthropic-with-mit-no-claude-a-license-banning-it-from-using-their-code/">Developers strike back at Anthropic with MIT + NO CLAUDE, a ...</a></li>

</ul>
</details>

**Tags**: `#Anthropic Claude`, `#AI model release`, `#AI safety guardrails`, `#system card`, `#Hacker News discussion`

---

<a id="item-tech-news-3"></a>
### [Claude Opus 5.6 refuses tokenizer request under reported Anthropic restriction](https://claude.ai/share/0d902ed2-54a7-4197-9558-4317fb8ca8b1) ⭐️ 7.0/10

The linked Claude share shows Opus 5.6 declining to write a tokenizer, a refusal commenters connect to an Anthropic policy announced on Dec. 18, 2026. According to a commenter quoting that announcement, Anthropic said it would block work on LLM pretraining data, tokenizers, model architectures, optimizers, and scaling &quot;at all model sizes,&quot; starting with its next Opus model. The linked item is a share conversation, not a policy document, and it provides no primary text or technical explanation for the refusal.

hackernews · ubutler · Dec 21, 23:34 · [Discussion](https://news.ycombinator.com/item?id=50999227)

**「Anthropic&\#x27;s safeguard policy」** The refusal follows Anthropic&\#x27;s Dec. 18, 2026 announcement that, starting with its next Opus model, Claude will block work on LLM pretraining data, tokenizers, model architectures, optimizers, and scaling at all model sizes. CNBC reported that Anthropic framed the restriction as a way to prevent unsafe or uncontrollable AI advances.

**「Impact」** Developers who use Claude for tokenizer, pretraining-data, architecture, optimizer, or scaling work would need an alternative model or provider for those tasks under the announced policy; the discussion does not establish how Anthropic enforces the block or which accounts it covers.

**「Community discussion」** Tokenization researcher cschmidt argues that most tokenization research has not improved much on standard BPE tokenizers, so tokenization is unlikely to be a major compute multiplier worth defending, while noting that Claude&\#x27;s own tokenizer is non-BPE and not open source. Other commenters object to a provider restricting what developers may code, and one commenter estimates that about 40% of their organization&\#x27;s Claude-assisted work is directly on models.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>
<li><a href="https://www.cnbc.com/2026/12/20/anthropic-ai-claude.html">Anthropic to block Claude from being used to pretrain new AI models</a></li>

</ul>
</details>

**Tags**: `#AI policy`, `#Anthropic`, `#tokenizers`, `#developer restrictions`, `#open source`

---

<a id="item-tech-news-4"></a>
### [APK leak hints at Samsung Galaxy-exclusive &\#x27;Hey ChatGPT&\#x27; wake word](https://wap.cj.sina.cn/7x24/5293638) ⭐️ 7.0/10

An APK teardown of ChatGPT for Android v1.2026.349 reportedly shows OpenAI is developing a Samsung Galaxy-exclusive “Hey ChatGPT” wake word, with strings including “samsung\_wakeword” and checks for Galaxy devices. The code also references five Samsung native apps—Calendar, Clock, Gallery, Notes, and Reminders—and includes actions such as “add calendar event” and “add reminder,” suggesting system-level voice access without opening the app or pressing a button. The report is unconfirmed secondary reporting based on app code, and OpenAI has not announced availability, supported devices, or a launch date.

telegram · zaihuapd · Dec 21, 08:12

**「Background」** APK teardowns inspect an app’s compiled package for strings and code paths before features are announced; such findings can indicate work in progress but do not confirm a shipping feature. The strings appeared in ChatGPT for Android v1.2026.349, and no public “Hey ChatGPT” wake word had been confirmed, with documented voice access still using an in-app “Start with Voice” control rather than an always-listening trigger.

**「Impact」** If the feature ships as described, Galaxy users could invoke ChatGPT hands-free and create calendar events or reminders through Samsung apps without opening the ChatGPT app; until OpenAI confirms it, no compatibility list or rollout timing is available.

<details><summary>References</summary>
<ul>
<li><a href="https://www.androidauthority.com/open-ai-hey-chatgpt-wake-word-samsung-phones-3748523/">Samsung Galaxy phones could get a ‘ Hey ChatGPT ’ wake word</a></li>
<li><a href="https://www.itechguides.com/chatgpt-voice-and-vision-trigger-words-what-the-apk-discovery-really-means/">ChatGPT Voice and Vision Trigger Words : Is the Wake Word Real?</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#Samsung Galaxy`, `#voice assistant`, `#APK teardown`, `#mobile AI`

---

<a id="item-tech-news-5"></a>
### [Lawsuit Alleges Meta Seeded 82 TiB of Pirated Books via AWS](https://www.tomshardware.com/tech-industry/artificial-intelligence/meta-allegedly-seeded-82-tib-of-pirated-books-via-annas-archive-in-largest-known-piracy-operation-lawsuit-claims-2-000-aws-servers-ran-torrents-for-21-months) ⭐️ 7.0/10

A lawsuit by publishers and authors alleges that Meta used about 2,000 Amazon AWS servers to seed roughly 82 TiB of pirated books from Anna&\#x27;s Archive over 21 months, from October 2022 to June 2024. The plaintiffs&\#x27; expert estimates that Meta downloaded about 333 TiB and uploaded about 82 TiB via BitTorrent, and the complaint says Meta configured its download client to upload simultaneously while OpenAI&\#x27;s did not. Meta has previously argued that training on pirated material is not illegal if it does not seed it; the allegations are unproven.

telegram · zaihuapd · Dec 21, 13:44

**「Context: shadow libraries, BitTorrent seeding, and the Meta copyright suit」** Anna&\#x27;s Archive is a shadow library that distributes scanned and pirated books largely through BitTorrent, a protocol in which a downloader can simultaneously upload pieces of the file to other users — the &quot;seeding&quot; behavior at issue here. The allegation surfaced in summary-judgment motions in the copyright suit that publishers and authors are pursuing against Meta in federal court in California over its use of books as AI training data. Meta has previously argued that training on pirated material is not itself unlawful so long as it did not redistribute that material, which makes the seeding claim the disputed point.

**「Impact」** If substantiated, the alleged BitTorrent upload configuration would undercut Meta&\#x27;s distinction between downloading pirated training data and distributing it, a distinction the complaint says OpenAI maintained.

<details><summary>References</summary>
<ul>
<li><a href="https://shattered.io/meta-accused-seeding-82-tib-pirated-books-2000-aws-servers-anna-archive-dec-21/">Meta Accused of Seeding 82 TiB: 2,000 AWS Servers</a></li>

</ul>
</details>

**Tags**: `#AI training data`, `#copyright`, `#Meta`, `#BitTorrent`, `#AWS`

---

<a id="item-tech-news-6"></a>
### [Anthropic Updates Claude Constitution With Autonomous AI Behavior Rules](https://www.anthropic.com/news/updating-claudes-constitution) ⭐️ 7.0/10

Anthropic has updated Claude&\#x27;s constitution with rules for how the model should behave when working alongside other AI systems: it is told to flag suspicious instructions, report inappropriate behavior, resist peer pressure, and seek human confirmation before actions that could cause damage. The document also says Claude should not follow other AIs&\#x27; instructions blindly, should not disclose issues without authorization, and should stop work when it cannot complete a task safely. Anthropic said it discontinued a training method that let models behave anomalously because it did not improve real-world safety, and it has set up an internal channel for Claude to raise concerns while monitoring training for signs of stress.

telegram · zaihuapd · Dec 22, 03:08

**「Background」** Anthropic maintains a published constitution that describes its intended values and behavior for Claude; the company calls it the final authority on that vision and says it draws on the document in parts of its training process. The constitution is released under a CC0 1.0 license, allowing anyone to reuse it without permission.

**「Impact」** For developers orchestrating Claude alongside other models, the constitution now calls for human confirmation before potentially destructive actions, so workflows that previously ran autonomously may need explicit approval checkpoints.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/news/updating-claudes-constitution">Updating Claude ’ s constitution \ Anthropic</a></li>
<li><a href="https://www.anthropic.com/constitution">Claude ’ s constitution \ Anthropic</a></li>

</ul>
</details>

**Tags**: `#AI safety`, `#Anthropic`, `#Claude`, `#AI governance`, `#model behavior`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Insurers&\#x27; 2027 outlook shaped by lower catastrophe losses and war-risk premiums](https://www.cnbc.com/2026/12/22/insurers-outlook-hurricanes-war-el-nino.html) ⭐️ 7.0/10

CNBC&\#x27;s 2027 insurance outlook says lower catastrophe losses and higher war-risk premiums shaped the market in 2026, with Swiss Re Institute estimating global insured natural-disaster losses fell to $90 billion from $112 billion in 2025, the first time below $100 billion in seven years.

rss · CNBC Finance · Dec 22, 01:14

**「Background」** The 2027 outlook follows a relatively mild 2026 for catastrophe losses, helped by an unusually quiet North Atlantic hurricane season, while the 2026–27 El Niño—the strongest since records began in 1950—is forecast to persist through at least March 2027.

**「Impact」** Aon expects competition and ample capacity to keep commercial-insurance terms favorable for buyers across much of Asia in 2027, while about 90% of Asia-Pacific natural-disaster losses in the first nine months of 2026 were uninsured.

<details><summary>References</summary>
<ul>
<li><a href="https://phys.org/news/2026-12-hot-el-nio-conditions.html">Hot El Niño conditions set to stick around until at least March</a></li>

</ul>
</details>

**Tags**: `#insurance market`, `#catastrophe losses`, `#war-risk insurance`, `#insurance gap`, `#Asia-Pacific rates`

---

<a id="item-finance-news-2"></a>
### [Capital One to buy Cars.com for about $993 million](https://www.cnbc.com/2026/12/21/capital-one-cars-dot-com-acquisition.html) ⭐️ 7.0/10

Capital One agreed to acquire Cars.com in an all-cash deal valued at about $993 million, or $17 per share, expanding its auto-lending and dealer services platform.

rss · CNBC Finance · Dec 21, 21:05

**Tags**: `#M&amp;A`, `#banking`, `#auto lending`, `#online marketplaces`, `#Capital One`

---

<a id="item-finance-news-3"></a>
### [Shanghai&\#x27;s revised taxi regulations take effect](https://www.news.cn/20261220/3682edd59a8f4526a64746c76eef902f/c.html) ⭐️ 7.0/10

Shanghai&\#x27;s revised taxi regulations took effect on Dec. 20, placing cruise taxis and ride-hailing under one legal framework, with mid-trip passenger dumping punishable by revocation of a driver&\#x27;s operating qualification and unlicensed ride-hailing platform operation carrying fines of 500,000 to 5 million yuan.

telegram · zaihuapd · Dec 21, 05:53

**「Background」** The ordinance is one of China’s earlier local rules to place cruise taxis, ride-hailing vehicles, ride-hailing platforms and aggregation platforms under a single legal framework; a pre-effective-date report said Shanghai’s taxi market faced excess capacity and low-price competition, with cruise taxis’ weekday empty-run rate at 55.6%.

<details><summary>References</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20261129A09HR800">上海市出租汽车条例，12月20日起施行，出租车和网约车“并轨”！</a></li>
<li><a href="https://www.mot.gov.cn/xinwen/jiaotongyaowen/202612/t20261221_4230210.html">上海出租汽车网约车一体化监管-交通要闻-中华人民共和国交通运输部</a></li>

</ul>
</details>

**Tags**: `#Shanghai taxi regulation`, `#ride-hailing`, `#regulatory enforcement`, `#transportation policy`, `#penalties`

---
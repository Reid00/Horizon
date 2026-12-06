---
layout: default
title: "Horizon Summary: 2026-12-06 (ZH)"
date: 2026-12-06
lang: zh
---

> 从 33 条内容中筛选出 12 条重要资讯。

---

**科技新闻**
1. [Anthropic 与 OpenAI 称发现部分加密弱点，提前后量子迁移](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenSSH 提交将默认生成密钥类型改为 ECDSA NISTP384](#item-tech-news-2) ⭐️ 7.0/10
3. [P-256 可能已被削弱：技术博客的论证与争议](#item-tech-news-3) ⭐️ 7.0/10
4. [DKIM 与 CVE-2008-0166 的弱密钥遗留](#item-tech-news-4) ⭐️ 7.0/10
5. [智能体记忆的苦涩教训：复杂方案为何失效](#item-tech-news-5) ⭐️ 7.0/10
6. [ESLint 为何不重写为 Rust：维护者与社区讨论](#item-tech-news-6) ⭐️ 7.0/10
7. [Google 发布 Android 18 首个测试版](#item-tech-news-7) ⭐️ 7.0/10
8. [马斯克承认特斯拉 HW3 芯片缺陷，涉约 400 万辆车](#item-tech-news-8) ⭐️ 7.0/10
9. [英特尔确认多代酷睿超线程硬件缺陷，暂无修复方案](#item-tech-news-9) ⭐️ 7.0/10
10. [NIST 将加快淘汰易受量子攻击的加密标准](#item-tech-news-10) ⭐️ 7.0/10

**财经新闻**
1. [特朗普签署 BAAJA 联邦许可改革法](#item-finance-news-1) ⭐️ 9.0/10
2. [黄仁勋称特朗普最初要求英伟达在华芯片销售分成 50%，最终定为 25%](#item-finance-news-2) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Anthropic 与 OpenAI 称发现部分加密弱点，提前后量子迁移](https://www.anthropic.com/news/joint-statement-cryptography) ⭐️ 8.0/10

Anthropic 与 OpenAI 在 12 月 5 日的联合声明中称，两家研究人员在测试未发布模型时分别发现，保护互联网的部分密码学存在数学弱点；这些弱点一直存在，不影响 NIST 后量子标准，也不构成对公众的迫在眉睫威胁。两家公司表示已向美国政府报告，支持加快向后量子密码迁移，并将自身系统迁移目标提前至 2027 年上半年，关键系统更早完成；他们未公开发现方法或确切时间表。声明没有说明受影响的具体算法或这些弱点是否可被实际利用，关于 RSA/ECC 影响的说法目前只是社区推测。

hackernews · aghuang · 12月5日 17:22 · [社区讨论](https://news.ycombinator.com/item?id=50775641)

**「背景」** 后量子密码学是 NIST 已发布标准的新一代公钥加密方案，采用与现有互联网加密不同的数学原理，目标是抵御量子计算机带来的解密风险。正因为它与此次被发现存在弱点的底层数学不同，联合声明才强调新发现不影响 NIST 后量子标准，并把加速迁移作为应对方向。

**「对使用方的影响」** 两家公司表示会把自身系统的后量子密码迁移提前到 2027 年上半年，关键系统更早完成；依赖其 API 和服务的客户因此需要按这一更紧的时间表评估兼容性。同时，声明称不公开发现方法、涉及的算法细节和时间表，因此受影响方无法自行核实哪些加密实现存在弱点，只能参照 NIST 后量子标准推进替换。

**「社区讨论」** 评论者主要质疑两家公司限制披露的做法，认为防御方需要了解具体风险才能做出风险管理决策；也有人引用 djb 的说法称，椭圆曲线攻击可以在不公开方法的情况下被证明。关于 N 位椭圆曲线密钥安全性从 N/2 位降至 N/3 位的说法只是社区推测，未获来源证实。

**标签**: `#cryptography`, `#AI safety`, `#Anthropic`, `#OpenAI`, `#security disclosure`

---

<a id="item-tech-news-2"></a>
### [OpenSSH 提交将默认生成密钥类型改为 ECDSA NISTP384](https://github.com/openssh/openssh-portable/commit/5b63da24d393ec5f08ec4371e09b692fc86587a8) ⭐️ 7.0/10

OpenSSH 项目的一个提交将其默认生成的密钥类型切换为 ECDSA NISTP384。这意味着使用默认设置生成新密钥的用户会得到基于 NIST P-384 曲线的 ECDSA 密钥。该信息目前仅来自代码提交，源内容没有说明这一改动将进入哪个 OpenSSH 版本、何时发布，也未给出兼容性影响或迁移步骤。

hackernews · throw0101d · 12月5日 12:51 · [社区讨论](https://news.ycombinator.com/item?id=50772977)

**「背景」** OpenSSH 的 \`ssh-keygen\` 在用户未用 \`-t\` 指定类型时，会按内置默认算法生成新密钥；因此，这次改动只影响之后新建的密钥，不会自动替换已有密钥或 \`authorized\_keys\` 中的条目。ECDSA NISTP384 指使用 NIST P-384 曲线的 ECDSA 密钥类型。

**「对旧服务端的兼容性风险」** 对仍运行旧版 SSH 服务端的组织而言，该默认值一旦随发行版落地，ssh-keygen 新生成的 ECDSA P-384 密钥可能不被老系统接受，升级前需要逐台验证。社区讨论中的建议是：先备份现有密钥，把新公钥追加到 authorized\_keys，确认所有目标主机（尤其是各发行版中最老的机器）都能认证后再删除旧条目。

**「社区讨论」** 评论中有人指出紧接的提交增加了 composite ML-DSA 87/ECDSA P-384 支持，并将其与后量子迁移联系起来；也有人质疑为何不转向 Curve448，认为其安全余量更大且参数来源更透明。另有用户建议更新前备份密钥、逐台测试旧服务器，先追加新公钥并保留旧条目，直到确认所有系统都接受新密钥。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openssh.org/">OpenSSH</a></li>

</ul>
</details>

**标签**: `#OpenSSH`, `#ECDSA`, `#SSH keys`, `#cryptography`, `#security defaults`

---

<a id="item-tech-news-3"></a>
### [P-256 可能已被削弱：技术博客的论证与争议](https://www.int08h.com/post/how-cooked-are-your-keys/) ⭐️ 7.0/10

一篇技术博客文章主张，广泛使用的 NIST P-256 椭圆曲线可能已被有效削弱，但文章把这一判断表述为“可能”而非已确认的攻击。P-256 常用于 TLS 密钥交换和数字签名，因此受影响的是仍依赖它提供安全性的协议、库和终端设备；目前公开信息不足以独立验证这一判断。Hacker News 上的讨论主要围绕影响范围、可能的攻击形态以及“现在捕获、以后解密”的风险，实际动作更应是盘点 P-256 依赖并评估迁移，而不是据此认定 P-256 已不可用。

hackernews · int08h · 12月5日 17:37 · [社区讨论](https://news.ycombinator.com/item?id=50775795)

**「背景：P-256 是什么」** P-256（又称 secp256r1 或 prime256v1）是 NIST 标准化的一条 256 位椭圆曲线，提供约 128 位安全强度，被广泛用于 TLS 的 ECDHE 密钥交换和 ECDSA 签名，是当前互联网部署最广的椭圆曲线之一。正因如此，任何关于它安全裕度下降的说法，都会直接牵动现有 TLS 连接与签名体系是否需要迁移到 P-384 等更高强度曲线。

**「实际影响」** 对需要长期保密的数据而言，最直接的后果是“先收集、后解密”：今天经 P-256 保护的 TLS 或 VPN 会话中传输的 API 密钥、口令等，一旦被录存，就可能在曲线被实际攻破后被还原。因此运维和协议实现方应现在就确认曲线与密钥交换的可替换性，例如检查客户端和服务端是否已支持 P-384 或混合密钥交换，而不是等到攻击被公开证实后才动手；目前这仍是对风险的评估，而非已证实的实际破解。

**「社区讨论」** 评论者把争论集中在影响范围：有人指出，若 P-384 和 RSA-2048 仍被认为可用，这更像针对椭圆曲线的“小 b”突破，而非全面崩塌；也有人推测存在一种尚需补上中间优化、可把 ECC 安全强度削弱约三分之一的攻击。另有评论强调，今天被捕获的加密流量未来可能被解密，因此 API 密钥、口令等长期秘密应尽快迁移；这些说法都是个人推测，未形成共识。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.linkedin.com/pulse/harvest-now-decrypt-later-most-dangerous-attack-youve-galanov-fbj0f">Harvest Now , Decrypt Later - The Most Dangerous Attack You&#x27;ve...</a></li>
<li><a href="https://medium.com/tls-port/harvest-now-expire-later-why-information-half-life-matters-more-than-quantum-computers-77971bebe749">Harvest Now , Expire Later : Why Information Half-Life... | Medium</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#elliptic-curve-crypto`, `#P-256`, `#security`, `#standards`

---

<a id="item-tech-news-4"></a>
### [DKIM 与 CVE-2008-0166 的弱密钥遗留](https://dreamstation.systems/personal/dkimdebian.html) ⭐️ 7.0/10

一篇安全回顾文章重新审视 DKIM 与 Debian OpenSSL 弱密钥漏洞 CVE-2008-0166 的时间重叠：DKIM 规范 RFC 4871 于 2007 年发布，而该漏洞 2006 年引入、2008 年才被发现并修复，文章认为这帮助弱 DKIM 密钥进入邮件系统并遗留至今。文章没有宣布新的 DKIM 协议漏洞或修复，而是解释历史成因。badkeys 作者 hannob 在评论中确认，他在 2024 年已公开指出该问题，且披露后仍有相当数量受影响主机。

hackernews · robinpie · 12月5日 19:12 · [社区讨论](https://news.ycombinator.com/item?id=50776787)

**「背景」** 据 badkeys 作者在讨论中的回顾，CVE-2008-0166 是 Debian OpenSSL 的弱密钥漏洞：该缺陷于 2006 年引入，2008 年被发现并修复。DKIM 规范 RFC 4871 恰好于 2007 年发布，而 DKIM 依赖密钥对并通过 DNS TXT 记录发布公钥；因此在漏洞窗口内生成的 DKIM 密钥可能属于弱密钥，这正是文章将两者联系起来的前提。

**「影响」** 仍在使用 2006 至 2008 年间在受影响 Debian 系统上生成的 DKIM 私钥的邮件域名，其签名密钥可能被他人推导，从而削弱 DKIM 对邮件来源的保证；运维方应检查密钥生成环境并轮换弱密钥。

**「社区讨论」** 评论区中，badkeys 作者 hannob 确认 2024 年披露后仍有大量受影响主机；pavinjoseph 则回忆，部分 DNS 服务商不支持超过 255 字符的 TXT 记录，曾迫使团队使用 1024 位 DKIM 密钥，直到今年才换成 2048 位。dwheeler 提出规范应直接忽略坏密钥，这属于个人建议而非已实施变更。

**标签**: `#DKIM`, `#CVE-2008-0166`, `#email security`, `#Debian`, `#weak keys`

---

<a id="item-tech-news-5"></a>
### [智能体记忆的苦涩教训：复杂方案为何失效](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory) ⭐️ 7.0/10

Hacker News 上围绕《The bitter lesson for agent memory》的讨论，聚焦于 LLM 智能体记忆方案为何复杂化后可能失效，以及实践者如何处理存储、召回与作用域。当前可用的正文内容有限，因此无法核实其具体主张、案例或版本；但可以确认，讨论者并未把“记忆”当作单一存储问题，而是把时间、范围、冲突和人工复核作为独立问题。

hackernews · tosh · 12月6日 00:06 · [社区讨论](https://news.ycombinator.com/item?id=50779419)

**「背景：智能体为何需要“记忆”」** LLM 智能体的上下文窗口有限，跨会话或长任务中早期信息会被挤出，因此实践者通常在模型之外另建一层记忆：把规格、研究笔记、决策记录写进文件、向量库或数据库，需要时再检索回上下文。标题中的“苦涩教训”借自 Rich Sutton 的著名论点——依赖算力扩展的通用方法最终会胜过精心手工设计的复杂方案；这篇随笔正是用该视角质疑层层叠加的记忆架构。

**「影响」** 开发者若把记忆库直接接入智能体热路径，容易把无时间、无作用域的陈述泛化，导致后续操作被旧记忆错误约束；评论者建议先建立声明分类、时间/范围模型和冲突处理流程，并保留人工复核。

**「社区讨论」** glub 认为首次使用 Claude Code 记忆功能约一周后，自建无强绑定、无热路径的目录式记忆更有效；peterbell\_nyc 则指出朴素记忆系统会因缺少时间与范围而错误泛化，并主张先做声明分类、本体和人工审核冲突。hellohello2 补充说，Claude 仍不能像人一样把情景记忆蒸馏为直觉或行为。

**标签**: `#agent memory`, `#AI agents`, `#LLM architecture`, `#context management`, `#Hacker News discussion`

---

<a id="item-tech-news-6"></a>
### [ESLint 为何不重写为 Rust：维护者与社区讨论](https://github.com/eslint/eslint/discussions/21626) ⭐️ 7.0/10

ESLint 官方 GitHub 仓库的一场讨论围绕“为何不把 ESLint 重写为 Rust”展开，维护者与参与者比较了性能收益、维护成本和生态约束，并提到 Oxlint 等 Rust 方案。讨论没有宣布 ESLint 的 Rust 重写计划、版本变更或时间表，核心是解释现有 JavaScript 实现的取舍。对 ESLint 用户来说，目前可确认的是这仍是一场关于方向的辩论，而不是已落地的迁移。

hackernews · ksec · 12月5日 13:19 · [社区讨论](https://news.ycombinator.com/item?id=50773224)

**「背景」** ESLint 是 2013 年创建的 JavaScript 静态代码分析工具，规则可配置，也允许定义和加载自定义规则。它使用 Espree 解析 JavaScript，并基于 AST 评估代码模式。

**「影响」** 对希望缩短 lint 时间的团队，讨论中可操作的选项是评估 Oxlint 这类基于 Oxc 的 Rust 工具，而不是等待 ESLint 官方重写；讨论没有给出 ESLint 迁移的承诺或时间表。

**「社区讨论」** 有评论者（JoshTriplett）以 Rust 项目成员身份呼吁，用户不要反复催促开源维护者用 Rust 重写项目；david\_p 则指出 Oxlint 是基于 Oxc 的 Rust 高性能 linter。另有评论者认为“够快就行”不应成为拒绝提速的理由，并批评 JavaScript 开发工具在 CI 和多用户场景下的效率，也有人直言 ESLint 很慢。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/ESLint">ESLint - Wikipedia</a></li>
<li><a href="https://www.npmjs.com/package/eslint">eslint - npm</a></li>

</ul>
</details>

**标签**: `#ESLint`, `#Rust`, `#JavaScript tooling`, `#open source maintenance`, `#performance`

---

<a id="item-tech-news-7"></a>
### [Google 发布 Android 18 首个测试版](https://developer.android.com/blog/posts/the-first-beta-of-android-18) ⭐️ 7.0/10

Google 已发布 Android 18 首个测试版，面向应用开发者，为后台服务加入按进程设置的内存软上限，把无锁消息队列扩展到所有应用，并在照片选择器中加入相机入口。Google 计划大约每两周推送一次测试版，目标是在 2027 年 2 月达到平台稳定并敲定 SDK 和 NDK 接口，正式版计划于 2027 年第二季度发布。上述路线图属于公布的计划，当前可用的是首个测试版。

telegram · zaihuapd · 12月5日 04:32

**「背景」** Android 测试版路线图中的“平台稳定”阶段意味着 SDK 和 NDK 接口已经定稿，开发者可以据此进行最终兼容性适配，而不必再担心接口变动。Google 此次把这一节点排在 2027 年 2 月，并将正式版目标定在 2027 年第二季度。

**「影响」** 依赖后台服务的开发者需要尽早验证进程内存占用和后台任务在软上限下的表现，并在正式版前调整资源规划；使用系统照片选择器的应用则可评估接入新增的相机入口。

**标签**: `#Android 18`, `#mobile development`, `#platform beta`, `#memory management`, `#photo picker`

---

<a id="item-tech-news-8"></a>
### [马斯克承认特斯拉 HW3 芯片缺陷，涉约 400 万辆车](https://electrek.co/2026/12/04/musk-admits-tesla-hw3-chip-defect-millions/?utm_source=chatgpt.com) ⭐️ 7.0/10

据 Electrek 转述，马斯克在特斯拉年度股东大会上承认，约 400 万辆汽车搭载的 HW3 自动驾驶芯片存在硬件缺陷：网络控制器的第三方设计问题使有效内存带宽仅约为 AI4 的 1/8，低于原定的约 1/3。特斯拉曾承诺 HW3 车型具备实现完全自动驾驶所需的硬件，但马斯克此前已表示 HW3 无法支持无监督 FSD。对于已购买 FSD 的 HW3 车主，他称购买 HW4 新车时可转移 FSD 并获得购车折扣，但具体条款尚未公布。

telegram · zaihuapd · 12月5日 09:48

**「背景：HW3 与 AI4 的代际差距」** HW3 是特斯拉较早期车型搭载的自驾计算平台，AI4 是其后续版本，因此报道中的 1/8 和 1/3 都是相对 AI4 的有效内存带宽而言。特斯拉曾承诺搭载 HW3 的车型具备实现完全自动驾驶所需的硬件，但马斯克此前已表示 HW3 无法支持无监督 FSD；此次他进一步把原因指向网络控制器的第三方设计问题。

**「对 HW3 车主的影响」** 对已付费购买 FSD 的约 400 万辆 HW3 车主而言，目前公布的补救方式只有一条：换购搭载 AI4 的新车时转移 FSD 并获得购车折扣，这意味着要获得无监督 FSD 能力，实际需要再购买一辆车，而不是通过硬件升级实现。由于马斯克未公布折扣幅度、转移条件与适用期限，车主暂时无法核算换车成本，也无法判断继续持有现车的智驾能力上限。

**标签**: `#Tesla`, `#autonomous driving`, `#AI hardware`, `#FSD`, `#hardware defect`

---

<a id="item-tech-news-9"></a>
### [英特尔确认多代酷睿超线程硬件缺陷，暂无修复方案](https://www.notebookcheck.net/Intel-finds-Hyper-Threading-bug-affecting-multiple-Core-CPU-generations-but-has-no-fix-for-it.1468434.0.html) ⭐️ 7.0/10

英特尔在最新的处理器规格更新勘误文档中确认，多代酷睿产品存在与超线程相关的硬件缺陷，勘误编号为 ADL095、RPL081 和 MTL085。受影响范围包括第 12 代酷睿、第 13/14 代酷睿、初代酷睿 Ultra 以及部分酷睿 Ultra 200U 系列处理器。报道称，在开启超线程时，特定微架构条件下同一物理核心上的一个逻辑线程可能延迟另一逻辑线程的指令执行；英特尔尚未披露具体触发指令和实际性能损耗幅度。该勘误目前被标记为“无修复方案”，英特尔仅表示主板固件或可提供一定缓解。

telegram · zaihuapd · 12月5日 11:23

**「背景」** 处理器勘误文档用于记录已确认的硬件缺陷、受影响产品以及修复或规避状态。此次涉及的超线程功能会让一个物理核心同时呈现两个逻辑线程；按照英特尔的勘误描述，在特定微架构条件下，其中一个逻辑线程可能会延迟同一物理核心上另一逻辑线程的指令执行。

**「影响」** 对于使用第 12 代至第 14 代酷睿、初代酷睿 Ultra 及部分酷睿 Ultra 200U 系列的平台，英特尔将该勘误标记为“无修复方案”，目前只能寄望于主板固件提供一定缓解。由于触发指令和实际性能损耗幅度尚未披露，受影响的开发者和企业难以判断自身负载是否会出现同一物理核心上逻辑线程互相拖慢的情况，也难以评估是否需要调整超线程配置。

**标签**: `#Intel`, `#CPU hardware`, `#Hyper-Threading`, `#CPU errata`, `#firmware mitigation`

---

<a id="item-tech-news-10"></a>
### [NIST 将加快淘汰易受量子攻击的加密标准](https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security) ⭐️ 7.0/10

美国国家标准与技术研究院（NIST）于 2026 年 12 月 3 日表示，将很快发布修订后的时间表，加快淘汰易受量子攻击的现行加密标准，但未公布具体发布日期。NIST 称，在评估 Anthropic 报告的研究结果后，仍对自身后量子密码标准的安全性有信心，并呼吁各机构加快向后量子密码迁移，优先处理高风险和关键应用及系统。目前尚无修订后的具体时间、受影响标准清单或迁移细节；该信息来自一篇聚合帖，应视为 NIST 公布的计划，而非已经完成的政策变更。

telegram · zaihuapd · 12月5日 14:16

**「背景」** NIST 是美国商务部下属的标准机构。后量子密码迁移的目标，是用能够抵御未来量子计算机攻击的新算法替换现有公钥加密体系；NIST 已制定相关后量子密码标准，因此此次调整针对的是淘汰旧标准的时间表，而不是撤回新标准本身。

**「影响」** 对仍使用现行量子易受攻击加密标准的机构来说，实际影响是迁移优先级需要提前：NIST 已呼吁优先处理高风险和关键应用及系统，但修订后的淘汰时间表尚未公布，具体截止日期仍不确定。相关团队应在时间表发布前先盘点这些系统，避免标准退役时集中改造。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.m.wikipedia.org/wiki/National_Institute_of_Standards_and_Technology">National Institute of Standards and Technology - Wikipedia</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#NIST`, `#encryption standards`, `#security migration`, `#quantum computing`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [特朗普签署 BAAJA 联邦许可改革法](https://www.cnbc.com/2026/12/05/baaja-permitting-law-energy-data-centers.html) ⭐️ 9.0/10

特朗普签署《两党美国可负担性与就业法》（BAAJA），旨在通过缩短诉讼窗口、限制撤销已发许可和收窄部分环境审查来加快能源与基础设施项目的联邦审批。白宫 10 月估计，该法每年可为普通家庭减少 178 至 251 美元电费；Rhodium Group 则估计，到 2040 年每年仅减少 50 至 78 美元。

rss · CNBC Finance · 12月5日 16:58

**「背景」** 美国能源项目此前常因联邦审查和诉讼拖延多年：SunZia 输电线建设耗时 3 年、审批却近 20 年，Resolution Copper 从提交文件到获最终环境批准用了 13 年。

**「影响」** 输电项目可能是最大受益者，因为新法在州政府未作决定时赋予联邦能源监管委员会一定权限；数据中心则被要求承担为其服务所建基础设施的全部成本。

**标签**: `#permitting reform`, `#energy policy`, `#electric grid`, `#critical minerals`, `#consumer energy costs`

---

<a id="item-finance-news-2"></a>
### [黄仁勋称特朗普最初要求英伟达在华芯片销售分成 50%，最终定为 25%](https://www.theinformation.com/briefings/huang-says-trump-asked-50-nvidia-china-chip-sales) ⭐️ 8.0/10

英伟达 CEO 黄仁勋在 12 月 1 日美国国会闭门听证中称，特朗普最初要求从英伟达在华芯片销售中抽取 50%分成，他先还价 15%，最终同意按特朗普提出的 25%执行。美国众议院外交委员会与中国问题特别委员会于 12 月 4 日晚公布了这份 253 页的听证记录。

telegram · zaihuapd · 12月5日 07:04

**「背景」** 这一说法出自黄仁勋 12 月 1 日在美国众议院外交委员会和中国问题特别委员会闭门听证中的证词，两委员会于 12 月 4 日公布了 253 页听证记录。

**「影响」** 对英伟达投资者而言，这项分成直接削减其在华芯片销售的单位收入，而中国区业务本已萎缩：据其第三季度财报，中国区销售仅占总营收约 5%。外部报道称，这 25%是以进口税形式征收，用于人工智能的芯片可获豁免。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.linkedin.com/posts/jean-marc-f-blanchard-1979819_white-house-sets-tariffs-to-take-25-cut-activity-7419445609604173824-tYHj">US Imposes 25 % Tax on NVIDIA China Chip Sales | LinkedIn</a></li>
<li><a href="https://economictimes.indiatimes.com/news/international/us/here-is-the-nvidia-q3-earnings-report-detail-that-may-disappoint-investors-china-revenue-decline-h20-chip-sales-collapse/articleshow/125466909.cms">Nvidia Q3 earnings report China revenue : All hunky-dory?</a></li>

</ul>
</details>

**标签**: `#英伟达`, `#美国对华芯片政策`, `#特朗普政府`, `#半导体行业`, `#国会听证`

---
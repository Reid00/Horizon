---
layout: default
title: "Horizon Summary: 2026-12-26 (ZH)"
date: 2026-12-26
lang: zh
---

> 从 29 条内容中筛选出 5 条重要资讯。

---

**科技新闻**
1. [谷歌称 Debian anacron 软件包存在后门，可 root 执行代码](#item-tech-news-1) ⭐️ 8.0/10
2. [Freenet 1.0 发布](#item-tech-news-2) ⭐️ 7.0/10
3. [《The Grug Brained Developer》引发软件复杂性讨论](#item-tech-news-3) ⭐️ 7.0/10
4. [NixOS 用户报告发现伪装成 Nix 更新服务的后门](#item-tech-news-4) ⭐️ 7.0/10
5. [日本数字厅系统遭非法访问，约 30 万人信息或外泄](#item-tech-news-5) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [谷歌称 Debian anacron 软件包存在后门，可 root 执行代码](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

谷歌安全团队称，在审计 Debian 软件包时发现 anacron 被植入后门，影响 2.3-46 至 2.3-53 版本，攻击者可借此以 root 权限运行一个 4 KB 的特定载荷。该团队称后门自 2025 年 12 月起存在，藏在一项错误修复代码中；载荷内容未知，推测用于加载更多代码。团队表示已在本地验证后门可用，并于 12 月 23 日通报 Debian。上述发现目前来自谷歌安全团队的通报，尚不等同于独立确认。

telegram · zaihuapd · 12月25日 04:40

**「背景」** 该后门被追踪为 CVE-2026-159651。Tenable 的 FAQ 指出，Debian stable 和 Ubuntu LTS 不在受影响范围内；SecurityLab 报道 Debian 已在 2.3-53.1 中回退相关可疑改动。

**「影响与应对」** 在 Debian 上，anacron 由 cron 或 systemd 定时器每小时以 root 身份触发，并预配置执行系统的每日任务；因此，只要安装了受影响版本，后门载荷就可能在无需用户手动调用的情况下获得 root 执行机会，风险不限于主动运行 anacron 的场景。管理员应核对已安装版本是否落在 2.3-46 至 2.3-53 区间，并在 Debian 给出修复前评估是否暂停该定时任务；现有来源未提及已发布的修复版本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tenable.com/blog/cve-2026-159651-frequently-asked-questions-about-the-anacron-supply-chain-backdoor">CVE-2026-159651: anacron backdoor FAQ ( Debian , Kali...) | Tenable</a></li>
<li><a href="https://www.securitylab.ru/news/585910.php">Одна строчка про ошибку открывала root. Google раскрыла бэкдор...</a></li>
<li><a href="https://manpages.debian.org/anacron">anacron (8) — anacron — Debian trixie — Debian Manpages</a></li>
<li><a href="https://packages.debian.org/stable/admin/anacron">Debian -- Details of package anacron in trixie</a></li>

</ul>
</details>

**标签**: `#Debian`, `#supply chain security`, `#backdoor`, `#root privilege`, `#anacron`

---

<a id="item-tech-news-2"></a>
### [Freenet 1.0 发布](https://freenet.org/about/news/freenet-1-0/) ⭐️ 7.0/10

Freenet 1.0 已发布，这是该去中心化隐私网络的新主版本。社区讨论指出，新实现使用 Rust 重写，而早期同名项目后来改名为 Hyphanet、原实现基于 Java；现有材料未提供详细的功能或兼容性清单。

hackernews · theanonymousone · 12月25日 18:01 · [社区讨论](https://news.ycombinator.com/item?id=51052051)

**「背景」** Freenet 项目的历史可追溯到 2000 年起持续开发的 Hyphanet；2008 年发布的 Freenet 0.7 曾进行一次大改写并引入 darknet 模式。社区评论称，旧版后来改名为 Hyphanet，而当前以 Freenet 名义发布的 1.0 是改用 Rust 的新实现；Hyphanet 官网也仍提供 Locutus 与 Freenet/Hyphanet 的安装指引。

**「影响」** 一位用户报告，运行 \`freenet service uninstall\` 并关闭 macOS 应用后进程仍在运行，且需要手动删除 root 所有的符号链接；节点运营者在停止共享或卸载时应预留清理步骤。

**「社区讨论」** 评论围绕匿名性是否是 Freenet 的核心卖点展开：有人认为若匿名性不强，它相对现有互联网缺乏独特价值，也有人强调匿名同时支撑言论自由与滥用内容。另有用户报告卸载残留和 root 符号链接问题，并有人提到 WebAssembly 宿主 ABI 碎片化会增加工具链适配成本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Hyphanet">Hyphanet - Wikipedia</a></li>
<li><a href="https://www.hyphanet.org/">Hyphanet</a></li>

</ul>
</details>

**标签**: `#Freenet`, `#decentralized networks`, `#privacy`, `#open source`, `#Rust`

---

<a id="item-tech-news-3"></a>
### [《The Grug Brained Developer》引发软件复杂性讨论](https://grugbrain.dev/) ⭐️ 7.0/10

Hacker News 上出现对 2022 年随笔《The Grug Brained Developer》的讨论，内容围绕如何避免和管理软件复杂性。文章总结的是一组务实的软件工程经验，核心立场是复杂性非常糟糕，开发者应主动识别并控制它。它不是新发布的产品或版本更新，而是对既有开发实践的再讨论。

hackernews · tosh · 12月25日 13:35 · [社区讨论](https://news.ycombinator.com/item?id=51049398)

**「背景」** 《The Grug Brained Developer》是 2022 年的一篇软件工程随笔，以“grug brained”（穴居人脑）的自嘲口吻讲开发实践，中心论点是复杂性对项目“非常非常糟糕”。它并非新发布的产品或事件，而是开发者社区广泛讨论的旧文，因此这次讨论更像是在重温其关于控制复杂性的建议。

**「社区讨论」** 有评论者表示自己遵循“复杂性非常、非常糟糕”和“表达复杂性原则”，并建议在写代码时设想五年后维护者能否读懂，在毫秒级效率不关键时优先简单、明确。也有评论者提出不同看法：许多“意大利面式”代码库恰恰源于过多简单增量改动、抽象和架构不足，而非抽象过度。

**标签**: `#software complexity`, `#software engineering`, `#programming practices`, `#developer culture`

---

<a id="item-tech-news-4"></a>
### [NixOS 用户报告发现伪装成 Nix 更新服务的后门](https://discourse.nixos.org/t/found-a-backdoor-on-my-nixos-laptop-disguised-as-a-nix-update-service/80793) ⭐️ 7.0/10

NixOS 论坛出现一篇用户报告，称其笔记本电脑上发现了一个伪装成 Nix 更新服务的后门。现有材料没有提供可独立验证的恶意样本、感染链或影响范围，因此这目前只能视为用户自述的安全事件，不能据此认定 NixOS 或 Nix 官方渠道已被入侵。

hackernews · aendruk · 12月25日 14:59 · [社区讨论](https://news.ycombinator.com/item?id=51050196)

**「背景」** NixOS 通过声明式系统配置管理软件包和 systemd 服务，但用户主目录中的文件并不因此自动受到同等约束。据相关报道，此次事件中的 12MB Go 后门伪装成 nix-update.service，实为定制版 ligolo-ng，正暴露了主目录这一安全盲区。

**「影响」** 这起报告的实际影响取决于恶意程序如何进入系统：如果它来自用户自行运行的安装脚本或第三方二进制，NixOS 的声明式配置和 Nix store 校验不会自动覆盖 Nix store 之外的可执行文件与服务，用户需要单独审计这些内容。

**「社区讨论」** 评论者质疑该后门是否与 NixOS 有关：wint3rmute 指出，静态链接的 Go 二进制同样可以感染其他 Linux 系统，tiffanyh 也追问是否有人明确证明这是 NixOS 独有的问题。cromka 则把矛头指向广泛存在的 curl \| sh 安装习惯，认为这类做法把供应链风险带进了 Linux 生态。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://daily.steinslab.io/en/events/2026-12-26-nixos-backdoor-nix-update-service/">A Disguised Backdoor on a NixOS Laptop: Where Did It Go Wrong?</a></li>

</ul>
</details>

**标签**: `#supply-chain-security`, `#NixOS`, `#Linux malware`, `#install scripts`, `#security incident`

---

<a id="item-tech-news-5"></a>
### [日本数字厅系统遭非法访问，约 30 万人信息或外泄](https://www.digital.go.jp/press/20261225_01) ⭐️ 7.0/10

日本数字厅 12 月 25 日称，其运营的 Mynaportal 电子申请系统和法人设立一站式服务遭外部非法访问，约 30 万人的姓名、住址等信息可能外泄，其中涉及约 9000 人的个人编号和 1.1 万人的账户号码。该厅 12 月 19 日检测到异常，当天停用相关服务；目前尚未确认出现二次损害，服务争取明年 1 月尽早恢复。数字厅表示，上述数字可能随调查变动。

telegram · zaihuapd · 12月25日 09:10

**「背景」** Mynaportal 是日本数字厅运营的在线行政手续门户，与个人编号（My Number）制度配套使用；法人设立一站式服务则用于企业设立等相关手续。这两类系统集中处理身份与账户信息，一旦遭非法访问，姓名、住址、个人编号和账户号码等数据可能同时暴露。

**「服务中断与信息外泄风险」** 数字厅自 12 月 19 日检测到异常起停用相关系统，在此期间，需要通过 Mynaportal 办理线上行政手续或使用法人设立一站式服务的用户无法完成申请，数字厅表示力争明年 1 月尽早恢复。可能受影响者约 30 万人，其中还涉及约 9000 人的个人编号和 1.1 万人的账户号码，相关用户需警惕身份冒用及借此事由的钓鱼联系；数字厅称目前尚未确认二次损害，上述数字也可能随调查变动。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.itmedia.co.jp/enterprise/articles/2612/25/news090.html">マイナポータル関连システムに不正アクセス、约30万人分漏えいか 中断...</a></li>
<li><a href="https://news.web.nhk/newsweb/na/nd-20261225de97443">マイナポータル不正アクセス 约30万人分 情报漏えいか | NHKニュース</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#data breach`, `#Japan digital government`, `#MyNumber`, `#incident response`

---
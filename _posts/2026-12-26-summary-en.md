---
layout: default
title: "Horizon Summary: 2026-12-26 (EN)"
date: 2026-12-26
lang: en
---

> From 29 items, 5 important content pieces were selected

---

**Technology News**
1. [Google reports backdoor in Debian anacron package](#item-tech-news-1) ⭐️ 8.0/10
2. [Freenet 1.0 Debuts as Rust Rewrite, With Anonymity and Install Questions](#item-tech-news-2) ⭐️ 7.0/10
3. [The Grug Brained Developer: Pragmatic Advice on Software Complexity](#item-tech-news-3) ⭐️ 7.0/10
4. [NixOS user reports backdoor disguised as Nix update service](#item-tech-news-4) ⭐️ 7.0/10
5. [Japan Digital Agency reports Mynaportal breach affecting about 300,000](#item-tech-news-5) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Google reports backdoor in Debian anacron package](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

Google&\#x27;s security team says it found a backdoor in Debian&\#x27;s anacron package affecting versions 2.3-46 through 2.3-53 that can be used to run a specific 4 KB payload with root privileges. The team says the backdoor has been present since December 2025, hidden in a bug-fix change, and that it verified the backdoor locally before notifying Debian on December 23. The payload&\#x27;s contents are unknown and are suspected to load additional code. The report does not identify a threat actor or describe how the package was compromised.

telegram · zaihuapd · Dec 25, 04:40

**「Background」** Anacron is a periodic job scheduler for machines that are not always running, so a compromise in the package can affect scheduled maintenance even when cron is inactive. The oss-security disclosure describes the backdoor as present in upstream anacron, and Tenable tracks it as CVE-2026-159651 while noting that Debian stable and Ubuntu LTS are not affected. SecurityLab reports that Debian reverted the suspicious changes in anacron 2.3-53.1.

**「Exposure and action」** Because anacron is preconfigured to run Debian&\#x27;s daily jobs and is activated hourly by cron or a systemd timer, the affected package is a routinely executed root-level component rather than an optional user application. Administrators should inventory systems running versions 2.3-46 through 2.3-53 and watch for Debian remediation, since the source does not identify a fixed release.

<details><summary>References</summary>
<ul>
<li><a href="https://www.tenable.com/blog/cve-2026-159651-frequently-asked-questions-about-the-anacron-supply-chain-backdoor">CVE-2026-159651: anacron backdoor FAQ ( Debian , Kali...) | Tenable</a></li>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/24/12">oss - security - backdoor in upstream anacron since Dec 2025</a></li>
<li><a href="https://www.securitylab.ru/news/585910.php">Одна строчка про ошибку открывала root. Google раскрыла бэкдор...</a></li>
<li><a href="https://manpages.debian.org/anacron">anacron (8) — anacron — Debian trixie — Debian Manpages</a></li>
<li><a href="https://packages.debian.org/stable/admin/anacron">Debian -- Details of package anacron in trixie</a></li>

</ul>
</details>

**Tags**: `#Debian`, `#supply chain security`, `#backdoor`, `#root privilege`, `#anacron`

---

<a id="item-tech-news-2"></a>
### [Freenet 1.0 Debuts as Rust Rewrite, With Anonymity and Install Questions](https://freenet.org/about/news/freenet-1-0/) ⭐️ 7.0/10

Freenet 1.0 has been released as a new version of the long-running decentralized, privacy-oriented network, with community discussion identifying it as a Rust rewrite of the Freenet lineage. The older Java implementation was renamed Hyphanet, according to a commenter, and commenters questioned whether the new release provides strong anonymity.

hackernews · theanonymousone · Dec 25, 18:01 · [Discussion](https://news.ycombinator.com/item?id=51052051)

**「Background」** Freenet is a long-running project rather than a new network: Hyphanet has been under continuous development since 2000, and its Freenet 0.7 release in May 2008 was a major rewrite that added darknet operation. Hyphanet&\#x27;s site now points users looking for Locutus to Freenet/Hyphanet downloads, reflecting that the Freenet name has moved to the newer Locutus line.

**「Impact」** Users who install the macOS app may face a difficult removal process: one commenter reported that \`freenet service uninstall\` and closing the app did not stop the service, and that root-owned symlinks had to be removed manually.

**「Community Discussion」** Commenters questioned whether Freenet has a unique selling point without strong anonymity, while others clarified the lineage—the original Java Freenet became Hyphanet and the new codebase is a Rust rewrite—and reported an unexpectedly intrusive uninstall. A separate comment praised the WebAssembly-based platform but criticized host-specific Wasm ABIs for making toolchain support harder.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Hyphanet">Hyphanet - Wikipedia</a></li>
<li><a href="https://www.hyphanet.org/">Hyphanet</a></li>

</ul>
</details>

**Tags**: `#Freenet`, `#decentralized networks`, `#privacy`, `#open source`, `#Rust`

---

<a id="item-tech-news-3"></a>
### [The Grug Brained Developer: Pragmatic Advice on Software Complexity](https://grugbrain.dev/) ⭐️ 7.0/10

The Grug Brained Developer is a 2022 essay that offers pragmatic software-engineering lessons about avoiding and managing complexity. It is not a new product or release; the Hacker News discussion revisits the essay&\#x27;s guidance for working developers. The essay&\#x27;s focus is on avoiding and managing complexity in everyday software work.

hackernews · tosh · Dec 25, 13:35 · [Discussion](https://news.ycombinator.com/item?id=51049398)

**「Background」** Published in 2022, The Grug Brained Developer is an essay in a recurring software-engineering debate about where complexity comes from: too many layers of abstraction versus too little structure. Its “grug-brained” caveman persona is a rhetorical frame for practical advice about keeping code simple and explicit.

**「Impact」** For developers, the essay&\#x27;s practical consequence is a maintainability test: one commenter says they ask juniors to imagine the code being debugged and extended five years later, after its original author has moved on.

**「Community Discussion」** Commenters largely endorse the essay&\#x27;s anti-complexity message, but vnorilo disputes the usual diagnosis, arguing that many spaghetti codebases come from too little abstraction and architecture rather than too much. Another commenter recommends the essay as the first thing a junior programmer should read at a new company.

**Tags**: `#software complexity`, `#software engineering`, `#programming practices`, `#developer culture`

---

<a id="item-tech-news-4"></a>
### [NixOS user reports backdoor disguised as Nix update service](https://discourse.nixos.org/t/found-a-backdoor-on-my-nixos-laptop-disguised-as-a-nix-update-service/80793) ⭐️ 7.0/10

A NixOS user reports finding a backdoor on their laptop disguised as a Nix update service in a NixOS Discourse post. The available discussion does not establish that the compromise is specific to NixOS or that it came through official Nix channels; commenters note that a statically linked Go binary could run on other Linux systems and may have arrived through an install script or third-party package. No version, package name, or independent confirmation of the infection is provided.

hackernews · aendruk · Dec 25, 14:59 · [Discussion](https://news.ycombinator.com/item?id=51050196)

**「Background」** NixOS is built around declarative system configuration, which is meant to make services explicit and reproducible. That model does not automatically cover binaries a user places and runs from their home directory; a secondary write-up described the reported 12MB Go backdoor disguised as \`nix-update.service\` as a customized ligolo-ng variant, making the home directory the relevant blind spot.

**「Impact」** NixOS users should treat the report as an endpoint compromise of unconfirmed origin rather than evidence that official Nix update channels were breached. One suggested mitigation in the thread is to restrict execution to Nix-store binaries with explicit exceptions, but no one demonstrates that this would have stopped the reported backdoor.

**「Community discussion」** Commenters pushed back on reading the incident as a NixOS vulnerability, with wint3rmute and tiffanyh arguing that a statically linked Go binary could compromise any Linux distribution and that the user may have installed the malicious software themselves. cromka instead blamed the broader norm of piping remote install scripts into a shell, while others asked whether compromises are increasingly coming from agent proxies or traditional package repositories.

<details><summary>References</summary>
<ul>
<li><a href="https://daily.steinslab.io/en/events/2026-12-26-nixos-backdoor-nix-update-service/">A Disguised Backdoor on a NixOS Laptop: Where Did It Go Wrong?</a></li>

</ul>
</details>

**Tags**: `#supply-chain-security`, `#NixOS`, `#Linux malware`, `#install scripts`, `#security incident`

---

<a id="item-tech-news-5"></a>
### [Japan Digital Agency reports Mynaportal breach affecting about 300,000](https://www.digital.go.jp/press/20261225_01) ⭐️ 7.0/10

Japan&\#x27;s Digital Agency said on Dec. 25 that unauthorized external access hit its Mynaportal e-application system and the corporate establishment one-stop service, potentially exposing the names and addresses of about 300,000 people. The agency said the exposed data may include MyNumber identifiers for about 9,000 people and account numbers for about 11,000 people. It detected the anomaly on Dec. 19 and suspended the services that day; it has not confirmed secondary damage and aims to restore service as early as January, with the figures subject to change as the investigation continues.

telegram · zaihuapd · Dec 25, 09:10

**「Background」** Mynaportal is the Japanese government&\#x27;s online portal for electronic administrative applications, including procedures linked to the MyNumber national identification system. The corporate establishment one-stop service is a separate Digital Agency system used for company-formation paperwork.

**「Impact」** The service suspension blocks users from completing Mynaportal e-applications and corporate establishment procedures until the agency restores them, with early January targeted. Because the potentially exposed records include about 9,000 MyNumber identifiers and 11,000 account numbers, affected users should watch for phishing or misuse that references those identifiers, not just their names and addresses.

<details><summary>References</summary>
<ul>
<li><a href="https://www.itmedia.co.jp/enterprise/articles/2612/25/news090.html">マイナポータル関連システムに不正アクセス、約30万人分漏えいか 中断...</a></li>
<li><a href="https://news.web.nhk/newsweb/na/nd-20261225de97443">マイナポータル不正アクセス 約30万人分 情報漏えいか | NHKニュース</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#data breach`, `#Japan digital government`, `#MyNumber`, `#incident response`

---
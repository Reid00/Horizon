---
layout: default
title: "Horizon Summary: 2026-12-23 (EN)"
date: 2026-12-23
lang: en
---

> From 41 items, 13 important content pieces were selected

---

**Technology News**
1. [SpaceX catches Starship and Super Heavy on Flight 16](#item-tech-news-1) ⭐️ 9.0/10
2. [SGLang v1.0.1 adds model support and requires PyTorch 2.15](#item-tech-news-2) ⭐️ 8.0/10
3. [Samba patches CVE-2026-125632, a CVSS 9.8 memory-disclosure flaw](#item-tech-news-3) ⭐️ 8.0/10
4. [OpenWrt 25.12.7 fixes 13-year-old uhttpd root command execution flaw](#item-tech-news-4) ⭐️ 8.0/10
5. [Anthropic&\#x27;s crypto-notes examine verifiable cryptographic lower bounds](#item-tech-news-5) ⭐️ 7.0/10
6. [Aurora Silicon opens beta for Linux on Apple M1–M6](#item-tech-news-6) ⭐️ 7.0/10
7. [Git 2.98 released, jumping from 2.56.1 to pave way for 3.0](#item-tech-news-7) ⭐️ 7.0/10
8. [MiniMax claims M4 completed million-gate chip flow, partners with EDA firms](#item-tech-news-8) ⭐️ 7.0/10
9. [Kansas Declares Emergency After AI Cyberattack Forces Unemployment System Offline](#item-tech-news-9) ⭐️ 7.0/10
10. [SemiAnalysis: Inner Mongolia Has 34GW Committed Data-Center Capacity, 4GW Delivered](#item-tech-news-10) ⭐️ 7.0/10

**Financial News**
1. [Insurers&\#x27; 2027 outlook: lower disaster losses, soaring war-risk premiums](#item-finance-news-1) ⭐️ 7.0/10
2. [US Congress passes Death Bets Act](#item-finance-news-2) ⭐️ 7.0/10
3. [S&amp;P cuts Nvidia long-term credit rating to AA- with negative outlook](#item-finance-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [SpaceX catches Starship and Super Heavy on Flight 16](https://www.space.com/news/live/spacex-starship-flight-16-live-updates-december-22-2026-starship-launch-double-landing-attempt) ⭐️ 9.0/10

SpaceX&\#x27;s Starship Flight 16 launched from Starbase on Dec. 21 and, by Dec. 22, returned both stages for tower catches, according to the supplied account. The Super Heavy booster, powered by 33 Raptor engines, performed hot staging and was caught by the second launch tower&\#x27;s arms; the Starship upper stage deployed 24 Starlink V3 satellites, spent about 22 hours in space, then reentered and was also caught. The account describes this as the first complete recovery of an orbital launch system and the first V3 booster to launch and return.

hackernews · iamronaldo · Dec 22, 19:46 · [Discussion](https://news.ycombinator.com/item?id=51012156)

**「Background」** Starship is SpaceX’s two-stage launch system, consisting of a Super Heavy booster and a Starship upper stage. Orbital rockets have traditionally been expendable, with spent stages discarded after launch; recovering both stages is the step that separates a fully reusable launcher from earlier partial-reuse designs.

**「What full recovery still has to prove」** The concrete payoff for satellite operators depends on reflight, not on the catch itself: the source reports both the V3 booster and the ship were recovered, but not that either vehicle has flown a second time, so the cost-per-kilogram gains commenters anticipate remain contingent on refurbishment and turnaround. What the mission did demonstrate operationally is a single flight that deployed 24 Starlink V3 satellites and returned both stages, making launch cadence and reuse intervals the variables to watch rather than propellant cost.

**「Community discussion」** Commenters focused on whether full reuse can translate into low cost to low Earth orbit; one estimate put propellant at about $1 million for a roughly 60,000 kg payload, or about $17/kg on a fuel-only basis, while stressing that operations and reliability costs remain unresolved. Others described the catch as a historic first and noted that the 33-engine booster design was initially controversial, citing the Soviet N1.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/List_of_Starship_launches">List of Starship launches - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#SpaceX Starship`, `#reusable launch`, `#aerospace engineering`, `#spaceflight economics`, `#Hacker News discussion`

---

<a id="item-tech-news-2"></a>
### [SGLang v1.0.1 adds model support and requires PyTorch 2.15](https://github.com/sgl-project/sglang/releases/tag/v1.0.1) ⭐️ 8.0/10

SGLang v1.0.1, a release incorporating 2,256 pull requests from 485 contributors, adds support for a long list of new LLM, VLM, rerank, diffusion, and VLA models, including Qwen4-35B-A3B, Mistral-Large-4, and Nemotron 3.5 variants. It moves to PyTorch 2.15 for CUDA 13.4 and adds features such as training-free middle-layer looping, NVFP4 online quantization for dense models, and direct loading of community GGUF and ComfyUI FP8 files for image and video models. The release notes report performance gains on specific hardware, including faster Kimi-K3.1 prefill on GB300 and roughly doubled DeepSeek-V4.1-Flash prefill on AMD MI355X for 128K-token prompts.

github · Fridge003 · Dec 22, 05:08

**「Background」** SGLang is an open-source serving framework for large language and multimodal models, packaging model integrations, runtime optimizations, and deployment images for multiple hardware platforms. Its releases are organized around supported models, inference features, and platform-specific containers, which is the context for the changes in v1.0.1.

**「Upgrade impact」** Users upgrading must install with \`--prerelease=allow\` and the CUDA 13.4 PyTorch extra index, and must use the reorganized Docker repositories: AMD images moved to \`lmsysorg/sglang-rocm\`, while nightly builds are now separate from releases.

**Tags**: `#SGLang`, `#LLM inference`, `#open source`, `#model support`, `#release`

---

<a id="item-tech-news-3"></a>
### [Samba patches CVE-2026-125632, a CVSS 9.8 memory-disclosure flaw](https://www.samba.org/samba/security/CVE-2026-125632.html) ⭐️ 8.0/10

Samba released versions 4.25.4, 4.24.11, and 4.23.15 to fix CVE-2026-125632, a CVSS 9.8 vulnerability affecting all versions since 3.4.0. An unauthenticated attacker can read up to 8 KiB of server memory per request, potentially exposing password hashes and enabling domain-controller compromise. Setting &quot;restrict anonymous = 2&quot; only blocks anonymous attacks, and passwords already exposed remain valid after the update, so administrators who suspect compromise should change them.

telegram · zaihuapd · Dec 22, 06:31

**「Context」** Samba is an open-source implementation of the SMB file-sharing protocol that can also serve as an Active Directory domain controller, so memory-handling bugs in its network service can expose authentication material rather than only file data. The newly fixed flaw is present in every Samba release since 3.4.0, according to the advisory.

**「Impact」** Administrators running affected Samba versions should upgrade to one of the fixed releases and rotate credentials that may have been exposed; the anonymous-access restriction is not a complete mitigation.

**Tags**: `#Samba`, `#CVE-2026-125632`, `#security vulnerability`, `#credential theft`, `#open source`

---

<a id="item-tech-news-4"></a>
### [OpenWrt 25.12.7 fixes 13-year-old uhttpd root command execution flaw](https://thehackernews.com/2026/12/openwrt-patches-13-year-old-router-web.html) ⭐️ 8.0/10

OpenWrt has released 25.12.7 to fix a CVSS 9.8 vulnerability in uhttpd that lets anyone who can reach the router&\#x27;s web interface execute commands as root without logging in. The project says the vulnerable code dates to 2013 and affects all versions that include uhttpd-mod-ubus. Exploitation requires network access to the web interface, which the default firewall does not expose to the internet, and root execution has been demonstrated on only one build. OpenWrt 24.10 is end-of-life and has no dedicated fix.

telegram · zaihuapd · Dec 22, 11:40

**「Background」** OpenWrt uses uhttpd as the lightweight web server behind its LuCI web interface, and the uhttpd-mod-ubus module lets browser clients reach ubus, OpenWrt&\#x27;s system-wide message bus, over HTTP. The project says the vulnerable code path dates to 2013 and that every build shipping uhttpd-mod-ubus is affected.

**「Who needs to act」** Anyone running a build that includes uhttpd-mod-ubus should move to 25.12.7, and devices still on the end-of-life 24.10 series will not receive a dedicated fix, so they must move to a supported release to get the patch. Exposure is bounded by reachability: the default firewall blocks the web interface from the internet, but on a flat LAN, or wherever the UI has been exposed, an attacker who can reach it needs no credentials to run commands as root.

**Tags**: `#OpenWrt`, `#uhttpd`, `#security vulnerability`, `#router firmware`, `#remote code execution`

---

<a id="item-tech-news-5"></a>
### [Anthropic&\#x27;s crypto-notes examine verifiable cryptographic lower bounds](https://github.com/anthropics/crypto-notes) ⭐️ 7.0/10

Anthropic has published a GitHub repository called crypto-notes, a collection of cryptography notes that Hacker News commenters discussed in terms of verifiable lower bounds for cryptographic functions. One commenter quotes a theorem describing a public-key encryption scheme that takes n gates to use and more than n\(log n\)^c gates to break, while noting that the example is too weak for cryptography. The repository is a set of notes rather than an announced deployed system, and commenters cautioned that some material may be &quot;crackpottery&quot; and that its overall significance is unclear.

hackernews · madars · Dec 22, 19:56 · [Discussion](https://news.ycombinator.com/item?id=51012335)

**「Background」** Anthropic&\#x27;s repository describes itself as rough notes and working ideas related to cryptography research, not a finished paper or library. The HN thread discusses whether the material can provide verifiable lower bounds for cryptographic functions—proofs that a scheme cannot be broken below a given cost—a longstanding goal because practical public-key systems currently rely on unproven hardness assumptions.

**「Research notes, not a break」** Security teams should treat the repository as rough working notes rather than a validated attack on deployed encryption; the project itself describes the material as rough notes and working ideas. WIRED reported that the research appears to affect systems that could power post-quantum cryptography, not the encryption widely used today, so it does not by itself justify changing current cryptographic deployments.

**「Community discussion」** Commenters focused on whether the notes represent meaningful progress: one described the approach as close to learning parity with noise and issued a possible-crackpottery warning, while another said the included index was bare and built a searchable full-text index with Gemini. A separate commenter shared a summary of 187 of the 221 notes, indicating the collection&\#x27;s size but not resolving the technical dispute.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/anthropics/crypto-notes">GitHub - anthropics/ crypto - notes · GitHub</a></li>
<li><a href="https://github.com/anthropics/crypto-notes">GitHub - anthropics/ crypto - notes · GitHub</a></li>
<li><a href="https://www.wired.com/story/anthropic-lattice-post-quantum-encryption-research/">Relax, Anthropic Probably Didn’t Break Encryption. | WIRED</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#AI-assisted research`, `#Anthropic`, `#public-key encryption`, `#GitHub`

---

<a id="item-tech-news-6"></a>
### [Aurora Silicon opens beta for Linux on Apple M1–M6](https://aurorasilicon.org/) ⭐️ 7.0/10

Aurora Silicon has opened a beta of its Linux support for Apple Silicon Macs from M1 through M6, according to its beta announcement. The release is a beta rather than a final product, and the supplied material does not specify supported models, installation requirements, or feature completeness. Community testers report running alpha builds on an M1 Air, M4 Air, M5 Max MacBook Pro, and M6 Mac Mini; one calls the result daily drivable, while another says setup was not painless and that M3 models are not yet good for gaming.

hackernews · jgoyvaerts · Dec 22, 13:38 · [Discussion](https://news.ycombinator.com/item?id=51006486)

**「Background」** Linux support on Apple Silicon has depended heavily on the Asahi Linux project, which did the early work to make the hardware usable under Linux. Aurora Silicon&\#x27;s public beta is built on Asahi Linux and installs Linux alongside macOS without requiring a virtual machine, according to MacRumors. Aurora also says its installers adapt the kernel and drivers for the Mac&\#x27;s display, speakers, and Wi-Fi.

**「Impact」** For developers and users evaluating Linux on Apple Silicon, the beta provides an M1–M6 target to test, but the reported rough edges—patch-dependent setup and weak M3 gaming performance—mean it should not yet be treated as a frictionless macOS replacement.

**「Community Discussion」** Commenters debate the project&\#x27;s Omarchy base—one says they will not touch anything built on Omarchy and will wait for other forks with M5 support, while another credits Omarchy with raising the bar for hardware support—and one argues that Asahi Linux&\#x27;s no-LLM-code stance has left it behind. Testers also report daily-drivable use across several M1–M6 machines, alongside a non-painless M6 Mac Mini setup and weaker M3 gaming performance.

<details><summary>References</summary>
<ul>
<li><a href="https://aurorasilicon.org/">Aurora Silicon | Linux and Windows on Apple Silicon</a></li>
<li><a href="https://www.macrumors.com/2026/12/22/linux-beta-supports-macbook-neo-and-m6/">New Linux Beta Supports MacBook Neo and M 6 Macs - MacRumors</a></li>

</ul>
</details>

**Tags**: `#Linux`, `#Apple Silicon`, `#hardware support`, `#open source`, `#Aurora Silicon`

---

<a id="item-tech-news-7"></a>
### [Git 2.98 released, jumping from 2.56.1 to pave way for 3.0](https://blog.github.com/open-source/git/highlights-from-git-2-98/) ⭐️ 7.0/10

Git 2.98 is out, improving push performance for large repositories and performance for repositories that share objects through alternates. The release contains 707 non-merge commits and adds a \`git history squash\` subcommand. Its version number jumps from 2.56.1 to 2.98 to signal that Git 3.0 is approaching; under the current plan, 2.99 will be followed by 3.0, which will make SHA-256 and reftable the defaults for new repositories and require Rust to build from source, with no date set.

telegram · zaihuapd · Dec 22, 05:53

**「Background」** Git has remained on the 2.x series, and the source presents 2.98 as a release whose unusually high number is meant to signal that 3.0 is approaching, with 2.99 planned before it. The stated 3.0 plan would change new-repository defaults to SHA-256 and reftable and require Rust for source builds, but no date is given.

**「Impact」** Developers pushing to large repositories or relying on alternates should see the release&\#x27;s performance gains, while anyone building Git from source should track the planned Rust requirement as a Git 3.0 migration item rather than a 2.98 change.

**Tags**: `#Git`, `#version control`, `#open source`, `#performance`, `#release`

---

<a id="item-tech-news-8"></a>
### [MiniMax claims M4 completed million-gate chip flow, partners with EDA firms](https://mp.weixin.qq.com/s/L3OVsCe4ocYAH7yqVM5isg) ⭐️ 7.0/10

MiniMax announced on Dec. 22 strategic partnerships with four Chinese EDA companies: Huada Jiutian on a chip-design agent, Primarius and Hongxin Weina on analog and digital chip design respectively, and Xinhe Semiconductor on packaging. The company also claimed its M4 model used seven domestic EDA tools to take a million-gate accelerator from RTL to a 55 nm layout and pass FPGA verification. MiniMax said the design has not yet been taped out or signed off, and no independent verification was provided.

telegram · zaihuapd · Dec 22, 10:15

**「Background」** MiniMax had already connected more than 10 domestic EDA tools into its model training environment with support from Huada Jiutian, according to ITHome, allowing the model to learn from actual run logs, simulation results, and verification reports. That earlier integration provides the basis for the announced seven-tool, million-gate RTL-to-55 nm layout flow.

**「Impact」** The partnerships point to tighter integration between MiniMax&\#x27;s models and specific toolchains: Empyrean for design agents, Primarius and Giga Design Automation for analog and digital design, and Xpeedic for packaging, with MiniMax saying circuit engineering was folded into M4&\#x27;s reinforcement-learning training. Because the million-gate accelerator result stops at 55 nm layout and FPGA verification without tapeout signoff, design teams evaluating these flows would still need conventional signoff and silicon validation before treating agent-generated output as production-ready.

<details><summary>References</summary>
<ul>
<li><a href="https://www.ithome.com/1/045/673.htm">MiniMax 与四家国产 EDA ...</a></li>
<li><a href="https://www.globaltimes.cn/page/202612/1376711.shtml">China’s MiniMax signs cooperation deals with EDA ... - Global Times</a></li>
<li><a href="https://www.digitimes.com/news/a20261222PD237/design-minimax-eda-accelerator-55nm.html">MiniMax partners with four China-based EDA firms after M 4 completes...</a></li>

</ul>
</details>

**Tags**: `#AI for EDA`, `#chip design`, `#MiniMax`, `#LLM agents`, `#semiconductor`

---

<a id="item-tech-news-9"></a>
### [Kansas Declares Emergency After AI Cyberattack Forces Unemployment System Offline](https://content.govdelivery.com/attachments/KSOG/2026/12/21/file_attachments/3905562/EO%2026-08%20KDOL%20Cyberattack%20Response%20Executed.pdf) ⭐️ 7.0/10

Kansas Governor Laura Kelly declared a disaster emergency on Dec. 21 and signed an executive order that temporarily relaxed the deadline for filing unemployment claims after an AI-related cyberattack forced the state&\#x27;s unemployment insurance system offline. The state labor department said Social Security numbers and bank account information of claimants who filed between July 1, 2018, and Dec. 9, 2026, may have been exposed; the attack has been contained, but no full restoration date has been set. The executive order states that unemployment systems in more than 30 states have been affected by attacks of this kind. The report did not provide technical details about the attack or independently verify the 30-state scope.

telegram · zaihuapd · Dec 22, 12:01

**「Background」** Kansas administers unemployment insurance through the Kansas Department of Labor, so taking that system offline interrupts claim filing and benefit processing for state residents. The Dec. 21 executive order temporarily relaxes the normal deadline for retroactive claims, and the state says the same attack pattern has affected unemployment systems in more than 30 states; the supplied account does not explain what made the attack &quot;AI&quot; enabled.

**「Impact」** People who claimed benefits during the stated period face potential exposure of their Social Security numbers and bank account information, and the relaxed filing deadline gives affected claimants more time to submit claims while system restoration continues.

<details><summary>References</summary>
<ul>
<li><a href="https://www.alexjoneslive.com/2026/12/22/wave-of-cyberattacks-strikes-31-states-sends-kansas-into-state-of-disaster/">Wave Of Cyberattacks Strikes 31 States , Sends Kansas Into State Of...</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#AI-enabled attack`, `#government systems`, `#data breach`, `#unemployment insurance`

---

<a id="item-tech-news-10"></a>
### [SemiAnalysis: Inner Mongolia Has 34GW Committed Data-Center Capacity, 4GW Delivered](https://newsletter.semianalysis.com/p/chinas-west-texas-inside-inner-mongolias) ⭐️ 7.0/10

SemiAnalysis estimates that Inner Mongolia had about 34GW of committed data-center capacity as of November, including roughly 25GW in Ulaanqab, but only about 4GW delivered and another 4GW under construction. The firm expects operating capacity in the region to triple between 2026 and 2028. It identifies power delivery, not generation, as the main bottleneck: local generation is sufficient, but grid delivery is expected to be tight in 2027, and dedicated power facilities under construction are planned to support 7.6GW of load, still insufficient for all committed capacity.

telegram · zaihuapd · Dec 22, 13:43

**「Why Inner Mongolia」** Inner Mongolia — and Ulanqab in particular — has become China&\#x27;s fastest-growing AI data-center region, attracting buildouts with low construction costs, ample wind generation and little of the public opposition seen in other markets. SemiAnalysis&\#x27;s bottom-up model attributes roughly 25GW of the region&\#x27;s ~34GW committed total to Ulanqab alone, a figure the firm says exceeds any previously reported number.

**「Impact」** For developers and AI-infrastructure planners, the 34GW commitment figure is not a near-term supply guarantee: project schedules are likely to be set by grid connections and dedicated power buildout, with 2027 supply expected to be tight.

<details><summary>References</summary>
<ul>
<li><a href="https://newsletter.semianalysis.com/p/chinas-west-texas-inside-inner-mongolias">China’s West Texas: Inside Inner Mongolia ’s 34 GW Datacenter Market</a></li>
<li><a href="https://picx.dev/news/rw61IH">SemiAnalysis : Inner Mongolia is China&#x27;s fastest-growing AI data ...</a></li>

</ul>
</details>

**Tags**: `#data centers`, `#AI infrastructure`, `#power constraints`, `#China`, `#SemiAnalysis`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Insurers&\#x27; 2027 outlook: lower disaster losses, soaring war-risk premiums](https://www.cnbc.com/2026/12/22/insurers-outlook-hurricanes-war-el-nino.html) ⭐️ 7.0/10

Swiss Re Institute estimates global insured losses from natural disasters fell to $90 billion in 2026 from $112 billion in 2025 — the first time below $100 billion in seven years — while Aon reported that war-risk premiums for certain high-risk vessels in the Strait of Hormuz reached 7.5% to 12.5% of a ship&\#x27;s value in exceptional cases, up from a typical 0.15% to 0.25% before the Middle East conflict escalated.

rss · CNBC Finance · Dec 22, 05:53

**「Background」** The relatively mild 2026 catastrophe year followed an unusually quiet North Atlantic hurricane season, and Swiss Re Institute&\#x27;s $90 billion insured-loss estimate compares with $112 billion in 2025, the first sub-$100 billion total in seven years.

**「Impact」** Businesses in much of Asia-Pacific may get lower commercial insurance rates and broader coverage in 2027 as competition and capacity persist, but a major typhoon or flood—or a strong El Niño—could change that outlook.

<details><summary>References</summary>
<ul>
<li><a href="https://www.artemis.bm/news/insured-catastrophe-losses-set-to-fall-under-100bn-in-2026-first-time-in-seven-years-swiss-re/">Insured catastrophe losses set to fall under $100bn in 2026 , first time...</a></li>
<li><a href="https://watchers.news/2026/12/22/wmo-forecasts-january-peak-for-el-nino-with-very-strong-conditions-through-march/">WMO forecasts January peak for El Niño , with very... - The Watchers</a></li>

</ul>
</details>

**Tags**: `#insurance`, `#catastrophe risk`, `#war-risk premiums`, `#reinsurance`, `#Asia-Pacific`

---

<a id="item-finance-news-2"></a>
### [US Congress passes Death Bets Act](https://www.bbc.co.uk/news/articles/c6y88941pj2vo) ⭐️ 7.0/10

The U.S. Congress passed the Death Bets Act on Dec. 21, barring CFTC-regulated prediction markets such as Kalshi and Polymarket from offering contracts tied to death, terrorism, assassination, war and U.S. military actions.

telegram · zaihuapd · Dec 22, 10:32

**「Background」** The Senate passed the same bill, S.4035, by voice vote on Nov. 19, before Congress completed passage on Dec. 21; the CFTC already had authority to block contracts deemed against the public interest, but the new law explicitly bars contracts on terrorism, assassination, war and U.S. military actions.

**「Impact」** CFTC-regulated prediction-market venues such as Kalshi and Polymarket US would have to stop offering contracts tied to death, terrorism, assassination, war, and U.S. military actions, narrowing their product offerings.

<details><summary>References</summary>
<ul>
<li><a href="https://next100xgems.io/news/death-bets-act-senate-s4035-kalshi-polymarket-what-it-bans">Senate passes DEATH BETS Act : bars war and death contracts</a></li>
<li><a href="https://polymarket.com/">Polymarket | The World’s Largest Prediction Market</a></li>
<li><a href="https://kalshi.com/">Kalshi - Prediction Market for Trading the Future</a></li>

</ul>
</details>

**Tags**: `#prediction markets`, `#US regulation`, `#CFTC`, `#Kalshi`, `#Polymarket`

---

<a id="item-finance-news-3"></a>
### [S&amp;P cuts Nvidia long-term credit rating to AA- with negative outlook](https://www.spglobal.com/ratings/en/regulatory/article/-/view/type/HTML/id/3679945) ⭐️ 7.0/10

A Telegram post citing S&amp;P Global Ratings says the agency cut Nvidia’s long-term issuer credit rating by one notch to AA- from AA on Dec. 22 and assigned a negative outlook, citing material weaknesses in internal controls, insufficient executive oversight and ongoing investigations. The post said Nvidia shares closed down 4.6% that day.

telegram · zaihuapd · Dec 23, 01:43

**「Background」** S&amp;P Global Ratings is a credit rating agency that publishes ratings on company debt; both AA and AA- denote a very strong ability to meet financial commitments, with AA- indicating somewhat greater credit risk.

**「Impact」** The post said S&amp;P warned that a further downgrade is possible if the investigations show severe damage to Nvidia’s reputation or business prospects, a risk for the company’s creditors.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/S&amp;P_Global_Ratings">S &amp; P Global Ratings - Wikipedia</a></li>
<li><a href="https://www.investing.com/news/stock-market-news/sp-downgrades-nvidia-by-one-notch-amid-governance-concerns-export-scrutiny-5100827">S &amp; P downgrades Nvidia by one notch amid governance concerns...</a></li>

</ul>
</details>

**Tags**: `#英伟达`, `#信用评级`, `#标普全球评级`, `#公司治理`, `#出口管制调查`

---
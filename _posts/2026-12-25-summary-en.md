---
layout: default
title: "Horizon Summary: 2026-12-25 (EN)"
date: 2026-12-25
lang: en
---

> From 31 items, 8 important content pieces were selected

---

**Technology News**
1. [Reported backdoor in anacron 2.3-46 through 2.3-53](#item-tech-news-1) ⭐️ 8.0/10
2. [Zero-click AirDrop exploit chain combines TLS bug and iOS flaws](#item-tech-news-2) ⭐️ 8.0/10
3. [Tencent Hunyuan open-sources Hy4.1 flash with 1M-token context](#item-tech-news-3) ⭐️ 8.0/10
4. [Dutch court reportedly orders Meta to halt smart-glasses sales](#item-tech-news-4) ⭐️ 7.0/10
5. [Arm Hackintosh runs macOS with a custom Metal driver for AMD RDNA3 GPUs](#item-tech-news-5) ⭐️ 7.0/10
6. [Nvidia reportedly plans to become a frontier AI model company](#item-tech-news-6) ⭐️ 7.0/10
7. [Microsoft plans native NVMe driver for Windows 11, claims 34% faster reads](#item-tech-news-7) ⭐️ 7.0/10

**Financial News**
1. [Reuters: Dreame Shelves 2027 Hong Kong IPO After State Funding Tightens, Turns to JD.com](#item-finance-news-1) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Reported backdoor in anacron 2.3-46 through 2.3-53](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

A backdoor reported in upstream anacron since December 2025 affects versions 2.3-46 through 2.3-53, according to community analysis of the oss-security post. Debian stable is reportedly unaffected because trixie ships anacron 2.3-43, while Debian testing and sid, Ubuntu 26.10, and Kali Linux are said to have shipped the compromised package. Commenters describe the payload as read from /tmp and limited to local privilege escalation, and note that anacron is installed by default on Ubuntu desktop and Debian testing.

hackernews · amlweems · Dec 24, 19:48 · [Discussion](https://news.ycombinator.com/item?id=51041924)

**「Background」** Anacron is a cron-like scheduler for machines that are not running continuously, such as laptops and desktops. The oss-security report says the backdoor was present in upstream anacron 2.3-46 through 2.3-53 and allowed an attacker to run a 4 KB payload matching a specific SHA-256 hash as root; the finding came from an audit of Debian packages.

**「Who needs to check and how」** Users of Debian testing/sid, Ubuntu 26.10 \(where a commenter notes anacron is installed by default on desktop\), the 27.04 dailies, and Kali should verify whether they have anacron 2.3-46 through 2.3-53 and upgrade; Debian stable is unaffected because trixie ships only 2.3-43. Detection is not as simple as looking for 4096-byte files in /tmp: a commenter&\#x27;s VM test found anacron appends mail headers, growing the payload file to roughly 4300 bytes, and suggested grepping /tmp/anacron-\* for the embedded string &\#x27;Message-ID:1\_LbOyJPOl\_kNlU008ZLv4k\_Uym-q9aY08ZfuTlk0B0=&\#x27; unless the file has already been deleted.

**「Community discussion」** Commenters questioned why a large change was merged into an old, stable package with no clear value, and what the target was given that the payload requires writing to /tmp. One user reported testing a harmless payload in a VM: anacron added mail headers, growing the file to about 4,300 bytes, so a 4,096-byte file search would miss it; they suggested a grep for a specific Message-ID string instead.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/24/12">oss - security - backdoor in upstream anacron since Dec 2025</a></li>

</ul>
</details>

**Tags**: `#open-source supply-chain`, `#security backdoor`, `#anacron`, `#Linux packaging`, `#local privilege escalation`

---

<a id="item-tech-news-2"></a>
### [Zero-click AirDrop exploit chain combines TLS bug and iOS flaws](https://calif.io/research/airdrop) ⭐️ 8.0/10

A security research post describes a zero-click AirDrop exploit chain affecting iOS users that combines a TLS bug with additional exploit primitives; commenters highlight a PDF viewer exploit and a possible sandbox escape as part of the chain. According to the discussion, Lockdown Mode prevents automatic file acceptance but the forged identity still works, so a request can appear to come from the user&\#x27;s own device or a contact. The supplied material does not establish whether the flaws were disclosed to Apple, patched, or independently reproduced.

hackernews · tech234a · Dec 24, 21:42 · [Discussion](https://news.ycombinator.com/item?id=51043148)

**「Background」** The chain hinges on AirDrop&\#x27;s sender-identity check: according to the research write-up, a TLS flaw lets an attacker&\#x27;s laptop impersonate the phone&\#x27;s owner, so AirDrop accepts and opens a PDF. The write-up describes a five-stage chain that then relies on a separate PDF-viewer bug, a sandbox escape, and a kernel exploit rather than on the TLS flaw alone.

**「AirDrop exposure」** The practical consequence for iOS users is that an unsolicited AirDrop transfer can start a five-stage, zero-click chain that the researcher says reaches kernel code execution, making receipt from unknown senders the exposure point. The supplied account does not identify a patched iOS version or CVE, so users cannot confirm a fix from it; disabling AirDrop receiving when it is not needed reduces that entry point.

**「Community discussion」** Commenters debated why iOS&\#x27;s PDF viewer remains a recurring exploit surface and whether it should be more isolated, with one noting that PDF exploits affect other platforms too but that combining one with AirDrop is especially dangerous. Another asked whether the researchers disclosed the three critical iOS exploits, including a sandbox escape, to Apple, and noted that Lockdown Mode stops automatic file acceptance but not the forged-identity effect.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=51043148">A full 0 - click AirDrop chain from a TLS bug | Hacker News</a></li>
<li><a href="https://calif.io/research/airdrop">A full 0 - click AirDrop chain from a TLS bug , plus a second attack...</a></li>
<li><a href="https://calif.io/research/airdrop">A full 0 - click AirDrop chain from a TLS bug, plus a second attack...</a></li>

</ul>
</details>

**Tags**: `#security`, `#iOS`, `#AirDrop`, `#exploit-chain`, `#TLS`

---

<a id="item-tech-news-3"></a>
### [Tencent Hunyuan open-sources Hy4.1 flash with 1M-token context](https://mp.weixin.qq.com/s?src=11&amp;amp;timestamp=1798096080&amp;amp;ver=7167) ⭐️ 8.0/10

Tencent Hunyuan released and open-sourced Hy4.1 flash for developers, a 220B-parameter mixture-of-experts model that activates 12B parameters per token and accepts image-text input with a 1M-token context window. Tencent reports a 74.9% success rate on OSWorld 2.1, 6.8 percentage points above Hy4 flash, and says pricing is unchanged from Hy4 flash. The flagship Hy4 model was also updated to reduce overthinking and token use at the same price.

telegram · zaihuapd · Dec 24, 07:34

**「About the benchmark」** OSWorld 2.1, the benchmark behind the reported 74.9% computer-use score, is the current release of XLANG Lab&\#x27;s OSWorld 2.0 benchmark. It tests computer-use agents on 108 long-horizon workflows spanning everyday and professional work, so the score reflects multi-step desktop task completion rather than a single-turn capability.

**「Deployment options and serving cost」** Because the weights are published on Hugging Face and GitHub, teams can self-host Hy4.1 flash instead of relying only on an API, and the 12B active parameters per token keep per-token compute far below what a dense 220B model would require. The 1M-token context window and switchable reasoning mode \(offered by third-party providers such as OpenRouter\) mean long-document and agent workloads need explicit memory and latency planning, and the 74.9% OSWorld 2.1 figure remains a vendor-reported benchmark rather than an independently reproduced result.

<details><summary>References</summary>
<ul>
<li><a href="https://snorkel.ai/osworld-2-1-long-horizon-computer-use-evaluation/">OSWorld 2 . 1 : Long-Horizon Computer - Use Benchmark | Snorkel AI</a></li>
<li><a href="https://github.com/Tencent-Hunyuan/Hy4.1-flash">GitHub - Tencent - Hunyuan / Hy 4 . 1 - flash · GitHub</a></li>
<li><a href="https://huggingface.co/tencent/Hy4.1-flash">tencent / Hy 4 . 1 - flash · Hugging Face</a></li>
<li><a href="https://openrouter.ai/tencent/hy4.1-flash">Hy 4 . 1 flash - API Pricing &amp; Providers | OpenRouter</a></li>

</ul>
</details>

**Tags**: `#Tencent Hunyuan`, `#open-source LLM`, `#multimodal models`, `#computer-use agents`, `#mixture-of-experts`

---

<a id="item-tech-news-4"></a>
### [Dutch court reportedly orders Meta to halt smart-glasses sales](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 7.0/10

Reuters reports that a Dutch court has ordered Meta to halt sales of its smart glasses in the Netherlands. The available item provides no details on the order&\#x27;s scope, timing, or legal reasoning, and it does not establish whether Meta will appeal or whether sales have already stopped.

hackernews · jacquesm · Dec 24, 11:23 · [Discussion](https://news.ycombinator.com/item?id=51036098)

**「Background」** Meta began selling camera-equipped smart glasses in partnership with Ray-Ban in 2021 and also produces them with Oakley; more than seven million pairs of its AI-powered glasses were sold last year, according to the Associated Press. The devices&\#x27; cameras and recording indicator light have made bystander detection and consent central to privacy disputes over wearable recording.

**「Impact」** The immediate sales ban closes the Dutch retail channel for Meta&\#x27;s camera-equipped glasses, so the product cannot be sold in the Netherlands while the order stands. The court&\#x27;s rationale—that bystanders cannot reliably distinguish ordinary glasses from camera glasses—could inform similar privacy challenges in other EU markets, but the order itself is national.

**「Community discussion」** Commenters debated whether the ruling is justified when shops and phones already capture public spaces, with one citing Dutch criminal-law provisions on secret filming and audio recording. Another noted that the suit also targeted Luxottica and that the glasses are Ray-Ban branded, arguing the brand&\#x27;s popularity and the company&\#x27;s role deserve more attention.

<details><summary>References</summary>
<ul>
<li><a href="https://www.aljazeera.com/news/2026/12/24/dutch-court-orders-meta-to-halt-sales-of-smart-glasses-over-privacy-fears">Dutch court orders Meta to halt sales of smart glasses over privacy ...</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/24/netherlands-dutch-court-bans-meta-smart-glasses-sales-privacy-concerns">Dutch court bans sale of Meta smart glasses over... | The Guardian</a></li>
<li><a href="https://www.bbc.com/news/articles/cqdrrd642v36o">Sale of Meta smart glasses banned in Netherlands</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#smart glasses`, `#Meta`, `#regulation`, `#wearable computing`

---

<a id="item-tech-news-5"></a>
### [Arm Hackintosh runs macOS with a custom Metal driver for AMD RDNA3 GPUs](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 7.0/10

Jeff Geerling has documented an Arm-based Hackintosh that uses a custom Metal driver to support AMD RDNA3 GPUs. The write-up is aimed at Hackintosh and GPU-driver enthusiasts and describes a community-built setup rather than an Apple-supported configuration. The supplied material does not include performance measurements, a compatibility list, or distribution details.

hackernews · trollied · Dec 24, 15:42 · [Discussion](https://news.ycombinator.com/item?id=51039008)

**「Earlier Arm macOS work」** Project Malum previously demonstrated macOS 27 on a Raspberry Pi 5; the Thelio Astra build extends that approach to a 128-core Ampere Altra Max workstation. Windfall is the custom Metal driver that lets discrete AMD GPUs handle desktop rendering and app GPU work in that unsupported configuration.

**「What it means for builders」** The build demonstrates macOS booting on a non-Apple Arm server board — the Thelio Astra, with 128 CPU cores, UEFI, and PCIe expansion — but graphics acceleration depends on a hand-written Metal driver for AMD RDNA3 rather than any Apple-supported GPU path. Developers attempting to reproduce the setup should treat that driver as the critical, unverified component: because it is custom, application compatibility has to be tested rather than assumed.

**「Community discussion」** In the comments, steelbrain praises the work and offers the metal2vulkan conformance suite for testing, noting that Metal lacks public specifications for GPU driver authors. orthogonal\_cube says they had assumed Apple silicon and the eventual drop of Intel support would end Hackintosh efforts, but sees this as a way the practice continues, possibly at higher cost.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/geerlingguy/macos-on-ampere">GitHub - geerlingguy/macos-on-ampere: macOS on Ampere Arm ...</a></li>
<li><a href="https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/">An Arm Hackintosh with a Metal driver for AMD RDNA 3 GPUs</a></li>
<li><a href="https://www.youtube.com/watch?v=0pWoH1fNruA">The Hackintosh is BACK (and it&#x27;s on Arm ) - YouTube</a></li>

</ul>
</details>

**Tags**: `#Hackintosh`, `#ARM`, `#GPU drivers`, `#Metal`, `#AMD RDNA3`

---

<a id="item-tech-news-6"></a>
### [Nvidia reportedly plans to become a frontier AI model company](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda) ⭐️ 7.0/10

Jensen Huang reportedly said Nvidia will become a frontier AI model company, but the supplied item contains only a headline and reader comments, with no announcement details, model names, timeline, pricing, or availability. Commenters quoting Huang describe a shift toward renting hardware—&quot;hardware as a service&quot;—where questions about end use arise, and toward retaining ownership of Nvidia technology through the supply chain. The discussion treats this as a reported strategic direction rather than a shipped capability.

hackernews · theanonymousone · Dec 24, 11:33 · [Discussion](https://news.ycombinator.com/item?id=51036170)

**「Background」** A frontier AI model company develops state-of-the-art foundation models itself, rather than only supplying the hardware used to train them. Nvidia&\#x27;s AI business has centered on selling GPUs and systems to model developers such as OpenAI and Anthropic, so the reported shift would change that supplier relationship.

**「Customer and procurement impact」** Nvidia&\#x27;s existing AI-model customers would face a supplier that is also a frontier-model competitor if the reported plan proceeds, and Huang&\#x27;s stated intent to rent rather than sell chips in some cases would shift procurement from purchase to subscription. The supplied item gives no model names, timelines, or rental terms, so the practical effect on customer contracts and on-premises robotics inference remains unconfirmed.

**「Community discussion」** Commenters split on the strategic logic: one framed the subscription shift as turning chip-tracking and regulatory pressure into a new growth engine, while another warned that Nvidia would be competing with customers such as OpenAI and Anthropic. Others argued robotics inference will often need to stay on-premises for latency, safety, and continuity, and that elite model-training talent—not hardware—is the main obstacle to Nvidia becoming a frontier model company.

<details><summary>References</summary>
<ul>
<li><a href="https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda">Huang: Nvidia Will Now Be a Frontier AI Model Company</a></li>
<li><a href="https://www.winzheng.com/en/article/nvidia-frontier-ai-model-company-huang-reinstatement-chip-re">Jensen Huang&#x27;s First Public Remarks Since Reinstatement ...</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#frontier AI models`, `#hardware-as-a-service`, `#AI industry competition`, `#robotics`

---

<a id="item-tech-news-7"></a>
### [Microsoft plans native NVMe driver for Windows 11, claims 34% faster reads](https://www.windowslatest.com/2026/12/24/windows-11-to-get-a-free-ssd-speed-boost-with-a-native-nvme-driver-that-made-reads-34-faster-in-microsofts-windows-server-tests/) ⭐️ 7.0/10

Microsoft plans to bring a native NVMe driver to consumer Windows 11 that bypasses SCSI command translation for reads and writes. In a server test using four enterprise SSDs, enabling the driver raised 4 KB read operations from about 10 million to 13.4 million per second, a roughly 34% increase. Microsoft said in August that it aimed to reach preview by the end of the year; Windows Latest reports that broader previews may arrive in January 2027, or February if delayed.

telegram · zaihuapd · Dec 25, 01:28

**「Background」** Microsoft first made its native NVMe driver available in Windows Server 2025, where it bypasses the SCSI command translation layer that Windows otherwise uses for NVMe reads and writes. That server release also prompted enthusiasts to hack the driver into Windows 11, the gap Microsoft is now reportedly preparing to close with an official consumer release.

**「Impact」** Windows 11 users with NVMe SSDs would see the benefit only if and when the driver reaches preview and then shipping builds; Microsoft&\#x27;s server test points to higher 4K read throughput, while external coverage of the plan cites up to 80% higher 4K random-read IOPS and roughly 45% fewer CPU cycles per I/O. Because those figures come from Microsoft&\#x27;s testing rather than independent consumer benchmarks, laptop and desktop gains may vary by drive, workload, and build, and the uncertain preview timing means no immediate change for current systems.

<details><summary>References</summary>
<ul>
<li><a href="https://www.tomshardware.com/pc-components/ssds/new-windows-native-nvme-driver-benchmarks-reveal-transformative-performance-gains-up-to-64-89-percent-lightning-fast-random-reads-and-breakthrough-cpu-efficiency">New Windows-native NVMe driver benchmarks reveal ...</a></li>
<li><a href="https://www.tomshardware.com/pc-components/ssds/windows-11-rockets-ssd-performance-to-new-heights-with-hacked-native-nvme-driver-up-to-85-percent-higher-random-workload-performance-in-some-tests">Windows 11 rockets SSD performance to new heights with hacked ...</a></li>
<li><a href="https://wccftech.com/microsoft-is-bringing-native-nvme-support-to-windows-11-promising-faster-ssd-performance-lower-cpu-overhead-and-better-slc-caching/">Microsoft Is Bringing Native NVMe Support to Windows 11 , Promising...</a></li>

</ul>
</details>

**Tags**: `#Windows 11`, `#NVMe`, `#storage performance`, `#Microsoft`, `#drivers`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Reuters: Dreame Shelves 2027 Hong Kong IPO After State Funding Tightens, Turns to JD.com](https://www.reuters.com/business/retail-consumer/how-chinas-dreame-went-2-billion-state-pledges-bailout-2026-12-24) ⭐️ 8.0/10

Reuters, citing about 20 people familiar with the matter, reported that Dreame has shelved its planned 2027 Hong Kong IPO and turned to JD.com for a rescue after local state funding approvals tightened in June. The company had secured 14.2 billion yuan in local government funding commitments across 23 of the 29 funds linked to its Sky Factory unit, and internal software showed its workforce fell by about 10,000 in four months to 13,000.

telegram · zaihuapd · Dec 24, 10:17

**「Background」** Dreame’s expansion relied on local-government-backed investment pools—state-linked funds that put public money into companies—and Reuters reported that when approvals for those funds tightened in June, that financing channel stalled. The company had also planned a Hong Kong IPO in 2027 at a prior-round valuation of about 70 billion yuan.

**「Affected parties」** The retrenchment affects Dreame’s remaining 13,000 employees and the more than 80 startups that received investment from its local-government-backed funds, as the company shuts satellite, auto and aviation units and turns to JD for a bailout.

<details><summary>References</summary>
<ul>
<li><a href="https://finance.ifeng.com/c/8z4FVWl8mVG">京 东 出手救 追 觅 ：注 资 之外，还折价接手库存_凤凰网</a></li>
<li><a href="https://www.ithome.com/1/045/808.htm">京 东 集团宣布向 追 觅 科技注 资 - IT之家</a></li>

</ul>
</details>

**Tags**: `#追觅`, `#地方国资`, `#IPO`, `#裁员`, `#京东纾困`

---
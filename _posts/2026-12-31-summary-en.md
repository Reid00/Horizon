---
layout: default
title: "Horizon Summary: 2026-12-31 (EN)"
date: 2026-12-31
lang: en
---

> From 35 items, 12 important content pieces were selected

---

**Technology News**
1. [Five U.S. agencies urge faster post-quantum migration as NIST sets 2027 cutoff](#item-tech-news-1) ⭐️ 8.0/10
2. [Ladybird releases Windows alpha for its independent browser engine](#item-tech-news-2) ⭐️ 7.0/10
3. [USB-C deep dive examines silent failures and cable diagnostics](#item-tech-news-3) ⭐️ 7.0/10
4. [Talk maps terminal fingerprinting via escape sequences and timing](#item-tech-news-4) ⭐️ 7.0/10
5. [Qwen releases Qwen-Image-3.5 with multi-turn editing and RGBA output](#item-tech-news-5) ⭐️ 7.0/10
6. [Xiaomi releases Xiaomi-Robotics-2 embodied model, claims 20-hour factory run](#item-tech-news-6) ⭐️ 7.0/10
7. [China Sets First Mandatory L2 Driver-Assistance Standard for 2027](#item-tech-news-7) ⭐️ 7.0/10
8. [Open-source UEFI tool reportedly unlocks RTX 40 GPU cores](#item-tech-news-8) ⭐️ 7.0/10

**Financial News**
1. [Fed minutes signal further rate hikes, some open to larger moves](#item-finance-news-1) ⭐️ 9.0/10
2. [China&\#x27;s SAMR Issues Ten Rules on Food-Delivery Subsidies](#item-finance-news-2) ⭐️ 8.0/10
3. [China regulators supervise BYD, Seres and others on supplier payment terms](#item-finance-news-3) ⭐️ 7.0/10
4. [Samsung reportedly seeks 30% mobile DRAM price increase from Apple](#item-finance-news-4) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Five U.S. agencies urge faster post-quantum migration as NIST sets 2027 cutoff](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) ⭐️ 8.0/10

Five U.S. government agencies, including the NSA, issued a joint statement on December 30 urging accelerated migration to post-quantum cryptography, and NIST updated its guidance the same day. NIST now marks elliptic-curve algorithms below 384 bits—including P-256 and Ed25519—as deprecated and says they must be disabled after December 31, 2027; it also lists DSA, deprecated Diffie-Hellman groups, and pairing-based cryptography as the most vulnerable, requiring immediate mitigation. The guidance sets later dates for RSA and other algorithms: deprecation after the end of 2028 and proposed full disablement after the end of 2032. These are guidance deadlines rather than evidence that the algorithms have been broken; the brief source does not detail agency-specific transition requirements or exceptions.

telegram · zaihuapd · Dec 31, 01:54

**「Background」** Post-quantum cryptography refers to algorithms designed to remain secure against attacks by future quantum computers, which is why federal agencies are moving away from widely deployed public-key schemes such as RSA and elliptic-curve cryptography. The source describes this as a follow-up joint statement, indicating it extends earlier U.S. government guidance rather than beginning the migration effort from scratch.

**「Migration deadline」** Teams that use P-256, Ed25519, DSA, or the deprecated Diffie-Hellman groups in certificates, signatures, or key exchange now face a concrete migration deadline: NIST says sub-384-bit elliptic curves are already deprecated and will be disallowed after Dec. 31, 2027, so they should inventory and replace those algorithms rather than wait for the cutoff. RSA-dependent systems have later dates but still need a transition plan because the guidance deprecates RSA after 2028 and aims to disable it after 2032.

**「Community discussion」** Commenters questioned whether deadlines stretching to 2028 and 2032 are realistic in a fast-moving field, with one speculating that more concrete guidance would arrive in mid-January after the holidays. Another commenter asked which algorithms should now be used for SSH keys and JWTs, while others speculated—without evidence in the source—that the concern involves a classical attack rather than quantum computing.

<details><summary>References</summary>
<ul>
<li><a href="https://csrc.nist.gov/projects/crypto-transitions">Cryptographic Algorithm Transitions | CSRC</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#NIST`, `#cybersecurity policy`, `#cryptography`, `#software migration`

---

<a id="item-tech-news-2"></a>
### [Ladybird releases Windows alpha for its independent browser engine](https://ladybird.org/posts/windows-alpha/) ⭐️ 7.0/10

Ladybird has published an alpha build of its independent browser engine for Windows, according to the project&\#x27;s announcement. The supplied material does not give a version number, system requirements, or feature-parity details, so this is an early Windows preview rather than a documented stable release. It makes a non-Chromium engine available to Windows users and developers, but the announcement alone does not establish performance or compatibility with specific sites.

hackernews · frabjoused · Dec 30, 16:50 · [Discussion](https://news.ycombinator.com/item?id=51120999)

**「Background」** Ladybird is an independent browser engine written from scratch rather than derived from Chromium, Gecko, or WebKit. Its non-Chromium architecture is why community members discuss it as a potential embedding backend and as an alternative browser engine; the Windows alpha is a platform expansion of that existing engine.

**「Impact」** Windows users can now test Ladybird without switching platforms, but because this is an alpha, they should not treat it as a drop-in replacement; the supplied announcement gives no compatibility, security-support, or update-channel details.

**「Community discussion」** Commenters are enthusiastic but qualify the alpha: one developer argues Ladybird is the first non-Chromium engine that is genuinely good for embedding and expects Electron/Tauri-like uses, while another reports that on macOS some canvas-heavy sites and a WebAssembly instrument lagged Chrome, the latter by roughly 50-100 ms. A separate user measured memory rising from 112 MB on an empty start to about 1.5 GB across five or six heavy sites before falling back to 180 MB, and others noted that a uBlock extension build could be installed and that first launch made no immediate outbound requests.

**Tags**: `#browser-engine`, `#ladybird`, `#windows`, `#open-source`, `#web-platform`

---

<a id="item-tech-news-3"></a>
### [USB-C deep dive examines silent failures and cable diagnostics](https://chuck.is/usb-c/) ⭐️ 7.0/10

An explainer-style deep dive examines USB-C&\#x27;s hidden complexity and failure modes; the accompanying Hacker News discussion focuses on silent failures where a cable, port, or device is at fault without a clear indication. The discussion adds reports that some inexpensive USB-C devices will not charge from USB Power Delivery-compliant chargers, and it points to diagnostic tools: whatcable for macOS and usbeehive, a Rust implementation for Linux with a GNOME extension called usbee. The item is an explainer and community discussion, not an announcement of a new specification, product, or independently measured test result.

hackernews · speckx · Dec 30, 17:21 · [Discussion](https://news.ycombinator.com/item?id=51121362)

**「USB-C power detection basics」** USB-C power delivery depends on the configuration channel \(CC\) pins before power is applied: a compliant charger waits to see a 5.1 kΩ pull-down on a CC pin before supplying 5 V, so a device without those resistors can look unplugged to a compliant C-to-C charger. Those resistors also remain connected during Power Delivery communications, with the pull-up/pull-down combination forming part of the detection and negotiation path.

**「Impact」** For users trying to standardize on USB-C, the practical consequence is that a PD-compliant charger may not work with every USB-C device; commenters report carrying a short USB-A-to-USB-C cable as a workaround, and the shared tools can help identify a cable&\#x27;s capabilities after it is plugged in.

**「Community discussion」** Commenters split on whether USB-C has delivered on its promise: one argues it traded obvious physical incompatibility for silent failures, while another says standardizing on one cable and charger has been a relief. A recurring practical complaint is that some inexpensive USB-C devices will not charge from PD-compliant chargers, with a short USB-A-to-USB-C cable suggested as a workaround; others share cable-diagnostic tools and ask for a compliance registry.

<details><summary>References</summary>
<ul>
<li>USB-C CC Resistors: Why Your Board Gets No Power From a C-to-C Cable</li>
<li>All About USB-C: Power Delivery | Hackaday</li>

</ul>
</details>

**Tags**: `#usb-c`, `#hardware`, `#standards`, `#consumer-electronics`, `#cables`

---

<a id="item-tech-news-4"></a>
### [Talk maps terminal fingerprinting via escape sequences and timing](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 7.0/10

A conference talk examined how terminal emulators can be fingerprinted through crafted escape sequences, Unicode character-width measurements, and response timing, framing the resulting identification as a privacy and security concern. It is a talk and demonstration rather than an announced product or standardized defense. The premise is that a terminal may reveal which emulator it is even when it does not self-identify.

hackernews · ryan-c · Dec 30, 13:37 · [Discussion](https://news.ycombinator.com/item?id=51118740)

**「Background」** Terminal emulators are programs that emulate a video terminal within another display architecture, interpreting control and escape sequences rather than just displaying a character stream. Because terminals answer certain escape-sequence queries and differ in details such as Unicode character-width handling and response timing, a program can probe those behaviors to infer which emulator is on the other end without the emulator self-identifying.

**「Fingerprinting risk for terminal users」** Terminal users can be identified even when their emulator does not self-identify: commenter jquast reports that unique Unicode width measurements and the latency of the automatic Cursor Position Report response distinguish terminal software, and the ttyscan project documents the technique. That makes automatic feature or color-depth detection a privacy tradeoff, as commenter nuc1e0n argues, rather than a neutral convenience.

**「Community discussion」** Commenter jquast said years of work show Unicode width measurements and Cursor Position Report latency can identify terminals that do not self-identify, while nuc1e0n argued that automatic 256- or 24-bit color detection is unreliable or undesirable and called such heuristic probing a privacy invasion. icecheese offered a benign use case—letting an ASCII-art editor know the editing font so it can render PNG or GIF output more accurately—and Bender asked whether the fingerprinting code would be released.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Terminal_emulator">Terminal emulator - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#terminal fingerprinting`, `#escape sequences`, `#privacy`, `#terminal emulators`, `#security`

---

<a id="item-tech-news-5"></a>
### [Qwen releases Qwen-Image-3.5 with multi-turn editing and RGBA output](https://x.com/Alibaba_Qwen/status/2138184689110405281) ⭐️ 7.0/10

Qwen released Qwen-Image-3.5, an image generation and editing model supporting text-to-image, image-to-image, and multi-turn editing. Qwen says the model maintains pixel-level consistency through more than 100 edit rounds, can reference up to 10 images, natively outputs RGBA transparent images, and renders dozens of languages. Published pricing is $0.008 per input image at both 1K and 2K, and $0.012 per 1K output image or $0.024 per 2K output image; the capability claims have not been independently verified.

telegram · zaihuapd · Dec 30, 09:56

**「Background」** Multi-turn image editing applies a sequence of instructions to the same image, so consistency depends on later edits preserving details established earlier rather than drifting. RGBA output includes an alpha channel for transparency, allowing an image to be composited without a separate background-removal step.

**「Impact」** Qwen says the model accepts up to 10 reference images and outputs native 4-channel RGBA, which can remove a separate background-removal step but requires downstream tools to preserve alpha. Qwen&\#x27;s published per-image pricing also makes resolution a direct cost lever: 2K output is $0.024 per image, double the $0.012 1K rate, while input is $0.008 per image at either size.

<details><summary>References</summary>
<ul>
<li>Qwen Image 3.5: Price, Access and the 100-Edit Claim</li>
<li>Alibaba Qwen Releases Qwen-Image-3.5 for 100+ Round Image Editing - MarkTechPost</li>

</ul>
</details>

**Tags**: `#Qwen`, `#image generation`, `#image editing`, `#multimodal AI`, `#model release`

---

<a id="item-tech-news-6"></a>
### [Xiaomi releases Xiaomi-Robotics-2 embodied model, claims 20-hour factory run](https://t.cj.sina.com.cn/articles/view/5953466493/162dab07d06101j00g) ⭐️ 7.0/10

Xiaomi has released Xiaomi-Robotics-2, an embodied model it calls China&\#x27;s first &quot;out-of-the-box&quot; model for real-world scenarios, claiming 78.1% average task progress and 54.2% success across 48 open-task evaluations. In a Xiaomi auto factory bin-dismantling station, the company says the model drove two robots through 20 hours of autonomous operation and folded 3,294 bins. Xiaomi also claims one-fifth of the fine-tuning data achieves the previous generation&\#x27;s performance with full data, and says it plans to open-source the model and offer an API. These are vendor claims reported by a Telegram post relaying Sina Finance, with no technical details or independent verification provided.

telegram · zaihuapd · Dec 30, 11:40

**「Background」** An embodied model is a learned control policy that turns sensor observations into robot actions; its practical value is judged by task success and sustained autonomous operation, not by benchmark scores alone. Xiaomi frames Xiaomi-Robotics-2 against an unnamed previous generation, claiming that one-fifth of the fine-tuning data matches the earlier model’s full-data performance, a comparison the source does not independently verify.

**「Impact」** For developers and factory teams, the immediate constraint is access: Xiaomi has only announced plans to open-source Xiaomi-Robotics-2 and offer an API, so there is no confirmed release date or integration path yet. The reported 54.2% success rate across 48 tasks also means the model is not drop-in autonomy; teams would need task-specific fine-tuning and failure handling, even though Xiaomi claims one-fifth of the fine-tuning data can match the previous generation.

**Tags**: `#具身智能`, `#机器人`, `#小米`, `#模型发布`, `#开源`

---

<a id="item-tech-news-7"></a>
### [China Sets First Mandatory L2 Driver-Assistance Standard for 2027](https://www.cs.com.cn/ssgs/cj2020/2026/12/30/detail_2026123010062992.html) ⭐️ 7.0/10

China’s State Administration for Market Regulation announced on Dec. 30 that GB 47955—2026, the country’s first mandatory national standard for L2 combined driving assistance, will take effect Jan. 1, 2027. It divides the functions into three categories—basic single-lane, basic multi-lane, and navigation-assisted driving—and sets requirements for driver-state monitoring, human-machine interaction, and the boundary of responsibility between driver and system. The standard also adds Chinese road scenarios such as construction-zone recognition and response and roundabout passage to testing, and requires data recording. The announcement establishes a future compliance deadline; it does not indicate that any specific vehicle or system has yet been certified.

telegram · zaihuapd · Dec 30, 13:38

**「Background」** L2 combined driving assistance covers systems that can control steering and speed in limited conditions while the driver remains responsible for monitoring the road and taking over when needed. The new measure is China&\#x27;s first mandatory national standard for this class of system, establishing a single set of safety and testing requirements where no mandatory national standard previously applied.

**「Impact」** Automakers and suppliers offering these L2 functions in China will face a compliance deadline of Jan. 1, 2027, and will need to address driver-monitoring, interaction, construction-zone and roundabout testing, and data-recording requirements in their systems.

**Tags**: `#autonomous driving`, `#L2 assistance`, `#automotive standards`, `#vehicle safety`, `#regulation`

---

<a id="item-tech-news-8"></a>
### [Open-source UEFI tool reportedly unlocks RTX 40 GPU cores](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 7.0/10

An open-source GitHub tool, nv-uefi-unlocker, reportedly unlocks soft-disabled cores on several RTX 40-series GPUs by modifying temporary registers during UEFI, without hardware modification or VBIOS flashing. Community tests cited by the source claim an RTX 4050 mobile reaches 3072 cores, close to an RTX 4060, with a 13% benchmark gain; the RTX 4080 reportedly unlocks to match the 4080 Super, and the RTX 4090 reaches 16896 cores. The claims remain community-sourced rather than independently verified. The tool cannot bypass physical fuses, does not change memory specifications, requires Secure Boot adjustments, and is recommended only for hardcore users.

telegram · zaihuapd · Dec 31, 00:00

**「Background」** These unlocks target GPU compute units that are present but soft-disabled by firmware or register settings, rather than physically fused off, which is why the tool operates before the OS driver loads and resets on power loss. The approach follows earlier UEFI pre-boot NVIDIA unlock projects: a related repository covers RTX 20/30/40 Tensor Core unlocking, while the nv-uefi-unlocker README points to an earlier RTX 3080 10GB UEFI experiment and a Windows/UEFI port of the Zagitta GA10x kernel module.

**「Impact」** For RTX 40 owners, the reported unlock is reversible—powering off restores the factory state—but it does not change memory specs, so any gain is limited to additional cores. Users must adjust Secure Boot settings and accept the risks, and the source recommends it only for hardcore enthusiasts.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/BrightRaider/universal-gpu-unlock">GitHub - BrightRaider/universal- gpu - unlock : Universal UEFI pre-boot...</a></li>
<li><a href="https://github.com/physicsdolphin/nv-uefi-unlocker">GitHub - physicsdolphin/ nv - uefi - unlocker : UEFI pre-driver NVIDIA...</a></li>
<li><a href="https://github.com/physicsdolphin/nv-uefi-unlocker/blob/main/README.en.md">nv - uefi - unlocker /README.en.md at main...</a></li>

</ul>
</details>

**Tags**: `#GPU unlocking`, `#NVIDIA RTX 40`, `#UEFI firmware`, `#open-source hardware tools`, `#hardware modding`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Fed minutes signal further rate hikes, some open to larger moves](https://www.cnbc.com/2026/12/30/fed-officials-see-more-rate-hikes-ahead-with-some-open-to-bigger-moves-minutes-show.html) ⭐️ 9.0/10

Federal Reserve meeting minutes released Wednesday showed officials expect further interest-rate increases, with a couple open to a 50-basis-point move if inflation fails to make convincing progress toward the 2% target. The Fed unanimously raised its benchmark rate by 25 basis points at the Dec. 8-9 meeting to a range of 4%-4.25%, and its dot plot pointed to at least two additional increases in 2027.

rss · CNBC Finance · Dec 30, 19:43

**「Background」** The minutes are the Federal Reserve&\#x27;s written summary of the Dec. 8-9 Federal Open Market Committee discussion, normally published about three weeks after a meeting, so they describe the debate behind the rate decision rather than announcing a new one.

**「Impact」** Households and businesses with variable-rate debt or new loans would face higher borrowing costs if the Fed follows through with the additional increases signaled in the minutes.

<details><summary>References</summary>
<ul>
<li><a href="https://www.federalreserve.gov/faqs/minutes-federal-open-market-committee-fomc.htm">What are the Minutes of the Federal Open Market Committee?</a></li>

</ul>
</details>

**Tags**: `#Federal Reserve`, `#monetary policy`, `#interest rates`, `#inflation`, `#FOMC minutes`

---

<a id="item-finance-news-2"></a>
### [China&\#x27;s SAMR Issues Ten Rules on Food-Delivery Subsidies](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=7818677859660477132&amp;amp;channelId=1215) ⭐️ 8.0/10

China’s State Administration for Market Regulation on Dec. 30 issued ten rules on food-delivery platform subsidies, barring platforms from forcing merchants or riders to bear subsidy costs and requiring at least seven days’ public notice of subsidy terms, including amount, type, and start and end dates.

telegram · zaihuapd · Dec 30, 12:53

**「Background」** The rules followed a draft the State Administration for Market Regulation released for public comment on June 17, 2026, citing China’s anti-monopoly, anti-unfair competition, pricing, e-commerce and food-safety laws.

**「Impact」** Merchants and riders gain a stated ban on being required to fund platform subsidies, while platforms must build seven-day notice periods into promotion planning.

<details><summary>References</summary>
<ul>
<li><a href="https://www.samr.gov.cn/xw/zj/art/2026/art_a5745c4dd7124ac697521f345418cc5d.html">市场监管总局就《外卖平台补贴行为 规范十条》公开征求意见</a></li>

</ul>
</details>

**Tags**: `#food delivery`, `#platform regulation`, `#subsidies`, `#SAMR`, `#gig economy`

---

<a id="item-finance-news-3"></a>
### [China regulators supervise BYD, Seres and others on supplier payment terms](https://www.cls.cn/detail/2577259) ⭐️ 7.0/10

China’s Ministry of Industry and Information Technology, working with the State Administration for Market Regulation, conducted on-site supervision at BYD, Seres, SAIC, Sunwoda and CALB over their payment terms to suppliers, urging them to comply with rules requiring timely payment to small and medium-sized enterprises. The ministry said it will set up a regular supervision mechanism to assess payment practices at automakers and battery companies.

telegram · zaihuapd · Dec 30, 10:01

**「Background」** The visits follow a September 2026 joint notice by the same two ministries under China’s SME payment regulation, which urged automakers to pay small and medium-sized suppliers within 30 days of acceptance and no more than 60 days, preferably in cash.

**「Impact」** Small and medium-sized suppliers to BYD, Seres, SAIC, Sunwoda and CALB are directly affected, because their cash flow depends on how quickly these customers pay invoices, and the planned public assessments would expose payment practices to outside scrutiny.

<details><summary>References</summary>
<ul>
<li>两部门：进一步规范汽车企业供应商账期管理，对中小企业最长在60天内完成支付_新浪科技_新浪网</li>
<li>工业和信息化部办公厅 市场监管总局办公厅关于推动汽车企业规范供应商账款支付 优化账期管理的通知</li>

</ul>
</details>

**Tags**: `#中国监管`, `#汽车产业`, `#供应链账款`, `#中小企业`, `#动力电池`

---

<a id="item-finance-news-4"></a>
### [Samsung reportedly seeks 30% mobile DRAM price increase from Apple](https://en.sedaily.com/article/20132686) ⭐️ 7.0/10

Seoul Economic Daily reported that Samsung proposed a roughly 30% mobile DRAM price increase to Apple, which reportedly accepted, as Q1 2027 mobile DRAM contract prices are seen rising by up to 21% from the prior quarter.

telegram · zaihuapd · Dec 31, 00:47

**「Background」** The reported first-quarter 2027 increase reflects memory makers shifting production capacity toward high-bandwidth memory \(HBM\) and server DDR5, tightening mobile DRAM supply while general NAND flash is oversupplied.

**「Impact」** Smartphone makers that buy mobile DRAM, including Apple, face higher component costs, while the reported NAND oversupply points to softer prices for flash-memory buyers.

**Tags**: `#mobile DRAM`, `#memory pricing`, `#Samsung`, `#Apple`, `#NAND oversupply`

---
---
layout: default
title: "Horizon Summary: 2026-12-17 (EN)"
date: 2026-12-17
lang: en
---

> From 40 items, 11 important content pieces were selected

---

**Technology News**
1. [Jilin University teams report 270K superconductivity in La-Sc-H hydrides](#item-tech-news-1) ⭐️ 9.0/10
2. [Reported iOS camera-permission bypass CVE-2026-86990 under scrutiny](#item-tech-news-2) ⭐️ 8.0/10
3. [Four US states sue AI firms over safety oversight](#item-tech-news-3) ⭐️ 8.0/10
4. [Oracle Patches 24-Year-Old Pre-Auth RCE in XML DB](#item-tech-news-4) ⭐️ 8.0/10
5. [Google announces Gemini Titanium cybersecurity model with gated access](#item-tech-news-5) ⭐️ 8.0/10
6. [Canada passes Bill C-22; Windscribe exits over surveillance mandates](#item-tech-news-6) ⭐️ 7.0/10
7. [fast.ai essay: AI may erode problem-finding research](#item-tech-news-7) ⭐️ 7.0/10
8. [Google announces Gemini Live 1 and Live Duplex 1 voice models](#item-tech-news-8) ⭐️ 7.0/10
9. [Xiaomi RF team&\#x27;s low-voltage GaN 6G PA paper accepted at IEDM 2026](#item-tech-news-9) ⭐️ 7.0/10
10. [Apple, Micron sign $8.5B deal for U.S.-made modem memory](#item-tech-news-10) ⭐️ 7.0/10

**Financial News**
1. [Bank stocks enter bear market after record 12-day losing streak](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Jilin University teams report 270K superconductivity in La-Sc-H hydrides](https://www.xinhuanet.com/20261217/2eee38d54bd64f7abce21375099ad03b/c.html?hl=zh-CN) ⭐️ 9.0/10

Two independent teams at Jilin University&\#x27;s School of Physics report observing superconductivity above 270 K in high-pressure lanthanum-scandium-hydrogen compounds, with both papers published simultaneously in Nature. Liu Guangtao&\#x27;s group made the cage-like hydride LaSc2H24 and repeated the transition in more than ten samples; Huang Xiaoli&\#x27;s group confirmed a 270 K-plus transition in a cubic La-Sc-H system. Huang&\#x27;s team also replaced hydrogen with deuterium and saw the transition temperature fall by about 72 K, supporting hydrogen vibrations as central to the mechanism. The results are laboratory observations under high pressure, not a demonstration of ambient-pressure superconductivity.

telegram · zaihuapd · Dec 17, 00:46

**「Why hydrogen-rich superconductors」** Hydrogen-rich materials are studied as superconductors because hydrogen&\#x27;s low mass can support high-frequency lattice vibrations, the phonon mechanism behind conventional superconductivity. These materials generally require high pressure to remain metallic and stable, so the reported 270 K transitions in La-Sc-H compounds are high-pressure laboratory results rather than ambient-condition devices.

**「Impact」** Any application would require high-pressure apparatus, and the reported results do not establish a route to ambient-pressure operation. Researchers building on the work will need high-pressure synthesis and measurement, while the isotope shift provides a specific check on hydrogen-vibration mechanisms in related compounds.

**Tags**: `#superconductivity`, `#hydrogen-based superconductors`, `#materials science`, `#high-pressure physics`, `#research breakthrough`

---

<a id="item-tech-news-2"></a>
### [Reported iOS camera-permission bypass CVE-2026-86990 under scrutiny](https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/) ⭐️ 8.0/10

A reported iOS camera-permission bypass, tracked as CVE-2026-86990, is described as allowing an app to access the camera even after the user taps “Don’t Allow.” The supplied item contains no technical write-up, so the app involved, the exploit mechanism, and the full affected scope are not established here. A commenter quotes the article as reporting that Apple fixed the flaw on 26 October 2026 in iOS and iPadOS 27.2, 26.7.2 and 18.7.11, macOS 27.2 and 26.7.2, and visionOS 27.2.

hackernews · MrFinch · Dec 16, 19:19 · [Discussion](https://news.ycombinator.com/item?id=50924548)

**「Background」** iOS camera access is normally controlled by a per-app permission prompt, with a green indicator shown while the camera is in use. The reported bypass involves CoreMedia, and Apple&\#x27;s security advisory says an access issue was addressed with improved access restrictions in iOS/iPadOS 18.7.11, 26.7.2, and 27.2, macOS 27.2 and 26.7.2, and visionOS 27.2 on October 26, 2026.

**「Update to patched builds; the green dot is not proof of enforcement」** Users on builds older than the patched releases remain exposed, so the practical action is to install iOS/iPadOS 27.2, 26.7.2 or 18.7.11, macOS 27.2 or 26.7.2, or visionOS 27.2, which the post reports as containing the fix for CVE-2026-86990. The case also shows why the green camera dot is a weak assurance on most hardware: according to coverage of Apple&\#x27;s Secure Exclave documentation, only the iPhone 18 Pro, iPhone 18 Pro Max and iPhone Duo protect the camera and microphone indicators at that level, leaving the indicator software-mediated on earlier devices.

**「Community discussion」** Commenters focused on whether the camera indicator can be trusted: one who says they worked on FaceTime at Apple argued the green dot was controlled by the camera-using process rather than an independent check, while another expressed surprise that the indicator is not hardware-driven and pointed to Apple’s secure-enclave material. A separate commenter criticized the article for not putting the fixed OS versions up front.

<details><summary>References</summary>
<ul>
<li>NVD-CVE-2026-86990 - NIST</li>
<li>About the security content of iOS 27.2 and iPadOS 27.2 - Apple Support</li>
<li>iPhone Camera Security Bypass Patch: Update to iOS 27.2 Now</li>
<li><a href="https://www.macrumors.com/how-to/when-app-uses-iphone-camera-microphone/">iPhone Displays Green and Orange Dots: What Do They Mean? Apple Locked the Camera and Mic Indicator in a Secure Exclave ... Why your iPhone shows green and orange dots, and what they ... Apple Says iPhone 18 Pro Holds Hey Siri Audio Until the Mic ... What Do the Orange and Green Dots on iPhone Mean? - Apple Scoop</a></li>

</ul>
</details>

**Tags**: `#iOS`, `#security vulnerability`, `#privacy`, `#camera permissions`, `#CVE`

---

<a id="item-tech-news-3"></a>
### [Four US states sue AI firms over safety oversight](https://www.cnbc.com/2026/12/16/four-states-sue-anthropic-openai-meta-spacex-over-safety-concerns.html) ⭐️ 8.0/10

Attorneys general from Rhode Island, Kentucky, New Mexico and New Hampshire filed suit Wednesday in the U.S. District Court for the District of Rhode Island against Anthropic, OpenAI, Meta, SpaceX, Alphabet, Alibaba, DeepSeek, Moonshot AI and Zhipu. The complaint seeks court-mandated independent safety oversight, a finding that companies are liable for harms caused by their models, and whistleblower protections. The states also requested a preliminary injunction barring the U.S. companies from training or releasing frontier models until they demonstrate their systems are sufficiently safe; the filing is not a ruling, so no measure is yet in force.

telegram · zaihuapd · Dec 16, 15:33

**「Background」** The action is a complaint filed in the U.S. District Court for the District of Rhode Island, not a final ruling. A preliminary injunction is an interim order that would apply while the litigation proceeds, so the requested freeze on frontier-model training or release would not by itself establish the companies&\#x27; liability.

**「Potential court-ordered limits」** If the court grants the requested preliminary injunction, the named US developers—Alphabet, Anthropic, OpenAI, Meta and SpaceX—could be barred from training or releasing frontier models until they demonstrate their systems are sufficiently safe, and all defendants would face claims that they can be held liable for model-caused harm. Because this is a complaint and injunction request rather than a ruling, no such obligation is in force yet; the immediate burden is litigation and response.

<details><summary>References</summary>
<ul>
<li><a href="https://nmdoj.gov/press-release/attorney-general-raul-torrez-leads-bipartisan-lawsuit-against-major-ai-companies-seeking-independent-safety-oversight-and-safer-development-practices/">Attorney General Raúl Torrez Leads Bipartisan Lawsuit Against ...</a></li>
<li><a href="https://www.cnbc.com/2026/12/16/four-states-sue-anthropic-openai-meta-spacex-over-safety-concerns.html">Anthropic, OpenAI, Meta, SpaceX sued over safety concerns - CNBC</a></li>

</ul>
</details>

**Tags**: `#AI regulation`, `#AI safety`, `#litigation`, `#frontier models`, `#US-China AI`

---

<a id="item-tech-news-4"></a>
### [Oracle Patches 24-Year-Old Pre-Auth RCE in XML DB](https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html) ⭐️ 8.0/10

Oracle&\#x27;s December Critical Patch Update fixed CVE-2026-127507, a pre-authentication remote code execution flaw in Oracle XML DB with a CVSS score of 9.8. The bug, called Oracle24Shell, is an integer underflow in HTTP authentication header parsing that causes an out-of-bounds write and can be triggered through normal web interfaces or the default 1521 database listener without leaving standard failed-login audit records. Oracle Database 19.3–19.32, 21.3–21.24, and 23.4.0–23.26.3 \(including Free\) are affected; 19c and 23ai users need 19.33 and 23.26.4 or later, while 21c users need the December patch. No confirmed in-the-wild exploitation has been reported, but technical analysis and third-party exploit code are circulating, and the report notes that unsupported releases such as 9.2 and 10.2 share the underlying defect and should be upgraded or network-restricted.

telegram · zaihuapd · Dec 16, 16:25

**「Background」** Oracle XML DB is a built-in Oracle Database component that provides XML storage and HTTP-based access to database content. Because that component parses HTTP authentication headers and can be reached through database-facing interfaces, a flaw there can be triggered before a normal database login.

**「Patch and exposure guidance」** Administrators running affected Oracle Database releases should move 19c to 19.33 or later and 23ai to 23.26.4 or later, while 21c requires the December patch; unsupported releases such as 9.2 and 10.2 share the underlying flaw but will not receive regular fixes, so upgrading or strictly isolating them is the remaining option. Because third-party exploit code and a public proof-of-concept are circulating, exposed Oracle XML DB HTTP endpoints and database listeners on port 1521 should be restricted until patching is complete.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/dinosn/CVE-2026-127507">GitHub - dinosn/ CVE - 2026 - 127507 : CVE - 2026 - 127507 Oracle 24 Shell ...</a></li>

</ul>
</details>

**Tags**: `#Oracle`, `#CVE-2026-127507`, `#pre-auth RCE`, `#database security`, `#vulnerability disclosure`

---

<a id="item-tech-news-5"></a>
### [Google announces Gemini Titanium cybersecurity model with gated access](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/) ⭐️ 8.0/10

Google announced Gemini Titanium, a frontier cybersecurity model it says has industry-leading defensive performance, available through a new Fairwind Beacon tier of its Fairwind Program to approved partners that undergo additional review. Google says the model is being deployed to some internal teams and tested with Wiz, Mandiant, and its own security operations teams. In early tests, Google says five groups of security researchers used it to find and report more than 100 zero-day vulnerabilities in 48 hours, with the findings being handled through responsible disclosure; these results are vendor claims and have not been independently verified.

telegram · zaihuapd · Dec 17, 01:38

**「Background」** Gemini Titanium is being offered through a gated partner program rather than general availability. Google&\#x27;s Fairwind Program now adds Fairwind Beacon, described as a dedicated, more tightly governed tier that requires additional vetting and applies the company&\#x27;s strongest security controls.

**「Access and workflow impact」** Access is limited to approved partners through the new Fairwind Beacon tier, so most developers and security teams cannot use Titanium through standard Gemini access and should not plan workflows around it until admitted. For those with access, Wiz&\#x27;s test found flaws in 10 hours that Google&\#x27;s general-purpose model missed, which can shift vulnerability triage and responsible-disclosure work onto Titanium.

**「Community discussion」** Commenters questioned the model’s gated access, with one arguing it is odd to treat reverse engineering as more dangerous than penetration testing when defenders need to decode malicious scripts quickly, and others asking how small startups or non-enterprise developers can use cybersecurity models that require vetting. The thread also included a question about whether such models will be limited to intelligence agencies and law enforcement rather than companies securing their own applications.

<details><summary>References</summary>
<ul>
<li>Introducing Gemini Titanium for frontier cyber defense</li>
<li>Google on X: &quot;Introducing Gemini Titanium, our frontier cybersecurity model with state-of-the-art performance for cyber defense 🛡️ It&#x27;s available to approved partners through Fairwind Beacon, a new tier of our Fairwind Program with additional vetting and our strongest security controls.&quot; / X</li>
<li><a href="https://www.cnbc.com/2026/12/16/google-gemini-titanium-cybersecurity-ai-wiz.html">Google unveils Gemini Titanium cybersecurity AI model</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#AI models`, `#Google`, `#vulnerability discovery`, `#responsible disclosure`

---

<a id="item-tech-news-6"></a>
### [Canada passes Bill C-22; Windscribe exits over surveillance mandates](https://news.ycombinator.com/item?id=50927980) ⭐️ 7.0/10

Canada has passed Bill C-22, according to a Hacker News post, which critics including the Canadian Civil Liberties Association say lets the government order digital services to build surveillance capabilities without judicial authorization and in secret, potentially requiring retention of location, contacts, and app-use data for up to six months. Canadian VPN provider Windscribe said it will not comply and is leaving Canada. The post says all opposition parties opposed the bill; the supplied material does not independently verify the bill&\#x27;s final text or passage.

hackernews · slopinthebag · Dec 16, 23:44

**「Background」** Lawful-access mandates require communications providers to assist with government interception or retain data; Canada’s Bill C-22 would apply that model to “any digital service,” according to the CCLA’s description. The bill’s critics focus on two design choices—no judicial authorization and secret orders—which they say would turn messaging apps, smart-home devices, and phones into surveillance infrastructure.

**「Provider obligations and fallout」** Covered digital-service providers in Canada face potential secret orders to build lawful-access capabilities and retain location, contact, and app-use data for up to six months; Windscribe says it will not comply and is leaving the country. The government&\#x27;s lawful-access page states that C-22 was amended to require a warrant or production order, so the source post&\#x27;s claim that no judicial authorization is required is contested and the practical scope of provider obligations remains disputed.

**「Community discussion」** Yegor of Windscribe argued in comments that C-22 moved through the House and Senate with little media or public attention after being tabled in March, and urged people to follow legislation early. Other commenters raised whether the bill could compel Canadian-linked services used abroad and argued that mandated access systems become attack surfaces, with one citing Salt Typhoon&\#x27;s compromise of AT&amp;T and Verizon through CALEA wiretap systems, while another expected Charter challenges.

<details><summary>References</summary>
<ul>
<li><a href="https://www.canada.ca/en/services/policing/police/crime-and-crime-prevention/lawful-access.html">Lawful access - Canada.ca</a></li>
<li><a href="https://www.ctvnews.ca/world/article/canadian-tech-company-leaving-country-over-liberal-lawful-access-bill/">Canadian tech company leaving country over Liberal &#x27;lawful ...</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#surveillance`, `#canada`, `#tech policy`, `#vpn`

---

<a id="item-tech-news-7"></a>
### [fast.ai essay: AI may erode problem-finding research](https://www.fast.ai/posts/2026-12-09-problem-finding/) ⭐️ 7.0/10

A fast.ai essay argues that current AI models are built to solve well-specified problems with clear constraints, and that this focus may undermine decades of research on problem-finding—the work of identifying which problems are worth solving. The piece is commentary rather than a report of a new model or measured result, and it prompted debate among AI and software practitioners. Commenters disagreed about the framing: one said the title is backwards because the essay actually argues AI neglects that research, while others described AI as a useful problem-finding collaborator only when a human supplies direction.

hackernews · eigenBasis · Dec 16, 16:23 · [Discussion](https://news.ycombinator.com/item?id=50921804)

**「Context」** The essay is the first part of a two-part series arguing that the current AI trajectory undermines more than 50 years of research on effective problem solving. That research tradition is the backdrop for its claim that current AI models are built in ways that conflict with established findings about problem solving.

**「Impact」** For teams applying AI to software work, the essay&\#x27;s distinction suggests treating problem framing as a human-led step and using models as collaborators; commenters who use frontier models say the models still need direction and iterative back-and-forth.

**「Community discussion」** Commenters split over the essay&\#x27;s framing. gavmor argued the title is backwards because the essay says AI neglects, rather than disproves, problem-finding research; iainmerrick and here\_to\_learn described AI as useful for problem-finding when a human provides guidance and iterates with it.

<details><summary>References</summary>
<ul>
<li>AI Undermines Decades of Research on Effective Problem Solving – fast.ai</li>
<li>AI Undermines Decades of Research on Effective Problem Solving – fast.ai</li>

</ul>
</details>

**Tags**: `#AI problem solving`, `#problem finding`, `#human-AI collaboration`, `#AI education`, `#fast.ai`

---

<a id="item-tech-news-8"></a>
### [Google announces Gemini Live 1 and Live Duplex 1 voice models](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) ⭐️ 7.0/10

Google announced Gemini Live 1 and Gemini Live Duplex 1, real-time voice models that it says are available through Google AI Studio and the Live Interactions API. Gemini Live 1 \(gemini-live-1\) is positioned for production voice agents, while Gemini Live Duplex 1 \(gemini-live-duplex-1\) adds full-duplex interaction, WebRTC and WebSocket transport, asynchronous tool calling, and Google Search grounding. The supplied material is a vendor announcement and does not include independent benchmarks or a full pricing breakdown.

hackernews · acossta · Dec 16, 20:07 · [Discussion](https://news.ycombinator.com/item?id=50925298)

**「Background」** Full-duplex voice interaction lets a model listen and speak at the same time instead of waiting for a user to finish a turn. Google is making both models available in AI Studio and the Live Interactions API, and launch coverage says Gemini Live 1 is also rolling out in the Gemini mobile app.

**「Impact for voice-agent developers」** Teams upgrading production voice agents target a different model ID \(\`gemini-live-1\` via AI Studio and the Gemini API\) than teams building on Duplex, which is exposed only through the Live Interactions API as \`gemini-live-duplex-1\` over WebRTC or WebSocket — so Duplex is not a drop-in swap for an existing Gemini API integration. Because Duplex adds asynchronous tool calling, applications must handle tool results arriving while the conversation continues rather than blocking the audio stream on each call.

**「Community discussion」** One commenter reported that after a couple of minutes in AI Studio, Gemini Live Duplex 1&\#x27;s audio lagged behind the on-screen transcript, which stayed a few sentences ahead; they suspected a UI problem. Another described a feedback loop when using a microphone and speakers at high volume, with Gemini Live 1 recognizing the problem but failing to isolate its own voice, while a third brief trial reported that it &quot;seems good.&quot;

<details><summary>References</summary>
<ul>
<li>Pushing the frontier of natural conversations with Gemini Live 1 and Gemini Live Duplex 1</li>
<li>Google releases Gemini Live Duplex 1 and Gemini Live 1</li>
<li>Gemini Live 1 and Duplex 1 Launch: App Rollout, API Access</li>
<li><a href="https://aistudio.google.com/docs/models/gemini-live-duplex-1">Gemini Live Duplex 1 - Gemini API | Google AI Studio</a></li>

</ul>
</details>

**Tags**: `#Gemini`, `#voice AI`, `#real-time API`, `#Google`, `#model release`

---

<a id="item-tech-news-9"></a>
### [Xiaomi RF team&\#x27;s low-voltage GaN 6G PA paper accepted at IEDM 2026](https://card.weibo.com/article/m/show/id/2309405376796341698849) ⭐️ 7.0/10

Xiaomi&\#x27;s handset RF team, with Suzhou Nengxun High-Energy Semiconductor and the Hong Kong University of Science and Technology, had a paper accepted at IEDM 2026 on a broadband low-voltage GaN RF power amplifier for the U6G candidate band \(6.425–7.125 GHz\). The paper reports 57% power-added efficiency and 39 dBm saturated output power at 10 V supply under continuous-wave testing, aimed at easing conventional GaN&\#x27;s high-voltage mismatch with handset power constraints. The source describes a conference paper and chip measurement, not a shipping phone component; it also marks the team&\#x27;s second consecutive IEDM acceptance after last year&\#x27;s debut.

telegram · zaihuapd · Dec 16, 13:37

**「Background」** U6G in this context is the 6.425–7.125 GHz band, corresponding to 3GPP NR n104 and providing 700 MHz of continuous spectrum for 5G-A capacity and future 6G. The IEDM session listing frames the handset target as Power-Class-1.5, and Xiaomi says this is its second consecutive IEDM paper after a first appearance last year.

**「Impact」** Handset RF designers evaluating U6G front ends get a concrete low-voltage GaN benchmark—57% PAE and 39 dBm at 10 V over 6.425–7.125 GHz—but the result is a paper-level chip measurement, with no phone integration or commercial availability disclosed.

<details><summary>References</summary>
<ul>
<li><a href="https://iedm26.mapyourshow.com/8_0/sessions/session-details.cfm?ScheduleID=248">IEEE IEDM 2026 | 19-2 | 0.1-μm Y-gate Low-voltage GaN HEMT ...</a></li>
<li><a href="https://news.qq.com/rain/a/20261216A0FBIQ00">小米射频团队论文再登IEDM 低压氮化镓功放突破6G候选频段</a></li>

</ul>
</details>

**Tags**: `#6G`, `#GaN RF`, `#power amplifiers`, `#IEDM`, `#wireless hardware`

---

<a id="item-tech-news-10"></a>
### [Apple, Micron sign $8.5B deal for U.S.-made modem memory](https://www.macrumors.com/2026/12/16/apple-strikes-us-memory-deal/) ⭐️ 7.0/10

Apple and Micron announced an $8.5 billion agreement under which Micron will produce LPDDR5X memory at its Manassas, Virginia, plant from 2028 for Apple&\#x27;s future 5G modems, with production expected to continue into the next decade. The memory is intended for Apple&\#x27;s in-house cellular modems, and the site is described as the first U.S. facility to make LPDDR5X using a 1-alpha process. Micron will invest at least $1 billion more in the plant, bringing its total Virginia investment above $3.5 billion, and the project is expected to support more than 3,100 jobs.

telegram · zaihuapd · Dec 16, 15:15

**「Context: LPDDR5X and U.S. production」** LPDDR5X is a low-power DRAM standard, and Micron plans to build this modem memory using its 1-alpha \(1α\) process. Apple&\#x27;s newsroom says the deal marks the first U.S. production of LPDDR5X and the most advanced low-power DRAM ever manufactured domestically.

**「Impact」** The announced plan would give Apple a U.S.-based LPDDR5X source for its modem roadmap, but output starting in 2028 means it does not affect memory sourcing for Apple products shipping before then.

<details><summary>References</summary>
<ul>
<li><a href="https://www.apple.com/newsroom/2026/12/micron-and-apple-expand-partnership-with-american-made-memory/">Micron and Apple expand partnership with American-made... - Apple</a></li>

</ul>
</details>

**Tags**: `#Apple`, `#Micron`, `#LPDDR5X`, `#semiconductor manufacturing`, `#supply chain`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Bank stocks enter bear market after record 12-day losing streak](https://www.cnbc.com/2026/12/16/bank-stocks-fall-for-12-days-as-yield-and-cyber-risks-mount.html) ⭐️ 7.0/10

The SPDR S&amp;P Bank ETF fell for a record 12th straight session, dropping 13% over the stretch and pushing bank stocks into a bear market, as investors weighed a flattening yield curve and rising cybersecurity risks.

rss · CNBC Finance · Dec 16, 22:44

**「Background」** A flattening yield curve narrows the gap between 2-year and 10-year yields, which can hurt banks&\#x27; net interest income by raising the interest they pay to keep deposits while making longer-term loan funding more difficult; the spread was about 0.20 percentage point on Wednesday.

**「Impact」** Smaller banks are especially exposed, according to a Goldman Sachs note, because cyber defenses add costs and a flat curve can squeeze the margin between deposit costs and loan income.

**Tags**: `#bank stocks`, `#yield curve`, `#cybersecurity risk`, `#market selloff`, `#financial sector`

---
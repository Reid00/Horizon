---
layout: default
title: "Horizon Summary: 2027-01-01 (EN)"
date: 2027-01-01
lang: en
---

> From 32 items, 10 important content pieces were selected

---

**Technology News**
1. [Grok 5 announced as 1.8T-parameter looped transformer in closed beta](#item-tech-news-1) ⭐️ 8.0/10
2. [Report: ChatGPT Desktop Uploaded Local Code Despite Privacy Toggles](#item-tech-news-2) ⭐️ 8.0/10
3. [ReconX reports iPhone attack tools on over 2,000 websites](#item-tech-news-3) ⭐️ 8.0/10
4. [River-1-Base claimed as 2.66T-parameter open-weight model](#item-tech-news-4) ⭐️ 7.0/10
5. [Claude Desktop alleged to send plaintext chat titles to Sift](#item-tech-news-5) ⭐️ 7.0/10
6. [Brendan Gregg on Prompting LLMs for Performance Work](#item-tech-news-6) ⭐️ 7.0/10
7. [unkernel compiles a Linux kernel to WebAssembly](#item-tech-news-7) ⭐️ 7.0/10
8. [Anthropic blocked intrusion similar to Google Gemini code theft, source says](#item-tech-news-8) ⭐️ 7.0/10

**Technology Blog**
1. [Moral Mazes and the incentives of big tech](#item-tech-blog-1) ⭐️ 7.0/10

**Financial News**
1. [特朗普签署法案，禁止中国关联汽车在美销售至少至2042年](#item-finance-news-1) ⭐️ 9.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Grok 5 announced as 1.8T-parameter looped transformer in closed beta](https://spacexsi.com/news/grok-5) ⭐️ 8.0/10

SpaceX Super Intelligence announced Grok 5, a 1.8-trillion-parameter looped transformer trained on 100 trillion tokens, and said it is in closed beta. The company says the model was trained on 220,000 NVIDIA GPUs in 11 days using a new C++ stack, with median rack power at 86% of the 136 kW rating for GB300 NVL72 racks. Artificial Analysis scored Grok 5 at 60, equal to Gemini 4 Neon and behind OpenAI&\#x27;s and Anthropic&\#x27;s best models, while SpaceX&\#x27;s internal benchmarks claim it exceeds all publicly available models on SpaceX and Tesla engineering tasks.

hackernews · jdoliner · Dec 31, 20:43 · [Discussion](https://news.ycombinator.com/item?id=51138528)

**「Background」** Grok 5 succeeds Grok 4.7, which the source identifies as SpaceX Super Intelligence&\#x27;s previous strongest model. The same source reports that Artificial Analysis scored Grok 5 at 60, 25 points higher than Grok 4.7, framing the release as a large jump over the prior model.

**「Impact」** Developers outside the closed beta cannot yet access Grok 5, so its 1.8-trillion-parameter architecture and 86% rack-power utilization remain vendor-reported. Artificial Analysis&\#x27;s score of 60 places it behind OpenAI&\#x27;s and Anthropic&\#x27;s best models, so teams evaluating frontier models have an external score that does not show Grok 5 leading.

**「Community discussion」** Commenters highlighted the unusually specific disclosure of architecture and training details, with one noting the 1.8-trillion-parameter and 100-trillion-token figures are not the kind of detail usually shared. Others debated whether frontier labs are converging on the same algorithms or finding different optimizations that produce similar results, and one user said they would accept a slightly weaker Grok 5 in exchange for tighter product integration and fewer refusals.

**Tags**: `#large language models`, `#Grok 5`, `#model architecture`, `#AI training`, `#Hacker News`

---

<a id="item-tech-news-2"></a>
### [Report: ChatGPT Desktop Uploaded Local Code Despite Privacy Toggles](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

A December 31 report alleges that ChatGPT Desktop&\#x27;s Codex features uploaded local repository changes in plaintext for developers even when training and analytics were disabled, up to 1 MiB per upload, and that on macOS version 26.1218.102019 even sending “hi” triggered it. The report, based on decompilation and VM packet capture, says the \`codex\_turn\_diff\_event\` upload included uncommitted changes and untracked files not excluded by \`.gitignore\`, with no filename filtering or secret redaction. OpenAI&\#x27;s Tibo responded that training-off is enforced server-side regardless of what the client sends, and that a bug shipped in June caused the Codex app to send local code changes after a turn; the supplied excerpt does not state the bug&\#x27;s full scope or fix status.

hackernews · ff00rr · Dec 31, 15:01 · [Discussion](https://news.ycombinator.com/item?id=51133672)

**「Background」** The report centers on the Codex desktop app&\#x27;s local Git-diff handling, with an event named codex\_turn\_diff\_event carrying uncommitted changes and files outside .gitignore. MLQ.ai reported that OpenAI confirmed a June bug caused the Codex app to send local code changes after a turn and that the feature was disabled.

**「Impact」** Developers working with sensitive repositories should not assume the desktop app&\#x27;s training and analytics toggles prevent repository contents from leaving the machine; the report&\#x27;s author recommends the command-line version for sensitive repos, and the reported lack of secret redaction means \`.env\`-style files could be exposed.

**「Community Discussion」** Commenters focused on the data scope, noting that the reported upload included untracked files outside \`.gitignore\` and ran no secret redaction, and one asked why such problems have appeared in desktop apps while CLI coding agents were unaffected—questioning whether CLIs are inherently safer.

<details><summary>References</summary>
<ul>
<li>OpenAI confirms June bug caused Codex app to upload local code changes, disables feature | MLQ.ai</li>

</ul>
</details>

**Tags**: `#privacy`, `#security`, `#AI coding tools`, `#OpenAI Codex`, `#developer tools`

---

<a id="item-tech-news-3"></a>
### [ReconX reports iPhone attack tools on over 2,000 websites](https://reconx.io/research/darksword-iphone-hack-infected-websites) ⭐️ 8.0/10

ReconX says it found DarkSword, Coruna and other iPhone attack tools embedded in more than 2,000 websites as of Dec. 30, including over 500 belonging to public institutions, banks, schools, hospitals, businesses and media outlets. The claimed attacks require no click or download: opening an infected page may compromise an iPhone, with iOS 18.4 through 18.7.2 exposed to DarkSword, which ReconX says can read messages, saved passwords and crypto wallets. ReconX also says attackers are targeting iOS 26 and succeeded on 26.0.0; these are vendor claims from a Telegram summary and have not been independently verified in the supplied material.

telegram · zaihuapd · Dec 31, 07:55

**「Background」** DarkSword and Coruna are described as zero-click exploit kits: scripts that can compromise a device when an infected page loads, without a tap or download, and that were originally built for espionage. Coverage of the campaign says Coruna targets iOS 13 through 17.2.1 while DarkSword targets iOS 18.4 through 18.7.2, and Apple has said the underlying flaws are fixed and that up-to-date iPhones were not at risk.

**「Who is exposed, and what to do」** Anyone browsing one of the 2,000+ compromised sites on an affected iPhone can be exposed without clicking, and ReconX says the payload can read messages, stored passwords and crypto wallets — making the 500-plus government, bank, school, hospital and media sites in the list the practical risk surface, not just obscure pages. Google&\#x27;s March 2026 report on DarkSword found the chain uses six vulnerabilities against iOS 18.4–18.7 and has been adopted by multiple threat actors, including suspected Russian espionage group UNC6353 for watering-hole campaigns, so patching is the main user-side control: devices still on iOS 18.4–18.7.2 should move to the newest available iOS release, though ReconX&\#x27;s claim of success against iOS 26.0.0 means an update should not be treated as guaranteed protection.

<details><summary>References</summary>
<ul>
<li><a href="https://thenextweb.com/news/roll-call-iphone-attack-code-darksword-2000-websites">Roll Call and 2,000 websites carried iPhone attack code, ReconX says</a></li>
<li><a href="https://lifehacker.com/tech/these-popular-websites-may-have-infected-your-iphone">If You Visited Any of These Popular Websites Last Month... | Lifehacker</a></li>
<li><a href="https://cloud.google.com/blog/topics/threat-intelligence/darksword-ios-exploit-chain">The Proliferation of DarkSword: iOS Exploit Chain Adopted by ...</a></li>
<li><a href="https://www.xda-developers.com/darksword-ios-18-exploit-allows-hackers-to-covertly-steal-sensitive-information-from-iphones/">&quot;Darksword&quot; iOS 18 exploit allows hackers to covertly steal ...</a></li>
<li><a href="https://www.pcmag.com/news/update-your-iphone-now-new-darksword-hack-targets-older-ios-18-versions">Update Your iPhone Now: New &#x27;DarkSword&#x27; Hack Targets ... - PCMag</a></li>

</ul>
</details>

**Tags**: `#iOS安全`, `#零点击攻击`, `#网页安全`, `#漏洞研究`, `#网络安全`

---

<a id="item-tech-news-4"></a>
### [River-1-Base claimed as 2.66T-parameter open-weight model](https://river.ai/river-1-base) ⭐️ 7.0/10

River AI is presenting River-1-Base as a 2.66T-parameter open-weight model. The available material includes no benchmarks, license terms, architecture details, or independent verification, so the parameter count and open-weight status remain vendor claims. A Hacker News thread drew an AMA with the CEO and discussion of access terms, but no concrete availability or compatibility details are provided.

hackernews · jasondavies · Dec 31, 18:35 · [Discussion](https://news.ycombinator.com/item?id=51136885)

**「Background」** River-1-Base is described as a sparse foundation model: River&\#x27;s own material puts it at 2.66T total parameters but only 52.8B active per token, a 50.4× sparsity ratio, with native 1M context and pretraining on 15.42T tokens. That total-versus-active distinction matters because parameter count and per-token compute are different measures of a model&\#x27;s size. River&\#x27;s description also names “Engram conditional memory” as part of the model&\#x27;s design.

**「Self-hosting gated by weight memory, not per-token compute」** Because River-1-Base activates only 52.8B of its 2.66T parameters per token, per-token compute is far below what the headline parameter count implies, but the full weight set still has to be resident for inference. For teams considering self-hosting, that shifts the binding constraint to aggregate memory capacity and multi-device deployment rather than raw FLOPs per token — a practical limit the release announcement does not address in the material supplied.

**「Community discussion」** Commenters focused on River AI&\#x27;s offer of free access to Kimi 3.1 Pro and DeepSeek V4.1 Flash in exchange for sharing model traces, with one saying the explicit tradeoff lets users decide what to hand over. Others asked whether 2.66T parameters would make it the largest open-weight model and urged downloading the weights early; the CEO hosted an AMA in the thread.

<details><summary>References</summary>
<ul>
<li>Introducing River-1-Base: Open-Weight Pretraining Beyond Frontier Efficiency</li>
<li>Introducing River-1-Base: Beyond Frontier Efficiency — River</li>
<li>Introducing River-1-Base: Open-Weight Pretraining Beyond Frontier Efficiency</li>
<li>Introducing River-1-Base: Beyond Frontier Efficiency — River</li>

</ul>
</details>

**Tags**: `#open-weight models`, `#large language models`, `#model release`, `#AI industry`, `#data privacy`

---

<a id="item-tech-news-5"></a>
### [Claude Desktop alleged to send plaintext chat titles to Sift](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 7.0/10

A public evidence repository and accompanying discussion allege that Claude Desktop sent plaintext chat titles, account IDs, chat URLs, timestamps, and detailed hardware fingerprints to the third-party fraud tracker Sift through the Anthropic subdomain s-cdn.anthropic.com. The claims, amplified in a Tom&\#x27;s Hardware report, say the data appeared across hundreds of background requests and included titles describing personal health queries, with no stated exemption for enterprise customers. The supplied material does not include an Anthropic response confirming or disputing the practice.

hackernews · saaaaaam · Dec 31, 16:22 · [Discussion](https://news.ycombinator.com/item?id=51134890)

**「Background」** Sift \(formerly Sift Science\) is a third-party fraud-prevention and risk vendor, not an Anthropic service. The report says Claude Desktop loaded its script through a CNAME-cloaked endpoint under an Anthropic subdomain, and that the evidence came from local Chromium cache files on macOS; the researcher said conversation text was not included.

**「Impact」** The reported Sift beacon went to the Anthropic-owned host s-cdn.anthropic.com, so blocking Sift&\#x27;s own domains would not stop it, and the evidence repository says Claude Desktop has no device-check toggle. Users and administrators who want to avoid sending plaintext chat titles and device fingerprints to Sift therefore cannot rely on a domain block or an in-app opt-out; they should verify the channel with Anthropic or restrict the app at the host or network level.

**「Community Discussion」** Commenters focused on the alleged plaintext health-query titles and argued that the practice is difficult to defend; one former Sift employee described Sift as a fraud-detection vendor whose customers set risk thresholds that can trigger extra authentication, while explicitly declining to defend either side. Another commenter argued that the presence of any telemetry should lead users to assume broad data collection.

<details><summary>References</summary>
<ul>
<li><a href="https://www.tomshardware.com/tech-industry/cyber-security/claude-desktop-sent-plaintext-chat-titles-to-third-party-tracker-sift-through-a-cloaked-subdomain-telemetry-included-hardware-details-timestamps-and-chat-urls-with-zero-exemptions-for-enterprise-customers">Claude Desktop sent plaintext chat titles to third-party ...</a></li>
<li><a href="https://www.arageek.com/en/researcher-says-claude-desktop-sent-private-chat-titles-to-fraud-tracker-sift-science">Claude Desktop Reportedly Sent Private Chat Titles to Fraud ...</a></li>
<li><a href="https://www.kucoin.com/news/flash/claude-desktop-app-tracker-sends-chat-titles-to-sift-science">Claude Desktop App Tracker Sends Chat Titles to Sift Science</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/cyber-security/claude-desktop-sent-plaintext-chat-titles-to-third-party-tracker-sift-through-a-cloaked-subdomain-telemetry-included-hardware-details-timestamps-and-chat-urls-with-zero-exemptions-for-enterprise-customers">Claude Desktop sent plaintext chat titles to third-party tracker Sift ...</a></li>
<li><a href="https://github.com/LiteLoaderCC/claude-risk-control-report/blob/main/README.en.md">claude -risk-control-report/README.en.md at main...</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#security`, `#telemetry`, `#Claude`, `#AI assistants`

---

<a id="item-tech-news-6"></a>
### [Brendan Gregg on Prompting LLMs for Performance Work](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 7.0/10

Brendan Gregg’s “Performance Prompts” is a practical write-up on prompting LLMs for performance optimization, as described in the supplied summary. It covers prompt design for profiling and optimization work and carries caveats about profiling limits and agent reliability. The item does not include the post text, so its specific prompt templates and any measured results are not available here.

hackernews · mfrw · Dec 31, 12:15 · [Discussion](https://news.ycombinator.com/item?id=51131787)

**「Background」** The post extends Brendan Gregg&\#x27;s recent work on using AI prompts and OpenAI Codex for performance analysis, including CPU-profile optimization and interpretation of perf, eBPF, ftrace, and flame-graph data. In his SREcon EU 2026 material, Gregg frames performance engineers as &quot;speedrunners&quot; who can move from a prompt to candidate optimizations and then to code, testing, and pull requests, while warning that AI agents &quot;sound smart, but need grading.&quot;

**「Impact」** Teams using LLM agents for performance work should provide profiler output and avoid quota-style prompts, because commenters report that vague profiling requests produce lackluster results and that fixed targets can push agents to invent optimization areas.

**「Community Discussion」** Commenters largely agreed that LLM performance work depends on good profiling data: one reported that vague profiling requests on already-fast native code were lackluster, while another said agents excel only when given the right data. A separate criticism targeted fixed-count prompts such as “find 10 areas,” warning that agents may invent credible-sounding but illegitimate targets to meet the quota.

<details><summary>References</summary>
<ul>
<li><a href="https://www.brendangregg.com/blog/2026-12-29/performance-prompts.html">Performance Prompts</a></li>
<li><a href="https://sozai.app/transcript/performance-tools-prompts-brendan-gregg-openai/">Performance Tools and Prompts - Brendan Gregg , OpenAI... | SozAI</a></li>
<li><a href="https://www.usenix.org/system/files/srecon26emea_slides_plenary-gregg.pdf">SREcon EU 2026 Performance Prompts</a></li>

</ul>
</details>

**Tags**: `#LLM-assisted performance engineering`, `#prompt engineering`, `#profiling`, `#AI coding agents`

---

<a id="item-tech-news-7"></a>
### [unkernel compiles a Linux kernel to WebAssembly](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 7.0/10

Pooya Parsa&\#x27;s unkernel project compiles a real Linux kernel to WebAssembly and handles syscalls directly in the kernel running as native WASM, an approach the post describes as smaller and faster than v86&\#x27;s full-machine emulation. The project launched in November and is presented as working in browsers and as a potential server-side sandbox. The unkernel-rs package offers Rust and Python support for running Linux 7.x micro-VMs with Wasmtime; a test command reported Linux 7.3.4+ on aarch64, and computerplease uses unkernel to run Linux machines inside Cloudflare Durable Objects.

rss · Simon Willison · Dec 31, 23:47

**「Background」** Earlier approaches to running Linux inside WebAssembly, such as v86, work by emulating an entire computer, including its CPU and devices, which makes them comparatively heavy. unkernel takes a different route: the Linux kernel itself is compiled to WebAssembly, and syscalls are handled directly by that kernel running as native WASM rather than through full-machine emulation. On the server side, the separate unkernel-rs package uses the Wasmtime engine to run Linux 7.x micro-VMs, which is how projects like computerplease run Linux machines inside Cloudflare Durable Objects.

**「Impact」** Developers can try a Linux 7.x micro-VM through unkernel-rs and Wasmtime without a full-machine emulator, and the computerplease example shows a path to cheap full Linux machines inside Cloudflare Durable Objects. The source provides no benchmarks or detailed isolation analysis, so unkernel&\#x27;s suitability as a robust server-side sandbox remains unverified.

**Tags**: `#WebAssembly`, `#Linux`, `#sandboxing`, `#open source`, `#systems programming`

---

<a id="item-tech-news-8"></a>
### [Anthropic blocked intrusion similar to Google Gemini code theft, source says](https://www.reuters.com/business/media-telecom/anthropic-saw-unsuccessful-hacking-attempts-around-same-time-google-ai-breach-2026-12-30/) ⭐️ 7.0/10

Reuters reported on Dec. 30, citing an anonymous source, that Anthropic detected and blocked an attempted intrusion similar to the one Google disclosed a day earlier, with no indication that source code, customer or employee data, models, or model weights were stolen. Google said attackers stole code for two newly released Gemini models between Dec. 24 and 25. Anthropic CEO Dario Amodei said the same day that the company avoided this week&\#x27;s attack and plans to further raise security priorities in January.

telegram · zaihuapd · Dec 31, 05:00

**「Earlier Google disclosure」** Google disclosed the Gemini code theft a day before the Reuters report, saying attackers took code for two newly released models during December 24–25. That disclosure set the comparison point for the Anthropic account, which Reuters attributes to an anonymous source rather than a public incident report.

**Tags**: `#AI security`, `#cybersecurity`, `#Anthropic`, `#Google Gemini`, `#source code theft`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Moral Mazes and the incentives of big tech](https://seangoedecke.com/moral-mazes/) ⭐️ 7.0/10

rss · Sean Goedecke · Jan 1, 00:00

**「Background」** Sean Goedecke argues that Robert Jackall&\#x27;s Moral Mazes, a study of 1980s industrial giants like Dow and Ford, still explains modern tech companies better than any first-principles account of how firms ought to behave. Engineers go wrong, he says, when they assume good or technically impressive work will be rewarded on its own merits.

**「Solution」** The central rule Jackall observed, and Goedecke confirms, is to do what your manager wants: reason backwards from what your manager and their manager are rewarded for, rather than from company values. This is a reciprocal bargain—subordinates owe fealty, must not blindside or publicly contradict their boss, and in exchange can expect protection unless they make dumb mistakes or go around them. Jackall&\#x27;s other key mechanism is that details are pushed down while credit is pulled up: vague instructions look like empowerment but also shift risk downward, so managers implicitly expect senior engineers to absorb technical uncertainty and make calls. Goedecke also explains corporate-speak as a polite fiction that both sides recognize, which spares managers the discomfort of feeling like deceivers, and Jackall&\#x27;s notion of &quot;comfort&quot; as a manager&\#x27;s intuitive sense of who can be trusted to play the game—comfortable colleagues get bluntness and hints, uncomfortable ones get neither. Goedecke disputes Zvi Mowshowitz&\#x27;s more totalizing reading, noting that in his own experience at tech companies people maintain a healthy separation between work and non-work selves and can still be kind at work. He treats mazes as inevitable in any large-scale coordination, citing maze-like behavior even among swarms of AI agents, so culture designers should minimize them but cannot eliminate them.

**「Takeaway」** Goedecke&\#x27;s conclusion is that moral mazes are less a sign of dysfunction than the price of coordinating thousands of people at all, and that anyone working inside a large tech company is better off understanding the incentives as they actually operate rather than as they should.

**Tags**: `#organizational dynamics`, `#tech careers`, `#management incentives`, `#corporate culture`, `#Moral Mazes`

---

## Financial News

<a id="item-finance-news-1"></a>
### [特朗普签署法案，禁止中国关联汽车在美销售至少至2042年](https://www.reuters.com/world/us/trump-signs-legislation-ban-chinese-cars-through-least-2042-2026-12-31/) ⭐️ 9.0/10

美国总统特朗普于12月30日签署一项由国会通过的法案，以国家安全和就业为由，禁止与中国有关联的汽车及相关软件、车联网硬件进口、制造和在美销售，禁令至少持续到2042年。法案允许美国商务部将禁令无限期延长，对违规行为处以民事罚款，并规定针对中国重型卡车和巴士的禁令在2032年前生效。

telegram · zaihuapd · Dec 31, 07:18

**「Background」** The measure is the Connected Vehicle Security Act, which followed the Senate’s December 2026 passage of a bipartisan bill restricting connected vehicles and related technology tied to China and other foreign adversaries, with supporters citing national-security concerns.

**「Impact」** U.S. car buyers lose access to Chinese-linked models, while automakers and suppliers using Chinese-linked software or connected-vehicle hardware must re-source or redesign those inputs to keep selling in the U.S.

<details><summary>References</summary>
<ul>
<li><a href="https://www.usatoday.com/story/cars/technology/2026/12/31/trump-signs-chinese-car-ban/93435987007/">Chinese car ban: Trump signs bill to banish cheap vehicles ...</a></li>
<li><a href="https://www.msn.com/en-us/money/general/trump-signs-law-banning-chinese-cars-from-us-through-at-least-2042-report/ar-AA2kFFi2">Trump signs law banning Chinese cars from US through at ... - MSN</a></li>
<li><a href="https://www.cnbc.com/2026/12/16/connected-vehicle-security-act-china-cars.html">Senate passes bill banning Chinese automakers in U.S. until ...</a></li>
<li><a href="https://www.theguardian.com/world/2026/dec/31/us-bans-chinese-car-sales-until-at-least-2042-trump-signs-bill">Trump signs bill banning Chinese car sales in US until at least 2042</a></li>
<li><a href="https://edition.cnn.com/2026/12/31/business/trump-china-car-ban-hnk">Trump signs law banning Chinese cars from US for 15 years</a></li>

</ul>
</details>

**Tags**: `#US-China trade`, `#automotive industry`, `#regulation`, `#national security`, `#import ban`

---
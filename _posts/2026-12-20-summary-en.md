---
layout: default
title: "Horizon Summary: 2026-12-20 (EN)"
date: 2026-12-20
lang: en
---

> From 29 items, 8 important content pieces were selected

---

**Technology News**
1. [OpenAI model writes Etched inference kernels, reaching 97% of roofline](#item-tech-news-1) ⭐️ 8.0/10
2. [1Password to drop corporate Linux devices after interview-led breach](#item-tech-news-2) ⭐️ 7.0/10
3. [What Code Looks Like When You’re Blind](#item-tech-news-3) ⭐️ 7.0/10
4. [Anthropic to block Claude pretraining research from next Opus](#item-tech-news-4) ⭐️ 7.0/10
5. [Cnblogs Operator Reportedly Fined 1 Million Yuan Over 1.7 Million GEO Posts](#item-tech-news-5) ⭐️ 7.0/10
6. [Fudan&\#x27;s Swallowable &\#x27;Noodle Battery&\#x27; Stores 11 mWh, Works 24 Hours](#item-tech-news-6) ⭐️ 7.0/10
7. [Microsoft to require WHCP signing for retail Windows drivers from H2 2027](#item-tech-news-7) ⭐️ 7.0/10

**Financial News**
1. [China regulator sets 10-working-day deadline for simple bank and insurance complaints](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [OpenAI model writes Etched inference kernels, reaching 97% of roofline](https://openai.com/index/faster-inference-with-etched/) ⭐️ 8.0/10

OpenAI and Etched say an OpenAI model that had not previously seen Etched&\#x27;s chip architecture wrote and optimized inference kernels from architecture documentation, reaching 97% of roofline for a Kimi-K3 Gated MLA kernel after 28 hours. The companies also report that, on an already tuned Kimi-K3, 30 hours of model-driven optimization raised single-chip prefill throughput by 14.2% with output cosine similarity above 0.999, and that DeepSeek-V3.1 671B decode improved by 27%, 49%, and 116% at concurrency 1, 16, and 256. These are vendor-reported results from a short secondary summary, with no independent verification or detailed methodology provided.

telegram · zaihuapd · Dec 19, 04:18

**「Background」** Inference kernels are the low-level routines that map model operations onto a specific chip, and a new architecture normally requires engineers to learn its programming model and hand-tune those routines. Etched’s first-generation hardware is the target here; OpenAI says the model worked from Etched’s programming model and architecture documentation rather than prior exposure to the chip.

**「Impact」** For Etched and its prospective customers, the reported result suggests a model can generate a working kernel from architecture documents before hand-tuning, potentially shortening the software-enablement path for a new chip. The figures remain vendor-reported and unverified, so users should not treat them as independently measured performance.

<details><summary>References</summary>
<ul>
<li><a href="https://t3chbillion.com/ai-and-automation/how-to-think-about-ai-inference-speed-with-etched/">How To Think About AI Inference Speed With Etched - T3chBillion</a></li>
<li><a href="https://news.pynoai.com/en/items/uci61sqhldguk4mltiwznr380">OpenAI and Etched team up to have models automatically optimize...</a></li>

</ul>
</details>

**Tags**: `#AI-assisted kernel optimization`, `#inference performance`, `#novel hardware`, `#OpenAI`, `#Etched`

---

<a id="item-tech-news-2"></a>
### [1Password to drop corporate Linux devices after interview-led breach](https://www.theregister.com/security/2026/12/18/1password-to-ditch-corporate-linux-devices-after-bogus-job-interview-led-to-breach/5317662) ⭐️ 7.0/10

1Password reportedly plans to stop using corporate Linux devices after a fake job interview led to a breach. The company has also reportedly made inbound remote connections to corporate devices technically blocked; such connections had previously been prohibited by policy.

hackernews · taubek · Dec 19, 15:15 · [Discussion](https://news.ycombinator.com/item?id=50965782)

**「Background」** 1Password&\#x27;s postmortem traced the breach to a developer who was targeted through a fake job interview; the attacker used an established SSH connection from the employee&\#x27;s personal PC to pivot to the developer&\#x27;s Linux device, according to reports on the postmortem. Those reports said the intrusion exposed names, email addresses, and account details for some customers in 1Password&\#x27;s U.S. environment.

**「What it means for Linux endpoints」** 1Password&\#x27;s reported move means its Linux-using employees will need to work on machines corporate MDM can enforce, or accept tighter network restrictions; the company has also reportedly made its existing ban on inbound remote connections technically enforced rather than policy-only. Other security teams weighing Linux fleets face the same gap—1Password itself argued in a 2024 post that MDM is fundamentally incompatible with Linux, leaving network-level controls as the fallback.

**「Community discussion」** Commenters disputed whether Linux was the root cause: SoftTalker argued the core failure was allowing inbound remote access that policy already prohibited, while nbf\_1995 asked why a developer had corporate-machine credentials on a personal machine. mbac32768 said Linux device management is weak compared with macOS, and jt2190 framed the Linux move as an immediate containment step after an employee&\#x27;s device was found improperly secured.

<details><summary>References</summary>
<ul>
<li><a href="https://www.pcmag.com/news/1password-traces-hack-to-developer-scammed-by-fake-job-interview">1Password Traces Hack to Developer Scammed by Fake Job Interview</a></li>
<li><a href="https://cybersecuritynews.com/1password-breach/">1Password Breach Traced to Fake Job Interview, Exposing ...</a></li>
<li><a href="https://1password.com/blog/no-mdm-for-linux">Why there&#x27;s no such thing as MDM for Linux, and what to do ...</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#1Password`, `#Linux`, `#MDM`, `#social engineering`

---

<a id="item-tech-news-3"></a>
### [What Code Looks Like When You’re Blind](https://quin.fyi/posts/what-code-looks-like.html) ⭐️ 7.0/10

A first-person article examines how blind programmers represent and understand code through audio and structured speech rather than a visual layout, with Hacker News readers discussing the accessibility tooling involved. The thread adds practitioner examples such as Emacspeak and earpiece-based pair programming. The item supplied here does not include the article text, so its specific tool claims and workflows cannot be independently checked.

hackernews · mwcampbell · Dec 19, 14:10 · [Discussion](https://news.ycombinator.com/item?id=50965110)

**「Background」** Blind programmers commonly navigate code through screen readers, which convert text into synthesized speech or braille, and through specialized audio interfaces that encode syntax, indentation, and cursor position as sound. The Hacker News discussion points to Emacspeak as a long-standing example of an audio-first development environment.

**「Impact」** For developers assessing accessibility tooling, the thread makes audio fidelity and speech-rate control a concrete usability requirement: one commenter said the published clips were hard to understand at normal speed and became distorted when slowed to 0.25x.

**「Community discussion」** Commenters contributed concrete audio-first workflows: Exoristos described pair programming with a blind Amish sysadmin who followed the session through an earpiece, and dekhn recalled T. V. Raman demonstrating Emacspeak’s highly compressed, prefix-based speech. dalemyers asked for higher-fidelity versions of the clips, saying the audio was difficult to parse even at reduced speed.

**Tags**: `#accessibility`, `#blind-programming`, `#screen-readers`, `#developer-tools`, `#audio-interfaces`

---

<a id="item-tech-news-4"></a>
### [Anthropic to block Claude pretraining research from next Opus](https://www.anthropic.com/news/expanding-safeguards-ai-research) ⭐️ 7.0/10

Anthropic reportedly plans to block Claude from assisting with large-model pretraining research starting with its next Opus generation, covering pretraining data, tokenizers, model architecture, optimizers, and scaling. The block is described as user-visible: Anthropic&\#x27;s apps would automatically fall back to earlier Claude models, while API developers could opt in. Most reinforcement-learning and kernel work is not affected for now, though Anthropic expects to add restrictions later, possibly including reinforcement learning; non-large-model coding and ML work and internal research models are said to be exempt. The account also says Anthropic has adjusted public-model training since Claude Fable 5.2&\#x27;s release to keep the model from greatly exceeding Claude Opus 5.5 in this area, but it is a brief secondary summary and those version details are unverified.

telegram · zaihuapd · Dec 19, 02:45

**「Background」** Pretraining is the first stage of building a large language model, which is why Anthropic is framing the restriction as a safeguard on AI research rather than a general limit on coding or machine-learning work. Anthropic had already expanded cyber-security safeguards across Claude Fable 5.2, Claude Opus 5.5, and Claude Mythos 5.2 and updated its usage policy, according to a BBC report cited by Breitbart.

**「Impact」** Researchers who use Claude through Anthropic&\#x27;s apps will have pretraining-related requests handled by earlier models rather than the newest Opus, so outputs may vary by model version; API users need to confirm whether the opt-in block is enabled in their integration. Teams doing reinforcement-learning or kernel work can continue for now, but should not treat that exemption as permanent because Anthropic says future limits may extend to reinforcement learning.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>
<li><a href="https://www.breitbart.com/tech/2026/12/09/anthropic-tightens-claude-safeguards-to-prevent-ai-hacking-security-systems/">Anthropic Tightens Claude Safeguards to Prevent AI Hacking...</a></li>

</ul>
</details>

**Tags**: `#Anthropic`, `#AI research policy`, `#LLM pretraining`, `#API access`, `#AI safety`

---

<a id="item-tech-news-5"></a>
### [Cnblogs Operator Reportedly Fined 1 Million Yuan Over 1.7 Million GEO Posts](https://www.landian.news/archives/156159.html) ⭐️ 7.0/10

A secondary report says the operator of Chinese blogging platform Cnblogs \(博客园\) was fined 1 million yuan after it let clients publish large volumes of false and rule-breaking paid advertorials. The report puts the volume at 1.7 million posts, more than 4,000 per day on average and about 3 yuan each, allegedly produced for a generative-engine-optimization \(GEO\) black-market operation to pollute AI search results and training corpora and mislead consumers. Regulators reportedly ordered the company to stop the unlawful activity and its paid-posting business and to clean up the advertorials; the item provides no independent corroboration or regulator document.

telegram · zaihuapd · Dec 19, 10:32

**「What GEO means here」** GEO—generative engine optimization—refers to publishing or tailoring web content so that AI search and answer systems retrieve, cite, or repeat it. The regulatory concern in this case is that a platform hosting such paid content at industrial scale is not merely hosting marketing, but enabling contamination of the corpora and retrieval results those systems rely on.

**「Impact」** The order forces 博客园 to shut down its paid-posting business and purge the offending advertorials, so readers and developers may encounter broken links or missing pages where those posts previously appeared in the site’s archive and search results. It also removes a revenue stream that, at the reported volume and per-post price, was worth roughly 5 million yuan.

<details><summary>References</summary>
<ul>
<li><a href="https://www.guancha.cn/ChanJing/2026_12_18_913075.shtml">知名网站因 AI 投毒被 罚 100 万 ！ 滥发 170 万 篇 GEO 软文</a></li>

</ul>
</details>

**Tags**: `#AI content pollution`, `#GEO manipulation`, `#platform regulation`, `#content moderation`, `#China tech policy`

---

<a id="item-tech-news-6"></a>
### [Fudan&\#x27;s Swallowable &\#x27;Noodle Battery&\#x27; Stores 11 mWh, Works 24 Hours](https://www.tomshardware.com/peripherals/wearable-tech/scientists-build-edible-noodle-battery-to-power-implanted-devices-digestible-energy-source-stores-enough-power-to-run-pacemakers-nerve-stimulators-daily) ⭐️ 7.0/10

Fudan University researchers have developed a swallowable &quot;B-noodle&quot; battery that uses gastric fluid as its electrolyte to power implanted devices. Each 5 cm strip stores 11 mWh, about 18 times the daily requirement cited for devices such as pacemakers, but gastrointestinal movement and digestive fluids limit it to 24 hours of operation. The battery has been tested in rodents and pigs without observed adverse effects, but it is not yet suitable for human implants: its zinc content is close to the human safe intake limit, and testing has lasted only 30 days, whereas implanted devices must work for years or decades.

telegram · zaihuapd · Dec 19, 11:44

**「Background」** The design addresses a longstanding constraint on implanted medical devices: sealed batteries often require surgical replacement, so an ingestible cell would instead use gastric fluid as its electrolyte and must be narrow and flexible enough to pass through the gastrointestinal tract. The B-noodle is described as a 1-mm-diameter zinc-gold strand with a gelatin-alginate matrix, and its 5-cm length provides the surface area needed to deliver more than 11 mWh over 24 hours.

**「Impact」** Developers of ingestible or short-term implantable devices gain a potential gastric-fluid-powered option, but the 24-hour operating window and zinc load mean it cannot yet replace long-life implanted batteries. Human use would require longer durability testing and a lower zinc dose.

<details><summary>References</summary>
<ul>
<li><a href="https://www.science.org/doi/10.1126/science.aec8672">Eating battery noodles for in-body power | Science</a></li>
<li><a href="https://gazewire.com/science-space/biotech/fudan-university-develops-edible-battery-for-implanted-medical-devices">Fudan Edible Battery Powers Implants Via Gastric Fluid — GazeWire</a></li>
<li><a href="https://cen.acs.org/energy/energy-storage-/battery-noodle-ingestible-biodegradable-power-implant/104/web/2026/12">Ready-to-eat battery noodles serve up power to implants</a></li>

</ul>
</details>

**Tags**: `#edible battery`, `#implantable devices`, `#biomedical engineering`, `#battery technology`, `#research`

---

<a id="item-tech-news-7"></a>
### [Microsoft to require WHCP signing for retail Windows drivers from H2 2027](https://techcommunity.microsoft.com/blog/hardware-dev-center/driver-certification-requirements-are-changing-attestation-signing-for-testing-w/4583417) ⭐️ 7.0/10

Microsoft announced that starting in the second half of 2027, production drivers for retail Windows devices must pass Hardware Lab Kit \(HLK\) testing and receive Windows Hardware Compatibility Program \(WHCP\) signing. Attestation signing will be limited to testing and pre-release validation. Microsoft also plans to phase out Attestation signing for non-PnP software drivers in the first half of 2028, with new partners beginning the transition in the second half of 2027. Drivers already signed and installed are unaffected, while how retail devices will treat Attestation-signed drivers remains undetermined.

telegram · zaihuapd · Dec 19, 13:16

**「Background」** WHCP is Microsoft&\#x27;s Windows Hardware Compatibility Program, and HLK is the Hardware Lab Kit used for compatibility testing. Attestation signing is a separate signing route that Microsoft is now restricting to testing and pre-release validation, leaving HLK testing plus WHCP signing as the path for retail production drivers.

**「Impact」** Driver and hardware vendors that rely on Attestation signing for production releases will need to plan for HLK testing and WHCP signing before the second-half 2027 requirement takes effect; existing signed and installed drivers are unaffected under the announced plan.

**Tags**: `#Windows drivers`, `#Microsoft`, `#driver certification`, `#WHCP`, `#hardware ecosystem`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China regulator sets 10-working-day deadline for simple bank and insurance complaints](https://weibo.com/1642634100/RwGmKiR1G) ⭐️ 7.0/10

China&\#x27;s National Financial Regulatory Administration \(NFRA\) issued rules requiring banks and insurers to resolve simple financial consumer complaints within 10 working days, with complex cases allowed up to 30 days.

telegram · zaihuapd · Dec 19, 10:20

**「Background」** The NFRA is China&\#x27;s banking and insurance regulator, and the measures set a nationwide complaint-handling standard for the sector.

**「Impact」** Financial consumers using banks or insurers gain a fixed resolution deadline and a route to seek review by a higher-level institution, up to the head office.

**Tags**: `#financial regulation`, `#consumer protection`, `#banking`, `#insurance`, `#complaint handling`

---
---
layout: default
title: "Horizon Summary: 2026-12-07 (EN)"
date: 2026-12-07
lang: en
---

> From 31 items, 6 important content pieces were selected

---

**Technology News**
1. [Tencent reports Hy4 solves 65 of 140 open math problems](#item-tech-news-1) ⭐️ 8.0/10
2. [NSA Weighs AI Cryptography Limits as Major Labs Pause Work](#item-tech-news-2) ⭐️ 8.0/10
3. [China police find training-data problems at over 60% of registered AI model services](#item-tech-news-3) ⭐️ 7.0/10
4. [DeepMind open-sources Formal Papers Lean 4 corpus](#item-tech-news-4) ⭐️ 7.0/10
5. [Gurman: Apple Discussed AI Agent App Store, iOS 27 Siri Extensions](#item-tech-news-5) ⭐️ 7.0/10

**Financial News**
1. [Mercedes-Benz, unions reach preliminary deal to keep all German plants](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Tencent reports Hy4 solves 65 of 140 open math problems](https://hy.tencent.ai/research/hymath?langVersion=en) ⭐️ 8.0/10

Tencent&\#x27;s research page claims its open-source Hy4 models can act as reliable mathematical research assistants, reporting that its systems solved 65 of 140 benchmark open problems. A commenter quoting the page says 52 were solved by Hy4 alone and 13 more when Hy4 was paired with HyProver, Tencent&\#x27;s multi-agent theorem-proving system. The page also claims strong Lean performance, but the results are vendor-reported and have not been independently verified in the supplied material.

hackernews · iamjs · Dec 6, 16:04 · [Discussion](https://news.ycombinator.com/item?id=50784883)

**「Lean and HyProver context」** Lean is a formal proof assistant that machine-checks each proof step, so a model can use failed proof attempts as feedback rather than relying only on free-form reasoning. Tencent&\#x27;s HyProver is a multi-agent theorem-proving system; the reported 65-problem total comprises 52 problems solved directly by Hy4 and 13 additional problems solved when Hy4 was paired with HyProver.

**「Impact」** For mathematicians and Lean developers, the practical takeaway is to test Hy4 and HyProver on their own formalization tasks rather than assume the 65-of-140 result transfers; the reported gains depend on a multi-agent prover and, according to commenters, potentially long Lean-based trial-and-error loops.

**「Community Discussion」** Commenters were split: one found it notable that a model with a 35 Artificial Analysis Intelligence index and 800B parameters, 50B active, found results while being compared with much larger models, and another reported Hy4-Flash scoring 32% on a 74-question Lean formalization subset, well behind Astra 6.2&\#x27;s 74%. A separate argument held that the gains reflect Lean-based trial-and-error and token budget more than model intelligence, while another commenter doubted that open-source models can reliably solve open problems.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50784883">Tencent solves 65 unsolved math problems with open -weight models...</a></li>

</ul>
</details>

**Tags**: `#AI for mathematics`, `#theorem proving`, `#Lean`, `#open-source LLMs`, `#benchmark evaluation`

---

<a id="item-tech-news-2"></a>
### [NSA Weighs AI Cryptography Limits as Major Labs Pause Work](https://www.reuters.com/world/us-nsa-weighing-restrictions-ai-powered-cryptography-work-2026-12-06/) ⭐️ 8.0/10

Reuters reports that the NSA is considering restrictions on AI-powered cryptography research, including security-clearance requirements for researchers and priority access for the agency to major findings. Google, OpenAI, and Anthropic have paused such work at the NSA&\#x27;s request, according to two people familiar with the matter. The restrictions are still under consideration, and the report relies on anonymous sources. OpenAI and Anthropic said on Saturday that slowing legitimate research would not prevent adversaries from making similar discoveries.

telegram · zaihuapd · Dec 7, 01:24

**「Background」** Axios reported that Anthropic, OpenAI and, to a lesser extent, Google told the NSA they were making faster-than-expected progress on mathematics that could help unlock encryption, prompting the Trump administration to ask them to pause the work, according to a ZeroHedge summary of that reporting. The FT, confirming an earlier New York Times report, said the NSA asked OpenAI and Anthropic to pause cryptography work after their disclosures.

**「Impact」** The immediate consequence for the three labs is a halt to AI-powered cryptography research while the NSA review proceeds; a clearance regime would further restrict participation to cleared researchers and give the NSA priority access to major findings.

<details><summary>References</summary>
<ul>
<li><a href="https://www.zerohedge.com/markets/its-about-keeping-it-you-massie-warns-ai-will-expose-nsas-secret-encryption-backdoors-labs">Amid Encryption Panic, Trump&#x27;s NSA Mulls Lockdown For AI Labs...</a></li>
<li><a href="https://www.ft.com/content/319cf763-44ce-4597-bfd6-518d73038f39?syn-25a6b1a6=1">OpenAI and Anthropic disclosures triggered US encryption warning</a></li>

</ul>
</details>

**Tags**: `#AI policy`, `#cryptography`, `#national security`, `#AI research`, `#technology regulation`

---

<a id="item-tech-news-3"></a>
### [China police find training-data problems at over 60% of registered AI model services](https://mp.weixin.qq.com/s/fdZUBgsiKn0VWarOst-XnA) ⭐️ 7.0/10

China&\#x27;s Ministry of Public Security cybersecurity bureau said it organized local police cybersecurity units in 2026 to inspect registered AI large models and services, and found that more than 60% of the enterprises had problems in training-data sourcing, labeling, or use. The inspections also found over 200 AI services that had not implemented the mandatory Multi-Level Protection Scheme \(等级保护\) for network security. The bureau added that filing a base model does not grant compliance exemptions to parties that call it: providers offering services to the public at the application layer must independently complete registration and a security assessment. The findings are reported here via a secondary summary of the bureau&\#x27;s release rather than the full official text, so the number of services inspected and the specific deficiencies were not disclosed.

telegram · zaihuapd · Dec 6, 08:43

**「Background」** The inspection targets AI models and services that have already completed China&\#x27;s filing \(备案\) registration, which the notice treats as the precondition for the checks rather than as a compliance endpoint. The notice also invokes the country&\#x27;s graded cybersecurity protection regime \(网络安全等级保护制度\), the baseline requirement that the 200-plus services cited had not implemented. The police statement stresses that a filed underlying model does not exempt application-layer providers that serve the public, who must separately complete registration and security assessment.

**「Compliance consequence」** For teams in China building on a third-party base model, an upstream model filing does not cover the deployed application: the public-facing service needs its own registration and security assessment, and training-data provenance and labeling records become an auditable item in police inspections.

**Tags**: `#AI regulation`, `#China`, `#LLM compliance`, `#training data`, `#AI services`

---

<a id="item-tech-news-4"></a>
### [DeepMind open-sources Formal Papers Lean 4 corpus](https://github.com/google-deepmind/formal-papers) ⭐️ 7.0/10

According to a Telegram summary, Google DeepMind has open-sourced Formal Papers on GitHub as 43 repositories containing nearly 28,000 AI-generated Lean 4 formalizations of mathematics and computer science papers, checked by the Lean 4 kernel. The initial release flags 1,109 papers as having a &quot;key conclusion disproved&quot;; DeepMind expects some of these to be errors and says theorem statements may diverge from the original papers.

telegram · zaihuapd · Dec 7, 00:19

**「Background」** Lean 4 is an open-source programming language and proof assistant in which a kernel mechanically checks proofs. Formal Papers is built on PaperLib, a shared library of reusable definitions, structures, and theorems, according to the project&\#x27;s GitHub page. Machine-checking establishes that a proof follows from its formal statement; it does not by itself guarantee that the formal statement faithfully captures the original paper&\#x27;s claim.

**「Flagged entries need auditing, not trust」** Because the Lean 4 kernel only verifies that a proof follows from the theorem as stated, the 1,109 entries marked &quot;key claims disproved&quot; may reflect misformalized statements rather than genuine errors in the original papers — DeepMind itself notes the theorem statements may deviate from the source. Researchers reusing the corpus should therefore check flagged entries against the original paper text before treating a disproof as a result, since work on Lean 4 autoformalization robustness shows that small edits to a problem&\#x27;s natural-language statement do not always carry through to the generated formalization.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/google-deepmind/formal-papers">GitHub - google - deepmind / formal - papers : Open collection of...</a></li>
<li><a href="https://lean-lang.org/">Lean Programming Language</a></li>
<li><a href="https://arxiv.org/pdf/2606.14867">Evaluating the Robustness of Proof Autoformalization in Lean 4</a></li>
<li><a href="https://aitechmodel.com/ai-generated-lean-certified-math-proofs-the-risks-analysts-and-engineers-are-tracking/">AI-Generated Lean-Certified Math Proofs: The Risks Analysts ...</a></li>

</ul>
</details>

**Tags**: `#formal verification`, `#Lean 4`, `#Google DeepMind`, `#AI for math`, `#open source`

---

<a id="item-tech-news-5"></a>
### [Gurman: Apple Discussed AI Agent App Store, iOS 27 Siri Extensions](https://www.iclarified.com/104130/apple-considers-an-app-store-for-ai-agents-gurman) ⭐️ 7.0/10

Bloomberg&\#x27;s Mark Gurman reported on December 6 that Apple has internally discussed an App Store for AI agents, including a proposal to automatically install a companion agent when a user downloads an iPhone app, similar to iMessage extensions. Gurman said iOS 27 contains a hidden mechanism for adding Siri extensions such as &quot;Ask ChatGPT&quot; during app installation, and that Apple can remotely disable extensions through configuration updates; ChatGPT is currently the only whitelisted extension. He said bundling agents with apps would let Apple preserve its existing App Store business model, which he estimates generates more than $20 billion a year. The report describes internal discussions and an unannounced mechanism, not a confirmed product or launch.

telegram · zaihuapd · Dec 7, 02:01

**「Background」** Apple already lets apps ship companion extensions that surface inside system features; Gurman&\#x27;s comparison is iMessage extensions, which install alongside an iPhone app rather than as separate downloads. iOS 27, the release that introduced the rebuilt Siri AI assistant, contains the hidden install-time hook and remote whitelist he describes, currently limited to ChatGPT. Apple&\#x27;s App Store business, which Gurman estimates at more than $20 billion a year, is the revenue base that bundling agents with apps would be designed to protect.

**「Impact」** If realized, the reported approach would tie agent distribution to iPhone app installs and to Apple&\#x27;s Siri-extension whitelist, which currently lists only ChatGPT and can be changed remotely, potentially making an agent&\#x27;s availability depend on App Store packaging and Apple&\#x27;s configuration decisions.

<details><summary>References</summary>
<ul>
<li><a href="https://wylsa.com/siri-ai-overview/">Умная Siri доступна в России: как начать ею... — Wylsacom</a></li>

</ul>
</details>

**Tags**: `#Apple`, `#AI agents`, `#App Store`, `#Siri`, `#Mark Gurman`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Mercedes-Benz, unions reach preliminary deal to keep all German plants](https://media.mercedes-benz.com/en/article/60bb540f-35c5-4ce1-9e84-b194aa1b812f) ⭐️ 7.0/10

Mercedes-Benz and labor representatives reached a preliminary agreement to keep all German plants, with employees giving up the 35-hour week to work 2.5 hours more per week without extra pay, according to a joint statement. The company said it will invest more than €7 billion \(about $7.6 billion\) in its German vehicle assembly and components plants, ending a long standoff over domestic production.

telegram · zaihuapd · Dec 6, 13:46

**「Background」** Before this tentative deal, Mercedes-Benz had halted all investment in its German plants in November 2026 and was exploring site closures because of high manufacturing costs, a stance that had prolonged talks with labor representatives.

**「Impact」** The deal affects Mercedes-Benz&\#x27;s German workforce and its local suppliers, trading short-term working-time and pay concessions for continued production at the country&\#x27;s higher-cost sites instead of closures and possible strike-driven stoppages.

<details><summary>References</summary>
<ul>
<li><a href="https://www.reuters.com/world/mercedes-benz-halts-german-investments-plant-closures-loom-2026-11-12/">Mercedes-Benz halts German investments as plant closures loom</a></li>
<li><a href="https://www.electrive.com/2026/11/13/mercedes-board-threatens-to-close-german-plants-and-stop-investments-in-germany/">Mercedes board threatens to close German plants and stop ...</a></li>

</ul>
</details>

**Tags**: `#Mercedes-Benz`, `#德国汽车业`, `#劳资协议`, `#工厂投资`, `#工时制度`

---
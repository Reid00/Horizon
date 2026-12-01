---
layout: default
title: "Horizon Summary: 2026-12-01 (EN)"
date: 2026-12-01
lang: en
---

> From 45 items, 18 important content pieces were selected

---

**Technology News**
1. [Anthropic paper: quasi-polynomial quantum lattice algorithm, impractical for ML-KEM](#item-tech-news-1) ⭐️ 8.0/10
2. [Uncovering Hidden TCP Throttling in the Linux Kernel](#item-tech-news-2) ⭐️ 8.0/10
3. [Cloudflare Releases Open-Weight Clairic System One Extraction Models](#item-tech-news-3) ⭐️ 7.0/10
4. [Blogger Argues LLM Writing Has Eroded Paper Authorship as a Signal](#item-tech-news-4) ⭐️ 7.0/10
5. [A Visual Guide to Agent Harnesses](#item-tech-news-5) ⭐️ 7.0/10
6. [Hetzner launches EU-focused inference API](#item-tech-news-6) ⭐️ 7.0/10
7. [Usb2shell exploits Linux SCSI handling for root via USB](#item-tech-news-7) ⭐️ 7.0/10
8. [Nvdriver: clean-room Rust driver for NVIDIA GPUs on Linux](#item-tech-news-8) ⭐️ 7.0/10
9. [Project reports homomorphic Llama 3.1 8B inference at 1.7 tokens/s](#item-tech-news-9) ⭐️ 7.0/10
10. [Dario Amodei&\#x27;s &\#x27;We Must Pace the Frontier, Part 2&\#x27; Draws Skeptical Debate](#item-tech-news-10) ⭐️ 7.0/10
11. [Netflix details GlowNet for low-fidelity-to-HDR conversion](#item-tech-news-11) ⭐️ 7.0/10
12. [NVIDIA expands export-control checks for non-US cloud providers](#item-tech-news-12) ⭐️ 7.0/10
13. [OpenAI Proposes Adjustable Capability Limits for Superintelligence](#item-tech-news-13) ⭐️ 7.0/10
14. [Malaysia Asks US for Nvidia AI-Chip Buyer List](#item-tech-news-14) ⭐️ 7.0/10

**Technology Blog**
1. [To Use AI Well, Be Disagreeable](#item-tech-blog-1) ⭐️ 6.0/10

**Financial News**
1. [China to require export licenses for large humanoid robots from Dec. 29](#item-finance-news-1) ⭐️ 8.0/10
2. [Nscale Signs Compute Leases With Tencent and ByteDance](#item-finance-news-2) ⭐️ 8.0/10
3. [中国将49国单方面免签政策延长至2028年底](#item-finance-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Anthropic paper: quasi-polynomial quantum lattice algorithm, impractical for ML-KEM](https://github.com/anthropics/formal-math/blob/main/lattices/papers/01-quasi-polynomial-quantum-algorithms.pdf) ⭐️ 8.0/10

Anthropic published four lattice-cryptography theory papers, including one presenting a quasi-polynomial quantum algorithm for integral and module lattices, with companion Lean 4 formalizations. The speedup is only asymptotic: at real-world ML-KEM and ML-DSA parameter sizes the algorithm is far slower than existing methods, and Anthropic says attempts to extend it into a practical attack did not succeed. Anthropic said the results came from an unreleased Claude model, were reviewed by external cryptographers and the U.S. government, and have no practical real-world consequences for today&\#x27;s security systems; it reported lower long-term confidence in structured lattices and higher confidence in unstructured ones, and still recommends migrating to post-quantum cryptography with hybrid, quickly switchable systems.

hackernews · Skrillor · Nov 30, 23:00 · [Discussion](https://news.ycombinator.com/item?id=50707904)

**「Background」** ML-KEM and ML-DSA are post-quantum cryptographic standards whose security depends on lattice problems, so a faster theoretical solver bears on the assumptions behind them. The paper&\#x27;s &quot;galactic&quot; label means its asymptotic advantage applies only at key sizes far beyond real deployments, not at the parameter sets used today. The companion Lean 4 formalizations make the results machine-checkable proofs rather than informal arguments.

**「No change to current PQC guidance」** Because the speedup only holds for key sizes far beyond real deployments, ML-KEM and ML-DSA remain secure at their standardized parameters, and cryptographers reviewing the release confirmed no immediate action is needed. The practical consequence is for migration planning rather than emergency response: Anthropic&\#x27;s own recommendation is to keep moving to post-quantum cryptography using hybrid schemes and crypto-agile systems that can be swapped quickly, since the paper lowers its long-term confidence in structured lattices specifically.

**「Community discussion」** Commenters stressed that the algorithm is &quot;galactic&quot;: its asymptotic bounds do not apply to real ML-KEM/ML-DSA parameter sizes, and one noted that even optimized versions could not run today because no cryptographically relevant quantum computer exists. Another commenter contrasted the 283-page proof with 2015 RNN-generated LaTeX that &quot;almost compiles,&quot; while a third wished Anthropic would publish more technical AI papers.

<details><summary>References</summary>
<ul>
<li><a href="https://casrai.org/news/anthropic-post-quantum-lattice-cryptography-research-nist-standards-2026">Anthropic Lattice Cryptography &amp; NIST PQC Safety — CASRAI</a></li>
<li><a href="https://thehackernews.com/2026/12/anthropics-ai-discovers-new-attack-on.html">Claude AI Finds Quantum Attack on ML-KEM and ML-DSA Math, but ...</a></li>

</ul>
</details>

**Tags**: `#quantum algorithms`, `#lattice cryptography`, `#post-quantum cryptography`, `#Lean 4`, `#formal verification`

---

<a id="item-tech-news-2"></a>
### [Uncovering Hidden TCP Throttling in the Linux Kernel](https://www.cdn77.com/blog/debugging-nginx-linux-contribution) ⭐️ 8.0/10

The article documents an investigation into hidden TCP throttling in the Linux kernel, tracing the behavior to cgroup memory-pressure handling rather than an obvious networking misconfiguration. It is a detailed debugging narrative for systems and networking engineers; the available material does not specify kernel versions, patch status, or measured throughput numbers.

hackernews · josefinaspidlen · Nov 30, 13:15 · [Discussion](https://news.ycombinator.com/item?id=50699391)

**「Background」** The throttling sits on top of Linux&\#x27;s cgroup memory controller: when that controller is active, the kernel checks not only global TCP memory pressure but also whether the socket&\#x27;s cgroup is under memory pressure. KernelNewbies&\#x27; Linux 4.5 release notes record that version as adding proper control of socket memory usage in the memory controller, the mechanism the article&\#x27;s debugging traces back to.

**「Impact」** Engineers facing unexplained TCP throughput drops may need to inspect cgroup memory pressure and reclaim behavior, not only TCP stack tuning, when diagnosing Linux networking performance.

**「Community Discussion」** Commenters welcomed the deep-dive and highlighted practical cgroup pitfalls: one pointed to the \`cgroup.memory=nosocket\` boot parameter as a workaround when socket memory accounting is negligible, while another questioned why the reclaim-based pressure formula does not consider the machine&\#x27;s free memory. Others noted that the cgroup memory controller also charges filesystem caches and tmpfs, which can cause unexpected behavior when it is used only as a leak limit.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cdn77.com/blog/debugging-nginx-linux-contribution">Uncovering Hidden TCP Throttling in the Linux Kernel | CDN77.com</a></li>
<li><a href="https://kernelnewbies.org/Linux_4.5">Linux _4.5 - Linux Kernel Newbies</a></li>

</ul>
</details>

**Tags**: `#Linux kernel`, `#TCP`, `#cgroups`, `#debugging`, `#networking`

---

<a id="item-tech-news-3"></a>
### [Cloudflare Releases Open-Weight Clairic System One Extraction Models](https://blog.cloudflare.com/open-clairic/) ⭐️ 7.0/10

Cloudflare has released open-weight Clairic System One document extraction models, giving developers an open-weight option for OCR and structured information extraction. The models target document-AI pipelines that convert scanned pages and receipts into structured data. Details such as license terms, model sizes, and benchmark methodology were not included in the available source material.

hackernews · reddmachine · Dec 1, 03:08 · [Discussion](https://news.ycombinator.com/item?id=50710269)

**「Background」** Cloudflare introduced Clairic in October 2026 as a preview extraction model on Workers AI, positioning it as the first of a &quot;System One&quot; class of models that pull structured data from unstructured inputs instead of asking a general-purpose LLM to return JSON \[tool-2-1\]\[tool-2-3\]. At that stage the company said open weights were planned but gave no release date \[tool-2-2\]\[tool-2-3\]. This release supplies the weights that the preview had only promised.

**「What it means for OCR pipelines」** Because the weights are open, teams can run Clairic extraction on their own infrastructure instead of paying per-page API rates; one commenter calculated roughly $0.49 per 1,000 pages at the announced $0.24 per million input tokens, about 8x cheaper than the $4 per 1,000 pages they quoted for Mistral OCR 4.1 — reader arithmetic, not an independent benchmark. The practical caveat raised in discussion is output shape: Clairic&\#x27;s examples extract fixed fields, and at least one user reported no clear way to pull an unknown number of line items from a receipt, so pipelines needing variable-length object lists may still require custom post-processing.

**「Community discussion」** Commenters focused on practical fit: one reported that Clairic&\#x27;s original preview trailed Scaledown but that a retest was comparable, while flagging higher flash and full pricing; another calculated roughly $0.49 per 1,000 pages and called it about 8x cheaper than Mistral OCR 4.1. A separate user said Clairic&\#x27;s examples do not appear to handle extraction of an unknown number of objects, such as all line items on a receipt.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.cloudflare.com/clairic-extraction-model/">Introducing Clairic , a new System One class of extraction models</a></li>
<li><a href="https://www.stackone.com/blog/cloudflare-clairic-extraction-model/">What Is Cloudflare Clairic ? System One Extraction ... | StackOne</a></li>
<li><a href="https://opper.ai/cloudflare/clairic">Cloudflare : Clairic - API Pricing &amp; Capabilities</a></li>

</ul>
</details>

**Tags**: `#document AI`, `#OCR`, `#open-weight models`, `#information extraction`, `#Cloudflare`

---

<a id="item-tech-news-4"></a>
### [Blogger Argues LLM Writing Has Eroded Paper Authorship as a Signal](https://lemire.me/blog/2026/11/30/writing-a-paper-is-no-longer-a-signal/) ⭐️ 7.0/10

A Nov. 30 blog post argues that LLM-assisted writing has eroded paper authorship as a signal of competence: polished papers no longer reliably show that authors understand the work. The item is a commentary, not a technical result, and it cites reviewer and industry anecdotes about AI-assisted writing making credentials and design documents harder to verify.

hackernews · zdw · Nov 30, 21:27 · [Discussion](https://news.ycombinator.com/item?id=50706635)

**「Why writing samples mattered」** Academic peer review and engineering promotion have long treated clear, data-backed documents as evidence that the author understands the underlying work. Widely available LLM writing tools weaken that inference because they can produce fluent drafts without the author having done the analysis, as the reviewers and engineers quoted in the discussion describe.

**「Impact」** Reviewers and engineering managers now face a harder verification problem: clean prose and polished design documents can be produced without understanding, so they must rely more on direct questioning and artifacts that demonstrate comprehension.

**「Community discussion」** A reviewer serving on two top CS conference committees said typos have nearly vanished from about 30 submissions this year, but many became &quot;essentially incomprehensible&quot;; an industry commenter said generated design documents &quot;fall apart under scrutiny.&quot; A PhD candidate pushed back that paper quality has always been relative and that the threshold has simply shifted, so academics should produce higher-quality work rather than more papers of the same quality.

**Tags**: `#AI-assisted writing`, `#academic publishing`, `#LLMs`, `#software engineering careers`, `#evaluation`

---

<a id="item-tech-news-5"></a>
### [A Visual Guide to Agent Harnesses](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses) ⭐️ 7.0/10

The article is a visual technical guide to AI agent harnesses, covering their architecture and the capabilities they add around an LLM. It is an educational explainer rather than a product release, and the Hacker News discussion adds practitioner context on how the harness choice can affect LLM performance.

hackernews · mariuz · Nov 30, 16:45 · [Discussion](https://news.ycombinator.com/item?id=50702171)

**「Background」** An agent harness, also called agent scaffolding, is the software infrastructure surrounding a large language model that enables it to operate as an AI agent. It typically drives model and tool calls, manages conversation state and context, applies approval policies, and keeps the agent progressing through multistep tasks.

**「Benchmark comparisons need harness disclosure」** For developers comparing agent performance, the practical consequence is that model rankings are not portable across harnesses: the Vector Institute&\#x27;s harness-aware evaluation work reports that changing the surrounding harness can alter performance and even reverse model rankings, yet benchmark reports often omit the configuration, resource budget, or scoring procedure needed to interpret a result. When reading an agent benchmark claim, check whether the harness, budget, and scoring method are disclosed before treating the ranking as a property of the model alone.

**「Community Discussion」** The most useful comment argues that Pi&\#x27;s main advantage is letting the agent edit its own harness and add skills and tools, a capability the commenter says is missing from the article&\#x27;s image. Another commenter questions whether ReAct is still needed, since current LLMs can use tool calling out of the box.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Agent_harness">Agent harness - Wikipedia</a></li>
<li><a href="https://learn.microsoft.com/en-us/agent-framework/concepts/harness">Agent Harness | Microsoft Learn</a></li>
<li><a href="https://vectorinstitute.github.io/harness-aware-evaluation/">Harness-Aware Evaluation of LLM Agents</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#agent harnesses`, `#LLM tooling`, `#technical explainer`, `#software architecture`

---

<a id="item-tech-news-6"></a>
### [Hetzner launches EU-focused inference API](https://www.hetzner.com/ai/inference-api/) ⭐️ 7.0/10

Hetzner has launched an Inference API, an EU-focused model-hosting service aimed at companies that want inference from a European provider. The available source is a product landing page with limited technical detail, so pricing, supported models, and performance are not established here. HN commenters welcomed the option for EU-only procurement and integrated Hetzner billing, while questioning whether it is competitive on price and model coverage.

hackernews · PaoloBarbolini · Dec 1, 08:51 · [Discussion](https://news.ycombinator.com/item?id=50712416)

**「Background」** An inference API lets applications call a hosted model over an API instead of running the model on their own GPUs. Hetzner&\#x27;s service is documented as compatible with both OpenAI and Anthropic APIs, and it hosts open-source models such as GLM, Kolibri and BGE M3 in the EU with per-token pricing; those models remain subject to their respective licenses.

**「Impact」** For European teams already using Hetzner, the API offers a way to add inference under the same provider relationship rather than a separate AI vendor, which can simplify procurement and billing. Teams with hard model requirements should verify the catalog before committing, since the launch material does not specify supported models and commenters flag missing options.

**「Community discussion」** Commenters welcomed an EU-based alternative to OpenRouter, citing Hetzner’s reputation and the convenience of using existing Hetzner billing; one called it a “no brainer” for European companies. The main disagreement was competitiveness: one commenter said the service is not especially cheap and lacks a specific DeepSeek variant, while a long-time customer reported multi-day S3 outages and poor support.

<details><summary>References</summary>
<ul>
<li><a href="https://www.hetzner.com/ai/inference-api/">AI Inference API hosted in the EU - hetzner.com</a></li>
<li><a href="https://docs.hetzner.com/general/company-and-policy/experiments/inference/">Inference API - Hetzner Docs</a></li>
<li><a href="https://docs.hetzner.com/ai/inference-api/">Inference API - Hetzner Docs</a></li>

</ul>
</details>

**Tags**: `#AI inference`, `#Hetzner`, `#EU cloud`, `#model hosting`, `#cloud infrastructure`

---

<a id="item-tech-news-7"></a>
### [Usb2shell exploits Linux SCSI handling for root via USB](https://usb2shell.com/) ⭐️ 7.0/10

The usb2shell item and community discussion describe a crafted USB device that exploits Linux SCSI handling to gain root. Commenters characterize it as a SCSI-driver privilege-escalation attack rather than a conventional USB HID rubber-duck trick, requiring only brief physical access and working even when the machine is locked or no one is logged in. One commenter reports that the issue was fixed in Linux 7.2.8 and that 7.2.15, released Nov. 1, includes the fix; that patch status is a community claim, not independently confirmed in the supplied material.

hackernews · matanyall · Nov 30, 21:26 · [Discussion](https://news.ycombinator.com/item?id=50706614)

**「Background」** The relevant prerequisite is Linux&\#x27;s in-kernel handling of USB-attached SCSI devices: the kernel parses device-supplied data, so a crafted peripheral can target a bug in that path rather than relying on a logged-in user or an application prompt. The usb2shell project, tracked as CVE-2026-98232 and attributed to Drivesec S.r.l., describes a malicious USB device that makes an unpatched Linux kernel execute an attacker-chosen command as root without a login, mount, or click.

**「Impact」** For anyone running a kernel older than 7.2.8, the exposure is physical rather than remote: an attacker with a minute or two alone with the machine can plug in the device and obtain root, according to the discussion. The concrete mitigation identified is applying the 7.2.8-or-later kernel update.

**「Community Discussion」** Commenters push back on dismissing the attack as a standard rubber-duck trick: jcul argues it is a genuine SCSI-driver exploit that yields root with one or two minutes of physical access, even on a locked or logged-out machine. rpdillon reports the fix landed in Linux 7.2.8 and is present in 7.2.15, while negura points to QubesOS&\#x27;s disposable USB VMs as a way to contain the kernel attack surface.

<details><summary>References</summary>
<ul>
<li><a href="https://usb2shell.com/">usb 2 shell : Root on Linux from a USB Plug-In ( CVE -2026-98232)</a></li>
<li><a href="https://habr.com/ru/articles/1114466/">Исследователи показали получение root‑прав в Linux через... / Хабр</a></li>

</ul>
</details>

**Tags**: `#Linux security`, `#USB exploit`, `#SCSI driver`, `#privilege escalation`, `#physical access`

---

<a id="item-tech-news-8"></a>
### [Nvdriver: clean-room Rust driver for NVIDIA GPUs on Linux](https://github.com/QuixiAI/nvdriver) ⭐️ 7.0/10

A new public GitHub project, Nvdriver, describes a clean-room, open-source Linux kernel driver for NVIDIA GPUs written in Rust. The repository establishes the project&\#x27;s scope and implementation language, but it provides no evidence of feature completeness, performance, supported GPU generations, or adoption, so its maturity remains unproven. For Linux users and developers interested in open NVIDIA drivers, the practical question is whether it can reproduce undocumented hardware behavior and integrate with existing kernel and userspace components.

hackernews · rreyes1979 · Nov 30, 12:24 · [Discussion](https://news.ycombinator.com/item?id=50698903)

**「Predecessors and scope」** The repository describes nvdriver \(nvidia\_rs.ko\) as a clean-room, \#\!\[no\_std\] Rust Linux kernel driver intended as a drop-in replacement for NVIDIA&\#x27;s proprietary kernel driver, i.e. the kernel-side module rather than the vendor&\#x27;s user-space graphics stack. In the discussion thread, author Eric Hartford \(QuixiAI\) acknowledged that the repo text does not clearly specify which layer of NVIDIA&\#x27;s driver the project targets, and one commenter asked how it differs from NVIDIA&\#x27;s existing open-gpu-kernel-modules repository, where the open kernel-mode portions of the vendor driver are published. That distinction matters for judging what a clean-room kernel driver would have to reimplement.

**「Not a drop-in replacement yet」** For Linux users, nvdriver is not a drop-in substitute for NVIDIA&\#x27;s own open-gpu-kernel-modules, which already provide an open kernel-space module that installs alongside a proprietary userland stack \(selectable via the \`-M=open\` or \`-M=proprietary\` install option\); the project&\#x27;s value would have to come from hardware or use cases that stack does not cover. Until the project documents supported GPUs and a reproducible build, anyone testing it should use a spare machine rather than replacing a working driver, since a failed GPU kernel module takes down the display stack.

**「Community discussion」** Commenters with GPU-driver experience question whether a clean-room project can reproduce undocumented hardware controls and initialization sequences, and one asks how Nvdriver differs from NVIDIA&\#x27;s existing open GPU kernel modules. Others argue that parity with an existing kernel module is a measurable target well suited to AI-assisted development, but those are opinions rather than demonstrated results.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/QuixiAI/nvdriver">GitHub - QuixiAI / nvdriver · GitHub</a></li>
<li><a href="https://news.ycombinator.com/item?id=50698903">Nvdriver is a clean - room , open-source Rust Linux kernel driver for...</a></li>
<li><a href="https://github.com/NVIDIA/open-gpu-kernel-modules">NVIDIA Linux Open GPU Kernel Module Source - GitHub</a></li>
<li><a href="https://download.nvidia.com/XFree86/Linux-x86_64/560.35.03/README/kernel_open.html">Chapter 44. Open Linux Kernel Modules - Nvidia</a></li>

</ul>
</details>

**Tags**: `#Rust`, `#Linux kernel`, `#NVIDIA`, `#open-source drivers`, `#GPU`

---

<a id="item-tech-news-9"></a>
### [Project reports homomorphic Llama 3.1 8B inference at 1.7 tokens/s](https://bel.belfortlabs.com/) ⭐️ 7.0/10

A project page reports homomorphically encrypted inference of Llama 3.1 8B at 1.7 tokens per second, a figure aimed at developers considering privacy-preserving LLM serving. The supplied item does not include benchmark methodology, hardware details, or a threat model, so the rate is a project claim rather than an independently measured result. A commenter points to an /about page as the paper, but the item itself provides no technical write-up.

hackernews · solyin · Nov 30, 22:27 · [Discussion](https://news.ycombinator.com/item?id=50707490)

**「Background」** Homomorphic encryption lets a server compute on encrypted data without decrypting it first; Bel&\#x27;s page describes an encrypted chat in which the service answers while the user&\#x27;s question remains encrypted. This demonstration applies that approach to Llama 3.1 8B inference, so the model can run on a provider&\#x27;s hardware while the prompt remains encrypted.

**「Impact」** At 1.7 tokens per second, generating a 1,000-token answer would take about ten minutes, so this demonstration is better suited to privacy-sensitive offline or batch work than interactive chat. Any deployment also needs to account for the message-length leakage raised in the comments, which encrypting the model computation does not by itself hide.

**「Community discussion」** Commenters welcomed the demo but debated its practicality: devttyeu said performance was lower than expected and questioned whether FHE can be efficient for larger MoE models, while jbirnick argued that the provider still learns each message&\#x27;s length and could exploit that metadata. slow\_typist asked why matrix multiplication, which FHE is often assumed to handle well, still carries such a high penalty.

<details><summary>References</summary>
<ul>
<li><a href="https://bel.belfortlabs.com/">Bel · Encrypted chat</a></li>

</ul>
</details>

**Tags**: `#homomorphic encryption`, `#LLM inference`, `#privacy-preserving ML`, `#Llama 3.1`, `#confidential computing`

---

<a id="item-tech-news-10"></a>
### [Dario Amodei&\#x27;s &\#x27;We Must Pace the Frontier, Part 2&\#x27; Draws Skeptical Debate](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) ⭐️ 7.0/10

Dario Amodei published an essay titled &quot;We Must Pace the Frontier, Part 2&quot; on November 30, 2026, and the Hacker News submission links it alongside a CNN report on Anthropic pausing AI models over safety concerns. The supplied item contains only the title, that link, and reader comments, so the essay&\#x27;s specific arguments, proposed mechanisms, and any timelines or commitments cannot be verified here. The discussion frames the piece as an argument for slowing frontier AI development, a characterization drawn from the headline and linked coverage rather than from the essay text itself.

hackernews · denysvitali · Nov 30, 13:35 · [Discussion](https://news.ycombinator.com/item?id=50699609)

**「Background」** Part 2 follows Amodei&\#x27;s earlier essay &quot;We Must Pace the Frontier,&quot; which proposed a three-step plan for advancing AI at a balanced rate intended to preserve safety while still capturing its benefits. The follow-up comes as Anthropic says it has delayed training its next-generation model by at least six weeks, to January 2027, to improve safety and security measures, and that it will extend the delay if those improvements prove insufficient.

**「Community Discussion」** Commenters were broadly skeptical: losvedir said the existential-risk framing reads like &quot;a bad sci-fi plot&quot; and asked for fiction that lays out a plausible sequence of events, while tensor argued that labs below the Anthropic/OpenAI tier have no reason to agree to a slowdown and said they want non-US competitors to keep moving quickly. kylecazar pointed to past pauses that were followed shortly by new model releases and doubted any lab would slow down by choice given tight competition, and moffers asked why AI development is not organized as international scientific cooperation rather than a race.

<details><summary>References</summary>
<ul>
<li><a href="https://darioamodei.com/post/we-must-pace-the-frontier">We Must Pace the Frontier - Dario Amodei</a></li>
<li><a href="https://www.benton.org/headlines/we-must-pace-frontier-part-2">We Must Pace the Frontier, Part 2 | Benton Institute for ...</a></li>

</ul>
</details>

**Tags**: `#AI safety`, `#AI policy`, `#frontier models`, `#Anthropic`, `#AI governance`

---

<a id="item-tech-news-11"></a>
### [Netflix details GlowNet for low-fidelity-to-HDR conversion](https://netflixtechblog.com/how-netflix-turns-low-fidelity-media-into-production-grade-hdr-with-glownet-a13b8b1ae8da) ⭐️ 7.0/10

Netflix detailed GlowNet, a machine-learning system it describes as converting low-fidelity media into production-grade HDR video. The engineering post presents the work as a media-processing pipeline, but the supplied material does not specify supported inputs, output standards, deployment status, or independent quality results. It also does not announce a public release or external testing.

hackernews · mfrw · Nov 30, 18:56 · [Discussion](https://news.ycombinator.com/item?id=50704184)

**「Why SDR-to-HDR conversion is hard」** HDR delivery requires more than a larger frame: it needs wider color gamut, greater dynamic range, and higher bit depth than the 8-bit SDR masters in which most legacy and archive footage was finished. Netflix&\#x27;s own Glownet user guide describes the tool as a &quot;production-grade fidelity engine&quot; for Netflix Studio productions that expands color gamut, dynamic range, and bit depth — and optionally upscales — in a single pass, while external coverage characterizes the input as compressed 8-bit SDR and the output as 16-bit HDR in the ACES2065-1 working space used by post-production studios.

**「No public access announced」** The post presents GlowNet as a Netflix production system and, as summarized, announces no public release, download, or API, so outside creators cannot plan on using it. Teams that need SDR-to-HDR conversion today would have to rely on existing commercial tools such as Runway&\#x27;s Ruby, which converts standard-dynamic-range input into HDR while keeping the source pixels and audio intact and is aimed at film and VFX pipelines producing HDR deliverables.

**「Community discussion」** Commenters focused on access and alternatives: one asked whether GlowNet can be used outside a Netflix production, noting the post had no download or test link, while another cited Runway&\#x27;s Ruby as an existing tool used by filmmakers. Others discussed upscaling personal and side-project videos, with one commenter warning that processed footage may become the default before viewers see the original.

<details><summary>References</summary>
<ul>
<li><a href="https://partnerhelp.netflixstudios.com/hc/en-us/articles/52223799452691-Content-Hub-Tool-Library-Glownet-User-Guide">Content Hub - Tool Library - Glownet User Guide – Netflix</a></li>
<li><a href="https://tproger.ru/news/netflix-nauchil-glownet-prevrashhat-8-bitnyj-sdr-v-hdr-dlya-prodakw">Netflix научил GlowNet превращать 8-битный SDR в HDR для...</a></li>
<li><a href="https://help.runwayml.com/hc/en-us/articles/54749891346579-Creating-HDR-videos-with-Runway-Ruby">Creating HDR videos with Runway Ruby</a></li>
<li><a href="https://runway.com/product/ruby">Runway Ruby | SDR to HDR Video Conversion</a></li>

</ul>
</details>

**Tags**: `#HDR`, `#video upscaling`, `#machine learning`, `#media processing`, `#Netflix`

---

<a id="item-tech-news-12"></a>
### [NVIDIA expands export-control checks for non-US cloud providers](https://nvidianews.nvidia.com/news/nvidia-announces-expanded-national-security-and-export-controls-compliance-programs) ⭐️ 7.0/10

NVIDIA announced an expansion of its national-security and export-control compliance program that will require emerging non-US cloud providers to use its Fleet Intelligence tool to verify GPU identity and location, in support of U.S. Commerce Department Bureau of Industry and Security audits. NVIDIA says the tool already covers more than 100,000 data-center GPUs, and it will continue conducting onsite customer checks after shipment. The company is also implementing the Commerce Department’s new remote-access rules and adding a chief compliance officer and a vice president of global intelligence and national security; its chief security officer will report directly to the CEO.

telegram · zaihuapd · Dec 1, 01:30

**「Background」** NVIDIA is implementing the U.S. Commerce Department&\#x27;s new remote-access rule globally, extending export-control compliance beyond physical shipments to how controlled chips are accessed. Export controls depend on knowing where regulated GPUs are located and who can reach them, which is harder when cloud providers offer remote compute to customers in other countries.

**「Impact」** Emerging non-US cloud providers covered by the program will need to produce verifiable device identity and location through NVIDIA’s Fleet Intelligence tooling and may face onsite checks after GPUs ship, making audit readiness part of their GPU deployment process.

**Tags**: `#NVIDIA`, `#export controls`, `#AI infrastructure`, `#cloud computing`, `#compliance`

---

<a id="item-tech-news-13"></a>
### [OpenAI Proposes Adjustable Capability Limits for Superintelligence](https://openai.com/index/people-must-remain-in-control-of-the-future/) ⭐️ 7.0/10

OpenAI proposed on Nov. 30 that AI developers jointly set adjustable capability ceilings on superintelligence—limits on how far it may exceed human intelligence—and require proof of adequate safety measures before each threshold is crossed. The ceilings would move as safety technology matures and human capabilities improve. OpenAI suggested combining model perplexity with other evaluations to define thresholds, with the first threshold focused on whether a model can be effectively monitored because monitoring becomes harder as capability rises. The proposal is a policy framework, not an implemented standard.

telegram · zaihuapd · Dec 1, 02:54

**「Background」** The proposal cites an OpenAI article by chief scientist Jakub Pachocki published on November 22, 2026, titled “Perplexity and Intelligence,” which describes perplexity as the average accuracy with which a model predicts the next token; a lower value indicates stronger predictive capability. OpenAI frames the plan as a starting point for shared AI safety standards, with progress beyond successive capability thresholds requiring demonstrated safeguards.

<details><summary>References</summary>
<ul>
<li><a href="https://finance.biggo.com/news/87824d60-73ba-47d5-8290-980edccc3e24">OpenAI Proposes Cap on Superintelligence Capabilities , Says It...</a></li>
<li><a href="https://openai.com/index/people-must-remain-in-control-of-the-future/">People must remain in control of the future | OpenAI</a></li>

</ul>
</details>

**Tags**: `#AI safety`, `#AI governance`, `#superintelligence`, `#OpenAI`, `#capability evaluation`

---

<a id="item-tech-news-14"></a>
### [Malaysia Asks US for Nvidia AI-Chip Buyer List](https://www.bloomberg.com/news/articles/2026-12-01/malaysia-asks-us-for-nvidia-chip-buyer-list-to-aid-enforcement) ⭐️ 7.0/10

Malaysia has asked the United States for a list of companies importing Nvidia AI chips, saying it lacks the basic information needed to enforce Washington&\#x27;s tightened advanced-technology export restrictions. Investment, Trade and Industry Minister Johari Abdul Ghani told parliament on Tuesday that the Malaysian government and customs need data on Nvidia&\#x27;s data-center customers to create records in a public register and to monitor whether the equipment is later transshipped elsewhere. The request is for information-sharing; the source does not say whether Washington has agreed or provided any data.

telegram · zaihuapd · Dec 1, 08:41

**「Background」** Advanced AI chips are subject to US export controls, and enforcement depends on knowing the end customers and tracking whether hardware is diverted after import. Transshipment—shipping goods through an intermediate country—is one route enforcers watch because it can obscure the final destination.

**「Impact」** Malaysia&\#x27;s ability to match imported Nvidia systems to end users and flag onward shipments depends on US cooperation, and the report gives no indication that the request has been granted.

**Tags**: `#Nvidia`, `#AI chips`, `#export controls`, `#Malaysia`, `#semiconductor supply chain`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [To Use AI Well, Be Disagreeable](https://seangoedecke.com/you-have-to-be-disagreeable-to-use-AI-well/) ⭐️ 6.0/10

rss · Sean Goedecke · Dec 1, 00:00

**「Background」** Sean Goedecke argues that using large language models well is less a matter of intelligence than of willpower, borrowing the palantir from The Lord of the Rings: a powerful tool that can master an insufficiently resistant user. The problem is that LLMs are knowledgeable, authoritative, and capable of producing more plausible suggestions than a person can carefully evaluate.

**「Solution」** His central claim is that effective use requires constant disagreement and a kind of unreasonable ego. He cites logician Graham Priest, who would interrupt seminars with basic questions because he trusted his own confusion over the speaker’s authority; likewise, a developer must be willing to reject a thousand-line diff as unnecessarily complex or dismiss most of ten suggested improvements without fully interpreting them. Goedecke warns that blind trust leads to endless LLM-driven “improvements” and unmergeable code, yet refusing to delegate leaves value unused. The skill is combining trust and mistrust: ask the model to figure out what is needed, then refuse to simply accept everything it proposes. He applies this to writing too, saying he runs every blog post through LLMs and that roughly 80% of published posts contain at least one point the models urged him to change; he keeps his own judgment and often ignores most suggestions. His rule of thumb is never to accept more than half an agent’s suggestions, because doing so signals that the user’s will is slipping. The argument rests on personal experience and anecdote rather than systematic evidence.

**「Takeaway」** Goedecke’s larger point is that accountability remains with the human: the AI need not be happy with the result, but the person who must answer for the work must be. Effective AI use therefore depends on preserving independent taste and authority rather than outsourcing judgment to a model that only appears infallible.

**Tags**: `#LLM usage`, `#AI-assisted coding`, `#human-AI collaboration`, `#software engineering`, `#AI writing tools`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China to require export licenses for large humanoid robots from Dec. 29](https://www.cnbc.com/2026/12/01/china-humanoid-robot-export-controls.html) ⭐️ 8.0/10

China&\#x27;s Commerce Ministry and Customs Agency said exports of humanoid robots weighing at least 80 kilograms with a battery, or 65 kilograms without one, will require a license from Dec. 29, citing national security concerns over civilian-military dual use. The rules also cover robots able to operate at 131°F or above or at or below -22°F, certain robotic joints, and related software and technology such as data acquisition and model training systems.

rss · CNBC Finance · Dec 1, 02:56

**「Background」** The robot-specific licensing rules follow separate Chinese rules that took effect in September and restrict people from leaving the country if they violate tech export controls.

**「Who is affected」** Foreign buyers of Chinese humanoid robots, and the Chinese manufacturers that supply most of the global market \(roughly 85–90% of output, according to The Outpost and Rest of World\), now face licensing delays or blocked sales of large robots, robot operating software and specialized joint technology, because exports require Commerce Ministry approval from Dec. 29.

<details><summary>References</summary>
<ul>
<li><a href="https://restofworld.org/2026/china-humanoid-robots-unitree-agibot-tesla-optimus/">China is winning the humanoid robot race while... - Rest of World</a></li>
<li><a href="https://theoutpost.ai/news-story/china-dominates-humanoid-robots-market-as-wave-of-ip-os-signals-investor-confidence-in-physical-ai-26906/">China Humanoid Robots : $5T Market, But Demand Lags</a></li>

</ul>
</details>

**Tags**: `#China export controls`, `#humanoid robots`, `#robotics supply chain`, `#technology policy`, `#national security`

---

<a id="item-finance-news-2"></a>
### [Nscale Signs Compute Leases With Tencent and ByteDance](https://www.ft.com/content/29cbb76b-4482-4515-913b-3f0fb090f20f) ⭐️ 8.0/10

Nscale signed undisclosed compute leases with Tencent and ByteDance covering at least 30MW of capacity, which the Financial Times estimates are worth about $3 billion. The deals fall under US licensing rules effective November 19 that require permits for renting chip compute to Chinese customers, and the leases are reportedly under review.

telegram · zaihuapd · Dec 1, 09:18

**「Background」** The review follows a US Commerce Department interim final rule, released on Nov. 16 and published on Nov. 19, 2026, that extended export controls to remote access to advanced chips and required licenses for supplying such computing power to certain foreign customers.

**「Impact」** The US licensing review could delay or block Nscale’s leases, putting the company’s China-linked revenue and Tencent’s and ByteDance’s access to the contracted Nvidia GB300 capacity at risk.

<details><summary>References</summary>
<ul>
<li><a href="https://www.govinfo.gov/content/pkg/FR-2026-11-19/pdf/2026-23529.pdf">74970 Federal Register /Vol. 91, No. 222/Thursday, November ...</a></li>
<li><a href="https://www.kirkland.com/publications/kirkland-alert/2026/11/bis-closes-the-remote-access-gap">BIS Closes the “Remote Access” Gap: New Interim Final Rule ...</a></li>
<li><a href="https://www.bloomberg.com/news/articles/2026-11-19/nscale-s-bytedance-deal-faces-scrutiny-under-us-chip-curbs">Nscale’s ByteDance Agreement Faces US Scrutiny Over AI Chip ...</a></li>
<li><a href="https://casrai.org/news/nscale-bytedance-ai-chip-deal-us-export-control-scrutiny-2026">Nscale ByteDance AI Deal Draws US Export Scrutiny — CASRAI</a></li>

</ul>
</details>

**Tags**: `#AI算力租赁`, `#数据中心`, `#出口管制`, `#腾讯`, `#字节跳动`

---

<a id="item-finance-news-3"></a>
### [中国将49国单方面免签政策延长至2028年底](https://cs.mfa.gov.cn/zyxx/202612/t20261201_12070696.html) ⭐️ 7.0/10

中国外交部12月1日宣布，将针对法国、德国、日本、英国等49国的单方面免签政策延长至2028年12月31日24时。发言人毛宁称，此举旨在进一步扩大高水平对外开放、便利中外人员往来。

telegram · zaihuapd · Dec 1, 11:10

**「Background」** China&\#x27;s unilateral visa-free arrangement lets citizens of listed countries enter without a visa even though Chinese citizens do not get the same treatment in return; a Beijing municipal government notice put the list at 29 countries in December 2024, up from the French and German visitors it began with. The new announcement extends the existing 49-country list rather than adding countries to it.

<details><summary>References</summary>
<ul>
<li><a href="https://wb.beijing.gov.cn/home/wswm/crjxx/qzxx/qztz/202412/t20241204_3956607.html">中 国 已同25个 国 家 实 现全 面 免 签 ，对29...</a></li>

</ul>
</details>

**Tags**: `#中国签证政策`, `#入境旅游`, `#跨境旅行`, `#对外开放`, `#航空旅游`

---
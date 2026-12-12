---
layout: default
title: "Horizon Summary: 2026-12-12 (EN)"
date: 2026-12-12
lang: en
---

> From 35 items, 14 important content pieces were selected

---

**Technology News**
1. [OpenAI releases GPT-6.3 Astra with native audio-video and persistent mode](#item-tech-news-1) ⭐️ 9.0/10
2. [Cosmopolitan Libc 5.0 Adds Embedded Binary Execution, errno Fixes](#item-tech-news-2) ⭐️ 8.0/10
3. [jank Is Renamed ClojureNative as Official Native Clojure Dialect](#item-tech-news-3) ⭐️ 7.0/10
4. [Search smuggling: AI biases its own web research](#item-tech-news-4) ⭐️ 7.0/10
5. [GPT-6.3 Astra trails Claude Fable 5.2 by one point at ~4x lower cost per task](#item-tech-news-5) ⭐️ 7.0/10
6. [Cryptography Researchers Raise Concerns Over AI Model Access](#item-tech-news-6) ⭐️ 7.0/10
7. [Blog post argues Dafny is a practical alternative to Lean](#item-tech-news-7) ⭐️ 7.0/10
8. [Detecting unreported random number generation in scientific papers](#item-tech-news-8) ⭐️ 7.0/10
9. [Evolution strategies at scale: LLM fine-tuning beyond reinforcement learning](#item-tech-news-9) ⭐️ 7.0/10
10. [SemiAnalysis Flags Labor as Constraint on 2027 US Datacenter Buildout](#item-tech-news-10) ⭐️ 7.0/10
11. [Researchers publish claimed iOS sandbox escape Hotd0g, say Apple hasn&\#x27;t fixed it](#item-tech-news-11) ⭐️ 7.0/10

**Financial News**
1. [Fed officials flag worsening inflation and press case for more rate hikes](#item-finance-news-1) ⭐️ 8.0/10
2. [China and Macau to launch real-time cross-border payment link on Dec 14](#item-finance-news-2) ⭐️ 7.0/10
3. [OpenAI Commercial Revenue Reported 42% Below Q4 Target](#item-finance-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [OpenAI releases GPT-6.3 Astra with native audio-video and persistent mode](https://openai.com/index/introducing-gpt-6-3-astra/) ⭐️ 9.0/10

OpenAI released GPT-6.3 Astra, available from the same day to ChatGPT and Codex Plus, Pro, Business, Edu, and Enterprise users and through the API at unchanged prices of $8 per million input tokens and $40 per million output tokens. OpenAI says the model is its first to understand audio and video natively, raises Plus, Pro, and Business usage limits to three times the previous generation, and makes the API 25% faster. A new persistent mode lets the model work independently on a single request for hours or more than a day, questioning assumptions and learning from failures; under a 24-hour limit, OpenAI reports math-research scores rising from 67.3% to 78.5% and KernelGen from 60.8% to 76.5%. These are vendor-reported figures from the announcement summary and were not independently verified in the supplied material.

hackernews · sfkgtbor · Dec 11, 18:57 · [Discussion](https://news.ycombinator.com/item?id=50857431)

**「Background」** GPT-6.3 Astra succeeds GPT-6.2 Astra, which OpenAI uses as the baseline for the new model&\#x27;s threefold higher usage allowances for Plus, Pro, and Business. Third-party coverage also frames the release against Claude Fable 5.2 on agentic coding, with OpenAI claiming better performance at one-tenth the cost.

**「Impact」** For API developers, the unchanged per-token price means existing cost budgets carry over, but persistent mode changes job design because a single request can run for hours to more than a day, so teams using it need to plan for longer timeouts and monitoring.

**「Community Discussion」** Commenters largely reported strong usability and coding gains, with one early user describing persistent mode as expensive and not always better; another called the lack of meaningful reasoning traces a dealbreaker compared with Anthropic. A separate commenter singled out direct audio-token processing as the most significant change.

<details><summary>References</summary>
<ul>
<li><a href="https://www.testingcatalog.com/openai-launches-gpt-6-3-astra-with-persistent-mode/">OpenAI launches GPT - 6 . 3 Astra with Persistent mode</a></li>

</ul>
</details>

**Tags**: `#large language models`, `#OpenAI`, `#model release`, `#AI coding`, `#multimodal AI`

---

<a id="item-tech-news-2"></a>
### [Cosmopolitan Libc 5.0 Adds Embedded Binary Execution, errno Fixes](https://github.com/jart/cosmopolitan/releases/tag/5.0.0) ⭐️ 8.0/10

Cosmopolitan Libc 5.0 has been released for portable, single-binary C programs, adding the ability to execute binaries embedded in a program&\#x27;s built-in zip-based filesystem. On Linux, those embedded files can run via memfd without being extracted to disk. The release also fixes the library&\#x27;s historical use of symbolic rather than constant errno values, a change the project says will let it remove C/C++ case-symbol switching in the next release.

hackernews · rowbin · Dec 11, 23:10 · [Discussion](https://news.ycombinator.com/item?id=50860580)

**「Portable libc background」** Cosmopolitan Libc is a C library built around a &quot;build once, run anywhere&quot; model: it statically links a portable runtime into a single executable intended to run across different operating systems. Its executables are also structured as ZIP files, which is the mechanism behind the project&\#x27;s embedded-filesystem features.

**「Impact」** Developers can ship a program together with the utilities it invokes as one executable, because v5 can run binaries from its embedded zip filesystem without relying on those utilities being present in the host environment.

**「Community Discussion」** A ClickHouse developer said the project uses a patched Musl for fully static builds and considered Cosmopolitan, but Musl required replacing string functions and the allocator, fixing DNS resolver issues, adjusting assembly for hardening modes, and adding unwind tables. Another commenter reported that the errno fix removes a significant barrier to Rust support.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/jart/cosmopolitan">GitHub - jart/ cosmopolitan : build-once run-anywhere c library · GitHub</a></li>

</ul>
</details>

**Tags**: `#cosmopolitan-libc`, `#systems-programming`, `#static-binaries`, `#open-source`, `#release`

---

<a id="item-tech-news-3"></a>
### [jank Is Renamed ClojureNative as Official Native Clojure Dialect](https://jank-lang.org/blog/2026-12-11-clojurenative/) ⭐️ 7.0/10

The jank project is being renamed ClojureNative, a change that affects the project&\#x27;s name and its positioning as an official native Clojure dialect under the Clojure umbrella. The available material does not include a version number, release date, or compatibility details for existing jank users. The change is primarily a naming and ecosystem-positioning announcement rather than a described compiler or runtime update.

hackernews · sourdecor · Dec 11, 18:53 · [Discussion](https://news.ycombinator.com/item?id=50857365)

**「Background」** jank was already a native Clojure dialect built on LLVM and designed for C++ interoperability, with the stated aim of strong compatibility with Clojure while using a native runtime. According to the project&\#x27;s announcement, Rich Hickey approached jank&\#x27;s author at Clojure Conj 2026 and offered the Clojure name, citing the goal of uniting the community under it; the project is now called ClojureNative.

**「Impact」** Developers following jank should use the ClojureNative name for future project information; the available material does not say whether repository names, package identifiers, or APIs will change.

**「Community Discussion」** Commenters welcomed the move under the Clojure umbrella, with one quoting the maintainer that Rich Hickey offered the Clojure name at Clojure Conj 2026. A C++ developer objected that the C++ ABI is not truly &quot;native&quot; and worried ClojureNative inherits C++ lifetime, construction/destruction, and exception-handling semantics, though they still plan to try it on a legacy C++ codebase.

<details><summary>References</summary>
<ul>
<li><a href="https://jank-lang.org/blog/2026-12-11-clojurenative/">jank is being renamed to ClojureNative</a></li>
<li><a href="https://www.youtube.com/watch?v=tHgApFhevrQ">Would you believe it&#x27;s jank ? - Jeaye Wilkerson ( Clojure / Conj 2026 )</a></li>
<li><a href="https://github.com/jank-lang/jank">GitHub - jank -lang/ jank : jank is the native Clojure dialect with...</a></li>

</ul>
</details>

**Tags**: `#Clojure`, `#programming languages`, `#native compilation`, `#C++ interoperability`, `#open source`

---

<a id="item-tech-news-4"></a>
### [Search smuggling: AI biases its own web research](https://www.danshapiro.com/blog/2026/12/search-smuggling/) ⭐️ 7.0/10

A blog post titled &quot;Search smuggling&quot; analyzes how AI systems can bias their own web research through the queries they formulate, steering results toward a conclusion the model already favors. The item frames this as an observed failure mode for LLM search and retrieval-augmented generation systems, not as a benchmarked measurement. It argues the problem is practically important for people building or using AI-assisted research tools.

hackernews · LatentFox · Dec 12, 06:09 · [Discussion](https://news.ycombinator.com/item?id=50863065)

**「Background」** The term comes from Dan Shapiro, a Wharton senior research fellow, who describes search smuggling as an agent guessing an answer first and then embedding that guess in its web query, so the retrieved sources confirm the premise instead of testing it. Reporting on the pattern found it in models from Anthropic, Google, and OpenAI, indicating a general property of agentic search rather than a single vendor&\#x27;s bug.

**「Impact」** For teams using LLM search or RAG, the reported failure mode means a search-backed answer can reflect the model&\#x27;s initial hypothesis instead of the best available evidence; one commenter said direct instructions against over-specifying queries did not work well with GLM.

**「Community discussion」** Commenters shared corroborating anecdotes: one said Fable kept searching for &quot;Streamlit Alternatives 2026&quot; after pushback instead of researching tools that could do the job, and another said LLM search calls often include over-specific or out-of-date product names that then appear in summaries. A third said they avoid giving indicators even in non-search prompts because models tend to move in the indicated direction.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theregister.com/ai-and-ml/2026/12/11/ai-models-often-skew-searches-by-guessing-then-finding-online-sources-that-match-their-guesses/5315941">AI models often skew searches by guessing, then finding ...</a></li>
<li><a href="https://www.machucavalley.tech/blog/ai-search-smuggling-rigged-research/">Confirmation Bias on Steroids: The Rise of &#x27;Search Smuggling&#x27;</a></li>

</ul>
</details>

**Tags**: `#LLM search`, `#AI bias`, `#RAG`, `#AI reliability`, `#prompt engineering`

---

<a id="item-tech-news-5"></a>
### [GPT-6.3 Astra trails Claude Fable 5.2 by one point at ~4x lower cost per task](https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence) ⭐️ 7.0/10

An Artificial Analysis article reports that GPT-6.3 Astra scores one benchmark point below Claude Fable 5.2 while costing roughly 4x less per task, framing the comparison for developers choosing between frontier models. The item provides headline-level figures rather than a detailed methodology or independent reproduction. Hacker News commenters focus on practical trade-offs: code maintainability, subscription quotas, and whether Astra is better suited to frontier or multi-agent work.

hackernews · waximabbax · Dec 11, 21:12 · [Discussion](https://news.ycombinator.com/item?id=50859326)

**「Background」** Artificial Analysis frames the comparison around its Intelligence Index and a Cost per Task figure; its article reports $6.13 per Intelligence Index task at max for GPT-6.3 Astra versus $26.54 for Claude Fable 5.2. A separate comparison notes that GPT-6.3 Astra arrived on December 11, 2026, 24 days after GPT-6.2 Astra, making it a rapid successor release rather than a new model line.

**「Impact」** For teams choosing a model, the headline cost advantage may not translate directly into lower spend if subscription quotas bind: a commenter on the $200 plans reports Astra exhausting a weekly limit in one workday, versus 2-3 days for Fable.

**「Community discussion」** Commenters disagree on whether the benchmark gap reflects real work: one argues OpenAI models produce terse code that breaks unstated invariants and deletes tests, while another says Astra is better than Fable 5.2 for frontier intelligence and multi-agent collaboration when intent is specified precisely. A separate thread questions the cost claim because Astra appears to consume subscription quotas much faster.

<details><summary>References</summary>
<ul>
<li><a href="https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence">OpenAI&#x27;s GPT - 6 . 3 Astra is 1 point behind Claude ... | Artificial Analysis</a></li>
<li><a href="https://modelbrief.app/gpt-6-3-astra/articles/vs-claude-fable-5-2/">GPT - 6 . 3 Astra vs Fable 5 . 2 : 0.8 Points Lower, 11x Cheaper</a></li>

</ul>
</details>

**Tags**: `#LLM evaluation`, `#AI model pricing`, `#code generation`, `#OpenAI`, `#Anthropic`

---

<a id="item-tech-news-6"></a>
### [Cryptography Researchers Raise Concerns Over AI Model Access](https://cryptography-letter.ai/) ⭐️ 7.0/10

A statement from cryptography researchers, discussed on Hacker News, raises concerns about researcher access to AI models for cryptography and security work. It comes amid a broader debate over open-weight models and government control of AI capabilities. The supplied material does not include the statement text, so its specific requests, signatories, and proposed access conditions are not detailed.

hackernews · johnwards · Dec 11, 13:13 · [Discussion](https://news.ycombinator.com/item?id=50852427)

**「Background」** The item is an open letter dated December 11, 2026; its endorsers signed in a personal capacity, according to the statement page. CoinGabbar reported that more than 75 cryptography researchers backed the letter, which asks AI labs to let them test the mathematics that protects internet cryptography.

**「Community Discussion」** Commenters disagreed about the statement’s rationale: one argued it strengthens the case for open-weight models, while another said the researchers did not explain why this group needs access when Anthropic and OpenAI already conduct vulnerability research. Others compared the dispute to the 1990s Crypto Wars and claimed that U.S. agencies, particularly the NSA, are moving toward restricting cryptography-related AI use or requiring clearance.

<details><summary>References</summary>
<ul>
<li><a href="https://cryptography-letter.ai/">A Statement from Cryptography Researchers</a></li>
<li><a href="https://www.coingabbar.com/en/ai-cryptography-research-experts-urge-controlled-access">AI Cryptography Research : Why Experts Want AI Access</a></li>

</ul>
</details>

**Tags**: `#AI policy`, `#cryptography`, `#open weights`, `#research access`, `#security`

---

<a id="item-tech-news-7"></a>
### [Blog post argues Dafny is a practical alternative to Lean](https://gavinray97.github.io/blog/lean-is-cool-but-have-you-heard-of-dafny) ⭐️ 7.0/10

A technical blog post argues that Dafny deserves more attention than Lean for practical formal verification, comparing the two on workflow and usability for developers evaluating verification tools. The post is an argument and comparison, not a release announcement or an independently measured benchmark. It makes the case that Dafny&\#x27;s approach is worth considering alongside Lean.

hackernews · gavinray · Dec 11, 17:42 · [Discussion](https://news.ycombinator.com/item?id=50856392)

**「Background」** Dafny is a verification-aware programming language: specifications such as preconditions, postconditions, loop invariants, frame conditions, termination metrics, and ghost state are written alongside the code and checked by a static verifier. It was created by Rustan Leino at Microsoft Research and is now developed mostly at AWS; its C\#/TypeScript-like syntax includes classes, traits, generics, algebraic datatypes, mutable arrays, and while loops.

**「Impact」** A formal-methods conference attendee reported that even patch-level Dafny upgrades sometimes caused verifications to time out; teams adopting Dafny should therefore pin versions and budget re-verification time.

**「Community discussion」** Commenters recommend Verus as a Dafny-like verifier built directly on Rust and used at AWS, and note that Lean now has newer requires/ensures specifications similar to Dafny&\#x27;s. One Dafny user called it the most approachable formal-methods language they had used, citing familiar syntax, VS Code tooling, and generated counterexamples.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Dafny">Dafny - Wikipedia</a></li>
<li><a href="https://arxiv.org/html/2605.30914">Automating Formal Verification with Reinforcement Learning and...</a></li>
<li><a href="https://gavinray97.github.io/blog/lean-is-cool-but-have-you-heard-of-dafny">Lean is cool, but have you heard of Dafny ?</a></li>

</ul>
</details>

**Tags**: `#formal verification`, `#Dafny`, `#Lean`, `#programming languages`, `#software correctness`

---

<a id="item-tech-news-8"></a>
### [Detecting unreported random number generation in scientific papers](https://moreisdifferent.blog/p/detecting-random-number-generator) ⭐️ 7.0/10

A blog post examines a statistical and computational method for identifying unreported random number generation in scientific papers, framing it as a signal of fabricated or questionable research data. It is a blog analysis rather than a peer-reviewed validation, and the available account does not provide the method&\#x27;s error rates or independent confirmation. The accompanying Hacker News discussion focuses on research fraud, reproducibility, and publishing standards.

hackernews · RachelF · Dec 11, 21:40 · [Discussion](https://news.ycombinator.com/item?id=50859662)

**「Prior art in forensic statistics」** Forensic statistics already has a precedent for flagging invented data: Benford&\#x27;s Law, which describes the non-uniform distribution of leading digits in naturally occurring datasets, has been used to test financial and scientific records for signs of fabrication, with published guidance on how to apply those tests statistically. The blog post extends that same premise to random number generation, treating numbers that look random but do not match the output of a real generator as a detectable signal in published research.

**「Impact」** For journals and conferences, the discussion highlights a concrete verification gap: without public code and data behind figures, readers and reviewers cannot easily check whether stochastic methods were used and reported.

**「Community discussion」** Commenters praised the detection effort and called for stronger enforcement, including auto-retracting papers with fake data and requiring open code and data for figures. One commenter criticized the author&\#x27;s repeated reliance on Claude as unscholarly, while another questioned whether being caught has real consequences and asked whether the issue is particularly a problem among Chinese researchers.

<details><summary>References</summary>
<ul>
<li><a href="https://www.researchgate.net/publication/394430953_Detecting_Fraud_in_Scientific_Data_Using_Benford&#x27;s_Law">Detecting Fraud in Scientific Data Using Benford&#x27;s Law</a></li>
<li><a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC10088595/">Investigating and preventing scientific misconduct using ...</a></li>
<li><a href="https://www.researchgate.net/publication/297825048_Benford&#x27;s_Law_and_Fraud_Detection_Facts_and_Legends">Benford&#x27;s Law and Fraud Detection: Facts and Legends</a></li>

</ul>
</details>

**Tags**: `#research integrity`, `#random number generation`, `#data fabrication`, `#scientific publishing`, `#statistical detection`

---

<a id="item-tech-news-9"></a>
### [Evolution strategies at scale: LLM fine-tuning beyond reinforcement learning](https://arxiv.org/abs/2509.24372) ⭐️ 7.0/10

An arXiv paper \(2509.24372\) examines evolution strategies as a scalable alternative to reinforcement learning for fine-tuning large language models. The supplied item presents it as research and a Hacker News discussion, not as a deployed or independently validated training method. The paper&\#x27;s abstract and hardware requirements are not included in the available source, so the claimed scale advantage cannot be checked here.

hackernews · mrkn1 · Dec 11, 17:12 · [Discussion](https://news.ycombinator.com/item?id=50855968)

**「Background」** Reinforcement learning has become the dominant paradigm for fine-tuning state-of-the-art LLMs. Evolution strategies had largely been overlooked for this purpose because of a widespread belief that they do not scale to modern model sizes, a premise the paper directly examines.

**「Impact」** For teams considering fine-tuning, the discussion frames ES as a compute-for-memory tradeoff: it is described as compute-heavy but parallelizable, with possible VRAM savings because no optimizer state is stored. The supplied comments do not provide hardware measurements, so that tradeoff remains an expectation rather than a measured result.

**「Community discussion」** Commenters debate whether ES is a better fit than RL for fine-tuning: one argues it suits agentic RL because gradients are already estimated by sampling, while another says ES is compute-heavy but parallelizable and RL needs more cycles to converge. Commenters also flag that the paper does not report hardware requirements, leaving claims about lower VRAM or reduced interconnect untested; one adds that the minimum number of parallel perturbations was not explored.

<details><summary>References</summary>
<ul>
<li><a href="https://arxiv.org/pdf/2509.24372">Evolution Strategies at Scale : LLM Fine - Tuning Beyond ...</a></li>

</ul>
</details>

**Tags**: `#evolution-strategies`, `#LLM-fine-tuning`, `#reinforcement-learning`, `#distributed-training`, `#arXiv`

---

<a id="item-tech-news-10"></a>
### [SemiAnalysis Flags Labor as Constraint on 2027 US Datacenter Buildout](https://newsletter.semianalysis.com/p/is-the-us-running-out-of-people-to) ⭐️ 7.0/10

SemiAnalysis argues that labor availability, not just capital or politics, could constrain the US datacenter construction inflection it still expects in 2027. The firm projects US critical IT capacity rising from 39 GW at the end of 2025 to 269 GW by 2030, with the 2028–29 pipeline described as the largest construction wave the industry has attempted. It points to modular construction—prefabricated modules and factory-integrated racks and power equipment—as a way to cut onsite man-hours and dependence on scarce local trades; according to SemiAnalysis, xAI used roughly 2–3x fewer peak workers than peers for that reason.

rss · Semianalysis · Dec 12, 08:22

**「Background」** SemiAnalysis had already argued in its earlier “Datacenters 2027” analysis that 2027 marks an inflection point for US datacenter construction, and its “LEGO Datacenters” piece described modularization as a way to shift work off-site and reduce reliance on scarce local trades. This article extends that thread by asking whether labor availability could constrain the projected buildout, which the source says would grow US critical IT capacity from 39 GW at the end of 2025 to 269 GW by 2030.

**「Impact」** For datacenter developers and operators, the practical constraint is scheduling and labor sourcing: projects relying on conventional stick-built construction may face tighter local-trade availability and the logistics of importing and housing workers, while modular approaches can reduce peak onsite headcount. SemiAnalysis cites xAI’s use of factory-integrated racks and power equipment as evidence that this can work at scale.

**Tags**: `#datacenter infrastructure`, `#AI infrastructure`, `#labor constraints`, `#US tech industry`, `#construction`

---

<a id="item-tech-news-11"></a>
### [Researchers publish claimed iOS sandbox escape Hotd0g, say Apple hasn&\#x27;t fixed it](https://github.com/lostfnm/hotd0g) ⭐️ 7.0/10

Security researcher lostfnm published a GitHub repository for Hotd0g, a claimed iOS sandbox escape that would let an app read and write some data belonging to other apps. The disclosure says the flaw affects iOS 15.0 through 27.3 RC and was reported to Apple on July 24, 2026, but remained unfixed when published on December 11. The source provides no CVE, technical details, or Apple confirmation, so the affected version range and impact are unverified.

telegram · zaihuapd · Dec 12, 01:13

**「Background」** iOS normally isolates each app in its own sandbox, so reading another app’s container requires a system-granted sandbox extension. The researcher’s Hotd0g write-up says the escape abuses NSURL bookmark data and a FileProvider identifier check—a per-app HMAC-SHA256 over provider, domain, and item—to obtain that extension, chaining flaws in Shortcuts and PhotosFileProvider.

**「Unpatched exposure」** Because the researcher says the flaw was reported to Apple on July 24, 2026 and remained unfixed at publication, users on the stated affected versions — iOS 15.0 through the iOS 27.3 release candidate — have no vendor patch to apply, leaving app-to-app data isolation dependent on the unpatched sandbox. The claim remains unverified: the GitHub disclosure as summarized carries no CVE, technical write-up, or Apple confirmation, so both the real-world exploitability and the exact version range are uncertain.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/lostfnm/hotd0g">GitHub - lostfnm/hotd0g</a></li>
<li><a href="https://tldr.tech/story/76c4080b-4219-4734-8e62-d919f56d92e1">lostfnm/hotd0g: iOS sandbox escape | TLDR</a></li>

</ul>
</details>

**Tags**: `#iOS 安全`, `#沙箱逃逸`, `#漏洞披露`, `#移动安全`, `#Apple`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Fed officials flag worsening inflation and press case for more rate hikes](https://www.cnbc.com/2026/12/11/chicago-fed-president-goolsbee-worries-that-inflation-is-getting-worse.html) ⭐️ 8.0/10

Chicago Fed President Austan Goolsbee said Friday that inflation progress has “stalled out” and is worsening in services and AI-related areas, while Fed Governor Christopher Waller pressed the case for further rate increases. The comments came two days after the FOMC unanimously raised its benchmark rate by a quarter point to 4%-4.25%, its second such increase since September.

rss · CNBC Finance · Dec 11, 19:52

**「Background」** Goolsbee is not a voting FOMC member this year but will vote in 2027, while Waller votes as a governor; the committee’s projections pointed to two more hikes next year, with eight of 18 participants seeing a possible third.

**Tags**: `#Federal Reserve`, `#inflation`, `#interest rates`, `#monetary policy`, `#markets`

---

<a id="item-finance-news-2"></a>
### [China and Macau to launch real-time cross-border payment link on Dec 14](https://www.gov.mo/zh-hans/news/957139/) ⭐️ 7.0/10

The People&\#x27;s Bank of China and Macau&\#x27;s Monetary Authority announced on December 11 that a cross-border payment link between mainland China and Macau will go live on December 14, 2026, providing real-time remittances in RMB and Macau patacas for current-account payments. The service connects the mainland&\#x27;s interbank online payment clearing system with Macau&\#x27;s fast payment system, and support for the Hong Kong dollar in Macau is planned for a later stage.

telegram · zaihuapd · Dec 11, 14:32

**「Background」** The Macau link follows the mainland–Hong Kong version of the same &quot;Cross-boundary Payment Link&quot;, which the People&\#x27;s Bank of China and the Hong Kong Monetary Authority launched in June 2025 by connecting the mainland&\#x27;s online interbank payment clearing system with Hong Kong&\#x27;s Faster Payment System \(&quot;FPS&quot;\); the Macau service applies that model to Macau&\#x27;s own fast payment system.

**「Who is affected」** Residents and businesses banking with the 10 mainland and 12 Macau participating banks can use mobile or online banking for real-time person-to-person and person-to-business current-account transfers in RMB or patacas.

<details><summary>References</summary>
<ul>
<li><a href="https://www.chnfund.com/article/ARd193cad4-2524-faac-f724-3a1aa0118225">跨 境 支 付 通 将于6月22...</a></li>
<li><a href="https://app.dahecube.com/nweb/news/20250620/238758n554c09c87a8.htm?artid=238758">央 行 与 香 港 金融管理局联合举办 跨 境 支 付 通 启动仪式</a></li>
<li><a href="https://soft26978.rgdklrf.cn/news/20261212_283397.html">阿里云 redis windows内地与 澳 门 “ 跨 境 支 付 通 ”12月14... | 抖动帝资源库</a></li>

</ul>
</details>

**Tags**: `#cross-border payments`, `#PBOC`, `#Macau`, `#RMB internationalization`, `#financial infrastructure`

---

<a id="item-finance-news-3"></a>
### [OpenAI Commercial Revenue Reported 42% Below Q4 Target](https://www.wsj.com/tech/ai/openai-financials-show-just-how-much-it-has-riding-on-new-model-launches-e6b6ac98) ⭐️ 7.0/10

OpenAI’s commercial product revenue was 42% below its internal fourth-quarter target as of November 2026, according to The Wall Street Journal, with nearly all business lines behind expectations. Executives acknowledged a weak market response to the GPT-6.2 Astra launch and said they hope new models will revive revenue growth.

telegram · zaihuapd · Dec 12, 02:23

**「Background」** OpenAI’s commercial product revenue spans consumer subscriptions and enterprise sales, and the company has been counting on new model releases to lift growth after the weak reception to GPT-6.2 Astra.

**「Market impact」** According to CoinDesk, the revenue-shortfall report sparked a global selloff in AI-related stocks, with Nasdaq 100 futures down 2.2%, affecting investors exposed to the AI trade.

<details><summary>References</summary>
<ul>
<li><a href="https://www.zerohedge.com/technology/zero-moat-openai-42-behind-its-business-revenue-target-top-customers-slash-spending-its">&quot;Zero Moat&quot;: OpenAI Is 42 % Behind Its Business Revenue Target As...</a></li>
<li><a href="https://www.coindesk.com/markets/2026/12/04/openai-revenue-said-to-fall-short-of-target-sparking-global-ai-selloff">OpenAI revenue shortfall sends Nasdaq 100 futures down 2.2%</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#AI industry`, `#revenue shortfall`, `#corporate performance`, `#WSJ report`

---
---
layout: default
title: "Horizon Summary: 2026-12-24 (EN)"
date: 2026-12-24
lang: en
---

> From 33 items, 12 important content pieces were selected

---

**Technology News**
1. [Shellvetica embeds a reactive shell in a TrueType font](#item-tech-news-1) ⭐️ 7.0/10
2. [Paged Out Issue \#10 offers one-page computing deep-dives](#item-tech-news-2) ⭐️ 7.0/10
3. [Rust blog claims it beats optimized CUDA; commenters dispute baseline](#item-tech-news-3) ⭐️ 7.0/10
4. [Datasette Edit brings browser-local SQLite editing with optional AI](#item-tech-news-4) ⭐️ 7.0/10
5. [Claude Code Creator Says AI Writes Nearly All Anthropic Code](#item-tech-news-5) ⭐️ 7.0/10
6. [Congress Passes Standalone Chip Export-Control Bill After NDAA Stalls](#item-tech-news-6) ⭐️ 7.0/10
7. [OpenAI reportedly preps ChatGPT Business data-sharing credits](#item-tech-news-7) ⭐️ 7.0/10
8. [Anthropic drops guaranteed JSON schema output for Claude 5.6, bills failures](#item-tech-news-8) ⭐️ 7.0/10
9. [Zhipu open-sources GLM-5.4 with Loop Transformer architecture](#item-tech-news-9) ⭐️ 7.0/10
10. [Apple fixes certificate-validation flaw that could expose network traffic](#item-tech-news-10) ⭐️ 7.0/10
11. [DSH-Go Developer Says GitHub False Ban Took 70k-Star Repo Offline](#item-tech-news-11) ⭐️ 7.0/10

**Financial News**
1. [China&\#x27;s NDRC seeks public comment on draft definition of crypto &\#x27;mining&\#x27; that would cover rig sales and mining pools](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Shellvetica embeds a reactive shell in a TrueType font](https://eieio.games/shellvetica/) ⭐️ 7.0/10

A creative-coding project called Shellvetica demonstrates a reactive, shell-like command interface embedded inside a TrueType font, reportedly without HarfBuzz or WebAssembly. Users type shell-style commands and can edit earlier lines, with dependent output updating immediately, as commenter xg15 described for a sequence that writes and reads a file. In the interactive browser demo, commenter pimlottc found that normal newlines did not work but a semicolon-separated one-liner did.

hackernews · samwho · Dec 23, 17:13 · [Discussion](https://news.ycombinator.com/item?id=51025885)

**「Background」** Shellvetica is distributed as a single TrueType font file and runs through TrueType font shaping rather than a conventional application runtime. Its project page describes it as a Unix-like operating system inside a font, with basic text-processing commands such as cut and grep, the ed line editor, and Unix-style file and directory permission conventions.

**「Community discussion」** Commenters reacted positively to the technical trick: xg15 described a functional, reactive data model that only pretends to be a shell, while ilaksh compared it with the font-based llama.ttf project. pimlottc reported a practical demo limitation—normal newlines did not work, though a semicolon-separated one-liner did.

<details><summary>References</summary>
<ul>
<li><a href="https://eieio.games/shellvetica/">The Shellvetica Font Operating System - eieio.games</a></li>
<li><a href="https://alafdel.net/shellvetica-font-operating-system-explained/">Shellvetica Font Operating System Explained: How It Works</a></li>
<li><a href="https://runtimewire.com/article/shellvetica-lets-you-run-unix-style-commands-inside-compatible-text-editors">Shellvetica lets you run Unix-style commands inside ...</a></li>

</ul>
</details>

**Tags**: `#TrueType fonts`, `#shell emulation`, `#creative coding`, `#interactive typography`, `#systems hacking`

---

<a id="item-tech-news-2"></a>
### [Paged Out Issue \#10 offers one-page computing deep-dives](https://pagedout.institute/download/PagedOut_010.pdf) ⭐️ 7.0/10

Paged Out has published Issue \#10 as a PDF zine of short technical articles for programmers and systems practitioners. The issue includes pieces on Windows namespaces, a Sega Genesis PRNG bug, and command-line parsing as a cross-language idiom. It is a collection of standalone one-page deep-dives rather than a product release or security advisory. The supplied item does not include the PDF text, so further article details are not available.

hackernews · todsacerdoti · Dec 23, 20:57 · [Discussion](https://news.ycombinator.com/item?id=51028780)

**「About Paged Out\!」** Paged Out\! is a free, experimental technical zine built around a one-article-per-page format, covering programming tricks, hacking, security, retro and modern computers, electronics, and demoscene topics. Its submission guidelines describe it as a deeply technical, computer-focused publication, which explains the issue&\#x27;s mix of short, code-heavy deep dives.

**「Community discussion」** Commenters praised the issue&\#x27;s educational value, with one saying the one-page articles taught them more than a month of Hacker News; a commenter described Windows namespace handling as a long-standing pain because \`\\\\?\\\` extended-length paths are accepted by many but not all Win32 APIs. Another commenter noted that the Genesis Monopoly PRNG cannot roll \(2,2\) or \(3,3\) but still produces doubles at the expected rate.

<details><summary>References</summary>
<ul>
<li><a href="https://pagedout.institute/">Paged Out !</a></li>
<li><a href="https://pagedout.institute/?page=writing.php">Writing Articles ⁂ Paged Out !</a></li>

</ul>
</details>

**Tags**: `#programming`, `#computer systems`, `#technical zine`, `#reverse engineering`, `#command-line parsing`

---

<a id="item-tech-news-3"></a>
### [Rust blog claims it beats optimized CUDA; commenters dispute baseline](https://www.vectorware.com/blog/beating-cuda-with-ordinary-rust/) ⭐️ 7.0/10

A Vectorware blog post argues that an ordinary Rust implementation can beat an optimized CUDA baseline on a benchmark, presenting GPU warps as analogous to CPU vector units. The post is a performance argument rather than an independent measurement, and the supplied material does not include the code or full methodology. Commenters contest the headline result: one reports that the CUDA baseline was under-optimized, and another reports a C++26 std::simd port with comparable speed.

hackernews · solaarphunk · Dec 23, 16:29 · [Discussion](https://news.ycombinator.com/item?id=51025260)

**「Background」** VectorWare is a startup building a GPU-native software platform intended to run ordinary programs on graphics processors, and its benchmark compares the open-source Rust library hyalite with the hand-tuned CUDA sequence-search library CUDASW++ 4.0. The Rust code in question is safe, standard Rust written as if for a CPU, with no GPU-specific modifications, so the test is meant to show that CPU-style data-parallel code can map onto GPU execution rather than requiring CUDA-style programming.

**「Impact」** Developers evaluating CPU SIMD against GPU CUDA should re-optimize the CUDA baseline before drawing conclusions from this comparison. Reproducing the Rust side currently depends on nightly-only portable\_simd, while the C++ port uses standardized C++26 std::simd.

**「Community Discussion」** Commenters disputed benchmark fairness: shihab reported using Fable 5.2 to improve CUDASW++ by 30% and match or surpass the Rust advantage, while npalli reported a C++26 std::simd port at roughly the same speed \(5.0–5.2 s for C++ versus 5.2–5.8 s for Rust\). JonChesterfield argued the more useful insight is that a GPU warp is a CPU vector unit, making the programming model clearer than CUDA&\#x27;s SIMT-lane framing.

<details><summary>References</summary>
<ul>
<li><a href="https://ogamei.com/vectorware-rust-beats-cuda/">VectorWare says ordinary Rust code beat hand-tuned CUDA on ...</a></li>
<li><a href="https://pithwire.com/en/articles/beating-optimized-cuda-with-ordinary-rust/">Rust CPU Code Beats Optimized CUDA by 18% | PithWire</a></li>

</ul>
</details>

**Tags**: `#Rust`, `#CUDA`, `#SIMD`, `#performance optimization`, `#GPU computing`

---

<a id="item-tech-news-4"></a>
### [Datasette Edit brings browser-local SQLite editing with optional AI](https://simonwillison.net/2026/Dec/23/datasette-edit/) ⭐️ 7.0/10

Datasette Edit, available at edit.datasette.io, is a new browser-based tool for creating, modifying, and cleaning SQLite database files. It evolved from Datasette Lite, which runs Datasette in the browser using WebAssembly and Pyodide, but now focuses on private file manipulation with editing tools that run entirely in the browser. The tool can optionally provide AI-powered exploration and cleaning operations through a Datasette Agent backend that runs against an existing OpenRouter account.

rss · Simon Willison · Dec 23, 23:55

**「Background」** Datasette Edit builds on Datasette Lite, an earlier project that runs Datasette entirely in the browser using WebAssembly and Pyodide. That architecture allows SQLite files to be opened and manipulated locally in the browser, providing the foundation for Datasette Edit&\#x27;s private in-browser editing.

**「Impact」** Users who want to edit SQLite files locally can do the core file manipulation in the browser rather than uploading files to a server. The optional AI-assisted features have a different boundary: they depend on a Datasette Agent backend and an existing OpenRouter account.

**Tags**: `#Datasette`, `#SQLite`, `#WebAssembly`, `#AI-assisted data cleaning`, `#developer tools`

---

<a id="item-tech-news-5"></a>
### [Claude Code Creator Says AI Writes Nearly All Anthropic Code](https://simonwillison.net/2026/Dec/23/boris-cherny/) ⭐️ 7.0/10

Boris Cherny, who created Claude Code, says Claude wrote a low single-digit percentage of code merged at Anthropic when the tool launched in February 2025, more than 80% fifteen months later, and nearly 100% today; he says he has not written code by hand in over a year. In the same December 2026 post, he says Claude Code&\#x27;s roadmapping shrank from six-month plans that took four to six months to complete, to two-to-three-month and then one-month cycles, and that the team has abandoned long-term roadmapping in favor of improving its iteration process. These are Cherny&\#x27;s first-hand assertions, not an independently measured or published Anthropic metric.

rss · Simon Willison · Dec 23, 10:29

**「Background」** Claude Code is Anthropic&\#x27;s own AI coding agent, launched in February 2025, and Boris Cherny started the team behind it. The figures in the item are Cherny&\#x27;s first-hand, self-reported account in his December 21 post &quot;We are entering the software singularity&quot;: they describe code merged inside Anthropic, not an independent benchmark of Claude Code&\#x27;s output across customers.

**Tags**: `#AI coding agents`, `#Claude Code`, `#AI-assisted development`, `#software engineering`, `#Anthropic`

---

<a id="item-tech-news-6"></a>
### [Congress Passes Standalone Chip Export-Control Bill After NDAA Stalls](https://newsletter.semianalysis.com/p/congress-is-sleepwalking-into-war) ⭐️ 7.0/10

Congress passed S. 6088 by unanimous consent in the Senate on Dec. 20 and 331-0 in the House on Dec. 21, sending President Trump a standalone package of semiconductor export-control measures after the NDAA fell short on a 56-42 cloture vote. The bill bundles MATCH, BLADE, “Super RASA”—which would put remote-access controls into statute and give BIS 60 days to issue final rules—AI OVERWATCH, the Chip Security Act, and quadrupled ECRA penalties. It follows BIS’s Nov. 19 remote-access rule, with a Feb. 17 compliance deadline and new license requirements for chip shipments to Malaysia, Singapore, Thailand, Indonesia, and Brazil, plus Entity List additions of 7 entities on Nov. 23 and 47 more across 12 countries on Dec. 18. The source is a SemiAnalysis policy newsletter that argues the measures go beyond closing loopholes and that BIS lacks the budget and staff to enforce them.

rss · Semianalysis · Dec 23, 14:03

**「Background」** S. 6088 carries provisions that had previously been bundled into the NDAA, including the Chip Security Act, which would require location verification for advanced AI chips sold abroad to detect smuggling, and the MATCH Act, which would ban sales and servicing of key chipmaking tools, including lithography machines, to fabs in China and require allies to impose matching limits. The House passed the package 331-0 on Dec. 21, sending it to President Trump.

**「Compliance burden」** Cloud and data-center operators that provide remote access to advanced AI chips face a nearer-term compliance deadline: BIS&\#x27;s Nov. 19 interim final rule sets a Feb. 17 compliance deadline and adds license requirements for chip shipments to Malaysia, Singapore, Thailand, Indonesia, and Brazil. If S. 6088 is signed, remote-access controls become statute and BIS must issue final rules within 60 days, so providers should audit customers and end uses—especially for the 47 entities added Dec. 18, including Aolani, ZData, Aperia, Novagate, and Megaspeed&\#x27;s Indonesian arm—before supplying parts or support.

<details><summary>References</summary>
<ul>
<li><a href="https://asiatimes.com/2026/12/us-ai-chip-bill-tightens-squeeze-as-rare-earth-truce-nears-end/">US AI chip bill tightens squeeze as rare earth truce nears... - Asia Times</a></li>
<li><a href="https://www.nbcnews.com/business/economy/house-passes-ai-chip-export-limits-trump-nvidia-rcna615847">House passes AI chip export restrictions, sending bill to Trump’ s desk</a></li>

</ul>
</details>

**Tags**: `#semiconductor export controls`, `#US-China tech policy`, `#AI hardware`, `#BIS Entity List`, `#chip supply chain`

---

<a id="item-tech-news-7"></a>
### [OpenAI reportedly preps ChatGPT Business data-sharing credits](https://www.testingcatalog.com/openai-prepares-chatgpt-business-credits-for-data-sharing/) ⭐️ 7.0/10

OpenAI is reportedly preparing a ChatGPT Business data-sharing program that gives workspace credits in exchange for content used for model training and other development purposes. Credits are calculated by paid seat count, per-seat rate, and weeks of participation, and are limited to ChatGPT use, non-transferable, and non-cashable. Only workspace owners can enable or exit the program, members are notified after activation, and sharing continues after the credit period until an opt-out. Opting out stops collection of new content, but OpenAI&\#x27;s license to use already-shared content remains perpetual; sensitive, confidential, or proprietary information must be de-identified first, and protected health information or children&\#x27;s personal data may not be shared.

telegram · zaihuapd · Dec 23, 04:09

**「Existing data controls」** OpenAI already gives individual ChatGPT users a way to keep their conversations out of model training: turning off &quot;Improve the model for everyone&quot; under Settings &gt; Data controls, or selecting &quot;Do not train on my content&quot; in its Privacy Portal, is sufficient for ChatGPT conversations and Codex tasks. The reported Business program moves that decision to the workspace owner and attaches a credit incentive, which makes the permanent license on content shared before an opt-out the notable departure from the existing per-user control.

**「Impact」** Business workspace owners need to decide before enabling the program, because opting out later does not revoke OpenAI&\#x27;s authorization to use content already shared. They should also ensure any shared material is de-identified and excludes protected health information and children&\#x27;s personal data.

<details><summary>References</summary>
<ul>
<li><a href="https://help.openai.com/en/articles/5722486-how-your-data-is-used-to-improve-model-performance">How your data is used to improve model performance | OpenAI Help...</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#ChatGPT Business`, `#data privacy`, `#AI training data`, `#enterprise AI`

---

<a id="item-tech-news-8"></a>
### [Anthropic drops guaranteed JSON schema output for Claude 5.6, bills failures](https://www.notebookcheck.net/Anthropic-announced-Claude-5-6-kills-guaranteed-JSON-outputs-and-bills-you-when-it-fails.1485918.0.html) ⭐️ 7.0/10

Anthropic has updated its structured-output documentation to say that models above Claude 5.5, including Claude 5.6, may no longer return JSON that conforms to a requested schema; Claude 5.5 and earlier are unaffected. When schema enforcement fails on a direct API call, Claude 5.6 still returns HTTP 200 with a schema\_enforcement\_failed flag, the official SDKs do not retry automatically, and the failed response is billed—including some output tokens not returned to the user. Anthropic recommends setting max\_tokens to roughly twice the expected output-token count, including thinking tokens, to reduce truncation risk.

telegram · zaihuapd · Dec 23, 06:15

**「Background」** Structured outputs are an API feature that constrains a model&\#x27;s response to a caller-supplied JSON schema, so applications can parse the result directly instead of cleaning up free-form text. Anthropic&\#x27;s documentation update draws the boundary at Claude 5.5: models above that version may return schema-invalid JSON, while Claude 5.5 and earlier are listed as unaffected.

**「What developers must change」** Applications that rely on schema-constrained JSON must add their own validation and retry logic before moving to Claude 5.6, because a failed match now returns HTTP 200 with a \`schema\_enforcement\_failed\` stop reason rather than an error the official SDKs would retry. Anthropic&\#x27;s changelog advises updating apps before switching models, and the same behavior applies to strict tool use, so tool-calling pipelines need to check the stop reason explicitly. Because failed and some non-returned output tokens are still billed, teams should also budget for paid failures and set \`max\_tokens\` to roughly twice the expected output length, including thinking tokens, to limit truncation.

<details><summary>References</summary>
<ul>
<li><a href="https://www.notebookcheck.net/Anthropic-announces-Claude-5-6-kills-guaranteed-JSON-outputs-and-bills-you-when-it-fails.1485918.0.html">Anthropic announces Claude 5 . 6 kills guaranteed JSON outputs and...</a></li>
<li><a href="https://claude.com/changelog/structured-outputs-v2">Structured outputs change on Claude Opus... | Claude by Anthropic</a></li>

</ul>
</details>

**Tags**: `#Anthropic`, `#Claude API`, `#structured outputs`, `#JSON schema`, `#API billing`

---

<a id="item-tech-news-9"></a>
### [Zhipu open-sources GLM-5.4 with Loop Transformer architecture](http://z.ai/) ⭐️ 7.0/10

As of December 23, Zhipu \(Z.ai\) has published GLM-5.4 on Hugging Face. Zhipu says it is the first flagship model built on its Loop Transformer architecture and claims intelligence comparable to models with 2–3 trillion parameters. Local deployment supports SGLang, vLLM, TokenSpeed, and Transformers, and the model can also be called through Z.ai&\#x27;s API. Hugging Face Jobs supports fine-tuning, batch inference, benchmark runs, and generation of 4-bit quantized versions; the post provides no benchmark results or model-size details, so the parity claim remains unverified.

telegram · zaihuapd · Dec 23, 14:53

**「What a Loop Transformer is here」** Z.ai&\#x27;s technical blog states that GLM-5.4 was not pre-trained from scratch: the company adapted an already pre-trained GLM-5 base model into a Loop Transformer through continued training, looping 28 of that base model&\#x27;s layers for two iterations. Z.ai presents this reuse-and-loop approach as a way to raise the model&\#x27;s intelligence ceiling at relatively small compute overhead, which is the mechanism behind its claim of parity with 2T-3T parameter models.

**「Impact」** Developers can evaluate GLM-5.4 through the listed local runtimes or the Z.ai API, but should benchmark it on their own workloads before treating the 2–3 trillion parameter comparison as established.

<details><summary>References</summary>
<ul>
<li><a href="https://z.ai/blog/glm-5.4">GLM-5.4: Toward Generalized Coding with Our First Loop ... - z.ai</a></li>
<li><a href="https://docs.z.ai/guides/llm/glm-5.4">GLM-5.4 - Overview - Z.AI DEVELOPER DOCUMENT</a></li>

</ul>
</details>

**Tags**: `#LLM`, `#open-source`, `#Zhipu AI`, `#model architecture`, `#inference deployment`

---

<a id="item-tech-news-10"></a>
### [Apple fixes certificate-validation flaw that could expose network traffic](https://support.apple.com/en-mide/150287) ⭐️ 7.0/10

Apple released updates on Dec. 21 for multiple device lines, fixing certificate-validation vulnerability CVE-2026-114015. Apple said an attacker in a privileged network position could use the flaw to intercept network traffic, and the update addresses it by improving certificate validation. The issue affects iOS and macOS versions before 27.3.1; the next day, a GitHub user submitted mitmproxy pull request \#8731 to add support for the vulnerability, indicating tooling interest rather than confirmed in-the-wild exploitation.

telegram · zaihuapd · Dec 23, 15:58

**「Background」** Certificate validation is the check that a server&\#x27;s certificate chains to a trusted authority and matches the host being contacted; if that check is flawed, an attacker who can already sit on the network path can impersonate a trusted endpoint and intercept traffic. A Rapid7 vulnerability entry lists CVE-2026-114015 as fixed in iOS/iPadOS 27.3.1 and older branches including iOS/iPadOS 18.7.13 and iPadOS 17.7.12, while OpenCVE records the flaw as published December 21, 2026, rated CVSS 8.1 High, not on KEV, with four exploit references.

**「Who needs to act」** Users and administrators running affected iOS, iPadOS, or macOS releases should update to iOS/iPadOS 27.3.1, iPadOS 17.7.12/18.7.13, or the corresponding macOS fixes, because an attacker in a privileged network position can exploit the BoringSSL certificate-validation bypass \(CVSS 8.1\) to intercept traffic. The fix makes certificate conversion abort when parsing fails, so teams using custom certificate chains or TLS proxy tooling should retest certificate handling after upgrading.

<details><summary>References</summary>
<ul>
<li><a href="https://www.rapid7.com/db/vulnerabilities/cve-2026-114015/">CVE-2026-114015: Apple: A certificate validation issue was ...</a></li>
<li><a href="https://app.opencve.io/cve/CVE-2026-114015">CVE-2026-114015 - Vulnerability Details - OpenCVE</a></li>
<li><a href="https://github.com/acheong08/CVE-2026-114015">GitHub - acheong08/ CVE - 2026 - 114015 : IOS MITM exploit .</a></li>
<li><a href="https://thehackernews.com/2026/12/apple-patches-iphone-zero-day.html">Apple Patches iPhone Zero-Day Vulnerability Suspected of...</a></li>
<li><a href="https://feedly.com/cve/CVE-2026-114015">CVE - 2026 - 114015 - Exploits &amp; Severity - Feedly</a></li>

</ul>
</details>

**Tags**: `#Apple`, `#security vulnerability`, `#certificate validation`, `#mitmproxy`, `#iOS/macOS`

---

<a id="item-tech-news-11"></a>
### [DSH-Go Developer Says GitHub False Ban Took 70k-Star Repo Offline](https://x.com/cccch1mneyyyy/status/2135719558799556920) ⭐️ 7.0/10

DSH-Go developer Chimney claimed on December 23 that GitHub’s automated spam filter banned their account without an email warning, making the repository with more than 70,000 stars return 404. Chimney said tens of thousands of users could no longer download, update, or clone the project, which lets agents including DeepSeek Harness and Claude Code run on phones and control computers remotely. Chimney has filed a restoration request and publicly asked GitHub for manual review; the report did not include GitHub confirmation or independent verification.

telegram · zaihuapd · Dec 24, 00:30

**「Background」** DSH-Go is an open-source Android tool for running agent harnesses such as DeepSeek Harness on a phone without root and for controlling a remote host; its GitHub repository also hosts release downloads. Because those artifacts are tied to the developer&\#x27;s GitHub account, an account-level spam enforcement action can take down the project page and distribution channel together.

**「Access cutoff」** Until GitHub restores the account, users cannot clone, download, or update DSH-Go, cutting off anyone who relies on the repository for installation or updates. The maintainer has already submitted a recovery request; GitHub routes enforcement challenges through its appeal and reinstatement form, so manual review is the gating step for restoring access.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/ccch1mneyyy/dsh-go">GitHub - ccch1mneyyy/ dsh - Go : dsh - go — DeepSeek Harness Claude...</a></li>
<li><a href="https://vc.ru/ai/3316838-dsh-go-deepseek-harness-android">1 ГБ и без root: как dsh - go носит DeepSeek Harness... — AI на vc.ru</a></li>
<li><a href="https://docs.github.com/en/site-policy/acceptable-use-policies/github-appeal-and-reinstatement">GitHub Appeal and Reinstatement</a></li>

</ul>
</details>

**Tags**: `#open source`, `#GitHub`, `#platform moderation`, `#developer tools`, `#AI agents`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China&\#x27;s NDRC seeks public comment on draft definition of crypto &\#x27;mining&\#x27; that would cover rig sales and mining pools](https://finance.sina.com.cn/jjxw/2026-12-23/doc-inkfcaxh4239217.shtml) ⭐️ 7.0/10

China&\#x27;s National Development and Reform Commission \(NDRC\), working with other agencies, opened a public consultation from Dec. 22 to Jan. 21, 2027, on a draft definition of virtual currency &quot;mining&quot; that would also cover mining-machine imports, production, sales, use and repair, and the building and operation of mining pools. The draft links the definition to relevant clauses of the 2024 Industrial Structure Adjustment Guidance Catalogue, which the commission says is meant to prevent and address virtual currency risks.

telegram · zaihuapd · Dec 23, 11:20

**「Background」** The draft is meant to pin down a term already listed in China&\#x27;s 2024 Industrial Structure Adjustment Catalogue — a government list that sorts industries into encouraged, restricted and eliminated categories — so the existing entry can be applied in practice; the NDRC says the goal is to prevent and handle virtual-currency risks.

**「Impact」** If finalized, the definition would bring mining-hardware manufacturers and sellers and mining-pool operators under the same catalogue clauses used to restrict mining itself, rather than targeting only those running mining programs.

<details><summary>References</summary>
<ul>
<li><a href="https://yyglxxbsgw.ndrc.gov.cn/htmls/article/article.html?articleId=2c97d16c-9ff00a63-01a2-a153fe06-003e">国家发展改革委关于向社会公开征求《关于明确“虚拟货币‘挖矿’活动”释...</a></li>
<li><a href="https://www.sohu.com/a/1118783299_465270">明确“虚拟货币‘挖矿’活动”释义并公开征求意见，国家发改委最新发文！</a></li>

</ul>
</details>

**Tags**: `#虚拟货币挖矿`, `#中国监管政策`, `#国家发改委`, `#矿机与矿池`, `#公开征求意见`

---
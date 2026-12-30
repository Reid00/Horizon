---
layout: default
title: "Horizon Summary: 2026-12-30 (EN)"
date: 2026-12-30
lang: en
---

> From 36 items, 10 important content pieces were selected

---

**Technology News**
1. [Reported 26-year-old glibc bug enables passwordless local root](#item-tech-news-1) ⭐️ 8.0/10
2. [Claimed Langlands reciprocity and Grand Riemann Hypothesis proof posted](#item-tech-news-2) ⭐️ 8.0/10
3. [ConfusedTCP disclosed as remote Linux kernel memory corruption](#item-tech-news-3) ⭐️ 8.0/10
4. [Google reports theft of Gemini model code from test environment](#item-tech-news-4) ⭐️ 8.0/10
5. [Telegram open-sources TinyASR multilingual speech model for edge devices](#item-tech-news-5) ⭐️ 7.0/10
6. [SpaceX files FCC plan for 605-satellite Lunarlink network](#item-tech-news-6) ⭐️ 7.0/10
7. [ByteDance releases SeedWorld world model, claims top scores on five benchmarks](#item-tech-news-7) ⭐️ 7.0/10

**Technology Blog**
1. [Cloud TPU Backend for vLLM-Omni Image and Video Generation](#item-tech-blog-1) ⭐️ 4.0/10

**Financial News**
1. [China&\#x27;s six ministries issue urban infrastructure plan for 2026-2030, targeting modernized system by 2030](#item-finance-news-1) ⭐️ 7.0/10
2. [Reuters: Nvidia customers weigh Google and AMD chips as Google targets 2027 output parity](#item-finance-news-2) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Reported 26-year-old glibc bug enables passwordless local root](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

A researcher report describes a 26-year-old glibc local privilege-escalation flaw that, according to the post, can yield root access without a password. The analysis points to unsafe handling of environment variables and charset/string operations, including privileged-variable blacklists and programmable charset substitution rules. The supplied excerpt does not identify a CVE, affected glibc versions, or exploit preconditions, so the root-access claim has not been independently verified here; the impact described is local rather than remote.

hackernews · MrFinch · Dec 29, 20:01 · [Discussion](https://news.ycombinator.com/item?id=51109070)

**「Background」** glibc is the C library used by most Linux distributions, and setuid programs depend on it while running with elevated privileges. Because environment variables are inherited from an unprivileged caller into those programs, unsafe handling of charset-related variables inside glibc can become a local privilege-escalation path; the reported flaw is tracked as CVE-2026-136270.

**「Patch priority for multi-user Linux hosts」** Because the flaw is reachable through setuid programs, any multi-user or multi-tenant Linux system that allows untrusted users to execute local code should prioritize applying the glibc update; fixes are available for Ubuntu and Debian, and the researchers report reproducing the bug on Debian, Ubuntu, RHEL, Fedora, Amazon Linux, and Arch. No active exploitation had been reported as of the December 10 threat bulletin, so the immediate action is to patch rather than assume compromise.

**「Community discussion」** Commenters focused on the root cause: BoppreH argued the flaw stems from unnecessary string operations, citing the privileged-environment-variable blacklist missing OUTPUT\_CHARSET, charset names accepting programmable substitution rules, ignored unknown options, and NUL-separated lists. tux1968 said the post did not appear to include exploit.py, so they could not test whether it works.

<details><summary>References</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html">26-Year-Old glibc Flaw Could Let Local Attackers Escalate ...</a></li>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE-2026-136270 · Wakefield</a></li>
<li><a href="https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html">26-Year-Old glibc Flaw Could Let Local Attackers Escalate ...</a></li>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE-2026-136270 · Wakefield</a></li>
<li><a href="https://www.uptycs.com/resources/threat-bulletins/20261210/cve-2026-136270-glibc-privilege-escalation-via-unsanitized-output-charset-variable">CVE-2026-136270: glibc Privilege Escalation via Unsanitized ...</a></li>

</ul>
</details>

**Tags**: `#glibc`, `#local privilege escalation`, `#security vulnerability`, `#Linux`, `#environment variables`

---

<a id="item-tech-news-2"></a>
### [Claimed Langlands reciprocity and Grand Riemann Hypothesis proof posted](https://github.com/constantterm/gln) ⭐️ 8.0/10

A GitHub repository, constantterm/gln, posted to Hacker News claims a proof of Langlands reciprocity for GL\_n over number fields and the Grand Riemann Hypothesis. The item supplies no independent verification, and the thread treats the claim as unconfirmed. Commenters focus on identifying the authors and on which major conjectures would follow if the proof holds.

hackernews · eab- · Dec 29, 11:58 · [Discussion](https://news.ycombinator.com/item?id=51102377)

**「Background」** The Langlands program is a set of conjectures, proposed by Robert Langlands, linking number theory, automorphic forms, and geometry. A commenter on the Hacker News thread notes that it generalizes the Taniyama–Shimura conjecture, a special case of which Andrew Wiles proved to settle Fermat&\#x27;s Last Theorem; the same comment says OpenAI had already solved special cases of Langlands and Grand Riemann as part of work on the Birch and Swinnerton-Dyer conjecture.

**「Verification burden」** Because the argument is presented as a Lean formalization rather than a conventional paper, the practical task for mathematicians is to compile and check the code — Scientific American describes the release as 18 million lines purportedly making a major step toward solving the Langlands program — before any of the downstream results commenters associate with it can be treated as established. Until that machine check is completed, claims such as modularity of elliptic curves over number fields or Fontaine–Mazur remain conditional on an unverified artifact.

**「Community discussion」** One commenter argues the repository is very likely by Alpoge or collaborators, citing matching 100-column line breaks and an unredacted version of an earlier redacted release; another lists ProofAtlas problems that would be settled if the proof holds, including modularity of elliptic curves over number fields and Fontaine–Mazur. A further comment predicts that formalized problems may now be solved within days, but that is speculation about research practice rather than an established consequence.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Langlands_program">Langlands program - Wikipedia</a></li>
<li><a href="https://news.ycombinator.com/item?id=51102377">Langlands reciprocity for GL _ n over number fields and Grand ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Alp%C3%B6ge&#x27;s_proof_of_the_Riemann_hypothesis">Alpöge&#x27;s proof of the Riemann hypothesis - Wikipedia</a></li>
<li><a href="https://www.scientificamerican.com/article/was-maths-grand-unified-theory-just-solved-by-ai/">Was math’s ‘grand unified theory’ just solved by AI ...</a></li>

</ul>
</details>

**Tags**: `#mathematics`, `#Langlands program`, `#Grand Riemann Hypothesis`, `#AI for math`, `#research claim`

---

<a id="item-tech-news-3"></a>
### [ConfusedTCP disclosed as remote Linux kernel memory corruption](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 8.0/10

A post to the oss-security mailing list reports a Linux kernel vulnerability named ConfusedTCP that is described as allowing remote memory corruption under default configurations. The supplied material does not identify affected kernel versions, provide exploit details, or confirm real-world exploitation. The reporter links to a writeup, and commenters discuss mitigation and which versions are affected.

hackernews · agusnicco · Dec 29, 20:17 · [Discussion](https://news.ycombinator.com/item?id=51109304)

**「Background」** The flaw is tracked as CVE-2026-157840 and named ConfusedTCP. According to the advisory, remote kernel memory corruption became possible starting with Linux v3.6, released on 2012-09-30. The advisory says the two default-configuration attack methods involve an ICMPv4 error that quotes a packet sent from 127.0.0.6 to 127.0.0.6.

**「Exposure and mitigation」** Unpatched Linux servers remain potentially remotely reachable: CVE-2026-157840 is an out-of-bounds read that the kernel uses as a pointer for an increment. A laboratory trigger used a single TCP connection without Multipath TCP, though on a modified kernel, so disabling MPTCP should not be treated as a reliable mitigation; operators should apply the kernel fix.

**「Community Discussion」** Commenters focused on practical mitigation and disclosure timing: one supplied a corrected iptables command because the mailing-list archive mangled the original, another said version 7.4 is not affected, and a third asked whether such bugs are found by watching kernel patches or disclosed after a fix. A separate argument held that very large codebases make security patches likely to introduce new gaps.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss-security - CVE-2026-157840 &quot; ConfusedTCP &quot;: Linux remote ...</a></li>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss-security - CVE-2026-157840 &quot; ConfusedTCP &quot;: Linux remote...</a></li>
<li><a href="https://alcybr.com/blog/jann-horn-triggers-linux-tcp-flaw-without-multipath-tcp-in-lab-test">Jann Horn triggers Linux TCP flaw without Multipath TCP in lab test</a></li>

</ul>
</details>

**Tags**: `#Linux kernel`, `#kernel security`, `#remote memory corruption`, `#TCP/IP`, `#vulnerability disclosure`

---

<a id="item-tech-news-4"></a>
### [Google reports theft of Gemini model code from test environment](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 8.0/10

Google confirmed that an attacker used a vulnerability tied to an employee credential to obtain copies of code for two widely available Gemini models, Gemini 4 Hydrogen and Gemini 4 Carbon, from a separate cloud testing environment between December 24 and 25. Google says it blocked the attacker&\#x27;s access and found no indication that the models were tampered with, that an insider was involved, or that customer, user, or training data was accessed without authorization; it also says unreleased next-generation models were not touched. Google is cooperating with law enforcement and says theft and distillation attempts targeting AI model code are increasing.

hackernews · acossta · Dec 29, 14:16 · [Discussion](https://news.ycombinator.com/item?id=51104011)

**「Background」** Google&\#x27;s account distinguishes the affected assets from customer-facing systems: the intrusion occurred in a separate cloud testing environment, and the stolen material was code for two already widely available models, Gemini 4 Hydrogen and Gemini 4 Carbon. Google says it found no evidence that customer data, training data, or unreleased next-generation models were accessed.

**「Impact」** Google&\#x27;s account reports no model tampering or unauthorized access to customer, user, or training data, so users of Gemini 4 Hydrogen and Gemini 4 Carbon have no described action to take; the confirmed theft is a direct loss of proprietary code for Google.

**「Community discussion」** Commenters said the disclosure was hard to parse, with one reading the reference to “code” rather than “models” as possibly pointing to an inference engine, and another asking why Google publicized an incident that reportedly did not affect user data. A separate commenter framed the episode as part of a broader tension between frontier labs restricting access and open-weight labs suspected of extracting frontier models.

**Tags**: `#AI security`, `#Google Gemini`, `#model exfiltration`, `#cybersecurity`, `#incident response`

---

<a id="item-tech-news-5"></a>
### [Telegram open-sources TinyASR multilingual speech model for edge devices](https://github.com/dkaraush/tinyasr) ⭐️ 7.0/10

Telegram has published TinyASR, an open-source speech recognition library with INT4-quantized Zipformer models covering 75 languages, on GitHub and Hugging Face. Each model is about 30–38 MiB and can run on phones, computers, and in browsers via WebAssembly, according to the release. Pavel Durov said TinyASR ranks first among all models on Hugging Face and is the best on-device speech-to-text model across those 75 languages; those rankings are vendor claims and were not independently verified in the source.

telegram · zaihuapd · Dec 29, 16:11

**「What TinyASR packages」** TinyASR is built on Zipformer, the speech-recognition architecture used in the released models, and ships INT4-quantized versions alongside float32 checkpoints. The quantization brings each model down to roughly 30–38 MiB, supporting deployment on mobile, desktop, and browser via WebAssembly across 75 languages.

**「Impact」** Developers can evaluate a compact multilingual ASR option for browser and edge deployments without a large model download, but should verify accuracy and latency for their own use before relying on the vendor&\#x27;s top-ranking claim.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/TelegramMessenger/TinyASR">TelegramMessenger/TinyASR · Hugging Face</a></li>

</ul>
</details>

**Tags**: `#speech recognition`, `#open source`, `#edge AI`, `#model quantization`, `#multilingual`

---

<a id="item-tech-news-6"></a>
### [SpaceX files FCC plan for 605-satellite Lunarlink network](https://x.com/SpaceX/status/2137941292189372851/photo/1) ⭐️ 7.0/10

SpaceX has asked the FCC for authority to deploy Lunarlink, a 605-satellite communications system for the lunar surface and cislunar spacecraft. The proposed constellation would place 288 satellites in lunar orbit across up to 10 shells at 300–1,800 km, plus a sub-300 km layer for high-resolution lunar imaging, and 317 satellites in cislunar space to relay data for Starship and other vehicles. Each satellite would weigh about 2,500 kg, have a five-year design life, launch on Starship, and connect via optical links to Starlink while using phased-array antennas for rover control, lunar navigation, and crewed-spacecraft data. This is a regulatory filing, not an operational service; deployment depends on FCC approval and Starship launches.

telegram · zaihuapd · Dec 29, 16:39

**「Regulatory and orbital context」** Satellite systems serving the Moon face different geometry from Earth-orbit broadband: surface assets and spacecraft can lose direct lines of sight, so coverage depends on relays in lunar orbit and cislunar space. SpaceX&\#x27;s filing is a request for FCC authorization, not evidence that the constellation has been deployed or is operating.

**Tags**: `#SpaceX`, `#satellite communications`, `#FCC`, `#lunar infrastructure`, `#Starlink`

---

<a id="item-tech-news-7"></a>
### [ByteDance releases SeedWorld world model, claims top scores on five benchmarks](https://mp.weixin.qq.com/s/VaHAb42hmulKEKkz_8ZdrQ) ⭐️ 7.0/10

ByteDance&\#x27;s Seed team released SeedWorld, a world model that generates real-time interactive virtual worlds from prompts or images, on December 29. The 1.0 Preview version is claimed to beat prior best results on five public benchmarks, including a physics-prediction score of 61.00 versus 55.10 for the second-place result; these are vendor claims without independent verification. Users can control viewpoint, object motion, and events separately, direct characters with keyboard/mouse or text, drag objects to set trajectories, and get synchronized audio. The preview is limited to invited enterprises, with others able to apply for a waitlist, and ByteDance says the model can also train robots to improve real-world task success.

telegram · zaihuapd · Dec 30, 03:04

**「Background」** A world model is a generative system intended to simulate an environment&\#x27;s dynamics, so users or agents can act on a scene and see it respond, rather than only generating a fixed image or clip. SeedWorld is presented as that kind of interactive system, with separate controls for viewpoint, object motion, and events, and with sound generated alongside the scene.

**「Access remains gated」** Because SeedWorld 1.0 Preview is limited to invited enterprises and everyone else can only join a waitlist, outside developers and researchers cannot yet reproduce the five benchmark claims or test the real-time controls. That leaves independent verification and third-party integration work blocked until ByteDance widens access.

**Tags**: `#world models`, `#generative AI`, `#ByteDance`, `#robotics`, `#benchmarks`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Cloud TPU Backend for vLLM-Omni Image and Video Generation](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu) ⭐️ 4.0/10

rss · vLLM Blog · Dec 30, 00:00

**「Background」** vLLM-Omni extends vLLM to omni-modality models spanning text, image, video, and audio. The new vllm-omni-torchtpu 0.34.0 package brings that serving stack to Cloud TPU, building on the vllm-torchtpu work the teams announced in October 2026, with the stated aim of matching vLLM-Omni&\#x27;s model coverage on TPU.

**「Solution」** The plugin is an out-of-tree platform plugin layered on vllm-torchtpu-core: vLLM-Omni&\#x27;s diffusion engine, workers, model runner, schedulers, and OpenAI-compatible API server run unmodified on TPU v7x \(Ironwood\), while the plugin supplies TPU attention, Pallas kernels, and distributed setup underneath. The release validates four model families — FLUX, Qwen-Image, Wan, and LTX-2 — across text-to-image, image editing, text-to-video, and image-to-video/VACE, though only some \(e.g., FLUX.1 schnell, Qwen-Image-Edit, Wan 2.1 T2V 1.3B\) are covered by per-PR CI, with the rest validated nightly. Pallas flash attention is the default diffusion attention backend with PyTorch SDPA as fallback, plus a fused QK-norm and RoPE kernel for Wan; models run eagerly unless VLLM\_OMNI\_COMPILE enables torch.compile for FLUX, Qwen-Image, and Wan, with LTX-2 compilation on the roadmap. Serving scales to 8 TPU v7x devices on one host via tensor, CFG, Ulysses, and ring-attention parallelism, but multi-host serving is not yet supported. Installation requires Python 3.12 and matching versions of vllm-torchtpu and vllm-omni-torchtpu, since both patch vLLM at runtime. The authors note TPU compiles on the first request at each new resolution, frame count, or step count, so a warm-up request should precede latency measurement; outputs are checked against diffusers references in CI and nightly single- and multichip jobs.

**「Takeaway」** The authors frame this as a foundation release that makes existing vLLM-Omni pipelines work on single-host TPU v7x without model-code changes, with multi-host serving, TPU v6e recipes, caching, FP8, and speech support still ahead.

**Tags**: `#vLLM-Omni`, `#Cloud TPU`, `#diffusion serving`, `#Pallas kernels`, `#parallelism`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China&\#x27;s six ministries issue urban infrastructure plan for 2026-2030, targeting modernized system by 2030](https://www.bjnews.com.cn/detail/1798547765129904.html) ⭐️ 7.0/10

Six Chinese ministries, led by the Ministry of Housing and Urban-Rural Development, jointly issued the national urban infrastructure construction plan for the 15th Five-Year Plan period, aiming to basically complete a modernized urban infrastructure system by 2030. The plan sets 9 development indicators, 5 key tasks and 7 major projects, and calls for 770,000 km of underground pipe networks to be built or renovated, alongside upgrades to transport and parking facilities, water and heating supply, elderly- and disability-friendly features, and safety work on gas, drainage and flood control, and roads and bridges.

telegram · zaihuapd · Dec 29, 15:00

**「Background」** China’s Five-Year Plans are national blueprints that set medium-term targets for ministries and local governments; the 15th plan period runs through 2030, and a separate urban-renewal plan for the same period cites the same 770,000-km underground-pipe target, split across gas, water, drainage, sewage and heating networks.

**「Impact」** Construction, pipe-making, water, gas and drainage firms are the industries most directly affected, because the plan sets a 770,000 km underground pipeline build-and-renovation target and the NDRC says such targets will be broken into annual goals and backed by government funds and policy financing tools.

<details><summary>References</summary>
<ul>
<li><a href="https://www.163.com/dy/article/KVK53TR105346RC6.html">地 下 基 建 蓄势突围 万 亿 管 网 开辟 城 市 更新新赛道|燃气_ 网 易订阅</a></li>
<li><a href="https://www.gov.cn/zhengce/202606/content_7072066.htm">“十五五”时期将建设改造约七十七万公里 城市地下管网如何“强筋健骨”_...</a></li>

</ul>
</details>

**Tags**: `#China policy`, `#urban infrastructure`, `#15th Five-Year Plan`, `#construction`, `#underground pipe networks`

---

<a id="item-finance-news-2"></a>
### [Reuters: Nvidia customers weigh Google and AMD chips as Google targets 2027 output parity](https://www.reuters.com/world/nvidias-grip-ai-market-loosens-huangs-troubles-persist-2026-12-29/) ⭐️ 7.0/10

Reuters reported on Dec. 29, citing people familiar with the matter, that Nvidia customers are increasingly willing to discuss switching to Google and AMD chips, and that Google expects its chip output to match Nvidia&\#x27;s in 2027. Meta has agreed to lease most of the 2027 TPU capacity from a Google-Blackstone joint venture, the report said.

telegram · zaihuapd · Dec 30, 02:09

**「Background」** Nvidia has been the leading supplier of AI chips, but cloud and internet companies are increasingly developing their own silicon to avoid depending on a single vendor; Google’s TPU is its in-house AI chip, and the 2027 capacity Meta is leasing belongs to Crux AI, a Google-Blackstone joint venture.

**「Impact」** The report said the near-term financial impact may be limited, with Nvidia saying its chips remain in short supply and projecting 75% revenue growth in the next fiscal year.

<details><summary>References</summary>
<ul>
<li><a href="https://worldattention.com/stories/google-ai-chip-production-expansion-and-meta-tpu-lease-agreement-2026-2027-a616786e5d">Google Targets Nvidia Chip Output by 2027 as Meta ...</a></li>
<li><a href="https://www.trendforce.com/news/2026/12/30/news-google-closes-in-on-nvidia-with-2027-tpu-production-reportedly-to-match-the-chip-giants-ai-gpu-volumes/">[News] Google Closes In on NVIDIA, with 2027 TPU Production ...</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#Google TPU`, `#AI chips`, `#supply chain`, `#Big Tech`

---
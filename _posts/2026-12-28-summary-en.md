---
layout: default
title: "Horizon Summary: 2026-12-28 (EN)"
date: 2026-12-28
lang: en
---

> From 29 items, 7 important content pieces were selected

---

**Technology News**
1. [Asahi Linux 7.4 report details Apple Silicon hardware work](#item-tech-news-1) ⭐️ 8.0/10
2. [SK hynix starts early HBM4E mass production with 8-layer 32 GB](#item-tech-news-2) ⭐️ 8.0/10
3. [OpenAI claims AI proved stronger BSD conjecture, pending verification](#item-tech-news-3) ⭐️ 8.0/10
4. [GPU JSON parsing with the pleasant parser](#item-tech-news-4) ⭐️ 7.0/10
5. [Dav1d 1.6.0 &\#x27;Concorde&\#x27; Released for AV1 Decoding](#item-tech-news-5) ⭐️ 7.0/10
6. [Trump won&\#x27;t sign chip export-control bill, letting it become law Jan. 1, 2027](#item-tech-news-6) ⭐️ 7.0/10

**Financial News**
1. [China industrial profits rise 14.8% in first 11 months as electronics earnings double](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Asahi Linux 7.4 report details Apple Silicon hardware work](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 8.0/10

Asahi Linux&\#x27;s 7.4 progress report documents reverse-engineering and hardware-support advances for running Linux on Apple Silicon, including work on Apple trackpads and audio sample rates. The available material is a progress update rather than a shipped feature announcement, and it does not provide version requirements, availability, or independent measurements.

hackernews · hjun1052 · Dec 27, 10:13 · [Discussion](https://news.ycombinator.com/item?id=51072336)

**「Background」** “7.4” refers to the latest installment of Asahi Linux’s periodic progress-report series, not a Linux kernel version. Asahi Linux is a community project that reverse-engineers Apple Silicon hardware so Linux can run natively on Macs, and its progress reports document kernel and driver work.

**「Community discussion」** Commenters praised the report&\#x27;s technical depth, singling out its explanation of the trackpad&\#x27;s Taptic Engine and the audio sample-rate section as unusually detailed reverse-engineering work. One user said they prefer Asahi Linux for NixOS on an M1 Pro but are waiting for Touch ID support, while another asked how Asahi compares with other Linux-on-ARM-Mac projects.

<details><summary>References</summary>
<ul>
<li>Asahi Linux Progress Linux 7.4 (asahilinux.org) | Tech Bytes</li>

</ul>
</details>

**Tags**: `#Asahi Linux`, `#Apple Silicon`, `#Linux kernel`, `#reverse engineering`, `#hardware support`

---

<a id="item-tech-news-2"></a>
### [SK hynix starts early HBM4E mass production with 8-layer 32 GB](https://www.bloomberg.com/news/articles/2026-12-27/sk-hynix-starts-mass-output-of-hbm4e-early-amid-samsung-rivalry) ⭐️ 8.0/10

SK hynix said on December 27 that it has completed development of HBM4E and begun mass production ahead of its original schedule, starting with an eight-layer 32 GB version built from eight vertically stacked 32 Gb DRAM dies. The product uses sixth-generation 10 nm-class DRAM, a 12 nm base die and Advanced MR-MUF packaging, with per-pin speeds above 16 Gbps and more than 20% better energy efficiency than HBM4, according to the report. SK hynix began sampling a 12-layer 48 GB version in June, and Bloomberg framed the early production start against intensifying competition with Samsung Electronics.

telegram · zaihuapd · Dec 27, 06:06

**「Background」** HBM is high-bandwidth memory built by vertically stacking DRAM dies for AI accelerators, and HBM4E is the next generation after HBM4. According to the source, SK Hynix had already begun sampling a 12-layer, 48 GB HBM4E version in June, while the newly mass-produced part is an eight-layer, 32 GB configuration.

**「Impact」** AI accelerator and server-platform teams get an earlier HBM4E supply option, but the first mass-produced part is an 8-high 32 GB stack, not the 12-high 48 GB version SK hynix has been sampling since June. Teams that need higher per-stack capacity will have to qualify the 32 GB stack for launch systems and track the 48 GB variant&\#x27;s production schedule separately; SK hynix&\#x27;s claimed &gt;20% power-efficiency gain over HBM4 remains a vendor figure.

<details><summary>References</summary>
<ul>
<li><a href="https://news.skhynix.com/en/mass-production-hbm4e/">SK hynix Completes Development and Begins Mass Production of...</a></li>

</ul>
</details>

**Tags**: `#HBM4E`, `#SK 海力士`, `#AI 内存`, `#半导体制造`, `#DRAM`

---

<a id="item-tech-news-3"></a>
### [OpenAI claims AI proved stronger BSD conjecture, pending verification](https://the-decoder.com/openai-says-its-ai-has-now-solved-the-stronger-version-of-a-millennium-prize-problem/) ⭐️ 8.0/10

OpenAI claims an internal AI has proved a stronger form of the Birch and Swinnerton-Dyer conjecture, one of the seven Millennium Prize problems, and has posted the proofs on GitHub. The claim comes six days after the company said the model proved a weaker form on December 19. The proofs still require independent review and verification, so this is not an established mathematical breakthrough. According to the report, the model introduced two new mathematical theories, one of which spans four companion long papers, and London mathematics professor Abhishek Saha described the episode as showing signs of recursive self-improvement.

telegram · zaihuapd · Dec 27, 13:53

**「Background」** The BSD conjecture is one of the seven Millennium Prize Problems, and a &quot;stronger form&quot; is a statement that would imply the original conjecture rather than merely restate it. The source says OpenAI previously claimed a proof of a weaker form on December 19; the new GitHub proofs, posted six days later, escalate that same line of work and still require independent review. The source does not describe the exact mathematical statement of either form.

**「Verification burden」** For number theorists and journal referees, the immediate consequence is a verification workload: OpenAI&\#x27;s GitHub release reportedly runs to four manuscripts totaling about 2,570 pages, so the stronger BSD statement remains a claim until independent review confirms it. Anyone building on the result should treat it as unverified rather than as an established theorem.

<details><summary>References</summary>
<ul>
<li><a href="https://www.datacamp.com/blog/openai-claims-proof-birch-and-swinnerton-dyer">Birch and Swinnerton-Dyer: OpenAI &#x27;s AI Proof Explained | DataCamp</a></li>

</ul>
</details>

**Tags**: `#AI for mathematics`, `#BSD conjecture`, `#OpenAI`, `#proof verification`, `#research claims`

---

<a id="item-tech-news-4"></a>
### [GPU JSON parsing with the pleasant parser](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 7.0/10

The post explains a GPU JSON parsing algorithm and the \`pleasant\` parser, with the author saying he is working locally to make it outperform simdjson in raw throughput and energy efficiency and using GPU profiling to guide optimizations. No transfer-inclusive benchmarks are presented, so the simdjson comparison remains a stated goal rather than a demonstrated result.

hackernews · matthewmatthew · Dec 27, 16:51 · [Discussion](https://news.ycombinator.com/item?id=51075712)

**「Prior GPU JSON parsing work」** GPU JSON parsing already has a direct predecessor: cuJSON, a highly parallel parser whose authors note that parsing is branch-heavy and conventionally considered a poor fit for GPUs. The project is published on GitHub and was presented at ASPLOS 2026, so the new algorithm is best understood against that existing GPU parser rather than as the first attempt at the problem.

**「Benchmarking caveat」** Developers evaluating GPU JSON parsing should measure end-to-end throughput including host-to-device transfer and kernel launch overhead; commenters note that for small documents those costs can erase the gains, so the approach is most useful for large files or batches that already reside on the GPU.

**「Community discussion」** Commenters questioned whether the work reinvents cuJSON and noted that StringZilla v6&\#x27;s release candidate already has SIMD CPU and GPU backends; another argued that GPU parsing is unlikely to help small documents because overhead can erase gains, making transfer-inclusive benchmarks for large files and batches the useful test.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/AutomataLab/cuJSON">AutomataLab / cuJSON : cuJSON : A Highly Parallel JSON Parser for...</a></li>
<li><a href="https://www.linkedin.com/posts/ashkanvedadi_asplos2026-gpu-systemsresearch-activity-7441876232218136576-DzKZ">Presenting cuJSON at ASPLOS 2026 GPU Conference | LinkedIn</a></li>

</ul>
</details>

**Tags**: `#GPU computing`, `#JSON parsing`, `#simdjson`, `#performance benchmarking`, `#parallel algorithms`

---

<a id="item-tech-news-5"></a>
### [Dav1d 1.6.0 &\#x27;Concorde&\#x27; Released for AV1 Decoding](https://jbkempf.com/blog/2026/dav1d-1.6.0/) ⭐️ 7.0/10

Dav1d 1.6.0, codenamed Concorde, has been released as a new version of the open-source AV1 decoder. The supplied material does not include the changelog, benchmark results, or platform details, so the release&\#x27;s concrete performance gains and compatibility changes are not independently established here. Discussion around the release centers on threading efficiency and codec performance rather than a new format or API.

hackernews · ksec · Dec 27, 06:48 · [Discussion](https://news.ycombinator.com/item?id=51071146)

**「Background」** dav1d is VideoLAN&\#x27;s open-source AV1 decoder, widely deployed as a decoding backend in media software. The 1.6.0 release, codenamed Concorde, is a threading-focused update: the project describes 137 commits from eight contributors, more than 100 by Henrik, and coverage links it to a reworked worker-thread scheduler that reduces wake-up overhead. That scheduler work is the basis for the reported roughly 40% faster 1080p decoding at 64 threads and about 20x fewer context switches.

**「AV2 compatibility」** Because dav1d 1.6.0 is an AV1 decoder, teams planning for AV2 should not expect this release to decode AV2 content; VideoLAN&\#x27;s AV2 work is in the separate dav2d project, which as of May 2026 was still described as an early CPU decoder with a C implementation, usable API, and platform ports on its roadmap.

**「Community Discussion」** Commenters focused on threading overhead: one compared the 1.5.5 behavior—where a thread taking a task woke another that usually found no work—to PostgreSQL&\#x27;s pre-19 LISTEN/NOTIFY context-switch waste, while another asked whether the work would be extended to AV2. Another commenter said they would like more streaming platforms to adopt AV1 and suggested moving to fully assembly implementations.

<details><summary>References</summary>
<ul>
<li>dav1d 1.6.0 Concorde | Jean-Baptiste Kempf</li>
<li>VideoLAN&#x27;s dav1d 1.6.0 speeds 64-thread AV1 decoding by 40% | MLQ.ai</li>
<li>dav1d 1.6.0 Delivers 40% Faster AV1 Decoding — Chip Dispatch</li>
<li>VideoLAN publishes dav2d, an early CPU decoder for AV2 video codec | VideoCardz.com</li>
<li>dav2d - VideoLAN</li>

</ul>
</details>

**Tags**: `#AV1`, `#dav1d`, `#video decoding`, `#performance optimization`, `#open source`

---

<a id="item-tech-news-6"></a>
### [Trump won&\#x27;t sign chip export-control bill, letting it become law Jan. 1, 2027](https://apnews.com/article/trump-china-chips-nvidia-controls-c71d4ef00d5decd2a4ab04734edd265d) ⭐️ 7.0/10

President Trump said he would not sign the reported 2026 Export Control Modernization Act, calling it unnecessary and harmful to U.S.-China relations, but he said he would not veto it, leaving it set to take effect automatically on Jan. 1, 2027. The bill would move U.S. chip export limits from administrative rules into federal law, naming performance thresholds such as total processing performance and DRAM bandwidth and barring exports of Nvidia Blackwell-class AI chips to China. It would also require licenses for remote cloud access to controlled U.S. AI chips, per-transaction foundry approvals, a 50% cap on China/Macau shipments relative to U.S. deliveries, and allied alignment on equipment and maintenance controls within 150 days. The reported package adds model-distillation enforcement and raises civil penalties to $1.2 million or four times the transaction value; the Telegram aggregation contains internal date inconsistencies, so the details should be treated with caution.

telegram · zaihuapd · Dec 28, 01:01

**「Background」** U.S. restrictions on advanced AI-chip exports to China have largely rested on Commerce Department regulations, which the executive branch can adjust without new legislation. The bill would instead write specific chip-performance thresholds and licensing conditions into federal law, so any future loosening would require Congress to act.

**「Impact」** For Nvidia and cloud providers, the practical effect is that both shipping Blackwell-class chips to China and renting remote access to controlled U.S. AI compute would require licenses, closing the &quot;rent instead of buy&quot; route and making compliance planning necessary before the Jan. 1, 2027 effective date.

**Tags**: `#export controls`, `#AI chips`, `#Nvidia`, `#semiconductor supply chain`, `#US-China tech policy`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China industrial profits rise 14.8% in first 11 months as electronics earnings double](https://www.peopleapp.com/column/30053859878-500007847075) ⭐️ 7.0/10

China&\#x27;s industrial enterprise profits rose 14.8% year on year in the first 11 months of 2026 to 7.45 trillion yuan \(about $1.12 trillion\), with electronics equipment manufacturers&\#x27; profits more than doubling, the National Bureau of Statistics said. The bureau attributed the gain to continued demand for AI-related equipment; November industrial profits were up 4.9% from a year earlier.

telegram · zaihuapd · Dec 27, 04:27

**「Background」** The figures come from the National Bureau of Statistics’ monthly survey of large industrial firms; November profit growth was 4.9%, down from 20.1% in October, and electronics contributed 10.0 percentage points to the 11-month increase.

<details><summary>References</summary>
<ul>
<li><a href="https://finance.eastmoney.com/a/202612273965169126.html">1— 11 月 份全 国 规上 工 业 企 业 利 润 增 长 14 . 8 ％ _ 东方财富网</a></li>
<li><a href="https://www.dw.com/zh/%E4%B8%AD%E5%9B%BD11%E6%9C%88%E5%B7%A5%E4%B8%9A%E5%88%A9%E6%B6%A6%E5%A2%9E%E9%80%9F%E9%AA%A4%E9%99%8D%E7%94%B5%E5%AD%90%E4%B8%9A%E5%88%A9%E6%B6%A6%E7%BF%BB%E5%80%8D%E6%B1%BD%E8%BD%A6%E4%B8%9A%E4%B8%8B%E6%BB%91285/a-80300566">中 国 工 业 利 润 增 速骤降 电 子 热汽车冷</a></li>

</ul>
</details>

**Tags**: `#China industrial profits`, `#macroeconomic data`, `#electronics manufacturing`, `#AI hardware demand`, `#National Bureau of Statistics`

---
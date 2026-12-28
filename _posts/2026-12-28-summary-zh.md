---
layout: default
title: "Horizon Summary: 2026-12-28 (ZH)"
date: 2026-12-28
lang: zh
---

> 从 29 条内容中筛选出 7 条重要资讯。

---

**科技新闻**
1. [Asahi Linux 7.4 进展报告：触控板与音频逆向工程](#item-tech-news-1) ⭐️ 8.0/10
2. [SK 海力士提前量产 HBM4E，八层 32 GB 先行](#item-tech-news-2) ⭐️ 8.0/10
3. [OpenAI 称 AI 证明更强 BSD 猜想，尚待验证](#item-tech-news-3) ⭐️ 8.0/10
4. [JSON Huang：GPU JSON 解析算法与 simdjson 对比](#item-tech-news-4) ⭐️ 7.0/10
5. [Dav1d 1.6.0“Concorde”发布，聚焦线程与解码性能](#item-tech-news-5) ⭐️ 7.0/10
6. [特朗普拒签芯片管制法案 仍将生效](#item-tech-news-6) ⭐️ 7.0/10

**财经新闻**
1. [中国前 11 月工业企业利润同比增长 14.8%](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Asahi Linux 7.4 进展报告：触控板与音频逆向工程](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 8.0/10

Asahi Linux 发布了 7.4 进展报告，记录了在 Apple Silicon 上运行 Linux 的逆向工程与硬件支持进展。报告包含对 Apple 触控板工作原理的详细拆解，并涉及音频采样率相关细节。这是开发进展说明，而非正式版本发布，具体硬件支持状态需以报告内容为准。

hackernews · hjun1052 · 12月27日 10:13 · [社区讨论](https://news.ycombinator.com/item?id=51072336)

**「背景」** Asahi Linux 要在 Apple Silicon Mac 上提供可用的 Linux，需要为苹果未公开的触控板、音频和虚拟化硬件自行开发驱动。此前内核已针对 M1/M2 的音频行为加入规避方案，这类支持通常先以 workaround 落地，再在后续进展报告中补齐细节。

**「影响」** 对计划在 Apple Silicon 上安装 Asahi Linux 的读者，报告中的触控板与音频细节可用于评估相关硬件是否已具备可用支持；但进展报告不等于稳定版功能清单，安装前仍需核对具体机型的支持状态。

**「社区讨论」** 有评论者称赞报告对 Apple 触控板 Taptic Engine 的拆解比以往见到的更深入，并对音频采样率部分的逆向工程细节表示印象深刻；也有用户表示会等到 Touch ID 获得支持后再安装。另有评论者询问各 Linux-on-ARM-Mac 项目的现状对比，并对 Asahi 在较新硬件上的支持范围和许可争议提出疑问。

<details><summary>参考链接</summary>
<ul>
<li>Progress Report: Linux 7.4 - Asahi Linux</li>
<li>Asahi Linux boots on Apple M5 Macs, adds KVM virtualization for M3 and Taptic Engine driver</li>

</ul>
</details>

**标签**: `#Asahi Linux`, `#Apple Silicon`, `#Linux kernel`, `#reverse engineering`, `#hardware support`

---

<a id="item-tech-news-2"></a>
### [SK 海力士提前量产 HBM4E，八层 32 GB 先行](https://www.bloomberg.com/news/articles/2026-12-27/sk-hynix-starts-mass-output-of-hbm4e-early-amid-samsung-rivalry) ⭐️ 8.0/10

SK 海力士 12 月 27 日宣布完成 HBM4E 开发，并比原计划提前启动量产，先行投产八层 32 GB 版本，由 8 颗 32 Gb DRAM 裸片垂直堆叠。公司称该产品采用第六代 10 纳米级 DRAM、12 纳米基底芯片和 Advanced MR-MUF 封装，每引脚速度超过 16 Gbps，能效较 HBM4 提升逾 20%。该公司 6 月已开始送样 12 层 48 GB 版本；彭博社称，此次提前量产正值其与三星电子竞争加剧。

telegram · zaihuapd · 12月27日 06:06

**「背景」** 高带宽内存（HBM）通过将多颗 DRAM 裸片垂直堆叠，并搭配基底芯片和先进封装，为 AI 加速器提供远高于常规 DRAM 的带宽。HBM4E 是 HBM4 之后的下一代产品；SK 海力士此前在 6 月已开始送样 12 层 48 GB 版本，本次则先量产 8 层 32 GB 版本。

**「对加速器设计的影响」** 对 AI 加速器厂商而言，HBM4E 的 16 Gbps 引脚速度和较 HBM4 高逾 20% 的能效，可用于在相同带宽下压低功耗，或在相同功耗预算内提高带宽；但首批量产仅覆盖八层 32 GB，若设计需要 48 GB 单堆容量，则要等待 6 月已开始送样的 12 层版本完成验证和导入。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.skhynix.com/en/mass-production-hbm4e/">SK hynix Completes Development and Begins Mass Production of...</a></li>

</ul>
</details>

**标签**: `#HBM4E`, `#SK 海力士`, `#AI 内存`, `#半导体制造`, `#DRAM`

---

<a id="item-tech-news-3"></a>
### [OpenAI 称 AI 证明更强 BSD 猜想，尚待验证](https://the-decoder.com/openai-says-its-ai-has-now-solved-the-stronger-version-of-a-millennium-prize-problem/) ⭐️ 8.0/10

OpenAI 声称其内部 AI 已证明伯奇和斯温纳顿-戴尔（BSD）猜想的更强形式，而 BSD 是七大千禧年大奖难题之一。相关证明已发布在 GitHub 上，距 12 月 19 日公布较弱形式证明仅 6 天。目前这些证明仍需独立审查和验证；该模型在过程中提出两个新数学理论，其中一个单独横跨 4 篇配套长文。伦敦数学教授 Abhishek Saha 称，这显示出类似递归自我改进的迹象。

telegram · zaihuapd · 12月27日 13:53

**「背景」** BSD 猜想（伯奇和斯温纳顿-戴尔猜想）是七大千禧年大奖难题之一，核心是刻画椭圆曲线的有理点群秩与相应 L 函数在 s=1 附近行为之间的关系。此次声称的更强形式，出现在 OpenAI 于 12 月 19 日声称证明较弱形式仅 6 天之后；相关证明仍需独立审查和验证。

**「验证负担与使用风险」** 由于两份证明都还没有经过独立审查，数学研究者在评审完成之前，不应把 BSD 更强形式当作已经确立的结论来引用或在此基础上继续推导。据 DataCamp 报道，OpenAI 在 GitHub 上发布了四篇手稿，总计约 2,570 页，其中主论文为 896 页；这一规模意味着，同行验证本身就是一项需要投入大量人力的工作。根据 CryptoBriefing 的说明，更强形式除了包含曲线秩的等式之外，还给出首项系数的精确公式，因此如果验证通过，它也会覆盖此前 12 月 19 日所声称的较弱形式。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cryptobriefing.com/openai-ai-birch-swinnerton-dyer-stronger-proof/">OpenAI says its AI proved the stronger Birch and Swinnerton-Dyer...</a></li>
<li><a href="https://www.datacamp.com/blog/openai-claims-proof-birch-and-swinnerton-dyer">Birch and Swinnerton-Dyer: OpenAI &#x27;s AI Proof Explained | DataCamp</a></li>

</ul>
</details>

**标签**: `#AI for mathematics`, `#BSD conjecture`, `#OpenAI`, `#proof verification`, `#research claims`

---

<a id="item-tech-news-4"></a>
### [JSON Huang：GPU JSON 解析算法与 simdjson 对比](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 7.0/10

Hacker News 上的一篇帖子介绍名为 JSON Huang 的 GPU JSON 解析算法，作者表示写作目的是分享底层算法并展示其 \`pleasant\` 库，目前正以 simdjson 为对照优化吞吐量和能效。作者称用 \`graph.profile\(\)\` 观察 GPU 时间以指导优化，但讨论中尚未给出可验证的对比数据。评论者指出，小文档上 GPU 开销可能抵消收益，且缺少计入数据传输的基准，因此相对 simdjson 的优势仍是待验证目标。

hackernews · matthewmatthew · 12月27日 16:51 · [社区讨论](https://news.ycombinator.com/item?id=51075712)

**「背景」** JSON 解析传统上被视为分支密集、难以并行的工作负载，因此主要跑在 CPU 上，这也让“用 GPU 解析 JSON”显得反直觉。cuJSON 是较早把这一工作负载搬到 GPU 的开源实现，其论文发表于 ASPLOS 2026，并提供可在 Python 中直接调用的解析接口。

**「适用边界与选型影响」** 对考虑采用该方案的开发者来说，目前公开材料缺少计入主机与 GPU 之间数据传输的端到端基准，因此还无法判断它在真实流水线中是否划算；讨论中给出的适用边界是：只有当文档较大或可批量处理，并且解析结果留在 GPU 上继续使用时，才可能获益，而小文档的启动与传输开销会抵消收益。StringZilla 已提供覆盖 NVIDIA、AMD、Apple GPU 的字符串处理后端，可作为同类替代方案一并评估。

**「社区讨论」** 评论中，ashvardanian 称 StringZilla v6 候选版已提供覆盖 NVIDIA、AMD 和 Apple GPU 的 SIMD/GPU 后端，并用于其 UStore 数据库；yangrq 则质疑该工作是否重复了已有 ASPLOS 论文和代码的 cuJSON。resarytrew 认为小文档上 GPU 开销会吃掉收益，在缺少计入数据传输的测量前，这只能算并行扫描的演示。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/AutomataLab/cuJSON">AutomataLab / cuJSON : cuJSON : A Highly Parallel JSON Parser for...</a></li>
<li><a href="https://pypi.org/project/cujson/">GPU JSON and JSON Lines parsing with cuJSON ( ASPLOS &#x27;26)</a></li>
<li><a href="https://www.linkedin.com/posts/ashkanvedadi_asplos2026-gpu-systemsresearch-activity-7441876232218136576-DzKZ">Presenting cuJSON at ASPLOS 2026 GPU Conference | LinkedIn</a></li>
<li>GitHub - jjsaunier/StringZilla: SIMD, SWAR &amp; GPU kernels for strings: search, hashing, sorting, edit distances, UTF-8 segmentation &amp; ciphers for C, C++, CUDA, Python, Rust, Go, Swift, JS, C# &amp; Java 🦖 · GitHub</li>
<li>ashvardanian/StringZilla | DeepWiki</li>

</ul>
</details>

**标签**: `#GPU computing`, `#JSON parsing`, `#simdjson`, `#performance benchmarking`, `#parallel algorithms`

---

<a id="item-tech-news-5"></a>
### [Dav1d 1.6.0“Concorde”发布，聚焦线程与解码性能](https://jbkempf.com/blog/2026/dav1d-1.6.0/) ⭐️ 7.0/10

Dav1d 1.6.0（代号 Concorde）已发布，这是开源 AV1 解码器的新版本，重点涉及线程效率与解码性能。它面向依赖 AV1 解码的播放器、转码工具和系统开发者。现有材料没有给出具体性能数字、平台兼容性变化或 API 变更，实际收益仍需以发布说明和独立基准测试为准。

hackernews · ksec · 12月27日 06:48 · [社区讨论](https://news.ycombinator.com/item?id=51071146)

**「背景」** dav1d 是 VideoLAN 维护、被广泛部署的开源 AV1 解码器。此次 1.6.0（代号 Concorde）主要改动集中在 C 代码与线程调度：共 137 个提交、来自 8 位贡献者，其中 100 多个来自 Henrik；外部报道指出，其 64 线程 1080p 解码速度提升约 40% 至约 2,120 fps，上下文切换减少约 20 倍。

**「对多线程解码与 AV2 路线的影响」** 对通过 FFmpeg 或播放器调用 dav1d 的用户来说，1.6.0 的线程改动针对的是多线程解码中的无效唤醒：评论者引述博客对 1.5.5 行为的描述——线程取走任务后会唤醒另一个线程，后者加锁查看队列、多数时候无事可做再睡回去——并将其与 PostgreSQL 19 之前 LISTEN/NOTIFY 的同类开销类比，因此升级后值得在自身负载上重新测量多线程解码吞吐，而不是假定收益固定。范围上的另一项限制是：dav1d 仍定位为 AV1 解码器，AV2 解码由 VideoLAN 单独的 dav2d 项目承担，其公开路线图包括完整的 C 解码器实现、可用 API 与主要平台移植，所以指望 dav1d 本身直接支持 AV2 目前没有依据。

**「社区讨论」** 评论中，JoelJacobson 把 1.5.5 的线程唤醒开销类比为 PostgreSQL 19 之前 LISTEN/NOTIFY 的无效上下文切换，认为两者的问题和解法相似；也有用户询问该项目是否计划扩展到 AV2。上述内容属于社区观点，并非发布方确认。

<details><summary>参考链接</summary>
<ul>
<li>dav1d 1.6.0 Concorde | Jean-Baptiste Kempf</li>
<li>VideoLAN&#x27;s dav1d 1.6.0 speeds 64-thread AV1 decoding by 40% | MLQ.ai</li>
<li>dav1d 1.6.0 Delivers 40% Faster AV1 Decoding — Chip Dispatch</li>
<li>VideoLAN publishes dav2d, an early CPU decoder for AV2 video codec | VideoCardz.com</li>
<li>dav2d - VideoLAN</li>

</ul>
</details>

**标签**: `#AV1`, `#dav1d`, `#video decoding`, `#performance optimization`, `#open source`

---

<a id="item-tech-news-6"></a>
### [特朗普拒签芯片管制法案 仍将生效](https://apnews.com/article/trump-china-chips-nvidia-controls-c71d4ef00d5decd2a4ab04734edd265d) ⭐️ 7.0/10

据美联社报道，美国总统特朗普拒绝签署《2026 年出口管制现代化法案》，但不行使否决权，法案将于 2027 年 1 月 1 日自动生效。法案把此前多由商务部行政规则实施的芯片管制写入联邦法律，明确禁止英伟达 Blackwell 级等顶级 AI 芯片对华出口，并要求受控芯片具备位置验证机制。它还要求商务部在 60 天内就境外云算力访问美制受控 AI 芯片出台许可证规则，取消代工通用许可、改为逐笔申请，并将同型号受控芯片对华及澳门累计出货量限制在美国交付量的 50% 以内。法案同时把 ASML、东京威力科创等盟友设备及已售设备的维护服务纳入许可，首次针对 AI 模型蒸馏，并将单次民事罚款上限从 30 万美元提高到 120 万美元或交易额的 4 倍。

telegram · zaihuapd · 12月28日 01:01

**「背景」** 此前美国对华先进芯片出口限制主要依赖商务部的行政规则，总统和行政部门拥有较大裁量空间，限制范围也集中在单类硬件出口。该法案把具体芯片性能门槛写入联邦法律，并将监管延伸至远程算力访问、代工产能分配以及盟友设备与维护服务，使放松管制需经国会修法。

**「影响」** 对在华运营存储芯片工厂的三星电子和 SK 海力士而言，法案虽给予新规豁免，但仍需每年申请特定设备许可，设备维护和扩产安排将继续受年度许可周期约束。

**标签**: `#export controls`, `#AI chips`, `#Nvidia`, `#semiconductor supply chain`, `#US-China tech policy`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [中国前 11 月工业企业利润同比增长 14.8%](https://www.peopleapp.com/column/30053859878-500007847075) ⭐️ 7.0/10

国家统计局 12 月 27 日公布，2026 年前 11 个月中国工业企业利润同比增长 14.8%，总额 7.45 万亿元人民币；电子设备制造商利润同比激增 103.1%，统计局称人工智能相关设备的持续需求带动了增长。

telegram · zaihuapd · 12月27日 04:27

**「背景」** 统计局数据还显示，电子行业利润同比增长约 1 倍，拉动全部规模以上工业企业利润增长 10.0 个百分点，是整体利润保持较快增长的主要支撑；而 11 月当月工业利润增速为 4.9%，低于 10 月的 20.1%，显示不同行业复苏并不均衡。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://finance.eastmoney.com/a/202612273965169126.html">1— 11 月 份全 国 规上 工 业 企 业 利 润 增 长 14 . 8 ％ _ 东方财富网</a></li>
<li><a href="https://www.dw.com/zh/%E4%B8%AD%E5%9B%BD11%E6%9C%88%E5%B7%A5%E4%B8%9A%E5%88%A9%E6%B6%A6%E5%A2%9E%E9%80%9F%E9%AA%A4%E9%99%8D%E7%94%B5%E5%AD%90%E4%B8%9A%E5%88%A9%E6%B6%A6%E7%BF%BB%E5%80%8D%E6%B1%BD%E8%BD%A6%E4%B8%9A%E4%B8%8B%E6%BB%91285/a-80300566">中 国 工 业 利 润 增 速骤降 电 子 热汽车冷</a></li>

</ul>
</details>

**标签**: `#China industrial profits`, `#macroeconomic data`, `#electronics manufacturing`, `#AI hardware demand`, `#National Bureau of Statistics`

---
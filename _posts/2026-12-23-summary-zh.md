---
layout: default
title: "Horizon Summary: 2026-12-23 (ZH)"
date: 2026-12-23
lang: zh
---

> 从 41 条内容中筛选出 13 条重要资讯。

---

**科技新闻**
1. [星舰第 16 次试飞实现整箭回收](#item-tech-news-1) ⭐️ 9.0/10
2. [SGLang 发布 v1.0.1：集成 2256 个 PR 并支持多类新模型](#item-tech-news-2) ⭐️ 8.0/10
3. [Samba 修复 CVSS 9.8 匿名内存泄露漏洞](#item-tech-news-3) ⭐️ 8.0/10
4. [OpenWrt 25.12.7 修复 uhttpd 存在 13 年的未登录 root 执行漏洞](#item-tech-news-4) ⭐️ 8.0/10
5. [Anthropic 发布 crypto-notes 密码学笔记仓库](#item-tech-news-5) ⭐️ 7.0/10
6. [Aurora Silicon 推出 M1–M6 Linux 支持 beta](#item-tech-news-6) ⭐️ 7.0/10
7. [Git 2.98 发布：提升大仓库性能，为 3.0 铺路](#item-tech-news-7) ⭐️ 7.0/10
8. [MiniMax 联手四家国产 EDA，M4 完成百万门级设计](#item-tech-news-8) ⭐️ 7.0/10
9. [堪萨斯州因失业保险系统遭 AI 攻击宣布紧急状态](#item-tech-news-9) ⭐️ 7.0/10
10. [SemiAnalysis：内蒙古数据中心承诺 34GW，已交付约 4GW](#item-tech-news-10) ⭐️ 7.0/10

**财经新闻**
1. [瑞士再保险研究院：2026 年全球自然灾害保险损失降至 900 亿美元](#item-finance-news-1) ⭐️ 7.0/10
2. [美国国会通过《死亡押注法案》，禁止预测市场押注死亡与战争](#item-finance-news-2) ⭐️ 7.0/10
3. [标普将英伟达长期发行人信用评级下调至 AA-](#item-finance-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [星舰第 16 次试飞实现整箭回收](https://www.space.com/news/live/spacex-starship-flight-16-live-updates-december-22-2026-starship-launch-double-landing-attempt) ⭐️ 9.0/10

据源内容，SpaceX 星舰第 16 次试飞于 12 月 21 日从得克萨斯州 Starbase 2 号发射台升空，超级重型助推器在 33 台猛禽发动机推动下完成热分离和返航，并被 2 号塔机械臂捕获，成为首枚完成发射与返回的 V3 助推器。12 月 22 日，星舰上面级在轨部署 24 颗 Starlink V3 卫星、飞行约 22 小时后点火再入，同样被发射塔机械臂捕获，源内容称这实现了轨道发射系统的首次完整回收。

hackernews · iamronaldo · 12月22日 19:46 · [社区讨论](https://news.ycombinator.com/item?id=51012156)

**「背景」** 星舰的回收路线是用发射塔机械臂直接夹住返回的助推器和飞船，而不是让它们靠着陆腿降落；此前的试飞已逐项验证过热分离、助推器返场和塔臂捕获等环节。第 16 次试飞所用的 V3 助推器是该版本中首枚完成发射并返回的助推器，且上面级在轨飞行约 22 小时后也被发射塔捕获，因此同一任务中首次实现了两级回收。

**「对发射客户的影响」** 对卫星运营商和发射客户而言，整箭回收是降低每公斤入轨成本、提升发射频次的前提；但本次只验证了助推器与星舰的捕获回收，尚未证明快速复用、翻修周期或实际报价下降，成本收益仍取决于后续复用数据。

**「社区讨论」** 评论者把这次双回收与莱特兄弟首飞相提并论，并围绕成本展开讨论：有人按约 100 万美元的甲烷/液氧和约 6 万公斤入轨载荷估算，仅燃料成本约为 17 美元/公斤，但能否接近航空级复用仍取决于其余发射成本。也有评论提到，33 台发动机的助推器方案曾因苏联 N1 的失败历史而受到质疑。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/List_of_Starship_launches">List of Starship launches - Wikipedia</a></li>

</ul>
</details>

**标签**: `#SpaceX Starship`, `#reusable launch`, `#aerospace engineering`, `#spaceflight economics`, `#Hacker News discussion`

---

<a id="item-tech-news-2"></a>
### [SGLang 发布 v1.0.1：集成 2256 个 PR 并支持多类新模型](https://github.com/sgl-project/sglang/releases/tag/v1.0.1) ⭐️ 8.0/10

SGLang 发布 v1.0.1，该版本汇总了来自 485 位贡献者的 2256 个 PR，新增 Qwen4-35B-A3B、Mistral-Large-4、Nemotron 3.5 系列以及多种扩散和 VLA 模型的推理支持。版本要求 PyTorch 2.15 与 CUDA 13.4，安装时需加入 PyTorch cu134 的额外索引源。发布说明还列出多项性能与功能更新，例如无需重训练的 \`--training-free-loop\`、NVFP4 在线量化，以及面向 GB300、B200、MI355X 等硬件的优化。

github · Fridge003 · 12月22日 05:08

**「背景」** SGLang 是开源的模型推理与服务框架，覆盖 LLM/VLM、扩散模型和 VLA 等负载，并集成推测解码、量化等部署能力。

**「升级影响」** 升级到 v1.0.1 的用户需要按新约束准备环境：PyTorch 2.15/CUDA 13.4，并在安装命令中保留 \`--extra-index-url https://download.pytorch.org/whl/cu134\`；Docker Hub 布局也已调整，AMD 镜像迁至 \`lmsysorg/sglang-rocm\`，nightly 构建与正式版本分仓，原有拉取脚本需要相应修改。

**标签**: `#SGLang`, `#LLM inference`, `#open source`, `#model support`, `#release`

---

<a id="item-tech-news-3"></a>
### [Samba 修复 CVSS 9.8 匿名内存泄露漏洞](https://www.samba.org/samba/security/CVE-2026-125632.html) ⭐️ 8.0/10

Samba 已发布 4.25.4、4.24.11 和 4.23.15，修复影响 3.4.0 以来所有版本的 CVE-2026-125632。该漏洞 CVSS 评分为 9.8，未认证攻击者每次请求最多可读取 8 KiB 服务器内存，从而可能窃取密码哈希并接管域控制器。公告指出，更新后已泄露的密码仍然有效，怀疑遭攻击的管理员应更换相关密码；设置“restrict anonymous = 2”只能阻止匿名攻击。

telegram · zaihuapd · 12月22日 06:31

**「背景」** Samba 是 SMB/CIFS 网络文件共享协议的开源实现，也可充当 Active Directory 域控制器。此类服务进程的内存中可能保存认证凭据和密码哈希，因此无需认证即可读取服务器内存的缺陷会直接威胁凭据安全。

**「影响」** 对仍运行受影响版本的管理员，升级后仍需更换可能已泄露的密码，因为旧密码不会因更新而失效；同时，“restrict anonymous = 2”只能阻止匿名攻击，不能替代安装修复版本。

**标签**: `#Samba`, `#CVE-2026-125632`, `#security vulnerability`, `#credential theft`, `#open source`

---

<a id="item-tech-news-4"></a>
### [OpenWrt 25.12.7 修复 uhttpd 存在 13 年的未登录 root 执行漏洞](https://thehackernews.com/2026/12/openwrt-patches-13-year-old-router-web.html) ⭐️ 8.0/10

OpenWrt 发布 25.12.7，修复 uhttpd 中 CVSS 评分为 9.8 的漏洞：能访问路由器网页界面的人无需登录，即可借 uhttpd 以 root 身份执行命令。项目称相关代码可追溯到 2013 年，所有带 uhttpd-mod-ubus 的版本均受影响。默认防火墙不允许从互联网访问该服务，攻击者仍需处于能访问网页界面的网络；目前仅在一个构建上演示了 root 执行。24.10 已停止支持，没有专门修复。

telegram · zaihuapd · 12月22日 11:40

**「背景」** uhttpd 是 OpenWrt 路由器网页界面的 Web 服务组件，此次漏洞影响所有带 uhttpd-mod-ubus 的构建。OpenWrt 项目称，相关缺陷代码可追溯到 2013 年，因此这次修复覆盖了沿用该代码十余年的版本；已停止支持的 24.10 没有专门修复。

**「受影响用户需采取的行动」** 仍在使用 24.10 的用户受影响最直接：该分支已停止支持且没有专门修复，只能升级到 25.12.7 及之后的版本才能获得补丁；判断设备是否受影响可看是否安装了 uhttpd-mod-ubus。由于默认防火墙不允许从互联网访问该服务，攻击者须先进入能访问网页界面的网络，因此把 Web 管理界面限制在可信内网、避免暴露到公网，仍是补丁之外的现实缓解手段。

**标签**: `#OpenWrt`, `#uhttpd`, `#security vulnerability`, `#router firmware`, `#remote code execution`

---

<a id="item-tech-news-5"></a>
### [Anthropic 发布 crypto-notes 密码学笔记仓库](https://github.com/anthropics/crypto-notes) ⭐️ 7.0/10

Anthropic 在 GitHub 上发布了 crypto-notes 仓库，内容围绕密码学函数的可验证下界。Hacker News 讨论中引用的笔记原文写道：存在某个 c &gt; 0，使得对所有足够大的 n，都存在一种公钥加密方案，使用它需要 n 个门，而破解它需要超过 n\(log n\)^c 个门；同一段引用随即承认，这个例子对密码学而言太弱。仓库自带的索引 markdown 较为简陋，社区成员另行搭建了带全文检索的镜像站，并称已为 221 条笔记中的 187 条生成摘要。由于没有可用的仓库正文，笔记的完整范围与结论尚无法独立核实。

hackernews · madars · 12月22日 19:56 · [社区讨论](https://news.ycombinator.com/item?id=51012335)

**「背景」** Anthropic 的 crypto-notes 是其在 GitHub 上公开的密码学研究笔记集合，仓库自述为“rough notes and working ideas”，并非经过同行评审的论文或正式产品发布。讨论中提到的“可验证下界”，指的是尝试以可验证的方式证明破解某类密码函数至少需要多少计算资源；现有公钥密码方案通常依赖整数分解、格问题等未被证明的困难性假设。

**「实际影响」** 对使用现有加密体系的开发者和组织而言，该仓库自述为“粗略笔记和工作设想”，并非经过验证的破解结果；WIRED 的报道也指出，相关研究影响的是未来可能用于后量子密码学的系统，而不是当前广泛使用的加密。因此，仅凭这批笔记不应触发密钥轮换或迁移，更合理的做法是等待可复现的验证与同行评审。

**「社区讨论」** 评论者 retrac 在开头标注“可能是民科（crackpottery）警告”，认为该思路接近自己研究的 BURL（二进制非结构化随机线性编码），在数学上即带噪声学习奇偶问题（LPN），并指出现有实用公钥体系都建立在整数分解、格距离等“某问题很难”的假设之上。madars 表示仓库自带索引过于简略，于是用 Gemini 生成了可搜索的全文索引；htrp 则追问 Claude 是否会拒绝概述该仓库内容。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/anthropics/crypto-notes">GitHub - anthropics/ crypto - notes · GitHub</a></li>
<li><a href="https://github.com/anthropics/crypto-notes">GitHub - anthropics/ crypto - notes · GitHub</a></li>
<li><a href="https://www.wired.com/story/anthropic-lattice-post-quantum-encryption-research/">Relax, Anthropic Probably Didn’t Break Encryption. | WIRED</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#AI-assisted research`, `#Anthropic`, `#public-key encryption`, `#GitHub`

---

<a id="item-tech-news-6"></a>
### [Aurora Silicon 推出 M1–M6 Linux 支持 beta](https://aurorasilicon.org/) ⭐️ 7.0/10

Aurora Silicon 宣布其 Linux 支持进入 beta，覆盖 Apple Silicon M1 至 M6。该公告把此前 alpha 阶段的硬件适配推进到公开 beta，但仍是测试版本，并非稳定发行版。社区用户报告已在 M1 Air、M4 Air、M5 Max MacBook Pro 和 M6 Mac Mini 上实际运行，称基本可日常使用；同时提到 M3 机型的游戏表现仍待优化。

hackernews · jgoyvaerts · 12月22日 13:38 · [社区讨论](https://news.ycombinator.com/item?id=51006486)

**「背景」** 此前，Apple Silicon Mac 上的原生 Linux 支持主要由 Asahi Linux 项目通过逆向工程推进；据 MacRumors 报道，Aurora Silicon 的这次公测正是构建在 Asahi Linux 之上，可将 Linux 与 macOS 并列安装，无需依赖虚拟机。Aurora Silicon 官网称，其提供面向多个 Linux 发行版的安装器，并改写内核与驱动，以启用 Mac 的显示屏、扬声器和 Wi-Fi。

**「影响」** 对希望在 Mac 硬件上双启动 Linux 的用户，beta 提供了可试用的路径；但它是测试版，且不同 M 系列机型体验不一致，关键工作负载仍应等待稳定版或更完整的兼容性说明。

**「社区讨论」** 有用户称在 M1、M4、M5 和 M6 设备上已可日常使用，但也有人指出 M6 Mac Mini 上显示和 GPU 仍需补丁、M3 机型游戏性能不佳。另有用户因发行版基于 Omarchy 而表示暂不采用，并有人批评 Asahi Linux 拒绝 LLM 代码的政策。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aurorasilicon.org/">Aurora Silicon | Linux and Windows on Apple Silicon</a></li>
<li><a href="https://www.macrumors.com/2026/12/22/linux-beta-supports-macbook-neo-and-m6/">New Linux Beta Supports MacBook Neo and M 6 Macs - MacRumors</a></li>

</ul>
</details>

**标签**: `#Linux`, `#Apple Silicon`, `#hardware support`, `#open source`, `#Aurora Silicon`

---

<a id="item-tech-news-7"></a>
### [Git 2.98 发布：提升大仓库性能，为 3.0 铺路](https://blog.github.com/open-source/git/highlights-from-git-2-98/) ⭐️ 7.0/10

Git 2.98 已发布，包含 707 个非合并提交，新增 \`git history squash\` 子命令，并提升向大型仓库推送及通过 alternates 共享对象时的性能。版本号从 2.56.1 跳至 2.98，官方称意在提示 Git 3.0 临近。按现有计划，2.99 之后将推出 3.0，新仓库默认改用 SHA-256 和 reftable，从源码构建需 Rust，但具体时间未定。

telegram · zaihuapd · 12月22日 05:53

**「背景」** Git 2.x 系列按小版本持续发布，而 3.0 被规划为一次带有默认值变化的大版本：新仓库将默认使用 SHA-256 对象哈希和 reftable 引用存储，从源码构建还需要 Rust。按现有计划，2.99 之后才会推出 3.0，因此 2.98 的编号是在为紧邻 3.0 的版本序列做铺垫。

**「影响与注意事项」** 大型仓库维护者升级后可获得推送和 alternates 场景的性能改进；计划跟进 Git 3.0 的团队则需评估 SHA-256、reftable 默认值及 Rust 构建要求，因为这些尚未随 2.98 落地且没有时间表。

**标签**: `#Git`, `#version control`, `#open source`, `#performance`, `#release`

---

<a id="item-tech-news-8"></a>
### [MiniMax 联手四家国产 EDA，M4 完成百万门级设计](https://mp.weixin.qq.com/s/L3OVsCe4ocYAH7yqVM5isg) ⭐️ 7.0/10

MiniMax 于 12 月 22 日宣布与华大九天、概伦电子、鸿芯微纳和芯和半导体四家国产 EDA 企业达成战略合作，分别涉及芯片设计智能体、模拟芯片设计、数字芯片设计和封装方案。MiniMax 同时称，其 M4 模型调用七款国产 EDA 工具，完成了百万门级加速器从 RTL 到 55 nm 版图的设计，并通过 FPGA 验证。该设计尚未流片签核，上述结果来自公司公告，尚无独立验证。

telegram · zaihuapd · 12月22日 10:15

**「背景」** 芯片设计依赖 EDA 工具完成从 RTL 到版图、验证等环节；“AI for EDA”指的是让大模型调用这些工具，并依据运行日志与仿真结果迭代设计。此前 MiniMax 已在华大九天支持下把 10 余款国产 EDA 工具接入模型训练环境，使模型能从实际运行日志、仿真结果和验证报告中学习，这为此次 M4 调用七款工具跑通百万门级流程提供了基础。国产 EDA 厂商整体规模仍小于国际巨头，但华大九天、芯和、鸿芯微纳等已被视为具备持续成长潜力的本土力量。

**「落地限制」** 对使用华大九天、概伦电子、鸿芯微纳和芯和半导体工具的芯片团队而言，短期可期待的是设计智能体嵌入现有流程，而不是替代流片签核；MiniMax 称已将电路工程纳入 M4 的强化学习训练，但此次演示仅到 FPGA 验证，采用类似流程仍需保留常规的流片前验证与签核环节。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ithome.com/1/045/673.htm">MiniMax 与四家国产 EDA ...</a></li>
<li><a href="https://www.geekpark.net/news/328483">巨头夹击之下 国产 EDA 本土化之路驶向何方？ | 极客公园</a></li>
<li><a href="https://www.globaltimes.cn/page/202612/1376711.shtml">China’s MiniMax signs cooperation deals with EDA ... - Global Times</a></li>
<li><a href="https://www.digitimes.com/news/a20261222PD237/design-minimax-eda-accelerator-55nm.html">MiniMax partners with four China-based EDA firms after M 4 completes...</a></li>

</ul>
</details>

**标签**: `#AI for EDA`, `#chip design`, `#MiniMax`, `#LLM agents`, `#semiconductor`

---

<a id="item-tech-news-9"></a>
### [堪萨斯州因失业保险系统遭 AI 攻击宣布紧急状态](https://content.govdelivery.com/attachments/KSOG/2026/12/21/file_attachments/3905562/EO%2026-08%20KDOL%20Cyberattack%20Response%20Executed.pdf) ⭐️ 7.0/10

美国堪萨斯州州长劳拉·凯利 12 月 21 日宣布该州进入灾难紧急状态并签署行政令，以应对迫使失业保险系统下线的 AI 相关网络攻击；行政令临时放宽失业金补报期限。州劳工部称，2018 年 7 月 1 日至 2026 年 12 月 9 日期间申领者的社会安全号码、银行账户等信息可能外泄。攻击已得到控制，但系统全面恢复时间尚未确定，行政令还称 30 多个州的失业保险系统受到此类攻击影响；现有信息为简要汇总，未提供攻击技术细节或独立验证。

telegram · zaihuapd · 12月22日 12:01

**「背景」** 美国失业保险由各州劳工部门分别运营，堪萨斯州劳工部负责本州失业金的申领受理与发放，因此系统一旦下线，申领和补报流程会立即中断；该系统同时保存社会安全号码、银行账户等敏感信息，属于高价值攻击目标。灾难紧急状态声明是州长在突发公共事件下启动的行政机制，可临时调整既有行政规则，本次行政令正是据此放宽失业金补报期限。

**「影响」** 对受影响申领者而言，社会安全号码和银行账户信息可能已暴露，需关注身份盗用和账户欺诈风险；系统下线期间，即使补报期限被放宽，失业金申领和查询仍可能无法正常进行。

**标签**: `#cybersecurity`, `#AI-enabled attack`, `#government systems`, `#data breach`, `#unemployment insurance`

---

<a id="item-tech-news-10"></a>
### [SemiAnalysis：内蒙古数据中心承诺 34GW，已交付约 4GW](https://newsletter.semianalysis.com/p/chinas-west-texas-inside-inner-mongolias) ⭐️ 7.0/10

SemiAnalysis 报告估算，截至 11 月，内蒙古数据中心承诺容量约 34GW，其中乌兰察布约 25GW；全区已交付和在建容量各约 4GW。报告预计，2026 年至 2028 年在运容量将增至三倍。报告同时指出，电力输送是扩张的主要瓶颈：当地发电充足，但难以送达园区，预计 2027 年供电偏紧。

telegram · zaihuapd · 12月22日 13:43

**「背景」** SemiAnalysis 的统计以自下而上的项目模型为基础，其给出的内蒙古承诺容量高于此前任何公开数字。该机构将内蒙古称为中国增长最快的 AI 数据中心区域，并提到当地建设成本低、公众阻力小，以及风电供电的 800MW 园区、一年内建成 120MW 等案例。

**「影响」** 对计划在乌兰察布等园区部署算力的运营商而言，电网接入进度可能比机房竣工更直接决定上线时间：报告称在建专用电力设施按规划仅可支撑 7.6GW 负载，不足以覆盖全部 34GW 承诺容量。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://newsletter.semianalysis.com/p/chinas-west-texas-inside-inner-mongolias">China’s West Texas: Inside Inner Mongolia ’s 34 GW Datacenter Market</a></li>
<li><a href="https://picx.dev/news/rw61IH">SemiAnalysis : Inner Mongolia is China&#x27;s fastest-growing AI data ...</a></li>

</ul>
</details>

**标签**: `#data centers`, `#AI infrastructure`, `#power constraints`, `#China`, `#SemiAnalysis`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [瑞士再保险研究院：2026 年全球自然灾害保险损失降至 900 亿美元](https://www.cnbc.com/2026/12/22/insurers-outlook-hurricanes-war-el-nino.html) ⭐️ 7.0/10

瑞士再保险研究院估计，2026 年全球自然灾害造成的保险损失降至 900 亿美元，低于 2025 年的 1120 亿美元，为七年来首次跌破 1000 亿美元，该机构将下降主要归因于北大西洋飓风季异常平静。

rss · CNBC Finance · 12月22日 05:53

**「背景」** 作为对比，瑞士再保险研究院估计，全球自然灾害保险损失将从 2025 年的 1120 亿美元降至 2026 年的 900 亿美元，这是七年来首次低于 1000 亿美元，为 2027 年保险业盈利与定价提供了较宽松的起点。

**「影响」** 在亚太，2026 年前九个月约 90%的灾害经济损失没有保险覆盖，家庭、企业和政府需自行承担大部分损失；2026 年第三季度亚洲多地商业保险费率下降 1%至 10%，使投保企业更容易获得更宽保障和更高保额。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.artemis.bm/news/insured-catastrophe-losses-set-to-fall-under-100bn-in-2026-first-time-in-seven-years-swiss-re/">Insured catastrophe losses set to fall under $100bn in 2026 , first time...</a></li>

</ul>
</details>

**标签**: `#insurance`, `#catastrophe risk`, `#war-risk premiums`, `#reinsurance`, `#Asia-Pacific`

---

<a id="item-finance-news-2"></a>
### [美国国会通过《死亡押注法案》，禁止预测市场押注死亡与战争](https://www.bbc.co.uk/news/articles/c6y88941pj2vo) ⭐️ 7.0/10

据 BBC 报道，美国国会于 12 月 21 日通过《死亡押注法案》（Death Bets Act），禁止 Kalshi、Polymarket 等受美国商品期货交易委员会（CFTC）监管的预测市场提供与死亡、恐怖主义、暗杀、战争及美军行动相关的押注合约。CFTC 此前已可叫停违背公共利益的合约，新法将这类合约改为直接禁止；报道未披露投票细节、生效日期和执行方式。

telegram · zaihuapd · 12月22日 10:32

**「背景」** 该法案（S.4035）此前已在参议院于 11 月 19 日以口头表决通过；美国商品期货交易委员会（CFTC）原本已有权叫停违背公共利益的押注，新法将把涉及恐怖主义、暗杀、战争和美军行动的合约列为直接禁止。

**「影响」** 该禁令直接适用于受 CFTC 监管的交易平台：Kalshi 以及以 CFTC 监管的指定合约市场（DCM）身份运营的 Polymarket 美国实体，将不得不下架死亡、恐怖主义、暗杀、战争和美军行动类合约，相关用户在这些平台上无法再交易此类事件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://next100xgems.io/news/death-bets-act-senate-s4035-kalshi-polymarket-what-it-bans">Senate passes DEATH BETS Act : bars war and death contracts</a></li>
<li><a href="https://polymarket.com/">Polymarket | The World’s Largest Prediction Market</a></li>
<li><a href="https://kalshi.com/">Kalshi - Prediction Market for Trading the Future</a></li>

</ul>
</details>

**标签**: `#prediction markets`, `#US regulation`, `#CFTC`, `#Kalshi`, `#Polymarket`

---

<a id="item-finance-news-3"></a>
### [标普将英伟达长期发行人信用评级下调至 AA-](https://www.spglobal.com/ratings/en/regulatory/article/-/view/type/HTML/id/3679945) ⭐️ 7.0/10

据该帖文，标普全球评级 12 月 22 日将英伟达长期发行人信用评级从 AA 下调一档至 AA-，展望为负面，并提到英伟达股价当日收跌 4.6%。帖文称，标普认为英伟达业务和财务基本面依然强劲，但内部控制重大缺陷、高管监督不足及持续进行的调查带来信用下行风险。

telegram · zaihuapd · 12月23日 01:43

**「背景」** 标普全球评级是发布企业、政府和结构性融资工具信用评级的机构；AA 与 AA-均表示偿债能力很强，但 AA-意味着信用风险略高。

**「影响」** 负面展望意味着，若调查结果显示英伟达声誉或业务前景严重受损，其评级可能再次被下调，直接影响持有其债券的投资者。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/S&amp;P_Global_Ratings">S &amp; P Global Ratings - Wikipedia</a></li>
<li><a href="https://www.investing.com/news/stock-market-news/sp-downgrades-nvidia-by-one-notch-amid-governance-concerns-export-scrutiny-5100827">S &amp; P downgrades Nvidia by one notch amid governance concerns...</a></li>

</ul>
</details>

**标签**: `#英伟达`, `#信用评级`, `#标普全球评级`, `#公司治理`, `#出口管制调查`

---
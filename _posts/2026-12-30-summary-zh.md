---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: zh
---

> 从 36 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [报告称 26 年前 glibc 漏洞可本地无密码提权](#item-tech-news-1) ⭐️ 8.0/10
2. [GL\_n 朗兰兹互反性与大黎曼猜想的未验证证明](#item-tech-news-2) ⭐️ 8.0/10
3. [ConfusedTCP：Linux 默认配置下的远程内核内存破坏](#item-tech-news-3) ⭐️ 8.0/10
4. [谷歌确认测试环境入侵，两款 Gemini 模型代码被窃](#item-tech-news-4) ⭐️ 8.0/10
5. [Telegram 开源 TinyASR：75 语种端侧语音识别模型](#item-tech-news-5) ⭐️ 7.0/10
6. [SpaceX 向 FCC 申请部署 605 颗 Lunarlink 卫星](#item-tech-news-6) ⭐️ 7.0/10
7. [字节跳动发布 SeedWorld 世界模型，称五项基准居首](#item-tech-news-7) ⭐️ 7.0/10

**科技博客**
1. [vLLM-Omni 的 Cloud TPU 图像与视频生成后端](#item-tech-blog-1) ⭐️ 4.0/10

**财经新闻**
1. [六部门印发城市基础设施建设“十五五”规划，2030 年目标基本建成现代化体系](#item-finance-news-1) ⭐️ 7.0/10
2. [路透：英伟达客户考虑替代芯片，谷歌预计 2027 年产量追平](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [报告称 26 年前 glibc 漏洞可本地无密码提权](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

一篇研究文章报告称，glibc 中存在一个已延续 26 年的本地提权漏洞，本地用户可在不知道密码的情况下取得 root 权限。文章将问题归因于字符串与环境变量处理不当，但提供的摘要未给出受影响版本、CVE 编号或利用所需的具体前提条件。由于目前只有报告和社区讨论，尚无独立验证或厂商修复状态可供确认。

hackernews · MrFinch · 12月29日 20:01 · [社区讨论](https://news.ycombinator.com/item?id=51109070)

**「背景」** glibc 是 Linux 系统广泛使用的 C 标准库；setuid 程序以 root 权限运行时仍会读取调用者可控的环境变量，因此其中的字符集和字符串解析缺陷可能让本地用户获得 root 权限。这个已存在约 26 年的问题被编号为 CVE-2026-136270，Wakefield 表示已在 Debian、Ubuntu、RHEL、Fedora、Amazon Linux 和 Arch 上复现，Ubuntu 与 Debian 已提供修复。

**「影响与处置」** 该漏洞需要攻击者先在目标机器上获得本地执行权限，再借助 setuid 程序提权至 root，因此最直接的风险落在允许多个不受信任用户登录的 Linux 主机上，例如多租户服务器、共享构建机和 CI 环境。研究者在 Debian、Ubuntu、RHEL、Fedora、Amazon Linux 和 Arch 上复现了该问题，其中 Ubuntu 与 Debian 已提供修复；使用其他发行版的运维人员应核实各自 glibc 更新的状态，在补丁到位前可通过限制本地不可信账户、收紧 setuid 程序来降低暴露面。

**「社区讨论」** 有评论者认为，根因是一连串不必要的字符串操作，包括特权环境变量黑名单漏掉 OUTPUT\_CHARSET、字符集名称可携带替换规则、未知选项被忽略，以及用 NUL 分隔列表。另有评论者指出，文章似乎没有提供 exploit.py，因此无法自行测试该漏洞在特定系统上是否有效。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html">26-Year-Old glibc Flaw Could Let Local Attackers Escalate ...</a></li>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE-2026-136270 · Wakefield</a></li>
<li><a href="https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html">26-Year-Old glibc Flaw Could Let Local Attackers Escalate ...</a></li>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE-2026-136270 · Wakefield</a></li>
<li><a href="https://www.uptycs.com/resources/threat-bulletins/20261210/cve-2026-136270-glibc-privilege-escalation-via-unsanitized-output-charset-variable">CVE-2026-136270: glibc Privilege Escalation via Unsanitized ...</a></li>

</ul>
</details>

**标签**: `#glibc`, `#local privilege escalation`, `#security vulnerability`, `#Linux`, `#environment variables`

---

<a id="item-tech-news-2"></a>
### [GL\_n 朗兰兹互反性与大黎曼猜想的未验证证明](https://github.com/constantterm/gln) ⭐️ 8.0/10

2026 年 12 月 29 日，Hacker News 上的一则讨论指向 GitHub 仓库 constantterm/gln，该仓库声称证明了数域上 GL\_n 的朗兰兹互反性以及大黎曼猜想（Grand Riemann Hypothesis）；帖子本身只链接到《科学美国人》一篇追问“数学的大统一理论是否刚被 AI 解决”的文章，未提供独立验证。对数学研究者而言，这目前是一个待核实的证明声明，而不是已确认的结果。

hackernews · eab- · 12月29日 11:58 · [社区讨论](https://news.ycombinator.com/item?id=51102377)

**「背景」** 朗兰兹纲领是一组关于数论、自守形式与几何之间联系的猜想，由罗伯特·朗兰兹提出（tool-1-1）。相关讨论把 GL\_n 上的互反性与 Taniyama–Shimura 猜想及 Wiles 对费马大定理的证明相类比，作为理解这类结果为何被视为深层数论进展的背景（tool-1-2）。

**「验证成本」** 若该仓库中的论证确为完整证明，最直接的后果是验证负担从阅读一篇论文变成检查约 1800 万行代码及相关材料：研究团队和期刊需先完成独立核验，其他数学家在引用 GL\_n 互反性或 Grand Riemann Hypothesis 时也应继续将其标为条件性结果，直到核验通过。

**「社区讨论」** 评论者 xcodevn 根据 100 列换行等排版线索推测作者可能是 Alpoge 或其合作者，并称仓库包含 Alpoge 早先删节版本的未删节内容，但这只是社区推断。QuesnayJr 列出若证明成立可能一并解决的 ProofAtlas 开放问题，mfn 则讨论“问题一旦形式化，解法可能很快出现”对研究组织方式的影响；这些后果都建立在证明尚未被核实的前提上。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Langlands_program">Langlands program - Wikipedia</a></li>
<li><a href="https://news.ycombinator.com/item?id=51102377">Langlands reciprocity for GL _ n over number fields and Grand ...</a></li>
<li><a href="https://www.scientificamerican.com/article/was-maths-grand-unified-theory-just-solved-by-ai/">Was math’s ‘grand unified theory’ just solved by AI ...</a></li>

</ul>
</details>

**标签**: `#mathematics`, `#Langlands program`, `#Grand Riemann Hypothesis`, `#AI for math`, `#research claim`

---

<a id="item-tech-news-3"></a>
### [ConfusedTCP：Linux 默认配置下的远程内核内存破坏](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 8.0/10

据 oss-security 邮件列表披露，名为 ConfusedTCP 的 Linux 内核漏洞被描述为可在默认配置下造成远程内核内存破坏，默认配置的 Linux 用户和运维者因此需要关注。公开材料目前没有给出受影响内核版本、触发条件或实际利用证据，所以这仍是一份披露层面的安全报告，尚不能据此确认已发生野外攻击。评论中给出的缓解思路之一，是用 iptables 丢弃非回环接口上的 ICMP destination-unreachable 报文；但相关命令在邮件归档中曾被破坏，需使用评论者更正后的版本。

hackernews · agusnicco · 12月29日 20:17 · [社区讨论](https://news.ycombinator.com/item?id=51109304)

**「背景」** 该问题被编号为 CVE-2026-157840；据披露，相关远程内核内存破坏能力可追溯至 2012 年 9 月 30 日发布的 Linux v3.6。默认配置下的两种攻击方式都依赖一个 ICMPv4 错误报文，该报文引用从 127.0.0.6 发往 127.0.0.6 的数据包。

**「影响与处置」** 对运行未修补内核、且对不可信网络提供服务的服务器，远程未认证攻击者可能触发内核越界读取，管理员应优先应用内核修复。现有实验室测试用单个 TCP 连接、无需 Multipath TCP 即可触发，但测试使用的是修改过的内核，尚不能据此确认默认配置下的实际利用条件。

**「社区讨论」** 评论者质疑此类漏洞为何常在补丁发布后才公开，并讨论影响范围是否真的覆盖所有默认配置；有人称 7.4 不受影响，但这一说法未获材料证实。另有评论以 OpenBSD 移除 IPv6 socket 的 IPv4 支持为例，争论内核网络功能面是否应收缩，并有人强调大型代码库中补丁可能引入新缺口。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss-security - CVE-2026-157840 &quot; ConfusedTCP &quot;: Linux remote ...</a></li>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss-security - CVE-2026-157840 &quot; ConfusedTCP &quot;: Linux remote...</a></li>
<li><a href="https://alcybr.com/blog/jann-horn-triggers-linux-tcp-flaw-without-multipath-tcp-in-lab-test">Jann Horn triggers Linux TCP flaw without Multipath TCP in lab test</a></li>

</ul>
</details>

**标签**: `#Linux kernel`, `#kernel security`, `#remote memory corruption`, `#TCP/IP`, `#vulnerability disclosure`

---

<a id="item-tech-news-4"></a>
### [谷歌确认测试环境入侵，两款 Gemini 模型代码被窃](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 8.0/10

谷歌确认，12 月 24 日至 25 日其托管 Gemini 模型的独立云测试环境遭未授权访问，攻击者借助与员工凭据相关的漏洞，获取了 Gemini 4 Hydrogen 和 Gemini 4 Carbon 两款已广泛提供模型的代码副本。谷歌称已阻断攻击者访问，未发现模型被篡改、内部人员参与，客户、用户及训练数据也未遭未授权访问，未发布的下一代模型未被触及，并正配合执法部门调查。谷歌还表示，针对 AI 公司模型代码的窃取和蒸馏尝试正在增多；公告所述为代码副本，未说明模型权重被获取。

hackernews · acossta · 12月29日 14:16 · [社区讨论](https://news.ycombinator.com/item?id=51104011)

**「背景」** 谷歌将 Gemini 模型托管在独立的云测试环境中，该环境与客户和用户数据所在的系统隔离；此次被窃取的是 Gemini 4 Hydrogen 和 Gemini 4 Carbon 两款已广泛提供模型的代码副本。谷歌同时指出，针对 AI 公司模型代码的窃取与蒸馏尝试正在持续增多。

**「影响」** 对使用 Gemini 4 Hydrogen 和 Gemini 4 Carbon 的客户，谷歌目前披露的影响范围限于代码副本，未称客户数据或模型服务受到影响；需要跟进的是隔离测试环境中员工凭据与代码访问权限的审计。

**「社区讨论」** 评论者对谷歌同时使用“代码”和“模型”两种说法感到困惑，有人推测被拿走的可能是推理引擎或权重，但这一点未获谷歌确认；也有评论者认为，在未影响用户数据的情况下主动披露，与一些公司倾向隐瞒泄露的做法不同。

**标签**: `#AI security`, `#Google Gemini`, `#model exfiltration`, `#cybersecurity`, `#incident response`

---

<a id="item-tech-news-5"></a>
### [Telegram 开源 TinyASR：75 语种端侧语音识别模型](https://github.com/dkaraush/tinyasr) ⭐️ 7.0/10

Telegram 已在 GitHub 和 Hugging Face 发布开源语音识别库 tinyasr，其中包含 INT4 量化的 Zipformer 模型，覆盖 75 种语言，单个模型约 30–38 MiB。模型可在手机、电脑和浏览器中通过 WebAssembly 运行，创始人 Pavel Durov 表示任何人都可免费用于自己的项目。Durov 还称 TinyASR 是 Hugging Face 全类别排名第一的模型，也是 75 种语言中最好的端侧语音转文字模型，但这一排名和“最好”说法来自其本人，尚未在来源中独立验证。

telegram · zaihuapd · 12月29日 16:11

**「技术背景」** TinyASR 采用 Zipformer 架构，并同时发布 INT4 量化模型与对应的 float32 检查点；前者用于压缩体积，后者保留未量化权重。项目以 GPL-3.0 许可发布，集成到自有项目时需遵守该许可证的条款。

**「影响」** 对需要在手机、桌面或浏览器内直接加入多语种语音转写的开发者，这一体积使端侧打包和 WebAssembly 部署成为可尝试的选项；不过来源未提供各语言的准确率、延迟或资源占用数据，采用前仍需自行评测。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/TelegramMessenger/TinyASR">TelegramMessenger/TinyASR · Hugging Face</a></li>
<li><a href="https://xerj.org/science/telegram-tinyasr-int4">Telegram TinyASR: 38 MiB INT4 streaming ASR for 75 langs</a></li>

</ul>
</details>

**标签**: `#speech recognition`, `#open source`, `#edge AI`, `#model quantization`, `#multilingual`

---

<a id="item-tech-news-6"></a>
### [SpaceX 向 FCC 申请部署 605 颗 Lunarlink 卫星](https://x.com/SpaceX/status/2137941292189372851/photo/1) ⭐️ 7.0/10

SpaceX 已向美国联邦通信委员会（FCC）提交 Lunarlink 月球卫星通信系统申请，计划部署 605 颗卫星，为月表及往返地月的航天器提供通信服务。其中 288 颗位于月球轨道，分布在最多 10 个、高度 300 至 1800 公里的轨道层，并另设 300 公里以下的高分辨率月面成像专用层；其余 317 颗部署在地月空间，为星舰等提供中继。单星约 2500 公斤、设计寿命 5 年，由星舰发射，主要通过光学链路回传并互联星链，依托相控阵天线支持月球车遥控、月面导航和载人航天器数据传输。

telegram · zaihuapd · 12月29日 16:39

**「背景」** “月链”申请属于美国联邦通信委员会（FCC）的卫星系统许可流程，涉及频率和轨道资源；提交申请并不等于获批或开始部署。SpaceX 现有的“星链”是近地轨道宽带星座，而“月链”拟通过光学链路回传并接入“星链”网络，把通信覆盖从近地轨道延伸到月面及地月空间。

**「影响」** 对月球任务运营方而言，Lunarlink 目前只是 FCC 申请中的规划能力，在获批和实际部署前不能作为可用通信服务；若推进，相关任务需围绕其相控阵天线和光学链路设计接口。

**标签**: `#SpaceX`, `#satellite communications`, `#FCC`, `#lunar infrastructure`, `#Starlink`

---

<a id="item-tech-news-7"></a>
### [字节跳动发布 SeedWorld 世界模型，称五项基准居首](https://mp.weixin.qq.com/s/VaHAb42hmulKEKkz_8ZdrQ) ⭐️ 7.0/10

字节跳动 Seed 团队于 12 月 29 日发布世界模型 SeedWorld，称其 1.0 Preview 版可根据提示词或图片生成可实时交互的虚拟世界，并在五项公开基准上超过此前最佳结果，其中物理预测得分为 61.00，第二名是 55.10。该版本支持分别控制视角、物体运动和事件，可用键鼠或文字指挥角色、拖动物体指定轨迹，并同步生成声音；团队还称它可用于训练机器人、提高真机任务成功率。上述基准成绩和机器人效果均为团队自述，预览版目前仅向受邀企业开放，其他用户可申请候补。

telegram · zaihuapd · 12月30日 03:04

**「背景」** 世界模型通常指学习环境状态如何随动作变化、并据此预测后续状态的模型。这类模型的关键前提是把视觉生成与动作条件预测结合起来，而不仅是生成静态图像或固定视频，因此可用于交互式环境模拟和机器人策略训练。

**「影响」** 由于 SeedWorld 1.0 Preview 仅向受邀企业开放，其他开发者和研究者目前只能申请候补，无法直接调用模型或独立复现其五项基准成绩与机器人训练效果。AICrier 报道称该模型将接入字节跳动的 Dreamina 创作套件，但未说明具体开放时间。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aicrier.com/post/m62tw0fwsezvzet2jnsb">Dreamina to add ByteDance SeedWorld model — AICrier</a></li>

</ul>
</details>

**标签**: `#world models`, `#generative AI`, `#ByteDance`, `#robotics`, `#benchmarks`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM-Omni 的 Cloud TPU 图像与视频生成后端](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu) ⭐️ 4.0/10

rss · vLLM Blog · 12月30日 00:00

**「背景」** vLLM-Omni 把 vLLM 扩展到图像、视频等全模态服务；要让这套栈跑在 Cloud TPU 上，需要平台后端。0.34.0 基于 2026 年 10 月的 vllm-torchtpu，目标是在 TPU 上对齐 vLLM-Omni 的模型覆盖。

**「方案」** 该后端是运行在 vllm-torchtpu-core 之上的树外平台插件，vLLM-Omni 会自动识别，管线、调度器和 OpenAI 兼容 API 无需修改；首版在 TPU v7x（Ironwood）上覆盖 FLUX、Qwen-Image、Wan 和 LTX-2，部分模型进入 PR CI，其余验证变体只在 nightly 测试。推理默认使用 Pallas flash attention，PyTorch SDPA 作为回退，Wan 另有融合的 QK-norm 与 RoPE 内核；模型默认 eager 执行，FLUX、Qwen-Image 和 Wan 可通过 VLLM\_OMNI\_COMPILE 启用 torch.compile，LTX-2 编译仍在路线图中。单台 TPU v7x 主机最多支持 8 个设备，提供张量并行、CFG 并行、Ulysses 序列并行和 ring attention，但暂不支持多主机；每个新分辨率、帧数或步数都会触发首次编译，测延迟前应先预热。安装要求 Python 3.12，且两个插件需同版本、面向同一 vLLM 发布构建；CI 和 nightly 以 diffusers 参考输出校验，但公告未给出吞吐或延迟数据。

**「启示」** 作者将 0.34.0 定位为打基础版本：先让扩散服务栈在 TPU v7x 上原样运行并建立验证覆盖，再靠多主机、v6e、缓存和 FP8 等路线图扩展。其意义目前主要是为特定模型在 TPU v7x 上提供可部署路径，而非已证明的性能优势。

**标签**: `#vLLM-Omni`, `#Cloud TPU`, `#diffusion serving`, `#Pallas kernels`, `#parallelism`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [六部门印发城市基础设施建设“十五五”规划，2030 年目标基本建成现代化体系](https://www.bjnews.com.cn/detail/1798547765129904.html) ⭐️ 7.0/10

住房城乡建设部等六部门联合印发《全国城市基础设施建设“十五五”规划》，提出到 2030 年基本建成系统完备、高效实用、智能绿色、安全可靠的现代化城市基础设施体系。规划设定 9 项发展指标，部署 5 个重点任务、7 个重大工程和 6 方面保障措施，并明确建设改造地下管网 77 万公里。

telegram · zaihuapd · 12月29日 15:00

**「背景」** “十五五”期间建设改造约 77 万公里城市地下管网的目标，此前也出现在《城市更新“十五五”规划》中；据媒体报道，该规划将这一目标细分为燃气约 20 万公里、排水和供水各约 17.5 万公里、供热约 12 万公里、污水约 10 万公里。

**「影响」** 规划提出的 77 万公里地下管网建设改造任务，意味着未来五年城市管网、供水供热、燃气和排水防涝等领域的建设需求将集中释放，承接这些工程的施工企业、管材设备制造商和公用事业运营方是直接相关方。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.163.com/dy/article/KVK53TR105346RC6.html">地 下 基 建 蓄势突围 万 亿 管 网 开辟 城 市 更新新赛道|燃气_ 网 易订阅</a></li>
<li><a href="https://news.qq.com/rain/a/20261229A0HOWA00">《全国城市基础设施建设“十五五”规划》：系统开展地下管网管廊建设改...</a></li>
<li><a href="https://www.gov.cn/zhengce/202606/content_7072066.htm">“十五五”时期将建设改造约七十七万公里 城市地下管网如何“强筋健骨”_...</a></li>

</ul>
</details>

**标签**: `#China policy`, `#urban infrastructure`, `#15th Five-Year Plan`, `#construction`, `#underground pipe networks`

---

<a id="item-finance-news-2"></a>
### [路透：英伟达客户考虑替代芯片，谷歌预计 2027 年产量追平](https://www.reuters.com/world/nvidias-grip-ai-market-loosens-huangs-troubles-persist-2026-12-29/) ⭐️ 7.0/10

路透社 12 月 29 日援引知情人士报道，英伟达客户越来越愿意讨论改用谷歌和 AMD 的 AI 芯片，谷歌预计到 2027 年芯片产量追平英伟达；英伟达称芯片供不应求，预计下一财年营收增长 75%。

telegram · zaihuapd · 12月30日 02:09

**「背景」** 英伟达目前是 AI 芯片市场的主导供应商，谷歌 TPU 是其自研 AI 芯片；Meta 此次租用的是谷歌与黑石合资公司 Crux AI 的 2027 年 TPU 产能。

**「影响」** Meta 已同意租用谷歌与黑石合资公司 2027 年大部分 TPU（谷歌自研 AI 芯片）产能，意味着其部分 AI 算力将来自谷歌自研芯片，而非全部依赖英伟达。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://worldattention.com/stories/google-ai-chip-production-expansion-and-meta-tpu-lease-agreement-2026-2027-a616786e5d">Google Targets Nvidia Chip Output by 2027 as Meta ...</a></li>
<li><a href="https://www.trendforce.com/news/2026/12/30/news-google-closes-in-on-nvidia-with-2027-tpu-production-reportedly-to-match-the-chip-giants-ai-gpu-volumes/">[News] Google Closes In on NVIDIA, with 2027 TPU Production ...</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#Google TPU`, `#AI chips`, `#supply chain`, `#Big Tech`

---
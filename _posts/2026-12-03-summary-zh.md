---
layout: default
title: "Horizon Summary: 2026-12-03 (ZH)"
date: 2026-12-03
lang: zh
---

> 从 39 条内容中筛选出 13 条重要资讯。

---

**科技新闻**
1. [开放权重模型落后闭源模型多少？](#item-tech-news-1) ⭐️ 8.0/10
2. [MiniMax 发布 M4 技术报告：2.74 万亿参数，权重未公布](#item-tech-news-2) ⭐️ 8.0/10
3. [八家科技公司联合呼吁加速迁移至 NIST 后量子密码标准](#item-tech-news-3) ⭐️ 8.0/10
4. [Cloudflare 计划 2027 年全面支持后量子密码学](#item-tech-news-4) ⭐️ 7.0/10
5. [Prelude 9B 发布：Apache 2.0 开放训练数据与检查点](#item-tech-news-5) ⭐️ 7.0/10
6. [NixOS 26.11 发布](#item-tech-news-6) ⭐️ 7.0/10
7. [Tailscale v1.106 引入后量子密钥交换](#item-tech-news-7) ⭐️ 7.0/10
8. [Anthropic 经 AWS AI Factories 开放 Claude 本地部署](#item-tech-news-8) ⭐️ 7.0/10
9. [Alien Chat 开发者涉黄案二审改判罪名](#item-tech-news-9) ⭐️ 7.0/10
10. [工信部拟禁人形机器人诱导情感依赖](#item-tech-news-10) ⭐️ 7.0/10
11. [深度求索发布 AI 风险管理政策摘要，模型权重开源分三档](#item-tech-news-11) ⭐️ 7.0/10

**财经新闻**
1. [特朗普媒体向 Coinbase 和 Blockchain.com 借款 4.5 亿美元](#item-finance-news-1) ⭐️ 8.0/10
2. [CFTC 提议收紧预测市场监管：限制误导性营销并审查激励计划](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [开放权重模型落后闭源模型多少？](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 8.0/10

Sebastian Raschka 发布了一篇技术分析，讨论开放权重模型与闭源模型之间的能力差距，以及应如何用基准测试估计这一滞后。文章面向需要选型的开发者和研究者，属于分析/比较，而非新模型发布或独立复现的测量结果。提供的材料未包含具体分数、模型版本或方法细节，因此无法确认文中给出的滞后月数。

hackernews · ModelForge · 12月3日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=50748168)

**「测量口径」** Raschka 的对比以 Artificial Analysis 的 Progress Index 为基准：先取一个开源权重模型发布时的得分，再查找首个达到同一得分的公开闭源模型，两者日期差即为滞后天数。该分析覆盖 2024 年至 2026 年，并按这一口径列出 Llama 3.1 405B、DeepSeek-R1 等旗舰开源模型的滞后时间。

**「对选型与成本的实际影响」** 对成本敏感的开发者来说，最直接的后果是常规任务可以整体交给开放权重模型：有评论者称，通过美国服务商调用 DeepSeek Flash 1017 并命中缓存时，每美元约可处理 1 亿 token，每月花费约 7 美元，已超过半年没有为前沿闭源模型付费，只在需要“重活”时才偶尔使用 Kimi 或 GLM。但“落后多久”的估算本身存在分歧，有评论者给出的估计是 6–7 个月，因此团队在选型时应按自身任务做基准测试，而不是依赖单一的落后月数结论；开放权重模型在可定制性、本地部署和大规模成本上的优势，也是这类评估需要一并计入的因素。

**「社区讨论」** 评论者围绕“落后多久”展开分歧：有人根据图表认为差距约为 6–7 个月，也有人批评“竞赛/AGI 时间表”框架，认为两年前的模型在合适护栏下已能满足许多实际任务。另有评论者指出开放模型在硬件与信息不对称下仍保持接近，并有人分享用 Deepseek Flash 1017 加缓存把成本降到每美元 1 亿 token 的使用体验。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://sebastianraschka.com/blog/">Blog and Notes - Sebastian Raschka, PhD</a></li>
<li><a href="https://zeli.app/story/50748168">Open-weight AI models trail the frontier · Hacker News | Zeli</a></li>
<li><a href="https://hakia.com/compare/open-vs-closed-llms/">Open Source vs Closed LLMs: Technical Comparison 2026</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#LLM benchmarks`, `#open source AI`, `#model evaluation`

---

<a id="item-tech-news-2"></a>
### [MiniMax 发布 M4 技术报告：2.74 万亿参数，权重未公布](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax 于 12 月 3 日发布技术报告，推出原生多模态 MoE 模型 M4：总参数 2.74 万亿，每 token 激活 660 亿，上下文窗口 100 万 token；M4 被描述为开放权重模型，但权重尚未公布。官方称 M4 在长周期编程和智能体任务上居开源模型前列，并称其在华为升腾 950DT 上单芯片解码吞吐达 1589 tps、每用户 100 tps，高于在 GB300 上运行的更小开源模型。上述吞吐与性能数据均为官方说法，尚待独立验证。

hackernews · cmrdporcupine · 12月3日 15:52 · [社区讨论](https://news.ycombinator.com/item?id=50747624)

**「背景」** MoE（混合专家）模型在每个 token 上只激活部分专家参数，因此总参数量可以远大于单次前向实际调用的参数量，用更大的参数容量换取相对可控的推理成本。原生多模态则指模型在训练阶段就联合处理多种模态，而不是在纯文本模型外接适配器；M4 的技术报告正是按这两点来描述其架构。

**「部署影响」** 对部署方而言，M4 的直接影响是华为升腾 950DT 成为可考虑的推理路径：MiniMax 称该芯片上单芯片解码吞吐达 1589 tps、每用户 100 tps，并高于 GB300 上运行的更小开源模型。但模型权重尚未公布，当前无法直接下载部署或独立复现这些吞吐数据。

**「社区讨论」** simonw 称通过 OpenRouter 测试了从低到 Max 的推理档位，整体表现不错，并指出 High 档消耗的推理 token 多于 xhigh，未指定档位时 OpenRouter 默认使用 Max。ianlevesque 则根据 M2/M3 的使用经验提醒 M4 可能同样对基准过拟合，实际编程表现仍需谨慎看待；jaen 则称赞技术报告在广度和细节上突出，并更深入讨论了强化学习。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.minimax.io/blog/m4">MiniMax M 4 : The Intelligence Frontier Under Compute Constraints...</a></li>
<li><a href="https://github.com/MiniMax-AI/MiniMax-M4">GitHub - MiniMax -AI/ MiniMax - M 4 · GitHub</a></li>
<li><a href="https://vc.ru/ai/3296588-minimax-predstavila-model-m4">Китайская MiniMax выпустила модель... — AI на vc.ru</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#multimodal AI`, `#mixture-of-experts`, `#Huawei chips`, `#model efficiency`

---

<a id="item-tech-news-3"></a>
### [八家科技公司联合呼吁加速迁移至 NIST 后量子密码标准](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography) ⭐️ 8.0/10

亚马逊、Anthropic、苹果、Cloudflare、谷歌、微软、OpenAI 和 Oracle 联合发表声明，强烈支持美国政府发布的指导意见，敦促各组织机构采用美国国家标准与技术研究院（NIST）后量子密码学（PQC）标准中的算法并尽快加快迁移，同时表示正协助各组织和政府在互联网上实施这一变革。声明所支持的美国国家安全局 12 月 1 日网络安全公告建议，国家安全系统运营方应立即加速向 PQC 迁移，首先清点密码资产、将 TLS 升级至 1.3 并启用合规加密配置。密码工程师 Filippo Valsorda 称，该公告实际上将 P-256、Ed25519 等 256 位椭圆曲线排除在外，RSA 3072 与 P-384 只能作为过渡，ML-DSA 和 ML-KEM 才是迁移目标。

telegram · zaihuapd · 12月3日 04:50

**「背景」** NIST 后量子密码学标准旨在提供可抵御量子计算攻击的算法，而现有互联网加密仍大量依赖 RSA 和椭圆曲线算法。NSA 12 月 1 日的公告将 TLS 1.3、RSA 3072 和 P-384 视为过渡安排，并把 ML-DSA 与 ML-KEM 列为迁移目标，这构成了上述联合声明所支持的迁移路线。

**「影响」** 对国家安全系统运营方和供应商而言，NSA 公告把密码资产清点、TLS 1.3 升级和合规配置列为应立即着手的步骤；但仅升级 TLS 1.3 并不足以实现量子安全，且据来源引述的 Filippo Valsorda 解读，P-256、Ed25519 被排除，RSA 3072 与 P-384 只能作过渡，最终目标仍是 ML-DSA 和 ML-KEM。依赖这些算法的现有系统需要同时评估兼容性并安排分阶段替换。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/">NSA Advises Immediate Transition to Post-Quantum Cryptography ...</a></li>
<li><a href="https://cybersecuritynews.com/nsa-post-quantum-cryptography/">NSA Urges Immediate Shift to Post-Quantum Cryptography to ...</a></li>
<li><a href="https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF">Immediate Actions to Push Toward Post-Quantum</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#NIST PQC`, `#TLS 1.3`, `#cybersecurity policy`, `#industry consortium`

---

<a id="item-tech-news-4"></a>
### [Cloudflare 计划 2027 年全面支持后量子密码学](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 7.0/10

Cloudflare 宣布计划在 2027 年让其服务全面支持后量子密码学，目标是覆盖依赖其网络与安全基础设施的站点、API 和企业客户。现有材料只呈现了这一时间表，未给出将采用的算法、分阶段迁移安排或客户端兼容性要求，因此这仍是待兑现的厂商计划，而非已经交付的能力。该公告的实际影响取决于后续技术细节和能否按期落地。

hackernews · jupenur · 12月3日 12:26 · [社区讨论](https://news.ycombinator.com/item?id=50744609)

**「背景」** 后量子密码学旨在抵御未来量子计算机破解现有公钥加密的威胁。Cloudflare 的 Project Quantum Leap 原定 2029 年完成全面后量子迁移，现提前到 2027 年，并计划在 2027 年初签发首批证书。

**「影响与行动」** 若计划按期推进，使用 Cloudflare 服务的开发和运维团队需要把后量子兼容性纳入客户端与依赖项测试；但公告未提供算法清单或分阶段迁移时间表，目前难以评估具体的兼容性风险。

**「社区讨论」** 有评论者建议保持审慎，引用外部文章质疑 NSA/IETF 标准化过程是否可能推动弱化密码学。也有人追问后量子算法针对的是量子攻击而非 AI 密码分析，并提醒不使用 Cloudflare 的开发者不应因此自满，应继续兼顾去中心化与安全。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post - quantum in 2027 | Cloudflare Blog</a></li>
<li><a href="https://trashexpert.ru/news/software-news/cloudflare-post-quantum-transition-2027">Cloudflare планирует завершить переход на постквантовую защиту...</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#Cloudflare`, `#internet security`, `#cryptography`, `#infrastructure`

---

<a id="item-tech-news-5"></a>
### [Prelude 9B 发布：Apache 2.0 开放训练数据与检查点](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 7.0/10

Prelude 9B 已发布，定位为完全开放的欧洲大语言模型，采用 Apache 2.0 许可，并公开基础模型、退火前后与中间检查点、训练数据、训练配置和代码、W&amp;B 训练日志及评测结果。按公开说明，指令微调版本仍待推出；社区评论还提到 32B 可能是下一步，且其训练进度可公开查看。当前可确认的是开放材料的范围，模型的实际能力与长期影响仍缺少独立评测支撑。

hackernews · magru · 12月3日 17:32 · [社区讨论](https://news.ycombinator.com/item?id=50749376)

**「背景」** Prelude 9B 是 OpenEuroLLM 的首个开源模型，也是其实验性 9B 稠密多语言基础模型，正在 CINECA 的 Leonardo 上训练，语料约 10T tokens（约 80% 为英语）。

**「影响」** 对开发者和研究者来说，训练数据、代码和各阶段检查点可直接用于复现、审计或继续微调，这比只放模型权重的发布更利于验证训练过程。由于指令微调版本尚未推出，需要开箱即用对话能力的用户仍需等待或自行微调。

**「社区讨论」** HN 评论中，armcat 强调其训练和数据准备代码全部开源、训练过程可公开观察；smayokart 则认为这类欧洲项目的实际影响可能有限，并怀疑部分动机是获取欧洲资金。TobiasJacob 把欧洲追赶的信号意义看得比当前结果更重要，并希望后续出现视觉模型。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openeurollm.eu/prelude">Prelude 9B - OpenEuroLLM</a></li>
<li><a href="https://openeurollm.eu/blog/prelude-announcement">Prelude 9B: the first open model from OpenEuroLLM</a></li>
<li><a href="https://huggingface.co/openeurollm/prelude/blob/main/README.md">README.md · openeurollm/prelude at main - Hugging Face</a></li>

</ul>
</details>

**标签**: `#open-source LLM`, `#model release`, `#AI transparency`, `#European AI`, `#LLM training`

---

<a id="item-tech-news-6"></a>
### [NixOS 26.11 发布](https://nixos.org/blog/announcements/2026/nixos-2611/) ⭐️ 7.0/10

NixOS 26.11 已发布，这是基于 Nix 的 Linux 发行版的新大版本，面向现有 NixOS 用户和基于 Nix 的部署环境。现有材料没有提供发布说明中的具体功能、升级步骤或兼容性细节，因此无法确认除版本号外的实际变化。社区讨论提到本次涉及约 8000 个软件包新增、25000 个更新和 3000 个移除，但这些数字来自评论，尚未得到发布说明或独立核验。

hackernews · lostmsu · 12月3日 19:24 · [社区讨论](https://news.ycombinator.com/item?id=50751083)

**「背景」** NixOS 是一个基于 Nix 包管理器的 Linux 发行版，其系统状态由声明式配置描述，每次变更会生成新的“代”（generation），因此可以回退到先前状态——评论中提到的内置回滚能力即建立在这一机制之上。26.11 是该发行版的稳定版本发布，稳定频道的软件包集合也随之整体更新，这也是讨论中关注新增、更新与移除软件包规模的原因。

**「社区讨论」** 有评论者认为 NixOS 的内置回滚降低了让 AI 修改系统后无法启动的风险，并称其适合 AI 时代；另一名用户则对新增 8000 个、更新 25000 个、移除 3000 个软件包后的质量和稳定性表示疑问，并称自己主要使用常见、成熟的软件包。

**标签**: `#NixOS`, `#Linux distribution`, `#open source`, `#package management`, `#release`

---

<a id="item-tech-news-7"></a>
### [Tailscale v1.106 引入后量子密钥交换](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 7.0/10

Tailscale 发布 v1.106，官方博客称该版本引入后量子密钥交换，面向其 WireGuard 组网用户。现有信息只说明这是临时密钥交换层面的量子抗性迁移，并未证明 WireGuard Noise 握手的全部安全属性都具备后量子安全性；评论还指出认证仍可能依赖经典曲线。由于缺少原文细节，具体算法、默认启用范围和兼容性要求尚不明确。

hackernews · tatersolid · 12月3日 18:29 · [社区讨论](https://news.ycombinator.com/item?id=50750276)

**「背景」** WireGuard 的 Noise 握手依赖椭圆曲线密码学；后量子密钥交换通常只替换其中的临时密钥交换环节，身份认证仍可能依赖经典曲线。社区讨论中，tptacek 指出这并不代表 WireGuard 的全部安全属性都具备量子抗性，thadt 也提到 Signal 的 PQXDH 目前仍用 X25519 做认证。这类迁移主要应对“先收集、后解密”（HNDL）风险，而不是立即防范中间人攻击。

**「升级收益与认证短板」** 升级到 Tailscale v1.106 的用户可获得针对“先收集、后解密”攻击的量子抗性临时密钥交换，但这一改动并未让 WireGuard/Noise 握手的全部安全属性都具备量子抗性：社区讨论指出，认证环节仍依赖 X25519 等经典曲线，且该临时密钥交换在理论上仍可能遭受中间人攻击。因此，有长期保密需求的部署应升级到 v1.106，但不应把它当作完整的端到端抗量子认证方案。

**「社区讨论」** 讨论中，tptacek 认为这提供的是抗量子的临时密钥交换，而非覆盖 WireGuard Noise 握手的全部安全属性，并称中间人攻击不在“先收集、后解密”（HNDL）威胁范围内；thadt 则提醒认证可能仍依赖 X25519 等经典曲线，Signal 的 PQXDH 也被指同样如此。另有评论者以“Y2K”作比，质疑迁移拖到最后一刻。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://tailscale.com/blog/pqc-key-exchange">Post-quantum key exchange in Tailscale v1.106</a></li>
<li><a href="https://tailscale.com/docs/concepts/post-quantum-cryptography">Post-quantum cryptography · Tailscale Docs</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#Tailscale`, `#WireGuard`, `#key exchange`, `#VPN security`

---

<a id="item-tech-news-8"></a>
### [Anthropic 经 AWS AI Factories 开放 Claude 本地部署](https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories) ⭐️ 7.0/10

Anthropic 宣布，获准地区的企业已可通过 AWS AI Factories 在自有数据中心运行 Claude，模型推理全程在本地完成，输入和输出不离开数据中心。AWS 负责搭建和运营专用基础设施，企业提供机房、电力和冷却设施，并通过 Amazon Bedrock 使用 Claude。该消息未披露定价、具体客户名单或独立验证结果。

telegram · zaihuapd · 12月3日 07:00

**「背景：首次本地部署」** 此次是 Claude 模型首次可通过 AWS AI Factories 在客户自有数据中心内运行；此前该服务没有面向 Claude 的本地部署选项。AWS 的 AI Factories 是由 AWS 搭建并运营的专用 AI 基础设施，亚马逊称 AWS 已满足 Anthropic 设定的安全要求，TechCrunch 则提到 Nitro v7 是 Anthropic 允许本地部署的原因之一。

**「影响」** 对受监管或有数据主权要求的企业而言，Claude 的输入与输出可以全程留在自有数据中心，从而消除使用闭源前沿模型时把数据送出本地的一大障碍。部署仍受限于获准地区和 AWS 运营的专用基础设施，企业需自备机房、电力和冷却设施，并继续通过 Amazon Bedrock 接入，因此能否采用取决于所在地和现有设施条件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.aboutamazon.com/news/aws/aws-anthropic-claude-on-premises-managed-agents">AWS and Anthropic bring Claude on - premises via AI Factories</a></li>
<li><a href="https://techcrunch.com/2026/12/02/aws-is-making-anthropic-claude-available-on-premises-for-the-first-time/">AWS is making Anthropic Claude available on - premises for the first...</a></li>
<li><a href="https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories">Run Claude on premises via AWS AI Factories | Claude by Anthropic</a></li>
<li><a href="https://techcrunch.com/2026/12/02/aws-is-making-anthropic-claude-available-on-premises-for-the-first-time/">AWS is making Anthropic Claude available on-premises... | TechCrunch</a></li>

</ul>
</details>

**标签**: `#Anthropic`, `#Claude`, `#AWS`, `#on-premises AI`, `#data sovereignty`

---

<a id="item-tech-news-9"></a>
### [Alien Chat 开发者涉黄案二审改判罪名](https://mp.weixin.qq.com/s/4Dc6s7GWG5n-ZUs_Sg4V8g) ⭐️ 7.0/10

12 月 3 日，上海市第一中级人民法院对国内首起 AI 服务提供者涉黄获刑案作出二审宣判：AI 伴侣应用 Alien Chat 的两名开发者仍分别获刑四年和一年半，但罪名由一审的“制作淫秽物品牟利罪”改为“制作、传播淫秽物品牟利罪”。该案一审于 2025 年 9 月作出，同样判处上述刑期；此次二审在刑期不变的情况下，将“传播”纳入定罪表述。案件起因是大量用户与 App 内 AI 智能体进行色情聊天，主要开发和运营者因此被追究刑事责任。

telegram · zaihuapd · 12月3日 10:33

**「背景」** Alien Chat 是一款 AI 伴侣聊天应用，用户可与 AI 智能体对话；本案追责源于大量用户与智能体进行色情聊天。2025 年 9 月的一审已以“制作淫秽物品牟利罪”判处两名主要开发和运营者四年和一年半有期徒刑；二审将罪名改为“制作、传播淫秽物品牟利罪”，刑期维持不变。

**「对开发者的影响」** 该案显示，用户与 AI 智能体的色情聊天可能被归责于主要开发和运营者；对国内同类 AI 伴侣应用而言，模型输出和用户互动需要纳入内容审核与合规设计。

**标签**: `#AI regulation`, `#developer liability`, `#content moderation`, `#AI companion apps`, `#China`

---

<a id="item-tech-news-10"></a>
### [工信部拟禁人形机器人诱导情感依赖](https://app.xinhuanet.com/news/article.html?articleId=202612027f09109049264d8aaa8a5003807d8d86) ⭐️ 7.0/10

工信部拟就制定人形机器人强制性伦理国家标准公开征求意见，方案拟限制情感陪伴功能，并禁止机器人诱导用户产生情感依赖。草案覆盖机器人全生命周期，要求机器人在开机期间持续表明自己是机器人、亲密身体接触须经用户事先明确确认，且用户可一键关闭情感模式。草案还要求生物识别数据加密存储，并在机器人报废时不可逆地清除全部数据。该标准目前仍是征求意见稿，尚未最终定稿或生效。

telegram · zaihuapd · 12月3日 13:04

**「背景」** 强制性国家标准不同于推荐性标准：前者一旦发布实施，相关产品和企业须遵守，不能仅作参考。此次工信部文件仍处于公开征求意见阶段，距离正式发布和生效还有程序，因此目前提出的是监管方向，而非已经落地的规则。

**「合规影响」** 若按草案落地，面向中国市场的人形机器人厂商和运营方需在交互层加入持续身份披露、情感模式一键关闭和亲密接触事前确认，并在数据层实现生物识别信息加密与报废不可逆删除；这些要求会直接影响产品功能设计和合规流程。由于仍是征求意见稿，具体适用细节和生效时间尚不确定。

**标签**: `#humanoid robots`, `#AI regulation`, `#robotics ethics`, `#China tech policy`, `#data privacy`

---

<a id="item-tech-news-11"></a>
### [深度求索发布 AI 风险管理政策摘要，模型权重开源分三档](https://fe-static.deepseek.com/chat/transparency/a683d4a380e91fbd5582f08ac33b1afc314e51b3d335c5bdf1827cf536498e18.pdf) ⭐️ 7.0/10

深度求索发布《AI 系统性风险管理政策摘要》，将模型权重开源与网页、API 服务分开评估，并在四个风险领域内按 L1 至 L3 分档。拟开源模型须在关闭服务层防护后接受评测：L1 模型可公开权重，L2 及以上模型须经伦理委员会批准。达到或超过相关领域前沿水平的 L3 模型还须通过红线分析，确认剩余风险与红线之间留有充分安全裕度并记录依据。

telegram · zaihuapd · 12月3日 14:18

**「背景」** 开放权重模型发布后可由第三方下载并在本地运行，网页或 API 侧的服务层防护无法继续约束这些使用场景。正因如此，评估拟开源模型时需要先关闭服务层防护，观察模型在缺少服务端防护时的风险表现，而不能直接沿用服务上线时的安全假设。

**「对开源发布流程的影响」** 对计划开源权重的开发者而言，发布门槛不再只取决于模型能力：L2 及以上模型须先获得伦理委员会批准，达到或超过相关领域前沿水平的 L3 模型还须完成红线分析并记录安全裕度依据。拟开源模型还必须在关闭服务层防护后接受评测，因此团队需要按分档准备相应的审批与文档材料。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aiweekly.co/alerts/deepseek-sets-three-tier-gate-on-frontier-open-weight-releases">DeepSeek sets three-tier gate on frontier open-weight ...</a></li>

</ul>
</details>

**标签**: `#AI governance`, `#open-weight models`, `#risk management`, `#DeepSeek`, `#model release policy`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [特朗普媒体向 Coinbase 和 Blockchain.com 借款 4.5 亿美元](https://www.cnbc.com/2026/12/03/trump-media-coinbase-blockchain-crypto-loans.html) ⭐️ 8.0/10

据证券文件，特朗普媒体科技集团从 Coinbase 子公司借款 2.5 亿美元、从 Blockchain.com 关联公司借款 2 亿美元，合计 4.5 亿美元，并以比特币作抵押，用于帮助偿还近 9 亿美元债务。

rss · CNBC Finance · 12月3日 16:13

**「背景」** 这两家加密公司都是 2026 年中期选举的重要政治捐款者，而 Coinbase 在 11 月 6 日获得可受联邦监管为客户保管加密货币的国民信托银行最终有条件批准。

**「影响」** 新贷款使特朗普媒体承担此前没有的定期利息支出，其中 Blockchain.com 贷款年利率为 8.15%，若违约，部分比特币持仓将面临风险。

**标签**: `#Trump Media`, `#Coinbase`, `#Blockchain.com`, `#crypto lending`, `#political donations`

---

<a id="item-finance-news-2"></a>
### [CFTC 提议收紧预测市场监管：限制误导性营销并审查激励计划](https://www.cnbc.com/2026/12/03/cftc-prediction-markets-incentives-marketing.html) ⭐️ 7.0/10

美国商品期货交易委员会（CFTC）12 月 3 日提出新规，拟限制预测市场平台的误导性营销，并要求激励计划在实施前接受该机构审查，而非像过去那样由交易所自行认证。该提案进入公开征求意见阶段，尚未成为最终规则。

rss · CNBC Finance · 12月3日 19:08

**「背景」** CFTC 称，随着“迷你”等低面值合约出现，零售交易者参与度上升，而现行规则可能不足以应对相关营销风险；此前《华尔街日报》调查称 Polymarket 的营销活动具有误导性。

**「影响」** 若规则落地，Kalshi、Polymarket 等平台在第三方广告和奖励补贴设计上将面临更严格的合规审查，零售交易者则获得更多信息披露和防误导保护。

**标签**: `#prediction markets`, `#CFTC`, `#financial regulation`, `#retail investors`, `#marketing practices`

---
---
layout: default
title: "Horizon Summary: 2026-12-04 (ZH)"
date: 2026-12-04
lang: zh
---

> 从 48 条内容中筛选出 17 条重要资讯。

---

**科技新闻**
1. [Qwen4-35B-A3B 开源：Apache 2.0 与百万上下文](#item-tech-news-1) ⭐️ 8.0/10
2. [Cloudflare 计划 2027 年全面转向后量子密码](#item-tech-news-2) ⭐️ 8.0/10
3. [Chrome 将于 2027 年停止信任 ECDSA P-256 CA 密钥](#item-tech-news-3) ⭐️ 8.0/10
4. [Prelude 9B 以 Apache 2.0 开放完整训练资料](#item-tech-news-4) ⭐️ 8.0/10
5. [SemiAnalysis 称 Trainium3 每美元性能优于 GB300，亚马逊计划外售](#item-tech-news-5) ⭐️ 8.0/10
6. [MiniMax-M4 技术报告：2.74 万亿参数原生多模态 MoE](#item-tech-news-6) ⭐️ 7.0/10
7. [生成式 AI 之后的智识债务](#item-tech-news-7) ⭐️ 7.0/10
8. [开放权重模型还落后闭源模型多少](#item-tech-news-8) ⭐️ 7.0/10
9. [机械工程师用 AI 代理独建物理引擎，89 步流程缩至 15 步](#item-tech-news-9) ⭐️ 7.0/10
10. [Tailscale v1.106 加入后量子密钥交换](#item-tech-news-10) ⭐️ 7.0/10
11. [以太坊量子紧急情况下的硬分叉救援提案](#item-tech-news-11) ⭐️ 7.0/10

**科技博客**
1. [vLLM 首日支持 Qwen4-35B-A3B 的工程取舍](#item-tech-blog-1) ⭐️ 8.0/10
2. [AI 数学证明并非靠暴力枚举](#item-tech-blog-2) ⭐️ 6.0/10

**财经新闻**
1. [特朗普签署法案放宽美国电力设施建设监管](#item-finance-news-1) ⭐️ 8.0/10
2. [CFTC 拟收紧预测市场激励与营销规则](#item-finance-news-2) ⭐️ 7.0/10
3. [Coinbase 与 Blockchain.com 向特朗普媒体合计贷款 4.5 亿美元](#item-finance-news-3) ⭐️ 7.0/10
4. [福特因排气系统缺陷全球召回近 80 万辆汽车](#item-finance-news-4) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Qwen4-35B-A3B 开源：Apache 2.0 与百万上下文](https://huggingface.co/Qwen/Qwen4-35B-A3B) ⭐️ 8.0/10

千问团队于 12 月 4 日在魔搭社区和 Hugging Face 开源了原生多模态模型 Qwen4-35B-A3B 的权重，采用 Apache 2.0 协议，允许免费下载、部署和商用。该模型使用混合专家架构，每次推理激活 30 亿个参数，支持百万词元上下文；团队称量化版本可在单张显卡上运行。社区讨论已给出本地推理速度、量化版本和基准测试的初步反馈，但这些数字并非官方发布。

hackernews · Philpax · 12月4日 02:12 · [社区讨论](https://news.ycombinator.com/item?id=50755448)

**「背景」** Qwen4 此前以闭源形式提供；据 explainx 的整理，Qwen4-35B-A3B 是首个可下载的 Qwen4 开放权重版本，其 FP8 构建已可在 vLLM 或 SGLang 中部署。魔搭页面还显示，官方计划通过 Qwen Cloud 以 qwen4-35b-a3b 这一模型名提供托管 API，但页面标注为“即将可用”。

**「对开发者的影响」** 对希望本地部署的开发者而言，Qwen4-35B-A3B 以 Apache 2.0 开放权重、35B 总参数/3B 激活和百万词元上下文，使量化版本可在单张显卡或 32GB Mac 上运行，适合隐私敏感或离线场景。但 Artificial Analysis Intelligence Index v5.0.2 得分约 25，明显低于 Qwen4-Max 的 43 以及 Claude Opus 5.5、Gemini 4 Carbon、GPT-6.2 Astra 的 59–62，因此不适合把最高准确率作为首要条件的工作负载。

**「社区讨论」** 社区反馈集中在本地部署表现：有用户报告 RTX 6000 单卡在 NVFP4 量化下可达约 438 词元/秒、支持视觉和视频，并认为精度损失在测量误差内；但也有人称其在复杂任务的提示遵循上仍不如 Qwen3.8-Flash-Next。另有用户称图像转 HTML 测试中这是首个表现较好的本地模型，并指出 Unsloth 已提供 GGUF 量化权重、Artificial Analysis 智能指数为 25。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://explainx.ai/blog/qwen4-35b-a3b-fp8-open-weights-apache-1m-context-december-2026">Qwen4-35B-A3B-FP8: Open Weights, 1M Context, Apache 2.0 ...</a></li>
<li><a href="https://www.modelscope.cn/models/Qwen/Qwen4-35B-A3B">Qwen4-35B-A3B · Models</a></li>
<li><a href="https://artificialanalysis.ai/models/qwen4-35b-a3b">Qwen4 35B A3B: Intelligence, Performance &amp; Price Analysis</a></li>
<li><a href="https://kingy.ai/blog/qwen4-35b-a3b-benchmarks-pricing-specs/">Qwen4-35B-A3B benchmarks, pricing and specs: How it compares</a></li>
<li><a href="https://smartscope.blog/en/blog/qwen4-35b-a3b-runs-locally-32gb-mac-benchmarks-2026/">Qwen4-35B-A3B: Runs Locally on a 32GB Mac, Benchmarks vs ...</a></li>

</ul>
</details>

**标签**: `#Qwen`, `#LLM release`, `#local inference`, `#model benchmarks`, `#Hugging Face`

---

<a id="item-tech-news-2"></a>
### [Cloudflare 计划 2027 年全面转向后量子密码](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 8.0/10

Cloudflare 计划在 2027 年实现全面后量子（post-quantum）化。该目标是公司公布的时间表，目前尚不能视为已经完成或经过独立验证的迁移成果。现有材料没有给出具体协议、算法或客户迁移条件，实际影响范围仍待 Cloudflare 的完整技术说明。

hackernews · jupenur · 12月3日 12:26 · [社区讨论](https://news.ycombinator.com/item?id=50744609)

**「背景」** Cloudflare 表示，其已用近十年推动行业转向后量子密码学，原定目标是 2029 年实现全面后量子。此次将期限提前到 2027 年，理由是 AI 加速的研究让后量子迁移变得更加紧迫。

**「影响」** Cloudflare 将全面后量子化的截止时间从 2029 年提前到 2027 年，其 TLS 证书将改为量子安全的 Merkle Tree Certificates。依赖 Cloudflare 终止 TLS 的站点运营者应在此之前测试证书链兼容性，并检查客户端和证书工具是否支持新格式。

**「社区讨论」** Hacker News 评论中，有人对后量子密码标准化可能被削弱表示怀疑，也有人质疑若真正威胁来自 AI 密码分析，后量子算法为何能解决问题；还有评论者提醒不使用 Cloudflare 的网站和项目不应因此放松自身的安全迁移。上述均为评论者观点，讨论并未形成共识。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post-quantum in 2027 | Cloudflare Blog</a></li>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post-quantum in 2027 | Cloudflare Blog</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/cyber-security/cloudflare-accelerates-full-shift-to-post-quantum-encryption-amid-ai-driven-cracking-fears-tls-certificates-to-be-replaced-with-quantum-safe-merkle-tree-certificates-in-2027">Cloudflare accelerates full shift to post-quantum encryption ...</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#Cloudflare`, `#Internet security`, `#TLS/PKI`, `#cryptography migration`

---

<a id="item-tech-news-3"></a>
### [Chrome 将于 2027 年停止信任 ECDSA P-256 CA 密钥](https://blog.google/security/keeping-https-connections-safe-in-chrome/) ⭐️ 8.0/10

Chrome 安全团队表示，从 2027 年 3 月 15 日起，Chrome 计划停止信任使用 ECDSA P-256（secp256r1）密钥的 CA。证书链挂在这类 CA 下的网站需要更换证书，否则用户访问时会看到全屏警告页。同日 Mozilla 表示，Firefox 将调整密钥共享配置，在无法使用混合后量子方案时优先 P-384 而非 P-256。

hackernews · arwt · 12月4日 05:16 · [社区讨论](https://news.ycombinator.com/item?id=50756729)

**「背景」** ECDSA P-256（secp256r1）是 Web 上最常见的 CA 密钥类型之一；Chrome 的信任策略决定浏览器是否接受由某类 CA 密钥签发的证书链，而此次调整的触发点是链中 CA 的密钥，不是站点自己的叶子证书。Chrome 表示其推动抗量子密码（PQC）已超过十年，并计划加快生态迁移。一份关于向后量子密码迁移的联合声明也支持美国政府敦促组织尽快迁移到 NIST PQC 标准的指引。

**「影响」** 网站运营方需要在 2027 年 3 月 15 日前检查证书链中是否含 ECDSA P-256 CA 密钥，并更换挂在该类 CA 下的证书；即使站点自身使用 RSA 服务器密钥，只要链中 CA 密钥是 P-256 也受影响。未完成迁移的站点将被 Chrome 默认不再信任，并显示全屏警告页。

**「社区讨论」** HN 评论中，有人把这一变更解读为 ECC 可能被实质性削弱、256 位曲线进入可暴力破解危险区，并引用 Bruce Schneier 所称“ECC P-256 已被攻破”的未证实说法；这些是猜测，并非 Google 公告内容。另有评论者追问，为何浏览器倾向 X25519MLKEM768 混合方案，而不是 NSA 建议的 P-384/MLKEM-1024 组合。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/security/keeping-https-connections-safe-in-chrome/">Keeping HTTPS Connections Safe in Chrome - The Keyword</a></li>
<li><a href="https://thehackernews.com/2026/12/google-chrome-to-distrust-p-256-ca-keys.html">Google Chrome to Distrust P-256 CA Keys in March 2027 Amid ...</a></li>
<li><a href="https://www.anthropic.com/news/joint-statement-post-quantum-cryptography">Joint statement on transition to post - quantum cryptography \ Anthropic</a></li>
<li><a href="https://blog.google/security/keeping-https-connections-safe-in-chrome/">Keeping HTTPS Connections Safe in Chrome - The Keyword</a></li>
<li><a href="https://securityarsenal.com/blog/chrome-to-distrust-ecdsa-p-256-ca-keys-in-march-2027-pki-inventory-and-migration-guide-for-defenders">Chrome to Distrust ECDSA P-256 CA Keys in March 2027: PKI ...</a></li>
<li><a href="https://officechai.com/ai/google-chrome-will-stop-trusting-ecdsa-p-256-certificate-authorities-from-march-2027-days-after-nsa-warning-on-ai-cryptography-discoveries/">Google Chrome Will Stop Trusting ECDSA P-256 Certificate ...</a></li>

</ul>
</details>

**标签**: `#HTTPS/TLS`, `#Chrome`, `#PKI/certificates`, `#cryptography`, `#post-quantum`

---

<a id="item-tech-news-4"></a>
### [Prelude 9B 以 Apache 2.0 开放完整训练资料](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 8.0/10

Prelude 9B 以 Apache 2.0 许可发布，定位为完全开放的欧洲大语言模型，公开模型检查点、训练数据、训练代码、训练日志和评测结果。根据社区引述的发布说明，发布物还包括预退火与后退火检查点、中间检查点及训练配置，指令微调版本仍待发布。该项目让外部研究者能够检查从数据准备到训练和评估的完整流程，而不只是获得最终权重。

hackernews · magru · 12月3日 17:32 · [社区讨论](https://news.ycombinator.com/item?id=50749376)

**「背景」** OpenEuroLLM 是欧洲推动开放大模型的合作项目，Prelude 9B 是该项目的首个开放模型，训练在 CINECA 的 Leonardo 超级计算机上。该项目公开了 Prelude 的训练运行状态和检查点，使外部可以跟踪并审查这一欧洲基础模型的训练过程。

**「影响」** 对研究者和开发者而言，公开中间检查点与训练日志使训练过程可复现、可审计，并可用于比较退火前后模型行为；采用时需注意指令微调版本尚未提供，当前更适用于基座模型研究与二次开发。

**「社区讨论」** 有评论者认为其真正特别之处在于训练与数据准备代码全部开源、训练过程可公开观察，并提到 Leonardo 和 LUMI 由 EuroHPC JU 支持；也有人质疑这类项目的实际影响有限、动机可能偏向获取欧洲资金，另有评论认为其象征意义可能大于当前结果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openeurollm.eu/blog/prelude-announcement">Prelude 9 B : the first open model from... | OpenEuroLLM</a></li>
<li><a href="https://huggingface.co/openeurollm/prelude-base">openeurollm / prelude -base · Hugging Face</a></li>

</ul>
</details>

**标签**: `#open-source LLM`, `#training transparency`, `#European AI`, `#Apache 2.0`, `#model checkpoints`

---

<a id="item-tech-news-5"></a>
### [SemiAnalysis 称 Trainium3 每美元性能优于 GB300，亚马逊计划外售](https://newsletter.semianalysis.com/p/the-everything-store-now-sells-annapurna) ⭐️ 8.0/10

SemiAnalysis 在 Re:Invent 2026 后称，亚马逊 Trainium3 已出现在 InferenceX 上，并在每美元性能上优于 Nvidia GB300；其微基准测试也验证了 Annapurna 面向机器学习负载的 Trainium 微架构设计。亚马逊 CEO Andy Jassy 在 2026 年第三季度财报电话会上表示，Trainium3 将于明年对外销售，不再只通过 AWS 出租；SemiAnalysis 将这一转向与 2025 年 12 月 Annapurna 重组联系起来——该部门由 Peter DeSantis 领导、直接向 Jassy 汇报，并拥有独立于 AWS 的损益。Re:Invent 2026 还发布了基于 SRAM 的低延迟解码芯片 Trainium3SR。

rss · Semianalysis · 12月4日 04:01

**「背景」** SemiAnalysis 在更早的 Trainium2 深潜中已判断，亚马逊有望在芯片、系统和编译器/框架层面提供有竞争力的定制 AI 芯片；一年后它又把 Trainium3 称为“Amazon Basics TPU”。据该文报道，亚马逊在 2025 年 12 月把内部芯片团队 Annapurna 划出 AWS，交给 Peter DeSantis 领导并直接向 CEO Andy Jassy 汇报，赋予其独立损益；这一组织调整是 Trainium3 计划从仅通过 AWS 出租转向对外销售的前提，CEO 在 2026 年第三季度财报电话会上称外部销售将在次年启动。

**「影响」** 对云客户和企业采购方而言，最直接的变化是 Trainium3 可能从只能在 AWS 租用变成可单独购买；但报道只给出明年外售的时间表，未披露定价、产能或与现有 AI 软件栈的兼容细节，实际采用仍取决于这些条件。

**标签**: `#Trainium3`, `#custom silicon`, `#AI accelerators`, `#Amazon Annapurna`, `#performance benchmarking`

---

<a id="item-tech-news-6"></a>
### [MiniMax-M4 技术报告：2.74 万亿参数原生多模态 MoE](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 7.0/10

12 月 3 日，MiniMax 公布 M4 技术报告：这是一个原生多模态 MoE 模型，总参数 2.74 万亿、每 token 激活 660 亿，上下文窗口 100 万 token，但模型权重尚未公布。官方称 M4 在长周期编程和智能体任务上居开源模型前列，并称其在华为升腾 950DT 上单芯片解码吞吐达 1589 tps、每用户 100 tps，高于在 GB300 上运行的更小开源模型。上述性能均为厂商说法，尚缺独立复现。

hackernews · cmrdporcupine · 12月3日 15:52 · [社区讨论](https://news.ycombinator.com/item?id=50747624)

**「背景」** 混合专家（MoE）模型由多个专家子网络组成，每个 token 只路由到其中少数专家，因此“总参数”和“每 token 激活参数”是两个不同口径：前者决定模型容量，后者更直接影响单次推理的算力开销。原生多模态则指模型在训练阶段就联合处理文本、图像等模态，而不是在纯文本模型外接独立的视觉编码器。

**「对开发者的实际影响」** 由于 MiniMax 明确表示权重尚未公布，开发者目前无法自行部署来复现官方所称的升腾 950DT 单芯片 1589 tps 解码吞吐和每用户 100 tps，这些数字仍属厂商自测口径。若团队打算据此规划国产芯片自建服务，需要把 CANN 与 CUDA 之间的移植成本以及按 token 计算的成本一并纳入评估，而不能只参考吞吐对比。

**「社区讨论」** 评论中有人引用 MiniMax 博客称，M4 在升腾 950DT 上以每用户 100 TPS 输出时，吞吐量是运行在 GB300 上的 Kimi K3.1 的 3 倍，尽管 950DT 的 HBM 容量和算力分别只有 GB300 的 50% 和 13%；该对比仍属厂商说法。另有评论者以个人使用经验称 M2、M3 曾过度拟合基准、实际编程表现不及 Kimi K2.7/K3，提醒对 M4 的基准成绩保持谨慎。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.spheron.network/blog/huawei-ascend-950-vs-nvidia-b300-b200-llm-inference-2026/">Huawei Ascend 950 vs NVIDIA B300 and B200 for LLM Inference:</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#multimodal AI`, `#mixture-of-experts`, `#AI hardware`, `#model evaluation`

---

<a id="item-tech-news-7"></a>
### [生成式 AI 之后的智识债务](https://www.noemamag.com/intellectual-debt-after-generative-ai/) ⭐️ 7.0/10

Noema 杂志的一篇文章与 Hacker News 讨论聚焦生成式 AI 带来的“智识债务”风险：开发者若把思考、技术判断和代码理解交给模型，可能积累日后难以偿还的理解缺口。现有材料没有给出具体案例、测量数据或可验证的规模，讨论主要停留在概念和从业者经验层面。对使用 AI 辅助编程的团队而言，争点不是能否用 AI 写代码，而是作者是否仍能解释并维护产出的代码。

hackernews · theanonymousone · 12月4日 07:24 · [社区讨论](https://news.ycombinator.com/item?id=50757517)

**「背景」** Noema 的这篇文章将“intellectual debt”定义为人们所依赖的 AI 结论与自己能够论证的内容之间的落差；即使 AI 给出的答案正确，这种落差仍然存在。该概念为理解生成式 AI 辅助编程和技术判断的讨论提供了前提。

**「影响」** 对采用 AI 辅助编程的团队，一个可操作的后果是把代码审查标准从“代码能否运行”扩展到“作者能否解释设计取舍并承担维护”；评论中拒绝 AI 生成 PR 的理由正是作者必须理解并能在 PR 中总结代码。

**「社区讨论」** 多位评论者区分“委托编码”和“委托技术决策”：Overdrivr 认为实现可以交给 AI，但定义功能与做技术判断不能外包；pif 报告自己拒绝了一个 AI 写的 PR，理由是作者必须理解代码并能在 PR 中总结，否则团队无法维护。kaon\_2 则提供相反经验，称代理工具加快了 CI/CD、监控和调试，并追问是否已进入“技术红利”阶段。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://vk.ru/wall-240944168_9991">О’Салливан объясняет, как верные ответы ИИ скрывают пробелы...</a></li>

</ul>
</details>

**标签**: `#generative AI`, `#intellectual debt`, `#AI-assisted coding`, `#software maintainability`, `#cognitive offloading`

---

<a id="item-tech-news-8"></a>
### [开放权重模型还落后闭源模型多少](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 7.0/10

这篇分析讨论开放权重模型与闭源前沿模型之间的性能差距，并把基准测试、实际可用性和信息不对称作为判断“落后多少”的关键变量。提供的材料没有文章正文，因此无法核实文中具体的模型版本、排名或差距月数。文章的核心问题是：在基准测试和实际使用场景中，开放权重模型与闭源模型的差距应如何衡量。

hackernews · ModelForge · 12月3日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=50748168)

**「背景：如何衡量开放权重模型的追赶差距」** 这类“落后多久”的比较，通常以开放权重模型达到此前闭源前沿模型同等基准分数所需的时间折算成天数，而不是比较同日最强模型。Raschka 于 2026 年 12 月 3 日发布的图表覆盖 2024 年至 2026 年，显示若干旗舰开放权重模型约落后闭源前沿 2 至 6 个月；按当天领先的开放权重模型计算，差距约为 93 天。

**「对选型的实际影响」** 对需要选型的开发者而言，实际影响是决策重心从榜单名次转向单位 token 成本与任务适配度：有评论者称，用 DeepSeek Flash 配合缓存命中可做到每美元 1 亿 token、每月约 7 美元；一份外部对比则称，开源阵营头部的 Kimi K3 定价（$3/$15）已与 Claude Sonnet 5 标准价持平，并落在 GPT-5.6 Sol 新价格的 25%–33% 区间内。由于评论同时指出基准分数存在“benchmax”刷分问题，团队在替换模型前应以自有任务集实测，而不是直接按排行榜上的差距做迁移决策。

**「社区讨论」** 评论区的分歧集中在基准分数能否代表实际能力：有人称两年前的模型在合适护栏下已足够，也有人认为开放模型在信息与算力不对称下仍紧追闭源模型，并按图表估算差距约 6–7 个月。另有评论者报告用 Deepseek Flash 1017 加缓存命中把成本降到每美元 1 亿 token，同时质疑模型会针对基准“刷分”。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html">How Far Behind Are Open-Weight Models? | Sebastian Raschka, PhD</a></li>
<li><a href="https://daily.dev/posts/how-far-behind-are-open-weight-models--zqbhczcot">How Far Behind Are Open-Weight Models? - daily.dev</a></li>
<li><a href="https://jamilxt.com/blog/open-weight-models-93-days-behind">Open-Weight Models Are 93 Days Behind. What Can They Do?</a></li>
<li><a href="https://news.lavx.hu/article/open-llms-may-catch-closed-models-in-some-benchmarks-before-they-catch-them-in-practice">Open LLMs may catch closed models in some benchmarks before...</a></li>
<li><a href="https://www.linkedin.com/pulse/comparing-open-weight-models-vs-closed-frontier-debunking-anand-qvnef">Open - Weight vs Frontier AI Models 2026</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#AI benchmarks`, `#model performance gap`, `#open source AI`, `#LLM evaluation`

---

<a id="item-tech-news-9"></a>
### [机械工程师用 AI 代理独建物理引擎，89 步流程缩至 15 步](https://drawsolve.com/blog/building-with-ai) ⭐️ 7.0/10

一位有 23 年硬件经验的机械/产品设计工程师自述，他于 4 月离开大厂，首次以软件方式独自构建基于第一性原理的工程物理引擎：由 LLM 生成符号残差方程 R\(x\)=0，独立的确定性求解器负责全部数学计算和目标寻优。经过 1000 多次会话、约 30 万行代码，以及规模约为产品 75%的测试套件，他发现第二周新一代前沿模型就让其耗时 5 个月、89 步的无状态流水线大部分过时。随后他把流水线重构为 15 步，删除约 10 万行代码，并称引擎在新领域上更强。这些是作者的个人经验报告，不是产品发布或独立测量结果。

hackernews · James\_Stryker\_D · 12月4日 00:55 · [社区讨论](https://news.ycombinator.com/item?id=50754860)

**「背景」** 文中提到的 Fable 5.2 和 Carbon 4 是 2026 年末的前沿编码模型；BenchLM 12 月的评测把 Claude Fable 5.2 列为编码得分最高者之一，Gemini 4 Carbon 紧随其后。作者最初用五个月搭了一条 89 步的无状态流水线来约束 LLM 的输出，后来新模型能单步完成其中多步任务，才把流程压到 15 步并删除约 10 万行代码。

**「影响」** 对采用编码代理的开发者，作者给出的可操作边界是把 LLM 用于生成方程、把数学求解与寻优交给确定性求解器，并为模型升级预留删除旧脚手架的空间；他用 89 步到 15 步、删除约 10 万行代码说明旧流程可能迅速变成负担。

**「社区讨论」** 评论区有人反驳“旧脚手架被淘汰就是浪费”的看法，认为原有工作为代理提供了必要上下文；也有长期使用代理式开发的开发者认同，工作被推向持续的高强度取舍，心理负担更重，并称简单业务胶水岗位更可能受冲击。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://benchlm.ai/best/for/coding">Best AI model for coding (December 2026): Claude Fable 5.2 ...</a></li>

</ul>
</details>

**标签**: `#AI coding agents`, `#LLM-assisted development`, `#software architecture`, `#agentic workflows`, `#engineering physics`

---

<a id="item-tech-news-10"></a>
### [Tailscale v1.106 加入后量子密钥交换](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 7.0/10

Tailscale 发布 v1.106，为其基于 WireGuard 的网络连接加入后量子密钥交换，目标是缓解“先收集、后解密”（HNDL）攻击。该改动提供的是具备量子抗性的临时密钥交换，并非让 WireGuard/Noise 握手的全部安全属性都具备量子抗性；有评论指出，这种交换理论上仍可能遭中间人攻击，但中间人攻击不在 HNDL 威胁模型内。对于通过 Tailscale 隧道传输、但自身尚未支持后量子加密的应用和基础设施，这可作为隧道内的缓解措施，隧道外和数据静态存储仍需另行处理。

hackernews · tatersolid · 12月3日 18:29 · [社区讨论](https://news.ycombinator.com/item?id=50750276)

**「背景」** 后量子密钥交换是在握手阶段引入可抵御量子计算机攻击的密钥协商算法，主要用来缓解“先收集、后解密”的风险。Tailscale 基于 WireGuard，而 WireGuard 的 Noise 握手提供多项安全属性；有评论指出，此次改动让临时密钥交换具备量子抗性，但并不代表 WireGuard/Noise 的所有安全属性都已量子安全。

**「升级与兼容性影响」** 要获得抗量子的握手，隧道两端都必须运行 v1.106 或更高版本；只有双方都满足该条件时，才会在标准 WireGuard 握手之上叠加临时的 ML-KEM-768 密钥协商，否则连接仍按经典方式建立。由于最终密钥由 X25519 与 ML-KEM-768 混合而成，只要其中任一算法未被攻破，密钥就仍然安全，因此运维方需要把两端客户端的升级纳入实际部署计划。

**「社区讨论」** 有评论者认为，这项改动的意义超出 Tailscale 本身：可用它把尚未支持后量子加密的应用穿过同样未就绪的基础设施，在隧道内获得对 HNDL 的防护；但也有人提醒，隧道外和数据静态存储仍需单独处理。另有评论者澄清，这并非让 WireGuard 的 Noise 握手全部安全属性都量子抗性，只是临时密钥交换具备量子抗性，且中间人攻击不在 HNDL 范围内。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://tailscale.com/docs/concepts/post-quantum-cryptography">Post-quantum cryptography · Tailscale Docs</a></li>
<li><a href="https://daily.dev/posts/tailscale-v1-106-adds-hybrid-post-quantum-key-exchange-fpx8yzute">Tailscale v1.106 adds hybrid post-quantum key exchange</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#Tailscale`, `#WireGuard`, `#key exchange`, `#network security`

---

<a id="item-tech-news-11"></a>
### [以太坊量子紧急情况下的硬分叉救援提案](https://ethresear.ch/t/how-to-hard-fork-to-save-most-users-funds-in-a-quantum-emergency/18901) ⭐️ 7.0/10

Ethereum 研究论坛上的一篇提案讨论如何在量子紧急情况下通过硬分叉保住大多数用户资金。它把硬分叉描述为发生大规模盗取后的应急手段，属于研究性方案，而非已经部署的功能。该帖在 Hacker News 上引发技术和治理层面的讨论，但公开材料没有给出实施时间表或具体代码。

hackernews · olaird25 · 12月3日 20:15 · [社区讨论](https://news.ycombinator.com/item?id=50751763)

**「背景」** 以太坊钱包目前依赖 secp256k1 椭圆曲线签名，其安全性建立在经典计算机难以求解的椭圆曲线离散对数问题上；一旦出现足够强的量子计算机，公开的公钥可能被用来推导私钥。为此，量子抗性密码学（如 Winternitz 签名、STARKs）以及账户抽象被视为让用户迁移到抗量子签名方案的路径。该提案由 Vitalik Buterin 于 2024 年 3 月在 ethresear.ch 提出，讨论的正是迁移完成前发生紧急情况时如何通过硬分叉应对。

**「实际影响」** 对已经发起过交易的以太坊地址来说，这一方案意味着更高的风险：讨论中的技术说明指出，交易会把公钥原样暴露出去，一旦量子计算机能够由公钥反推私钥，这些地址就无从躲避；而硬分叉的目标本身也只是保住“大部分”资金，并非全部。对依赖以太坊的其它代币和合约，评论者提醒回滚会一并波及它们，相关项目需要提前就分叉协调达成一致；至于量子威胁何时真正到来，目前仍无确定时间表。

**「社区讨论」** 评论区的核心争论是救援分叉是否可执行：Animats 认为现在回滚交易会把依赖以太坊的其他加密资产一并卷入，并可能招致诉讼；AnotherGoodName 则追问，交易已暴露公钥的账户在量子攻击下是否还有可行的救援路径。另有评论者质疑，为何加密资产比传统银行体系更直接地承受量子解密风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ethresear.ch/t/how-to-hard-fork-to-save-most-users-funds-in-a-quantum-emergency/18901">How to hard - fork to save most users &#x27; funds in a quantum emergency</a></li>
<li><a href="https://gist.github.com/zt-9/0449ecfaa1c8495b760c8b83cc057367">Are Crypto Wallets Ready for the Quantum Threat? · GitHub</a></li>
<li><a href="https://cryptothreads.io/insights/how-is-eth-defending-itself-against-a-quantum-catastrophe/">How Is ETH Defending Itself Against a Quantum Catastrophe?</a></li>
<li><a href="https://cointelegraph.com/magazine/ethereum-quantum-emergency-cryptography">Q-Day approaching: Can Ethereum survive a quantum emergency?</a></li>

</ul>
</details>

**标签**: `#quantum computing`, `#ethereum`, `#blockchain security`, `#hard fork`, `#cryptography`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM 首日支持 Qwen4-35B-A3B 的工程取舍](https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b) ⭐️ 8.0/10

rss · vLLM Blog · 12月4日 00:00

**「背景」** Qwen4-35B-A3B 是 Qwen4 系列首个开放模型：35B 总参数、3B 激活参数，另带 20B N-gram 嵌入和 2B MTP 模块，原生支持 1M token 上下文。vLLM 团队称已在发布首日支持它，但真正的难题是让 1M 上下文装进单卡，并压住小激活模型的解码开销。

**「方案」** 为此，vLLM 把 40 层按“3 层 Gated DeltaNet + 1 层 QSA（Qwen 稀疏注意力）”组成 10 块：只有 10 个 QSA 层保留 NVFP4 KV 缓存，30 个 Gated DeltaNet 层用固定大小状态，使 1M 上下文缓存降到 8 GiB，而 40 层全用 BF16 全注意力则需 80 GiB。20B N-gram 表被放在 pinned host memory，每个 token 只读少量行，并在前一层计算时经侧流预取。针对约 4 ms 的解码步，vLLM 将 MTP 第 2、3 步的索引器元数据改为 GPU 原地更新以合并为一个 CUDA 图，把 top-k/top-p 掩码按词表拆分到更多 SM 且保持精确，并用程序化依赖启动（PDL）重叠依赖内核。在单张 B300 的 FP8 检查点上，1 请求达 514 tokens/s、P50 TPOT 1.91 ms、TTFT 46 ms，平均每步接受 2.25 个 MTP token；4 并发为每请求 336 tokens/s。RL 方面，开启 VLLM\_BATCH\_INVARIANT=1（批不变）并保留 NVFP4 KV 等推荐特性后，10 步 DAPO 的 682,536 个位级比较中 0 不一致，而关闭时 97.8% 生成 token 发散；GB200 上 c=32 的 rollout 为 6,322 tokens/s，达标准模式 92.7%，c=64 为 89.2%。

**「启示」** 作者的核心结论是：这类小激活、长上下文 MoE 的首日支持，关键在 KV/状态布局、主机内存卸载与解码开销的系统级配合；批不变 serving 能以可量化的吞吐代价换来可复现的 RL。

**标签**: `#vLLM`, `#Qwen4`, `#MoE inference`, `#NVFP4`, `#batch invariance`

---

<a id="item-tech-blog-2"></a>
### [AI 数学证明并非靠暴力枚举](https://seangoedecke.com/ai-mathematics-does-not-rely-on-brute-force/) ⭐️ 6.0/10

rss · Sean Goedecke · 12月4日 00:00

**「背景」** 有一种流行看法认为，AI 的数学能力只是暴力枚举：生成海量候选证明，再用 Lean 验证碰运气。Lean 是可形式化并自动检查数学证明的语言，因此这种说法把 AI 的“发现”降格为随机搜索。

**「方案」** 作者认为，现有证据并不支持这种解释：OpenAI 的 8 月证明发布称，证明先在自然语言中发现，再整理成稿，随后才用 Lean 形式化；其 10 月的 ETH 反例在 10 月 16 日以自然语言发现、17 日形式化，局部平滑猜想也在发现次日形式化。Kevin Buzzard 转述 OpenAI 的 Unit Distance 反例未在 Lean 中形式化，Akhil Mathew 用 Sol 生成反例后需用 Fable 做 Lean 形式化；Anthropic 的黎曼猜想下界工作也先有非形式化推理，随后才形式化，其子代理记录没有 Lean 代码，只有大量自然语言推理。作者承认 DeepMind 的 AlphaProof 和 Harmonic 的 Aristotle 等确实在尝试形式化或混合搜索，但这不是主流，也不是头条成果的来源。他还指出，AI 证明目前多是在组合已有数学思想，尚未产生全新思想，这算不算“暴力”有争议，但更像人类数学家的组合，而非暴力求解器。

**「启示」** 作者的核心结论是：AI 数学成果主要来自自然语言中的证明发现与后续 Lean 验证，而非大规模候选枚举；暴力枚举解释之所以流行，部分是为了维护“AI 不可能有创造性洞察”的既有信念。

**标签**: `#AI mathematics`, `#Lean formalization`, `#LLM reasoning`, `#proof discovery`, `#AI capability debate`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [特朗普签署法案放宽美国电力设施建设监管](https://www.whitehouse.gov/fact-sheets/2026/12/fact-sheet-president-trump-signs-bipartisan-american-affordability-and-jobs-act-into-law/) ⭐️ 8.0/10

美国总统特朗普签署「两党减负与就业法案」，放宽发电站、输电网和管道等基础设施的建设与维护监管，缩短环境审查和许可时间，并原则上禁止后续政府干预已获批项目；数据中心运营商须承担全部输电费用。特朗普称此举将使美国赶上中国。

telegram · zaihuapd · 12月4日 01:20

**「背景」** 白宫将这项两党法案称为“历史性”审批改革，称缩短环境审查和许可时间旨在降低建设成本，并最多释放 1.5 万亿美元新投资。

**「影响」** 数据中心运营商须承担其项目触发的全部输电升级费用，这会推高其用电成本，并把电网升级成本从其他用户身上转移开。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.whitehouse.gov/releases/2026/12/president-trumps-historic-permitting-reform-legislation-will-lower-costs-unleash-american-energy-and-get-america-building-again/">President Trump’s Historic Permitting Reform Legislation Will Lower...</a></li>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-03/trump-signs-landmark-permitting-bill-in-victory-for-white-house">Trump Signs Permitting Bill to Speed Infrastructure... - Bloomberg</a></li>
<li><a href="https://www.nytimes.com/2026/11/16/climate/permitting-bill-data-centers-electricity-rates.html">Permitting Bill Would Charge Data Centers Billions for Power - The...</a></li>
<li><a href="https://time.com/article/2026/11/10/permitting-bill-data-centers/">Congress’s Permitting Bill Is a ‘Massive Giveaway’ to the AI Data ...</a></li>

</ul>
</details>

**标签**: `#US energy policy`, `#permitting reform`, `#electricity infrastructure`, `#data centers`, `#environmental regulation`

---

<a id="item-finance-news-2"></a>
### [CFTC 拟收紧预测市场激励与营销规则](https://www.cnbc.com/2026/12/03/cftc-prediction-markets-incentives-marketing.html) ⭐️ 7.0/10

美国商品期货交易委员会（CFTC）12 月 3 日提出新规，拟收紧预测市场的激励计划和营销行为，并开放公众评论。提案要求交易所的激励项目在实施前接受 CFTC 审查，同时限制含重大虚假陈述或宣称“衍生品交易适合所有人”的营销。

rss · CNBC Finance · 12月3日 19:08

**「背景」** CFTC 将预测市场的事件合约视为衍生品并主张拥有专属监管权，但已起诉这类平台的多个州认为，联邦监管体系不含各州对赌博业长期施加的消费者保护，因此主张体育类产品应归州管辖。

**「影响」** 若规则最终生效，Kalshi 和 Polymarket 等依赖奖励计划吸引用户的平台将新增上线前审查，并需对第三方代其投放的广告负责。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.coindesk.com/policy/2026/12/03/cftc-proposes-new-protections-for-retail-investors-as-it-embraces-prediction-markets">CFTC proposes new protections for retail investors as it embraces...</a></li>

</ul>
</details>

**标签**: `#prediction markets`, `#CFTC regulation`, `#retail trading`, `#marketing practices`, `#incentive programs`

---

<a id="item-finance-news-3"></a>
### [Coinbase 与 Blockchain.com 向特朗普媒体合计贷款 4.5 亿美元](https://www.cnbc.com/2026/12/03/trump-media-coinbase-blockchain-crypto-loans.html) ⭐️ 7.0/10

据证券文件，特朗普媒体科技集团从 Coinbase 子公司和 Blockchain.com 关联公司合计借款 4.5 亿美元，并以比特币作抵押，用于应对 11 月 30 日到期的近 9 亿美元债务赎回；这两家加密公司均是 2026 年中期选举的主要政治捐款者。

rss · CNBC Finance · 12月3日 16:13

**「背景」** 这笔债务源自公司 2025 年 5 月为比特币战略融资约 24 亿美元时发行的 10 亿美元可转换成公司股票的债务；该债务原定 2028 年 5 月到期，但投资者可在 11 月 30 日要求提前赎回，最终 8.835 亿美元全部选择赎回。

**「影响」** 对特朗普媒体而言，新贷款把原本无需定期付息的债务换成需付息、以比特币抵押的借款；若公司未能还款，部分抵押比特币将面临风险。

**标签**: `#Trump Media`, `#crypto lending`, `#campaign finance`, `#regulatory policy`, `#corporate finance`

---

<a id="item-finance-news-4"></a>
### [福特因排气系统缺陷全球召回近 80 万辆汽车](https://weibo.com/1642634100/RugL85SYQ) ⭐️ 7.0/10

福特宣布在全球召回近 80 万辆汽车，其中美国约 70.4 万辆，原因是催化器部件可能开裂，导致含一氧化碳的废气在发动机怠速时进入车厢。召回涉及搭载 1.5 升发动机的部分 2020 至 2022 款锐际和 2021 至 2024 款烈马运动版；美国国家公路交通安全管理局称，福特已获悉两起可能与该缺陷有关的死亡案例。

telegram · zaihuapd · 12月3日 15:35

**「背景」** 美国国家公路交通安全管理局（NHTSA）负责监督车辆安全召回，并表示这一缺陷是通过其监管工作发现的。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nhtsa.gov/press-releases/ford-recall-carbon-monoxide-risk">Recall: Ford Escape, Bronco Sport | Carbon Monoxide Risk | NHTSA</a></li>

</ul>
</details>

**标签**: `#Ford`, `#vehicle recall`, `#safety defect`, `#NHTSA`, `#automotive`

---
---
layout: default
title: "Horizon Summary: 2026-12-25 (ZH)"
date: 2026-12-25
lang: zh
---

> 从 31 条内容中筛选出 8 条重要资讯。

---

**科技新闻**
1. [上游 anacron 被曝后门，影响特定版本与发行版](#item-tech-news-1) ⭐️ 8.0/10
2. [AirDrop 零点击利用链：TLS 漏洞叠加 PDF 与沙箱逃逸](#item-tech-news-2) ⭐️ 8.0/10
3. [腾讯混元开源 Hy4.1 flash，强化电脑操作](#item-tech-news-3) ⭐️ 8.0/10
4. [荷兰法院命令 Meta 停止销售智能眼镜](#item-tech-news-4) ⭐️ 7.0/10
5. [Arm Hackintosh 获 AMD RDNA3 自定义 Metal 驱动](#item-tech-news-5) ⭐️ 7.0/10
6. [黄仁勋称英伟达将转型为前沿 AI 模型公司](#item-tech-news-6) ⭐️ 7.0/10
7. [微软计划为 Windows 11 引入原生 NVMe 驱动](#item-tech-news-7) ⭐️ 7.0/10

**财经新闻**
1. [路透社：追觅搁置 2027 年赴港 IPO，转向京东纾困](#item-finance-news-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [上游 anacron 被曝后门，影响特定版本与发行版](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

oss-security 邮件列表报告称，上游 anacron 自 2025 年 12 月起被植入后门，相关代码影响 2.3-46 至 2.3-53 版本。评论者根据发行版软件包信息指出，Debian stable 不受影响（trixie 仅为 2.3-43），但 Debian testing/sid、Ubuntu 26.10 和 Kali Linux 曾提供受影响版本。讨论还称该后门从 /tmp 读取载荷，属于本地权限提升，而非远程直接利用。

hackernews · amlweems · 12月24日 19:48 · [社区讨论](https://news.ycombinator.com/item?id=51041924)

**「背景」** anacron 是 cron 的补充工具，主要用于不常开机的桌面和笔记本，按周期补跑错过的任务。oss-security 披露的 Debian 软件包审计结果显示，上游 anacron 2.3-46 至 2.3-53 被植入后门，可让攻击者以 root 运行一个匹配特定 SHA-256 的 4KB 载荷。Debian 稳定版 trixie 仅提供 2.3-43，因此不受影响；但 Ubuntu 26.10、Kali 以及 Debian testing/sid 曾发布受影响版本。

**「受影响范围与排查建议」** 据评论者 dathery 与 shmulc 的说法，Debian 稳定版不受影响（trixie 仅为 2.3-43），但 Ubuntu 26.10 和 Kali 已发布受影响版本，且 Ubuntu 26.10 桌面版默认安装 anacron，这些用户需要确认并升级到修复版本。shmulc 还提醒，按 4096 字节大小在 /tmp 中查找残留文件会漏检：anacron 会为文件加上邮件头，使其约为 4300 字节，应改用其给出的特征字符串执行 grep 搜索 /tmp/anacron-\*。

**「社区讨论」** 有评论者质疑，为何一个老旧稳定包会合并这种没有实际价值的大改动，并担心审查只是走过场；也有人追问攻击目标为何仅限于本地提权。另有评论者实测称，anacron 会给 /tmp 中的载荷加上邮件头，文件约 4300 字节，因此按 4096 字节查找会漏掉，并给出了基于 Message-ID 的 grep 检查方法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/24/12">oss - security - backdoor in upstream anacron since Dec 2025</a></li>

</ul>
</details>

**标签**: `#open-source supply-chain`, `#security backdoor`, `#anacron`, `#Linux packaging`, `#local privilege escalation`

---

<a id="item-tech-news-2"></a>
### [AirDrop 零点击利用链：TLS 漏洞叠加 PDF 与沙箱逃逸](https://calif.io/research/airdrop) ⭐️ 8.0/10

一篇安全研究文章描述了一条针对 iOS AirDrop 的零点击（0-click）利用链：它把 TLS 漏洞与 PDF 查看器漏洞结合起来，并据称还包含一个沙箱逃逸，从而无需用户交互即可完成攻击。所给材料将其定位为完整利用链，但未说明受影响 iOS 版本、披露时间线，也未说明 Apple 是否已修复。对 iOS 用户而言，这意味着 AirDrop 的自动接收路径被视为攻击面；在获得补丁或缓解措施前，应将其视为尚未确认修复的风险。

hackernews · tech234a · 12月24日 21:42 · [社区讨论](https://news.ycombinator.com/item?id=51043148)

**「背景」** 这项链条的前提是 AirDrop 对发送方身份的 TLS 校验：研究页面称，TLS 缺陷可让一台笔记本电脑冒充手机主人，从而使 AirDrop 接受并自动打开随后发送的 PDF。也就是说，攻击者先绕过 AirDrop 的信任判断，再把 PDF 阅读器漏洞等后续环节串成完整的 0-click 利用链。

**「实际影响」** 对 iOS 用户而言，这条五阶段链可从 AirDrop 身份冒充一路走到内核代码执行，意味着无需用户点击即可触发文件接收与打开流程。评论指出 Lockdown Mode 会阻止自动接收并改为先询问，但伪造身份仍然有效，因此它只是部分缓解；在确认修复前，开启该模式并谨慎处理异常 AirDrop 请求是现实可行的降低风险措施。

**「社区讨论」** 评论者最关注 PDF 查看器为何反复成为 iOS 攻击面，有人认为应把查看器或相关库放入沙箱；也有人指出 PDF 漏洞并非 iOS 独有，但与 AirDrop 漏洞组合后后果尤其严重。另有评论提到 Lockdown Mode 会阻止自动接收文件、改为先询问，但伪造身份仍可能生效，并质疑研究者是否已把包括沙箱逃逸在内的三个 iOS 漏洞报告给 Apple。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://calif.io/research/airdrop">A full 0 - click AirDrop chain from a TLS bug , plus a second attack...</a></li>
<li><a href="https://calif.io/research/airdrop">A full 0 - click AirDrop chain from a TLS bug, plus a second attack...</a></li>

</ul>
</details>

**标签**: `#security`, `#iOS`, `#AirDrop`, `#exploit-chain`, `#TLS`

---

<a id="item-tech-news-3"></a>
### [腾讯混元开源 Hy4.1 flash，强化电脑操作](https://mp.weixin.qq.com/s?src=11&amp;amp;timestamp=1798096080&amp;amp;ver=7167) ⭐️ 8.0/10

12 月 24 日，腾讯 Hy 团队发布并开源 Hy4.1 flash，这是一款总参数 2200 亿、每个 token 仅激活 120 亿的 MoE 模型，支持图文输入和 100 万 token 上下文。腾讯称其在 OSWorld 2.1 上的任务成功率为 74.9%，较 Hy4 flash 提升 6.8 个百分点，重点补强办公、前端开发和电脑操作能力。定价与 Hy4 flash 持平；旗舰 Hy4 同步更新，腾讯称其减少过度思考、更省 token，价格不变。

telegram · zaihuapd · 12月24日 07:34

**「OSWorld 2.1 基准是什么」** OSWorld 2.1 是 XLANG Lab 推出的计算机使用智能体基准，也是 OSWorld 2.0 的当前版本；它通过 108 个长流程工作流，评测智能体在日常生活和专业工作场景中操作电脑的能力。

**「对开发者的影响」** 对开发者来说，Hy4.1 flash 的权重已在 Hugging Face 和 GitHub 开放，也可通过 OpenRouter 调用，因此既能自托管，也能按 API 计费接入；它每个 token 仅激活 120 亿参数，支持 100 万 token 上下文和图文输入，适合长文档处理与电脑操作类智能体。模型还允许开启或关闭推理模式，接入时需按任务在延迟与推理开销之间取舍；但 2200 亿总参数（含 640 亿 Engram 参数）意味着自托管的显存与存储门槛仍明显高于激活参数量所暗示的水平。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://snorkel.ai/osworld-2-1-long-horizon-computer-use-evaluation/">OSWorld 2 . 1 : Long-Horizon Computer - Use Benchmark | Snorkel AI</a></li>
<li><a href="https://github.com/Tencent-Hunyuan/Hy4.1-flash">GitHub - Tencent - Hunyuan / Hy 4 . 1 - flash · GitHub</a></li>
<li><a href="https://huggingface.co/tencent/Hy4.1-flash">tencent / Hy 4 . 1 - flash · Hugging Face</a></li>
<li><a href="https://openrouter.ai/tencent/hy4.1-flash">Hy 4 . 1 flash - API Pricing &amp; Providers | OpenRouter</a></li>

</ul>
</details>

**标签**: `#Tencent Hunyuan`, `#open-source LLM`, `#multimodal models`, `#computer-use agents`, `#mixture-of-experts`

---

<a id="item-tech-news-4"></a>
### [荷兰法院命令 Meta 停止销售智能眼镜](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 7.0/10

据路透社报道，荷兰一家法院已命令 Meta 停止在荷兰销售智能眼镜。该命令直接针对 Meta 在荷兰的智能眼镜销售，但现有信息未披露涉及的具体型号、生效时间，以及 Meta 是否会上诉或已作出回应。

hackernews · jacquesm · 12月24日 11:23 · [社区讨论](https://news.ycombinator.com/item?id=51036098)

**「背景」** Meta 自 2021 年起与 Ray-Ban 合作销售智能眼镜，并与 Oakley 合作生产同类产品；半岛电视台援引美联社数据称，其 AI 智能眼镜去年销量超过 700 万副。这类产品把摄像头和 AI 功能集成进日常眼镜外观，使旁人难以判断是否正在被拍摄，这也构成荷兰法院此次隐私争议的直接背景。

**「影响」** 裁决立即生效，荷兰境内的零售商和销售渠道不能再销售涉事 Meta 智能眼镜，当地消费者通过正规渠道购买该产品的途径因此被切断。现有信息只涉及销售禁令，并未表明已售设备的使用被禁止。

**「社区讨论」** 评论中，有人引用法官理由称，允许日常佩戴 Meta 眼镜会让旁观者不得不分辨普通眼镜与 Meta 眼镜，并寻找录制指示灯；也有人质疑，商店监控和口袋里的手机摄像头同样普遍，为何智能眼镜被单独限制。另有评论者指出，荷兰法律对秘密拍摄陌生人及未经同意发布影像已有刑事责任和民事责任规定，并提到诉讼也涉及眼镜集团 Luxottica 和雷朋品牌。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/24/dutch-court-meta-halt-sales-smart-glasses-netherlands.html">Dutch court orders Meta to halt sales of smart glasses in...</a></li>
<li><a href="https://www.aljazeera.com/news/2026/12/24/dutch-court-orders-meta-to-halt-sales-of-smart-glasses-over-privacy-fears">Dutch court orders Meta to halt sales of smart glasses over privacy ...</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/24/netherlands-dutch-court-bans-meta-smart-glasses-sales-privacy-concerns">Dutch court bans sale of Meta smart glasses over... | The Guardian</a></li>
<li><a href="https://www.thefirewall.eu/en/articles/offlimits-en-the-firewall-winnen-kort-geding-rechter-verbiedt-meta-bril-per-direct">Offlimits and The Firewall Win: Judge Bans Meta Glasses Effective...</a></li>

</ul>
</details>

**标签**: `#privacy`, `#smart glasses`, `#Meta`, `#regulation`, `#wearable computing`

---

<a id="item-tech-news-5"></a>
### [Arm Hackintosh 获 AMD RDNA3 自定义 Metal 驱动](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 7.0/10

Jeff Geerling 记录了一套基于 Arm 的 Hackintosh 方案，并为 AMD RDNA3 GPU 编写了自定义 Metal 驱动。这展示了在 Arm 硬件上运行 macOS 并让 AMD 独立显卡参与图形加速的技术路径，属于 Hackintosh 实验而非苹果官方支持配置。现有公开信息未说明该驱动的性能、稳定性或面向普通用户的发布计划。

hackernews · trollied · 12月24日 15:42 · [社区讨论](https://news.ycombinator.com/item?id=51039008)

**「背景」** 这条路线建立在已有的 Arm 版 macOS 移植工作上：Geerling 的 macos-on-ampere 项目说明，System76 Thelio Astra（128 核 Ampere Altra Max）上运行的是基于 Project Malum 的 macOS 27，而 Project Malum 原本用于把 macOS 27 带到 Raspberry Pi 5。Windfall 则是该项目中让 AMD 独显承担 Metal 桌面渲染和应用 GPU 工作的驱动。

**「对开发者的实际影响」** 对于希望在非 Apple 的 Arm 硬件上运行 macOS 的开发者和爱好者来说，图形加速将依赖第三方为 AMD RDNA3 编写的 Metal 驱动，而不是 Apple 的官方支持；目前演示复盖 Thelio Astra 工作站和 Raspberry Pi 5 启动 macOS，但 GPU 功能与兼容性仍需按具体配置自行验证。

**「社区讨论」** 评论者认为，在苹果转向自研 Arm 芯片并放弃 Intel 支持的背景下，这类项目让 Hackintosh 得以延续，但也有人指出成本可能比过去更高；steelbrain 则建议用其 metal2vulkan 一致性测试套件检验该驱动的兼容性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/geerlingguy/macos-on-ampere">GitHub - geerlingguy/macos-on-ampere: macOS on Ampere Arm ...</a></li>
<li><a href="https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/">An Arm Hackintosh with a Metal driver for AMD RDNA 3 GPUs</a></li>
<li><a href="https://www.youtube.com/watch?v=0pWoH1fNruA">The Hackintosh is BACK (and it&#x27;s on Arm ) - YouTube</a></li>

</ul>
</details>

**标签**: `#Hackintosh`, `#ARM`, `#GPU drivers`, `#Metal`, `#AMD RDNA3`

---

<a id="item-tech-news-6"></a>
### [黄仁勋称英伟达将转型为前沿 AI 模型公司](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda) ⭐️ 7.0/10

据该条目，黄仁勋表示英伟达将成为一家“前沿 AI 模型公司”，这意味着这家 GPU 供应商会与 OpenAI、Anthropic 等采购其芯片的模型厂商在模型层面直接竞争。社区讨论中引述的说法还包括芯片“只租不卖”的硬件订阅模式，以及“在存在疑问的环节保留技术所有权”的供应链控制思路。需要说明的是，该条目只提供标题和评论，没有英伟达公告原文，也没有具体模型、发布时间表或适用范围，因此这仍是一项表态，而不是已经交付的能力。

hackernews · theanonymousone · 12月24日 11:33 · [社区讨论](https://news.ycombinator.com/item?id=51036170)

**「背景」** 英伟达此前主要向 OpenAI、Anthropic 及云厂商等客户提供 GPU 与 AI 系统，自身并不以发布前沿基础模型为核心业务。所谓“前沿 AI 模型公司”，通常指像 OpenAI、Anthropic 那样自行训练并发布顶级通用模型；若英伟达转向这一角色，就会同时成为其芯片客户的模型竞争对手。当前条目只有黄仁勋相关表态的转述和社区讨论，尚无完整公告细节，因此这一战略变化的范围与时间表仍不明确。

**「采购模式变化」** 对英伟达客户而言，最直接的变化是：在用途或信任存疑的场景，芯片将不再出售而是出租，采购团队需按订阅或租赁而非资产购买来评估成本与退出条款。目前披露未说明适用客户范围、租赁期限和价格，因此现有采购计划不宜据此立即调整。

**「社区讨论」** 评论者提出两点具体担忧：一是英伟达会与现有客户形成渠道冲突，并以 3dfx 被收购的结局作类比，同时认为 OpenAI 等厂商自研 GPU 和 ASIC 可能正是英伟达先行动的原因；二是若面向机器人推理，工厂出于延迟、安全与断网续运的考虑，会倾向于在本地部署推理硬件而非依赖云端。另有评论认为最大障碍是人才——顶尖模型训练者多受 AI 安全理念影响，未必认同英伟达，也有人把订阅模式解读为将芯片追踪的监管压力转化为新增长引擎。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda">Huang: Nvidia Will Now Be a Frontier AI Model Company</a></li>
<li><a href="https://www.winzheng.com/en/article/nvidia-frontier-ai-model-company-huang-reinstatement-chip-re">Jensen Huang&#x27;s First Public Remarks Since Reinstatement ...</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#frontier AI models`, `#hardware-as-a-service`, `#AI industry competition`, `#robotics`

---

<a id="item-tech-news-7"></a>
### [微软计划为 Windows 11 引入原生 NVMe 驱动](https://www.windowslatest.com/2026/12/24/windows-11-to-get-a-free-ssd-speed-boost-with-a-native-nvme-driver-that-made-reads-34-faster-in-microsofts-windows-server-tests/) ⭐️ 7.0/10

微软计划将原生 NVMe 驱动引入消费版 Windows 11。该驱动在读写时可跳过 SCSI 命令转换；在配备四块企业级 SSD 的服务器 4 KB 读取测试中，每秒读取次数从约 1000 万增至 1340 万，提升约 34%。微软 8 月称目标是年内进入预览版，Windows Latest 了解到更多预览版可能在 2027 年 1 月支持，若延迟则为 2 月；报道未给出消费级设备上的实测收益。

telegram · zaihuapd · 12月25日 01:28

**「背景」** 微软的原生 NVMe 驱动此前已随 Windows Server 2025 提供，其读写路径可绕过 SCSI 命令转换，这也是服务器测试中读取性能提升的来源。2025 年 12 月已有用户将该驱动移植到 Windows 11 进行测试，并报告随机工作负载性能提升；此次消息意味着微软计划把这一驱动正式引入消费版 Windows 11。

**「影响」** 对使用 NVMe SSD 的 Windows 11 用户，潜在收益是绕过 SCSI 命令转换并降低存储路径开销；外部报道还称原生驱动可减少每次 I/O 的 CPU 周期，但 34% 的读取提升目前仅来自四块企业级 SSD 的服务器 4 KB 测试，消费级收益尚未验证。由于更多预览版可能要到 2027 年 1 月、延迟则到 2 月才支持，普通用户短期内仍无法获得这一驱动带来的优化。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tomshardware.com/pc-components/ssds/new-windows-native-nvme-driver-benchmarks-reveal-transformative-performance-gains-up-to-64-89-percent-lightning-fast-random-reads-and-breakthrough-cpu-efficiency">New Windows-native NVMe driver benchmarks reveal ...</a></li>
<li><a href="https://www.tomshardware.com/pc-components/ssds/windows-11-rockets-ssd-performance-to-new-heights-with-hacked-native-nvme-driver-up-to-85-percent-higher-random-workload-performance-in-some-tests">Windows 11 rockets SSD performance to new heights with hacked ...</a></li>
<li><a href="https://wccftech.com/microsoft-is-bringing-native-nvme-support-to-windows-11-promising-faster-ssd-performance-lower-cpu-overhead-and-better-slc-caching/">Microsoft Is Bringing Native NVMe Support to Windows 11 , Promising...</a></li>

</ul>
</details>

**标签**: `#Windows 11`, `#NVMe`, `#storage performance`, `#Microsoft`, `#drivers`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [路透社：追觅搁置 2027 年赴港 IPO，转向京东纾困](https://www.reuters.com/business/retail-consumer/how-chinas-dreame-went-2-billion-state-pledges-bailout-2026-12-24) ⭐️ 8.0/10

路透社援引约 20 名知情人士称，追觅已搁置 2027 年赴港 IPO 计划；其关联的 29 只基金中有 23 只获地方政府参投，累计承诺出资 142 亿元，但在今年 6 月地方基金审批收紧后融资受阻，最终转向京东纾困。内部软件显示，追觅员工四个月内减少约 1 万人至 1.3 万人，卫星、造车和航空业务已陆续关停。

telegram · zaihuapd · 12月24日 10:17

**「背景」** 追觅此前主要依靠地方政府出资参与的基金获得资金，这些基金累计承诺出资 142 亿元，用于孵化 80 余家初创企业；今年 6 月这类基金的审批收紧后，追觅的外部资金支持受阻，随后出现业务关停并转向京东纾困。

**「影响」** 追觅关停卫星、造车和航空业务并大幅减员，直接影响其员工和向其追债的债权人；京东注资并折价接手库存，成为其缓解阶段性资金压力的外部支撑。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://finance.ifeng.com/c/8z4FVWl8mVG">京 东 出手救 追 觅 ：注 资 之外，还折价接手库存_凤凰网</a></li>
<li><a href="https://www.ithome.com/1/045/808.htm">京 东 集团宣布向 追 觅 科技注 资 - IT之家</a></li>

</ul>
</details>

**标签**: `#追觅`, `#地方国资`, `#IPO`, `#裁员`, `#京东纾困`

---
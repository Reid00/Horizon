---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: zh
---

> 从 35 条内容中筛选出 12 条重要资讯。

---

**科技新闻**
1. [美五机构呼吁加速后量子密码迁移，NIST 设 2027 年禁用期限](#item-tech-news-1) ⭐️ 8.0/10
2. [Ladybird 独立浏览器引擎发布 Windows Alpha](#item-tech-news-2) ⭐️ 7.0/10
3. [USB-C 的隐藏复杂度与失效模式](#item-tech-news-3) ⭐️ 7.0/10
4. [终端指纹识别：转义序列与响应延迟](#item-tech-news-4) ⭐️ 7.0/10
5. [Qwen 发布 Qwen-Image-3.5 图像生成与编辑模型](#item-tech-news-5) ⭐️ 7.0/10
6. [小米发布 Xiaomi-Robotics-2 具身模型，称可连续作业 20 小时](#item-tech-news-6) ⭐️ 7.0/10
7. [中国 L2 组合驾驶辅助首个强制国标 2027 年实施](#item-tech-news-7) ⭐️ 7.0/10
8. [开源工具 nv-uefi-unlocker 称可解锁 RTX 40 系核心](#item-tech-news-8) ⭐️ 7.0/10

**财经新闻**
1. [美联储纪要：预计进一步加息，部分官员对更大幅度持开放态度](#item-finance-news-1) ⭐️ 9.0/10
2. [市场监管总局发布外卖补贴规范十条](#item-finance-news-2) ⭐️ 8.0/10
3. [工信部、市场监管总局赴比亚迪、赛力斯等企业督导优化账期管理](#item-finance-news-3) ⭐️ 7.0/10
4. [报道：三星向苹果提出移动 DRAM 涨价约 30%，一季度合约价最高环比涨 21%](#item-finance-news-4) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [美五机构呼吁加速后量子密码迁移，NIST 设 2027 年禁用期限](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) ⭐️ 8.0/10

美国国家安全局等五家机构 12 月 30 日发布联合声明，呼吁加快向后量子密码迁移；NIST 同日更新指南，将小于 384 位的椭圆曲线算法列为已弃用，并规定 2027 年 12 月 31 日后禁用，影响依赖这些算法的软件、硬件和安全系统。声明点名 DSA、已弃用的 Diffie-Hellman 组、配对密码以及 P-256、Ed25519 等椭圆曲线算法，称前三类最脆弱、需立即缓解。指南还说 RSA 等算法在 2028 年底后弃用，并拟在 2032 年底后全面禁用。

telegram · zaihuapd · 12月31日 01:54

**「背景」** 后量子密码指设计为能抵御未来量子计算机攻击的公钥密码；目前广泛部署的 RSA、DSA 和椭圆曲线算法则依赖经典计算机难以求解的数学问题。NIST 指南把“弃用”和“禁用”分开：前者意味着不应再用于新系统，后者是在指定日期后停止使用，这一区别决定了迁移时间表如何落地。

**「受影响系统的迁移压力」** 对仍在使用 P-256、Ed25519 等小于 384 位椭圆曲线的系统——包括 TLS 证书、SSH 密钥、代码签名与设备固件——NIST 已将其状态定为“现已弃用”，并在 2027 年 12 月 31 日后禁用，运维方需在此之前完成密码资产清点与算法替换。同一份指南还规定，使用 FIPS 186 型参数的有限域 Diffie-Hellman 与 MQV 已被禁止使用，这类配置应优先排查。

**「社区讨论」** 在 Hacker News 讨论中，有评论者认为这份声明信息量有限，真正的新变化是要求彻底迁移到后量子算法、而不只是换用更大曲线，并猜测 1 月中旬会有更具体公告；也有人质疑把 RSA 和 P-384 以上曲线的弃用排到 2028 年底是否过长。另有非密码专业用户追问当前 SSH 密钥和 JWT 应改用哪些算法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://csrc.nist.gov/projects/crypto-transitions">Cryptographic Algorithm Transitions | CSRC</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#NIST`, `#cybersecurity policy`, `#cryptography`, `#software migration`

---

<a id="item-tech-news-2"></a>
### [Ladybird 独立浏览器引擎发布 Windows Alpha](https://ladybird.org/posts/windows-alpha/) ⭐️ 7.0/10

Ladybird 项目宣布，其独立浏览器引擎现已提供 Windows Alpha 版，Windows 用户可试用。现有信息只确认了平台为 Windows、阶段为 Alpha，未披露版本号、系统要求或与其他平台版本的功能差异。

hackernews · frabjoused · 12月30日 16:50 · [社区讨论](https://news.ycombinator.com/item?id=51120999)

**「背景」** Ladybird 是一个从零编写的独立浏览器引擎，不基于 Chromium。此次发布的是 Windows alpha，即该引擎面向 Windows 平台的早期测试版本；此前已有社区用户在 macOS 上试用过它。

**「影响」** 对评估非 Chromium 嵌入方案的开发者来说，Windows Alpha 增加了可测试的平台；但 Alpha 阶段意味着，在用于生产或依赖其长期稳定性前，需要自行验证站点兼容性和资源占用。

**「社区讨论」** 评论者最看好其嵌入潜力，有人称它是首个适合嵌入的非 Chromium 引擎，并已将其用作终端图形框架的渲染后端；也有人报告在 macOS 上部分 Canvas 和 WASM 场景比 Chrome 慢。另有用户给出空载约 112MB、打开多个重站点约 1.5GB 的内存数据，并称关闭重站点后内存会明显回落。

**标签**: `#browser-engine`, `#ladybird`, `#windows`, `#open-source`, `#web-platform`

---

<a id="item-tech-news-3"></a>
### [USB-C 的隐藏复杂度与失效模式](https://chuck.is/usb-c/) ⭐️ 7.0/10

这篇解释性长文梳理 USB-C 的隐藏复杂度和常见失效模式，重点不在发布新标准或新产品，而在说明接口统一后问题如何转移到线缆、充电器和设备协商层面。配套的 Hacker News 讨论补充了实际案例：有评论者称部分廉价 USB-C 设备无法从符合 PD 规范的充电器取电，问题被指与两个电阻的配置有关，并可用短 USB-A 转 USB-C 线绕过。讨论还提到 whatcable（macOS）和 usbeehive（Linux，Rust）等工具，用于在插线后判断线缆能力。

hackernews · speckx · 12月30日 17:21 · [社区讨论](https://news.ycombinator.com/item?id=51121362)

**「背景：CC 电阻与供电协商」** USB-C 的供电并非插上即通：充电器需要先在 CC 引脚检测到 5.1 kΩ 下拉电阻，才会输出 5 V；缺少该电阻的设备在 C-to-C 连接中会被当作未插入。PD 协商期间，CC 引脚上的电阻与 emarker 仍需持续参与，因此线缆、端口或充电器任一侧不合规，都可能造成无供电或静默失败。

**「影响」** 对想统一用 USB-C 的用户，实际影响是接口形状不再足以判断线缆或充电器是否支持所需功率与数据能力，需借助 whatcable、usbeehive 这类工具，或保留 USB-A 转 USB-C 的兼容方案。

**「社区讨论」** 评论者对 USB-C 的体验并不一致：at1as 认为统一接口只是把明显的物理不兼容换成了更难定位的静默失败，jwr 则报告部分廉价 USB-C 设备无法由合规 PD 充电器供电、只能用 USB-A 转 USB-C 绕过。blfr 的相反体验是，经过逐件研究后可以真正统一到 USB-C，并认为这是欧盟带来的第二项实际好处。

<details><summary>参考链接</summary>
<ul>
<li>All About USB-C: Resistors And Emarkers | Hackaday</li>
<li>USB-C CC Resistors: Why Your Board Gets No Power From a C-to-C Cable</li>
<li>All About USB-C: Power Delivery | Hackaday</li>

</ul>
</details>

**标签**: `#usb-c`, `#hardware`, `#standards`, `#consumer-electronics`, `#cables`

---

<a id="item-tech-news-4"></a>
### [终端指纹识别：转义序列与响应延迟](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 7.0/10

这场 40C3 演讲考察终端模拟器如何通过精心构造的转义序列和细微行为特征被指纹识别，涉及 Unicode 字符宽度测量、光标位置报告（CPR）响应延迟等信号。演讲将终端指纹识别与隐私和安全风险联系起来，说明即使终端不主动声明型号，也可能被推断出所用软件。现有材料未提供完整的可复现测量数据，也未说明指纹识别代码是否会公开。

hackernews · ryan-c · 12月30日 13:37 · [社区讨论](https://news.ycombinator.com/item?id=51118740)

**「背景」** 终端模拟器是在其他显示架构中模拟视频终端的程序，通常用来承载 shell 和 TUI 工具。它需要解析应用程序发来的转义序列并回写光标位置等状态；不同实现对同一查询的响应内容和延迟可能不同，这构成了此次演讲所讨论的终端指纹识别基础。

**「影响」** 对需要连接不可信主机的用户而言，终端对转义序列的自动响应会泄露模拟器类型等环境特征，使远端无需用户交互即可完成指纹识别；这类探测通常不会触发明显提示，用户也难以逐项关闭。实际缓解手段有限，较稳妥的做法是避免让终端直接处理不可信输出，终端开发者则应重新评估自动探测与响应行为的必要性。

**「社区讨论」** 评论中，jquast 报告其多年研究可用独特的 Unicode 宽度测量和 CPR 自动响应延迟识别不自报身份的终端；nuc1e0n 则认为依赖启发式自动检测 256 色或 24 位色并不可靠，且更像隐私侵犯，主张直接询问用户。Bender 还询问演讲中的客户端泄露演示所用指纹代码是否会公开。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Terminal_emulator">Terminal emulator - Wikipedia</a></li>
<li><a href="https://news.ycombinator.com/item?id=51118740">Fingerprinting the Terminally Online: Lies, Damned... | Hacker News</a></li>
<li><a href="https://unix.stackexchange.com/questions/15101/how-to-avoid-escape-sequence-attacks-in-terminals/15102">security - How to avoid escape sequence attacks in terminals ?</a></li>

</ul>
</details>

**标签**: `#terminal fingerprinting`, `#escape sequences`, `#privacy`, `#terminal emulators`, `#security`

---

<a id="item-tech-news-5"></a>
### [Qwen 发布 Qwen-Image-3.5 图像生成与编辑模型](https://x.com/Alibaba_Qwen/status/2138184689110405281) ⭐️ 7.0/10

Qwen 于 12 月 30 日发布 Qwen-Image-3.5 图像生成与编辑模型，面向需要文生图、图生图和多轮编辑的用户；官方称其经过 100 轮以上编辑仍保持像素级一致，可参考最多 10 张图片，并原生输出 RGBA 透明图像、支持数十种语言渲染。价格按张计：输入每张 0.008 美元，1K 与 2K 同价；输出 1K 每张 0.012 美元，2K 每张 0.024 美元。上述能力与一致性指标均为 Qwen 的发布声明，当前来源只是简短公告，尚无独立验证或更详细的技术说明。

telegram · zaihuapd · 12月30日 09:56

**「背景」** 多轮图像编辑的核心要求是：每次修改后，未编辑区域仍要与上一轮保持一致，否则连续调整会累积偏移。透明通道输出和多语言文字渲染还会额外考验模型对图层与字形的控制能力。

**「对开发者的成本与流程影响」** 按 Qwen 公布的价格，输入图 1K 与 2K 同为每张 0.008 美元，但输出 1K 为每张 0.012 美元、2K 为每张 0.024 美元，批量生成 2K 结果的输出成本是 1K 的两倍。原生 RGBA 透明输出可让下游流程直接处理四通道文件，无需再单独执行背景移除步骤。

<details><summary>参考链接</summary>
<ul>
<li>Qwen Image 3.5: Price, Access and the 100-Edit Claim</li>
<li>Alibaba Qwen Releases Qwen-Image-3.5 for 100+ Round Image Editing - MarkTechPost</li>

</ul>
</details>

**标签**: `#Qwen`, `#image generation`, `#image editing`, `#multimodal AI`, `#model release`

---

<a id="item-tech-news-6"></a>
### [小米发布 Xiaomi-Robotics-2 具身模型，称可连续作业 20 小时](https://t.cj.sina.com.cn/articles/view/5953466493/162dab07d06101j00g) ⭐️ 7.0/10

小米发布具身模型 Xiaomi-Robotics-2，称其是国内首个“真实场景开箱即用”的具身模型，并在 48 项开放任务评测中取得 78.1% 的平均任务进度和 54.2% 的成功率。小米称，在小米汽车工厂拆料箱工位，该模型驱动两台机器人连续 20 小时自主作业，折叠 3,294 个料箱。公司还表示，用五分之一微调数据即可达到上一代使用全量数据的表现，并计划开源模型、提供 API 服务。上述指标及“国内首个”等说法均来自小米，经新浪财经转述，尚无独立验证或技术细节。

telegram · zaihuapd · 12月30日 11:40

**「背景」** 在具身模型部署中，微调数据量会影响训练成本和适配新任务的速度。小米称 Xiaomi-Robotics-2 仅用五分之一微调数据即可达到上一代使用全量数据的表现，但来源未说明上一代型号、数据规模和评测条件，这一数据效率主张仍需独立验证。

**「对开发者的实际影响」** 对开发者来说，最直接的影响是微调成本：小米称新模型只需上一代五分之一的微调数据即可达到同等表现，如果这一点在开源版本中成立，那么把模型迁移到新工位时，数据采集与标注的投入会明显下降。但 48 项任务 54.2% 的成功率说明它还不能无人值守地完成通用任务，工厂里连续 20 小时的作业仍限定在拆料箱这类单一工位；模型开源与 API 目前只是计划，开发者暂时无法复现或接入。此前小米已开源首代具身模型 Robotics-0，并披露 Robotics-1 的预训练使用 10 万小时、覆盖 1,700 多个场景的数据，因此 Robotics-2 的实际可用性还需等权重与接口放出后验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="http://robotics.xiaomi.com/xiaomi-robotics-1.html">Robotics @ XIAOMI</a></li>
<li><a href="https://aisharenet.com/xiaomi-robotics-0/">Xiaomi - Robotics -0 - 小 米 开源的首代 具 身 智能大 模 型 | AI分享圈</a></li>

</ul>
</details>

**标签**: `#具身智能`, `#机器人`, `#小米`, `#模型发布`, `#开源`

---

<a id="item-tech-news-7"></a>
### [中国 L2 组合驾驶辅助首个强制国标 2027 年实施](https://www.cs.com.cn/ssgs/cj2020/2026/12/30/detail_2026123010062992.html) ⭐️ 7.0/10

市场监管总局 12 月 30 日宣布，《智能网联汽车 组合驾驶辅助系统安全要求》（GB 47955—2026）作为我国 L2 级组合驾驶辅助首个强制性国家标准，将于 2027 年 1 月 1 日起实施。标准按功能分为基础单车道、基础多车道和领航驾驶辅助三类，并对驾驶员状态检测、人机交互及驾驶员与系统的责任边界提出明确要求。试验场景覆盖施工区域识别与响应、环岛通行等国内典型道路场景，同时规定了数据记录要求。

telegram · zaihuapd · 12月30日 13:38

**「背景」** 组合驾驶辅助即 L2 级功能，指系统同时承担转向与加减速控制，但驾驶员仍需持续监控道路并随时接管，因此驾驶员状态监测与责任划分一直是这类功能落地的关键争议点。在中国标准体系中，强制性国标（GB）与推荐性国标（GB/T）约束力不同，此次编号为 GB 47955—2026 的标准是 L2 组合驾驶辅助领域首个强制性国标，此前相关要求并不具备强制效力。

**「影响」** 对在中国市场提供 L2 组合驾驶辅助的车企和供应商而言，2027 年 1 月 1 日后的产品合规需覆盖功能分类、驾驶员状态检测、人机交互、典型场景测试和数据记录，测试与验证范围将随之扩大。相关团队需要提前把施工区域、环岛等场景纳入验收用例，并确保数据记录能力符合标准要求。

**标签**: `#autonomous driving`, `#L2 assistance`, `#automotive standards`, `#vehicle safety`, `#regulation`

---

<a id="item-tech-news-8"></a>
### [开源工具 nv-uefi-unlocker 称可解锁 RTX 40 系核心](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 7.0/10

GitHub 开源工具 nv-uefi-unlocker 据称可在 UEFI 阶段修改临时寄存器，唤醒多款 RTX 40 系显卡中被软屏蔽的计算单元，无需硬件改卡或刷写 VBIOS，断电后恢复原厂状态。社区实测称，RTX 4050 移动版核心数增加 20% 至 3072 个、跑分提升约 13%，RTX 4080 可解锁至追平 4080 Super，RTX 4090 核心数增至 16896 个。上述数据来自社区报告而非独立验证；工具无法绕过物理熔断，显存规格不变，并需调整安全启动设置。

telegram · zaihuapd · 12月31日 00:00

**「背景」** 显卡“开核”指绕过厂商在固件或驱动层对计算单元的软屏蔽，让同一芯片上被关闭的核心重新参与计算；这与绕过物理熔断不同。RTX 40 之前，社区已有 RTX 30 系的 UEFI 预启动解锁尝试：nv-uefi-unlocker 的 README 将 rtx-30-unlock 描述为 Zagitta 内核模块的 Windows/UEFI 移植，并列出更早的 RTX 3080 10GB UEFI 实验。此次项目把同类思路扩展到 RTX 40 系。

**「影响」** 对尝试者而言，解锁后仍需面对未变的显存规格和物理熔断限制，RTX 4050 移动版不会等同于完整 RTX 4060，实际收益取决于具体负载。调整安全启动设置也会带来启动与兼容性成本，因此目前更适合愿意承担风险的硬核玩家。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/physicsdolphin/nv-uefi-unlocker">GitHub - physicsdolphin/ nv - uefi - unlocker : UEFI pre-driver NVIDIA...</a></li>
<li><a href="https://github.com/physicsdolphin/nv-uefi-unlocker/blob/main/README.en.md">nv - uefi - unlocker /README.en.md at main...</a></li>

</ul>
</details>

**标签**: `#GPU unlocking`, `#NVIDIA RTX 40`, `#UEFI firmware`, `#open-source hardware tools`, `#hardware modding`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美联储纪要：预计进一步加息，部分官员对更大幅度持开放态度](https://www.cnbc.com/2026/12/30/fed-officials-see-more-rate-hikes-ahead-with-some-open-to-bigger-moves-minutes-show.html) ⭐️ 9.0/10

美联储周三公布的 12 月 8-9 日会议纪要显示，几乎所有与会者认为基准情形下还需进一步加息，联邦基金利率目标区间已在本次会议后升至 4%-4.25%；少数官员曾认为当时加息 50 个基点也有道理，但最终选择了 25 个基点。纪要还显示，点阵图指向 2027 年至少再加息两次，部分官员表示若通胀未能令人信服地朝 2%目标回落，更大幅度加息可能变得合适。

rss · CNBC Finance · 12月30日 19:43

**「背景」** 联邦公开市场委员会（FOMC）是美联储制定货币政策的委员会，其会议纪要通常在会后约三周公布，概述会议讨论内容和决定。

**「影响」** 若后续加息落地，信用卡、浮动利率贷款和短期企业融资等与政策利率挂钩的借贷成本可能进一步上升。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.federalreserve.gov/faqs/minutes-federal-open-market-committee-fomc.htm">What are the Minutes of the Federal Open Market Committee?</a></li>

</ul>
</details>

**标签**: `#Federal Reserve`, `#monetary policy`, `#interest rates`, `#inflation`, `#FOMC minutes`

---

<a id="item-finance-news-2"></a>
### [市场监管总局发布外卖补贴规范十条](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=7818677859660477132&amp;amp;channelId=1215) ⭐️ 8.0/10

市场监管总局 12 月 30 日发布《外卖平台补贴行为规范十条》，规定平台不得强制或变相强制商家参加补贴活动，也不得要求商家、外卖骑手承担补贴成本；平台开展补贴须至少提前 7 日公开补贴金额、类型和起止时间等交易规则。

telegram · zaihuapd · 12月30日 12:53

**「背景」** 该规范经历了公开征求意见：市场监管总局于 2026 年 6 月 17 日发布《外卖平台补贴行为规范十条（征求意见稿）》，征求意见至 7 月 17 日。总局当时称，平台“拼补贴、拼价格、控流量”损害经营者、骑手和消费者利益，并加剧行业“内卷式”竞争。

**「影响」** 对依赖补贴争夺订单的外卖平台，促销活动将受到更严格的成本与信息披露约束，商家和骑手在补贴分摊上获得明确的合规依据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.samr.gov.cn/xw/zj/art/2026/art_a5745c4dd7124ac697521f345418cc5d.html">市场监管总局就《外卖平台补贴行为 规范十条》公开征求意见</a></li>

</ul>
</details>

**标签**: `#food delivery`, `#platform regulation`, `#subsidies`, `#SAMR`, `#gig economy`

---

<a id="item-finance-news-3"></a>
### [工信部、市场监管总局赴比亚迪、赛力斯等企业督导优化账期管理](https://www.cls.cn/detail/2577259) ⭐️ 7.0/10

工信部会同市场监管总局近期赴比亚迪、赛力斯、上汽集团、欣旺达、中创新航等企业开展现场督导调研，检查货款支付方式、管理机制和实际付款周期，督促企业落实《保障中小企业款项支付条例》、及时支付供应商账款。工信部表示，下一步将建立监督检查机制，按“企业报送、专班核查、专家评议、公开发布”的思路常态化评估汽车、动力电池企业账款支付情况。

telegram · zaihuapd · 12月30日 10:01

**「背景」** 2026 年 9 月，工信部办公厅与市场监管总局办公厅已发文推动汽车企业规范供应商账款支付，鼓励自货物验收合格之日起 30 天内向中小企业供应商付款、最长不超过 60 天；此次赴企业现场督导，即是核查该要求以及《保障中小企业款项支付条例》的落实情况。

**「影响」** 为比亚迪、赛力斯等整车厂以及欣旺达、中创新航等电池厂供货的中小企业将直接受影响：随着监管部门督导企业缩短实际付款周期，这些供应商收回货款的速度预计加快。此前，动力电池行业已于 2026 年 6 月发起供应商账期最长 60 天的支付倡议，宁德时代、欣旺达、中创新航等企业相继表态响应。

<details><summary>参考链接</summary>
<ul>
<li>两部门：进一步规范汽车企业供应商账期管理，对中小企业最长在60天内完成支付_新浪科技_新浪网</li>
<li>工业和信息化部办公厅 市场监管总局办公厅关于推动汽车企业规范供应商账款支付 优化账期管理的通知</li>
<li><a href="https://k.sina.com.cn/article_7857201856_1d45362c001907kt6c.html">动 力 电池 行 业 倡议“60...” | 新 浪网</a></li>
<li><a href="https://finance.sina.cn/2026-06-30/detail-inifcvuk3468416.d.html?vt=4&amp;pos=108">缩短 账 期 风吹到电池链： 行 业 倡议最长60天！宁德时代等表态</a></li>

</ul>
</details>

**标签**: `#中国监管`, `#汽车产业`, `#供应链账款`, `#中小企业`, `#动力电池`

---

<a id="item-finance-news-4"></a>
### [报道：三星向苹果提出移动 DRAM 涨价约 30%，一季度合约价最高环比涨 21%](https://en.sedaily.com/article/20132686) ⭐️ 7.0/10

据《首尔经济日报》报道，三星向苹果提出移动 DRAM 涨价约 30%，并称 2027 年第一季度移动 DRAM 合约价环比最高上涨 21%（其中 LPDDR4X 4GB 涨 21%、LPDDR5X 12GB 涨 13%）。报道称苹果已接受这一涨价要求，SK 海力士的客户也倾向接受。

telegram · zaihuapd · 12月31日 00:47

**「背景」** 移动 DRAM 供应趋紧，是因为存储厂商把产能转向用于人工智能加速器的高带宽内存（HBM）和服务器用 DDR5，挤压了手机内存供给；同一报道称，通用 NAND 闪存则出现供过于求。

**「影响」** 报道显示移动 DRAM 因产能转向 HBM 与服务器 DDR5 而趋紧，而通用 NAND 出现供应过剩，这意味着手机厂商的存储采购成本面临上升压力，NAND 买家则处于相反的供需环境。

**标签**: `#mobile DRAM`, `#memory pricing`, `#Samsung`, `#Apple`, `#NAND oversupply`

---
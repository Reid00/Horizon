---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: zh
---

> 从 35 条内容中筛选出 12 条重要资讯。

---

**科技新闻**
1. [OpenSSH 10.7 发布：安全修复激增，初步应对经典密码学风险](#item-tech-news-1) ⭐️ 8.0/10
2. [Ansible Galaxy 官方仓库据报遭重大入侵](#item-tech-news-2) ⭐️ 8.0/10
3. [中国首部人工智能法草案提请人大初审](#item-tech-news-3) ⭐️ 8.0/10
4. [Linux man-pages 项目因缺乏资金停止维护](#item-tech-news-4) ⭐️ 7.0/10
5. [CCC 2026 演讲：破解 Starlink 用户终端](#item-tech-news-5) ⭐️ 7.0/10
6. [中国通报针对 AI 开发环境的 Windows 木马](#item-tech-news-6) ⭐️ 7.0/10
7. [宇树开源 Dex5-S 转笔与视觉遥操作技能](#item-tech-news-7) ⭐️ 7.0/10
8. [Cacti 高危漏洞：特定 nginx 配置下可免登录创建管理员](#item-tech-news-8) ⭐️ 7.0/10
9. [摩尔线程发布夸娥 3.0 十万卡集群](#item-tech-news-9) ⭐️ 7.0/10

**科技博客**
1. [MAGI-2 的 vLLM-Omni Day-0 部署](#item-tech-blog-1) ⭐️ 8.0/10
2. [vime v0.4.0：跨硬件的异步 RL 训练优化](#item-tech-blog-2) ⭐️ 8.0/10

**财经新闻**
1. [2026 年市场回顾：标普 500 创新高后回调，英伟达与比特币下跌](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenSSH 10.7 发布：安全修复激增，初步应对经典密码学风险](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 已发布，面向运维者和依赖 SSH 的开发者；发布说明称其包含数量空前的缺陷修复，其中部分具有安全影响。发布说明还称，在 10.6 到 10.7 之间的 2.5 个月里提交的变更数量超过 2025 年全年，该版本也是项目对经典密码学不确定性（尤其是有限域密码学和 256 位素数域椭圆曲线密码学）的初步回应。现有材料未给出具体算法变更、默认配置或兼容性细节。

hackernews · hellcow · 12月28日 13:41 · [社区讨论](https://news.ycombinator.com/item?id=51087429)

**「背景」** 后量子密码学旨在开发能够抵御量子计算机攻击的公钥算法，这类算法目前通常被认为安全，但尚未获得证明。OpenSSH 10.7 的发布说明将其定位为项目对经典密码学日益增长的不确定性的初步回应，并特别提到有限域密码学和 256 位素数域椭圆曲线密码学。

**「运维影响」** 运维者需要关注服务端与客户端的升级兼容性：发布说明指出 10.6 到 10.7 之间的提交数量超过 2025 年全年，并包含多处以安全影响为目标的修复，因此继续停留在 10.6 会保留这些缺陷的暴露面。同时 10.7 是项目对经典密码学不确定性的初步回应，属于方向性调整而非成熟的迁移方案；社区中有人询问是否存在只保留现代密码与认证协议的精简 OpenSSH 能力集，也有人担心回到 ECDSA 后 nonce 复用与虚拟机随机数源配置等运维细节，这些尚需结合自身环境验证。

**「社区讨论」** 有评论者欢迎在这一层放弃压缩，认为这符合关注点分离，并降低了相关密码学风险；也有人提到 Ubuntu 的 openssh-pq PPA 目前提供 10.6p2，可作为后量子预览。另有评论者追问回归 ECDSA 后的 nonce 重用与虚拟机熵源问题，并希望获得一个只保留现代密码学和认证协议、尽量减少攻击面的 OpenSSH 子集。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post - quantum cryptography - Wikipedia</a></li>
<li><a href="https://www.openssh.org/txt/release-10.7">openssh .org/txt/ release - 10 . 7</a></li>
<li><a href="https://lwn.net/Articles/1116736/">OpenSSH 10 . 7 released [LWN.net]</a></li>
<li><a href="https://www.openssh.org/txt/release-10.7">openssh .org/txt/release- 10 . 7</a></li>

</ul>
</details>

**标签**: `#OpenSSH`, `#security`, `#post-quantum cryptography`, `#open source`, `#release notes`

---

<a id="item-tech-news-2"></a>
### [Ansible Galaxy 官方仓库据报遭重大入侵](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

Ansible 官方 Galaxy 仓库据报发生重大入侵，影响这一广泛使用的 Ansible collection 分发渠道。现有分析摘要称，12 月 7 日之后从该仓库下载过 collection 的用户，无论直接下载还是经镜像或缓存获取，都面临供应链完整性风险；评论中引述的公告建议相关组织校验完整性。提供的材料仅含标题、分析摘要和评论，未见厂商声明或独立验证，因此入侵范围与受影响包清单仍不明确。

hackernews · geerlingguy · 12月28日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

**「背景」** Ansible Galaxy 是 Ansible 的官方仓库，用于分发被广泛使用的 collections。据 Lava 披露，其于 2026 年 12 月 26 日发现攻击者利用零日漏洞入侵 Galaxy 的生产基础设施，并于同日向 Red Hat 报告；Galaxy 此后一直处于离线状态。社区讨论中有人指出，自 12 月 7 日攻击发生以来下载过集合的组织应校验完整性。

**「完整性核验」** 对于在 12 月 7 日后从 Ansible Galaxy 或其镜像、缓存下载过 collection 的团队，应优先用发布时保存的归档和当时记录的 SHA-256 校验和进行比对；重新从 Galaxy 下载只能反映当前提供的内容，无法证明原始构建未被篡改。若没有保留原始归档或校验和，这种核验方式就无法使用。

**「社区讨论」** 有评论者认为包管理器仓库目前风险最高，并建议把自托管服务收回 VPN 后、尽量减少暴露面。另一条评论提到已在 Ansible 论坛交叉发布清单方法，用于核对已安装 collection 和 role 的版本、路径、来源与日期。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible’s Official Registry | LAVA</a></li>
<li><a href="https://news.ycombinator.com/item?id=51090466">Major breach of Ansible &#x27;s official registry | Hacker News</a></li>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible ’s Official Registry | LAVA</a></li>

</ul>
</details>

**标签**: `#security`, `#supply-chain`, `#ansible`, `#open-source`, `#devops`

---

<a id="item-tech-news-3"></a>
### [中国首部人工智能法草案提请人大初审](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

12 月 28 日，《中华人民共和国人工智能法（草案）》提请十四届全国人大常委会第二十六次会议初次审议，目前仍处立法程序起点，尚未生效。草案共 6 章 81 条，从人工智能发展、治理和国际合作等方面作出规定，并为各行业应用发展预留制度空间。草案要求统筹发展和安全，建立人工智能协调机制、覆盖全生命周期的安全风险防治体系，以及分级分类治理机制和动态适应的监管体系。草案还明确，对不履行安全义务、导致安全风险或严重后果等行为追究法律责任。

telegram · zaihuapd · 12月28日 08:18

**「立法背景」** 这部草案共 6 章 81 条，被定位为中国人工智能领域的基础性、综合性立法，覆盖发展、治理和国际合作，并为各行业应用预留制度空间。它于 2026 年 12 月 28 日提请十四届全国人大常委会第二十六次会议初次审议，即由国家立法机关对该草案进行首次正式审议。

**「对开发者的实际影响」** 对开发者和部署方而言，草案提出的分级分类治理机制与覆盖全生命周期的安全风险防治体系，意味着未来的合规义务很可能按应用风险等级区分，并延伸到训练、上线到运行维护的各环节，而非一次性备案；草案同时明确了对不履行安全义务、造成安全风险或严重后果行为的法律责任。不过草案目前仅处于初次审议阶段，尚未生效，因此暂不产生新的强制性义务——据政策观察类梳理，截至 2026 年底中国 AI 治理中相当部分仍属指南或提案而非有约束力的法律，企业现阶段更宜跟踪后续审议中分级标准与安全义务清单的细化，而非按草案条文直接调整合规流程。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.globaltimes.cn/page/202612/1377019.shtml">China&#x27;s draft AI Law submitted to NPC Standing Committee for ...</a></li>
<li><a href="https://ai.intlaws.com/en/legislation/ai-law-draft-first-reading-npc-2026/">Draft AI Law of the PRC submitted for first reading at the ...</a></li>
<li><a href="https://gaeedu.org/ai-governance-profiles/china">China AI Governance Framework 2026 | AIGW Policy Observatory</a></li>

</ul>
</details>

**标签**: `#AI regulation`, `#China policy`, `#AI governance`, `#legislation`, `#risk management`

---

<a id="item-tech-news-4"></a>
### [Linux man-pages 项目因缺乏资金停止维护](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 7.0/10

Linux man-pages 项目因缺乏资金已停止维护。该项目提供 Linux 系统调用、库函数和配置文件说明，依赖这些手册页的开发者与用户将失去持续更新和修订。

hackernews · LawnGnome · 12月28日 20:16 · [社区讨论](https://news.ycombinator.com/item?id=51093501)

**「背景」** man-pages 项目记录的是开发者调用 Linux 内核与 GNU C 库接口时所需的文档，属于长期由少数人维护的基础设施。据外部报道，Alejandro Colomar 依据与多家企业赞助方的协议维护该项目约两年，而赞助方数量已从五家减至三家；社区讨论中也有开发者回顾，Michael Kerrisk 曾在 2004 至 2021 年间主持这一项目，之后才将其移交他人。

**「对开发者的直接影响」** 该项目文档的是用户空间程序所依赖的内核与 C 库（主要是 glibc）接口，因此失去维护后，\`man 2\`、\`man 3\` 中关于系统调用和库函数行为的说明将不再随内核与 glibc 的变更更新，发行版打包的 man-pages 也会逐渐与实际行为脱节。依赖手册页确认接口语义的开发者需要转向内核文档或 glibc 手册等替代来源，或自行参与提交补丁。

**「社区讨论」** 评论者围绕文档工作的处境展开讨论：wqtz 认为技术写作受 AI 冲击最重、同行大量失业，而 NordSteve 称用 Claude 生成文档得到的是有用信息、错误和过度解释的混合体，仍需大量人工指导。SEJeff 则回顾 Michael Kerrisk 在 2004 至 2021 年维护该项目，认为继任者停止维护是巨大损失。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.startuphub.ai/ai-news/technology/2026/man-pages-dies-of-a-funding-model-not-neglect">Man-pages dies of a funding model, not neglect | StartupHub.ai</a></li>
<li><a href="https://runtimewire.com/article/linux-man-pages-maintainer-stops-work-as-sponsors-fall-from-five-to-three">Linux man-pages maintainer stops work as sponsors fall from ...</a></li>
<li><a href="https://www.kernel.org/doc/man-pages/">The Linux man-pages project - The Linux Kernel Archives</a></li>

</ul>
</details>

**标签**: `#Linux`, `#open source`, `#documentation`, `#maintenance`, `#funding`

---

<a id="item-tech-news-5"></a>
### [CCC 2026 演讲：破解 Starlink 用户终端](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 7.0/10

CCC 2026 的一场演讲录像公开，主题是研究人员如何破解 Starlink 用户终端。现有条目只提供 media.ccc.de 的视频链接，没有配套的详细技术文章。评论区称 SpaceX 在收到报告当天修复了其中的 TFTP 守护进程，并支付 10 万美元、安排两名学生前往雷德蒙德，用 PAC、MDWE 和 seccomp 加固其余软件栈；这些说法来自评论者，尚未在给定材料中独立核实。

hackernews · ersinesen · 12月28日 13:07 · [社区讨论](https://news.ycombinator.com/item?id=51086990)

**「背景」** 该议题页面称，由于近期冲突，Starlink 已成为国家行为体试图干扰、瘫痪或劫持其网络的主要目标，而 SpaceX 的第一道防线是收紧对终端这一入口的访问控制。另一份议题摘要指出，相关利用需要能直接访问 Starlink 用户终端的网络，例如通过以太网，或经由随附路由器并开启旁路模式。

**「对开发者的影响」** 对于想复现或评估该终端风险的开发者，当前可用的只是演讲录像，缺少漏洞编号、受影响固件版本和修复细节；因此在获得书面材料前，无法做版本比对或验证缓解措施。

**「社区讨论」** 有评论者指出视频约 34:30 处称 SpaceX 当天修复了 TFTP 守护进程，并称赞其另付 10 万美元、安排两名学生赴雷德蒙德用 PAC、MDWE 和 seccomp 加固其余栈；另一名评论者则质疑为何向 SpaceX 而非乌克兰方面披露。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/">A SpaceX Odyssey: Hacking the Starlink User Terminal - 40C3</a></li>
<li><a href="https://gerfalk.com/briefs/hacking-the-starlink-user-terminal/">Hacking the Starlink User Terminal · Gerfalk</a></li>

</ul>
</details>

**标签**: `#security research`, `#Starlink`, `#embedded security`, `#vulnerability disclosure`, `#hardware hacking`

---

<a id="item-tech-news-6"></a>
### [中国通报针对 AI 开发环境的 Windows 木马](https://www.chinanews.com.cn/gn/2026/12-28/10755870.shtml) ⭐️ 7.0/10

中国国家计算机病毒应急处理中心等机构近日通报称，境内发现一款针对 Windows 平台人工智能开发环境的木马病毒，可长期驻留后台并利用 CPU 和 GPU 算力挖矿。该病毒伪装成 Windows 系统服务，通过延时休眠和反调试规避检测，可运行 7 款挖矿程序、挖掘 30 余个币种。它还会窃取 Claude Code、Cursor IDE 等 AI 编程助手、Telegram 和 Discord 等即时通信软件以及 18 款浏览器中保存的登录凭据，可能造成敏感信息泄露和经济损失。

telegram · zaihuapd · 12月28日 06:00

**「背景」** AI 编程助手、IDE 和浏览器通常会在本地保存登录凭据或会话令牌，恶意程序一旦获得相应文件或进程访问权限，就可能冒用这些账号。Windows 服务可由系统自动启动，恶意软件常借此实现长期驻留。

**「影响与处置」** 对使用 Windows 开发机的团队来说，风险不止是 CPU/GPU 被占用：该木马以系统服务方式长期驻留，并读取 Claude Code、Cursor IDE 以及 18 款浏览器中保存的登录凭据，因此只重置密码并不够，需要先清除服务持久化，再轮换相关令牌。窃取的 AI 工具凭据还可能被进一步利用：据 tool-2-2 报道，名为 AI Hulud 的攻击在 2026 年 12 月 10 日前已波及约 50 个账号下的 400 多个 GitHub 仓库，攻击者用窃得的 GitHub 令牌植入针对 Claude Code、Gemini CLI、Cursor 和 VS Code 的恶意配置文件，这意味着此类凭据泄露可能延伸到代码供应链。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cybersecuritynews.com/ai-hulud-malware/">AI Hulud Malware Targets Claude, Gemini and Cursor Through ...</a></li>

</ul>
</details>

**标签**: `#AI development security`, `#malware`, `#credential theft`, `#cryptomining`, `#Windows`

---

<a id="item-tech-news-7"></a>
### [宇树开源 Dex5-S 转笔与视觉遥操作技能](https://x.com/UnitreeRobotics/status/2137506962111955271) ⭐️ 7.0/10

宇树 12 月 28 日在 X 宣布，已完全开源 22 自由度 Dex5-S 灵巧手的转笔和视觉遥操作两项技能，代码分别托管在两个 GitHub 仓库中。公司称这些技能上手简单、效果不错，但公告未附仓库链接，也未提供独立验证结果。演示显示，视觉遥操作通过摄像头捕捉手部骨架并实时映射到机械手，设备反馈延迟为 2 至 3 毫秒，并支持校准、暂停、录制和切换摄像头。

telegram · zaihuapd · 12月28日 13:37

**「背景」** 转笔技能的 GitHub 仓库说明，该技能基于强化学习与 SuperMimic 流程，利用 Isaac Lab 和 Newton 的 GPU 加速仿真学习动作及手与笔的接触，再用于策略优化。视觉遥操作仓库则注明不包含闭源硬件桥接（dex5\_lonicera）和逐台校准文件，因此要驱动实体 Dex5-S 仍需补齐这些部分。

**「影响」** 从事 22 自由度灵巧手操作和遥操作的研究者与开发者可获取这两项技能的实现代码，用于转笔控制与低延迟视觉遥操作实验；由于公告未给出仓库链接，使用前需自行定位项目并验证其宣称的 2 至 3 毫秒反馈延迟及兼容性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/unitreerobotics/unitree_dex5s_vision_teleop">Unitree Dex5-S Vision Teleoperation - GitHub</a></li>
<li><a href="https://github.com/unitreerobotics/unitree_dex5s_pen_spin">GitHub - unitreerobotics/unitree_dex5s_pen_spin: Dexterous ...</a></li>

</ul>
</details>

**标签**: `#robotics`, `#dexterous manipulation`, `#teleoperation`, `#open source`, `#Unitree`

---

<a id="item-tech-news-8"></a>
### [Cacti 高危漏洞：特定 nginx 配置下可免登录创建管理员](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 7.0/10

Cacti 1.2.0 至 1.2.31 存在一个 CVSS 评分为 9.8 的高危漏洞：当 nginx 未先检查文件是否存在、就把请求交给 PHP-FPM 处理时，未登录攻击者可创建永久管理员账户。该漏洞以 GHSA-qpc4-4j9q-wc9g 跟踪，目前没有 CVE 编号，也没有修复版本，概念验证代码已公开。研究人员在实验室复现了该漏洞，并表示三种配置可阻止攻击，目前尚无确认的在野攻击。补丁发布前，建议限制访问、为 PHP 位置添加文件存在检查、设置 cgi.fix\_pathinfo=0，并审查管理员账户和 SNMP 字符串。

telegram · zaihuapd · 12月28日 13:57

**「配置前提」** 该漏洞的关键前提是 Cacti 作为 PHP 应用运行在 nginx 与 PHP-FPM 之后：若 nginx 未先用 try\_files 等规则检查请求的 .php 文件是否存在，就把不存在的路径转给 PHP-FPM，后者可能按 PATH\_INFO 规则回退执行同目录下真实存在的脚本，从而绕过正常入口的认证。Cacti 安全公告以 1.2.31 和 develop 分支为报告对象，并指出为 PHP 位置增加文件存在检查或设置 cgi.fix\_pathinfo=0 可阻断这一路径回退；这也说明为何 Apache mod\_php 或严格 try\_files 配置下不一定受影响。

**「影响与应对」** 对于运行受影响版本且采用这类 nginx/PHP-FPM 配置的运维者，目前没有补丁可安装，因此需要先按公告限制访问并加固配置；同时还应立即检查是否出现新增管理员账户或被篡改的 SNMP 字符串，以降低未授权持久访问的风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ethiack.com/info-hub/cve-explained/ghsa-qpc4-4j9q-wc9g">GHSA-qpc4-4j9q-wc9g (Cacti authentication bypass) explained</a></li>
<li><a href="https://privatebyte.com/blog/cacti-ghsa-qpc4-4j9q-wc9g-nginx-php-fpm-auth-bypass-fix">Cacti GHSA-qpc4-4j9q-wc9g (CVSS 9.8): Nginx Bypass Fix</a></li>
<li><a href="https://github.com/Cacti/cacti/security/advisories/GHSA-qpc4-4j9q-wc9g">Cacti 1.2.31 and develop: a stranger without a login creates ...</a></li>

</ul>
</details>

**标签**: `#Cacti`, `#security vulnerability`, `#nginx`, `#PHP-FPM`, `#unauthenticated access`

---

<a id="item-tech-news-9"></a>
### [摩尔线程发布夸娥 3.0 十万卡集群](https://tech.ifeng.com/c/8zFKuWqdsfW) ⭐️ 7.0/10

12 月 29 日，摩尔线程在 MUSA 开发者大会·2026 上发布夸娥 3.0 十万卡超级智算集群，面向超大规模 AI 训练场景。公司称该集群支持 10 万亿参数以上 AI 训练，AI 算力 240 EFLOPS，系统内存 25PB、存储 350PB，并采用十万卡单体液冷超节点设计，官方称运行稳定性 95% 以上、系统功率 185MW。摩尔线程同时发布 AI 训练套件，包括训练诊断工具 KUAE Insight、性能仿真工具 SimuMax，并称支持强化学习常用框架；上述性能与稳定性数据均为厂商公布，尚无独立验证。

telegram · zaihuapd · 12月29日 04:22

**「背景」** 十万卡级 AI 集群的关键不只是单卡算力，而是把大量加速卡通过高速互联、统一调度和液冷散热组织成可长期运行的系统；规模越大，通信效率、功耗和故障定位越容易成为瓶颈。摩尔线程此次同步发布 KUAE Insight 训练诊断工具和 SimuMax 性能仿真工具，正是针对这类大规模训练中的诊断与调优需求。

**「部署与迁移影响」** 对计划部署的机构而言，185MW 系统功率和十万卡单体液冷超节点设计意味着供电、散热与机房改造是前置条件。对开发者而言，随集群发布的 KUAE Insight 和 SimuMax 提供了训练诊断与性能仿真入口，但官方未说明其具体框架兼容范围、交付时间和价格，实际迁移仍需等待可验证的基准与可用性信息。

**标签**: `#Moore Threads`, `#AI infrastructure`, `#GPU clusters`, `#large-scale AI training`, `#China AI`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [MAGI-2 的 vLLM-Omni Day-0 部署](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** vLLM-Omni 为 Sand.ai 的 MAGI-2 提供 Day-0 支持；这是一个 482B 参数、联合生成视频与立体声的 MoE 扩散 Transformer，难点是 36 层 MoE 的专家路由、音视频联合去噪，以及 720p/25fps 下的注意力与显存开销。

**「方案」** 作者按路由头切分专家：16 个头各有 256 个专家、每 token 选 top-8，8 卡 Ulysses 下每卡持有两个头及 512 个专家，并用两次 all-to-all 在专家选择前发送激活、归约后返回，使每 token 每头每方向只传一个 512 维向量。FlashInfer 将同专家 token 行分组复用权重；B300 上把路由专家从 BF16 换成 NVFP4 后，峰值显存由 173.42 GiB 降至 89.41 GiB（48.4%），生成时间 113.36→111.58 秒，但作者强调只测一次，不能把 1.78 秒当作可复现加速，且 RGB 误差升至 7.23，未评估音频与唇同步。Sol-Attn 以 64 token 块做稀疏注意力，音视频/文本/参考块保持稠密，在 93,795 token 的算子测试中于 RTX PRO 6000/5090 分别快 3.55×/3.31×，但 B300 视频基准仍用稠密注意力。H100 预取诊断中，4 秒片段用 Sol-Attn 有 6.25% 拷贝未按时完成，服务时间从 62.16 降至 39.81 秒；B300 上 8 卡优化版从 131.12 降至 120.57 秒（8.0%），4 卡从 306.87 降至 246.03 秒（19.8%），但布局随卡数改变，不能单独归因于 GPU 翻倍。

**「启示」** 作者认为，MAGI-2 这类超大 MoE 扩散模型已能在 vLLM-Omni 上 Day-0 跑通，但部署收益主要来自路由头对齐的专家并行、通信/预取重叠和精度换显存，且每项优化都伴随输出变化与验证边界。

**标签**: `#MoE inference`, `#diffusion transformers`, `#expert parallelism`, `#quantization`, `#vLLM-Omni`

---

<a id="item-tech-blog-2"></a>
### [vime v0.4.0：跨硬件的异步 RL 训练优化](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 8.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** 分布式 RL 训练中，rollout 与训练重叠后，调度瓶颈、权重同步开销和训练-推理不一致会拖慢长任务；vime v0.4.0 试图在更多硬件上同时改善性能与可靠性。

**「方案」** 作者把 rollout 的请求调度、打分和样本过滤分散到 Ray 节点，由全局调度器组装训练批次，并用 PipelineRL 在权重同步时保留 KV cache，避免长响应重算。其基准在 2×16 NPU、Qwen3.5-35B-A3B 上把每步 rollout 从 451.65 s 降至 383.24 s（−15.15%），端到端吞吐从 5,576 升至 6,648 tokens/s（+19.22%）。权重更新接入 vLLM 原生 Weight Transfer，并用逐位比较的稀疏 delta 只传变化值和索引；Qwen3-30B-A3B 上每次更新载荷从 56.87 GiB 降至 0.38 GiB（−99.33%），同步时间从 31.63 s 降至 12.58 s（−60.2%），但作者指出目前仍未打包传输。在线投机解码让 DSpark/EAGLE3 草稿模型随策略更新，DSpark 带来 2.02× rollout 加速和 1.21× 整步加速；冻结草稿对照显示在线更新能维持更高接受率。可靠性上，Weight Checker 校验首次同步，Trace Replay 固定序列定位概率分歧，并支持请求中断续跑和引擎恢复；硬件上新增 Ascend NPU 原生支持并改进 ROCm。

**「启示」** 作者的核心结论是，RL 训练基础设施的收益来自调度、权重传输、投机解码与一致性诊断的协同优化，而非单点加速；这些机制让异步 RL 更可扩展，但稀疏传输打包和跨精度数值漂移仍是待解问题。

**标签**: `#reinforcement learning`, `#LLM inference`, `#weight synchronization`, `#speculative decoding`, `#distributed training`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [2026 年市场回顾：标普 500 创新高后回调，英伟达与比特币下跌](https://www.cnbc.com/2026/12/28/2026-markets-in-six-charts-sp-500-nvidia-oil-and-the-fed.html) ⭐️ 7.0/10

CNBC 在 12 月 28 日的年度回顾中称，2026 年标普 500 指数从 3 月低点上涨逾 20%，于 10 月 6 日创下 7818.93 点的收盘纪录，但 11 月转入回调；截至 12 月 24 日，英伟达年内下跌 24%，比特币下跌逾 45%。

rss · CNBC Finance · 12月28日 17:31

**「背景」** 霍尔木兹海峡通常承担全球约五分之一的石油贸易；2026 年 2 月底美国和以色列对伊朗开战后，伊朗封锁该海峡，引发能源供应冲击。凯文·沃什于 2026 年 5 月接任美联储主席，面对仍高于 2%目标的通胀，美联储在 9 月启动自 2023 年以来首次加息。

**「影响」** 据 CNBC 分析，伊朗战争使霍尔木兹海峡航运量骤降近 96%，美国汽油价格从 2 月底的每加仑 2.98 美元升至 3 月底的 3.98 美元，直接推高美国家庭的燃油支出。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Kevin_Warsh">Kevin Warsh - Wikipedia</a></li>
<li><a href="https://lancasteronline.com/business/stock_market/fed-chair-warsh-signals-rate-hikes-may-be-needed-with-us-inflation-stubbornly-elevated/article_d31204d2-7407-592f-b3f6-94bede1e480a.html">Fed Chair Warsh signals rate hikes may be... | lancasteronline.com</a></li>
<li><a href="https://en.wikipedia.org/wiki/2026_Strait_of_Hormuz_crisis">2026 Strait of Hormuz crisis - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/2026_Iran_war_fuel_crisis">2026 Iran war fuel crisis - Wikipedia</a></li>
<li><a href="https://www.reuters.com/graphics/IRAN-CRISIS/OIL-LNG/mopaokxlypa/">How the Strait of Hormuz closure affects global oil supply</a></li>

</ul>
</details>

**标签**: `#US equities`, `#AI investment`, `#Federal Reserve`, `#oil shock`, `#bitcoin`

---
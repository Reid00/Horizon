---
layout: default
title: "Horizon Summary: 2026-12-13 (EN)"
date: 2026-12-13
lang: en
---

> From 25 items, 7 important content pieces were selected

---

**Technology News**
1. [OpenAI posts model-generated papers claiming abc and Riemann proofs](#item-tech-news-1) ⭐️ 9.0/10
2. [MediaTek mt\_wifi flaws: WPA2/WPA3 bypass, SAE key recovery, pre-auth DoS](#item-tech-news-2) ⭐️ 8.0/10
3. [TableTop-Beamer: Open-source projection mapping for board games](#item-tech-news-3) ⭐️ 7.0/10
4. [GPU image matching finds re-used figures in Alzheimer&\#x27;s papers](#item-tech-news-4) ⭐️ 7.0/10
5. [Home Assistant 2026.12.2 released as critical security update](#item-tech-news-5) ⭐️ 7.0/10
6. [SECOM issued 1.01 million certificates with predictable serial numbers](#item-tech-news-6) ⭐️ 7.0/10

**Technology Blog**
1. [Software Bugs Are Socially Constructed](#item-tech-blog-1) ⭐️ 6.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [OpenAI posts model-generated papers claiming abc and Riemann proofs](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 9.0/10

OpenAI added 12 model-generated mathematics manuscripts to its public math repository on December 12, claiming proofs of the abc conjecture, Schanuel&\#x27;s conjecture, and an extended Riemann hypothesis that includes the classical Riemann hypothesis. OpenAI says it formalized the three propositions in Lean, and MIT and University of Waterloo researchers have reported independent checks in which the core formal proofs passed, while some extended conclusions and the full codebase still require verification. The papers are preprints, so the claims remain subject to further independent review.

hackernews · asdfologist · Dec 12, 18:11 · [Discussion](https://news.ycombinator.com/item?id=50867875)

**「Background」** The abc conjecture is a number-theory statement about the relationship between integer addition and prime multiplication. Lean is a proof assistant that mechanically checks formal proofs, so OpenAI&\#x27;s claims rest on Lean artifacts as well as prose manuscripts.

**「Verification burden」** Mathematicians and Lean users should treat the preprint as a set of formalization targets rather than settled results: the reported independent checks cover the core proofs, but extended conclusions and the full codebase remain unverified, and a Lean statement alone does not constitute a verified proof.

**「Community discussion」** Commenters noted that the batch includes an extended Riemann hypothesis proof apparently independent of Levent Alpöge&\#x27;s earlier GRH proof, yielding two distinct RH proofs within three weeks, and one asked why Alpöge pre-announced results without releasing them. Another commenter reported that the Lean proof totals roughly 100,000 lines, about 27,000 for abc and 70,000 for transcendence, excluding mathlib.

<details><summary>References</summary>
<ul>
<li><a href="https://www.datacamp.com/blog/abc-and-vojta-conjectures-claudes-new-proof-claims">ABC and Vojta Conjectures : Claude&#x27;s New Proof Claims | DataCamp</a></li>

</ul>
</details>

**Tags**: `#abc conjecture`, `#Riemann hypothesis`, `#Lean theorem prover`, `#formal verification`, `#AI for mathematics`

---

<a id="item-tech-news-2"></a>
### [MediaTek mt\_wifi flaws: WPA2/WPA3 bypass, SAE key recovery, pre-auth DoS](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 8.0/10

Security researcher Mohammed al-Ramadany reports that flaws in MediaTek&\#x27;s mt\_wifi access-point driver let an attacker join WPA2 or WPA3 networks without the password, recover WPA3 session keys, or trigger a router reboot before authentication on affected routers and access points, including the GL.iNet GL-MT6000 he tested. He says every firmware version he checked was unpatched, and the post does not name a fixed release. The findings were posted to the oss-security list and have not been independently confirmed in the available material.

hackernews · throwaway887228 · Dec 12, 17:42 · [Discussion](https://news.ycombinator.com/item?id=50867581)

**「Background」** WPA2 and WPA3 are the Wi-Fi security modes that protect the link between a client and an access point; WPA3&\#x27;s SAE handshake is specifically intended to resist offline password guessing. On routers, the access-point driver handles the authentication exchange, so a flaw in that driver can undermine the security mode before a client is fully associated.

**「Exposure and mitigation」** MediaTek’s estimated 15–20% share of the 2024 Wi-Fi chipset market means the mt\_wifi driver flaws are not confined to the GL.iNet GL-MT6000 the researcher tested: affected access points can be joined without the WPA2/WPA3 passphrase, and pre-auth reboots can disrupt service. Administrators should check for fixed firmware and, on units left unpatched in the tested firmware, should not rely on the Wi-Fi passphrase alone to prevent association.

**「Community discussion」** Commenters compared the report to earlier router flaws, noting that a WPS authentication bypass worked even when WPS was disabled and that a similar Broadcom Wi-Fi stack bug reportedly lacked a CVE because Broadcom considered one unnecessary. A GL-MT6000 owner reported a separate exposure—SSH bound to all interfaces with password authentication enabled—while another commenter stressed how widely MediaTek chips are used in APs and routers.

<details><summary>References</summary>
<ul>
<li><a href="https://www.marketsandmarkets.com/ResearchInsight/wi-fi-chipset-market.asp">Wi-Fi Chipset Companies - Top Companies List of Wi-Fi Chipset ...</a></li>

</ul>
</details>

**Tags**: `#security`, `#Wi-Fi`, `#MediaTek`, `#vulnerabilities`, `#WPA3`

---

<a id="item-tech-news-3"></a>
### [TableTop-Beamer: Open-source projection mapping for board games](https://github.com/McFredward/TableTop-Beamer) ⭐️ 7.0/10

TableTop-Beamer is an open-source DIY projection-mapping setup for tabletop board games that uses a projector and camera aimed at the table to overlay game visuals and interpret tabletop activity. The GitHub project by McFredward is presented as a practical interactive-tabletop implementation rather than a commercial product; the supplied material gives no versioned release, pricing, or hardware requirements. Hacker News discussion focused on whether the approach suits home game nights or is better suited to conventions and events.

hackernews · coconutrandom · Dec 12, 17:02 · [Discussion](https://news.ycombinator.com/item?id=50867196)

**「Background」** The project sits alongside earlier tabletop systems that combine physical play with digital overlays. Dynamicland&\#x27;s Realtalk used ceiling cameras to recognize ordinary physical objects and projectors to illuminate them \(tool-2-2\), while Tilt Five raised $7.5 million to build AR goggles, a game board, and a wand controller for tabletop board games \(tool-3-2\).

**「Impact」** For board-game groups, the project’s usefulness depends on having a projector and camera aimed at the table and on preparing digital scene assets, so it is not a drop-in replacement for physical components. Commenters suggested event organizers and tournament booths may find the technology more practical than ordinary home play.

**「Community discussion」** Commenters saw more potential for convention booths and tournaments than for typical board-game nights, while one argued that buying or making assets and designing scenes can add hours of preparation for game masters and deter casual players from running games. Others compared the projector-and-camera approach to DynamicLand/Realtalk and Tilt Five’s AR goggles.

<details><summary>References</summary>
<ul>
<li><a href="https://dynamicland.org/archived-media/2024/09/DL2024-09-04-bc5875.pdf">Realtalk - dynamicland.org</a></li>
<li><a href="https://coingenius.news/tilt-five-raises-7-5-million-for-ar-goggles-for-tabletop-board-games/">Tilt Five Raises $7.5 Million For AR Goggles For Tabletop Board...</a></li>

</ul>
</details>

**Tags**: `#projection mapping`, `#board games`, `#interactive tabletops`, `#computer vision`, `#DIY hardware`

---

<a id="item-tech-news-4"></a>
### [GPU image matching finds re-used figures in Alzheimer&\#x27;s papers](https://science.caseyhandmer.com/alzheimers/) ⭐️ 7.0/10

A researcher reports using GPU-based image matching to find re-used image regions across Alzheimer&\#x27;s research papers. The described method compares every image region from a researcher against every other region from the same researcher, allowing for cropping, rescaling, rotation, mirroring, recolouring and contrast inversion. Discussion of the post puts the run at under $100 and a few days on one GPU. The item presents this as an automated integrity check but does not establish how many papers were affected or whether the findings have been independently confirmed.

hackernews · momentmaker · Dec 12, 21:44 · [Discussion](https://news.ycombinator.com/item?id=50870018)

**「Background」** The article frames its screen against earlier automated checks: an October test using a general model found image problems in only 1 of 46 retracted papers, while GPU image detectors flagged a repeated panel in 59% of random papers. That comparison illustrates the difference between general-purpose model screening and GPU-based image matching.

**「Impact」** The reported under-$100, few-day GPU run gives research-integrity teams a concrete screening option that does not require manual figure-by-figure comparison, though the post does not show a journal deploying it.

**「Community discussion」** A self-identified Alzheimer&\#x27;s researcher argues that image-reuse findings should not be read as proof that falsified papers sent the field down a failed amyloid path, saying amyloid&\#x27;s role is among medicine&\#x27;s most replicated findings. Other commenters focus on the low cost of the check and ask why journals do not run it on every submission.

<details><summary>References</summary>
<ul>
<li><a href="https://science.caseyhandmer.com/alzheimers/">I found dozens of re-used images in Alzheimer&#x27;s papers</a></li>

</ul>
</details>

**Tags**: `#research-integrity`, `#image-forensics`, `#alzheimers`, `#ai-for-science`, `#scientific-publishing`

---

<a id="item-tech-news-5"></a>
### [Home Assistant 2026.12.2 released as critical security update](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/) ⭐️ 7.0/10

Home Assistant has published a critical security update in version 2026.12.2 for users of its home automation platform. The announcement is largely link-based: it points to an LWN article and a Trail of Bits post titled “Unpatched critical vulnerabilities in orjson,” but it does not specify which Home Assistant components are affected, the exploitation conditions, or whether attacks have been observed. The linked material concerns orjson, a Python JSON library, but the item does not establish how the vulnerabilities translate into risk for particular Home Assistant deployments.

hackernews · coryalthoff · Dec 12, 17:04 · [Discussion](https://news.ycombinator.com/item?id=50867211)

**「Background」** The Home Assistant update follows Trail of Bits&\#x27; December 10, 2026 disclosure of five unpatched critical vulnerabilities in orjson, a fast Python JSON library, with demonstrated code-execution and JSON cache-poisoning risks. The update notice says there is no evidence the flaws were exploited in any Home Assistant instance, while Nabu Casa disabled remote access for Home Assistant 2026.12.1 and older until users update to 2026.12.2 or newer.

**「Upgrade priority」** Home Assistant administrators, especially those exposing their instance remotely, should upgrade to 2026.12.2 because it fixes critical vulnerabilities in the orjson library. A third-party upgrade guide also advises verifying the installed version on HAOS, Docker, or Core and restoring Nabu Casa remote access after the update.

**「Community discussion」** Commenters linked a separate discussion of the underlying orjson bug and traded upgrade experiences: one reported losing all device names after upgrading from 2026.9 in a Docker setup with an external config directory, while another described Home Assistant upgrades as reliably easy because the UI takes a backup first. A third commenter said they had upgraded and believed WireGuard-only access had mostly protected them.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/">Unpatched critical vulnerabilities in orjson - The Trail of Bits Blog</a></li>
<li><a href="https://blog.authon.dev/orjson-vulnerability-5-cves-no-patch-check-your-stack">orjson Has 5 Unpatched CVEs: How to Check If You&#x27;re... | Authon Blog</a></li>
<li><a href="https://community.home-assistant.io/t/critical-security-update-in-home-assistant-2026-12-2/1039184">Critical security update in Home Assistant 2026.12.2</a></li>
<li><a href="https://community.home-assistant.io/t/update-home-assistant-to-2026-12-2-to-fix-a-security-vulnerability/1039130">Update Home Assistant to 2026.12.2 to fix a security ...</a></li>
<li><a href="https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/">Critical security update in Home Assistant 2026.12.2</a></li>
<li><a href="https://computingforgeeks.com/home-assistant-orjson-security-update/">Home Assistant 2026.12.2 Security Update | ComputingForGeeks</a></li>

</ul>
</details>

**Tags**: `#security`, `#home-assistant`, `#orjson`, `#open-source`, `#vulnerabilities`

---

<a id="item-tech-news-6"></a>
### [SECOM issued 1.01 million certificates with predictable serial numbers](https://bugzilla.mozilla.org/show_bug.cgi?id=2096366) ⭐️ 7.0/10

Japan&\#x27;s SECOM Trust Systems issued about 1.01 million certificates with predictable serial numbers because its signing environment seeded the random number generator from boot time; Mozilla reported the flaw in Bugzilla on 30 October 2026 after a third-party researcher found it. SECOM replaced the generator and removed the time-dependent seed on 5 November 2026, so certificates issued after that change are unaffected, according to the report. As of 30 November 2026, 143,179 affected certificates remained valid.

telegram · zaihuapd · Dec 12, 13:39

**「Context」** Certificate serial numbers are unique identifiers assigned by a certificate authority; the issuance system must generate them with enough randomness to avoid collisions. The report says SECOM&\#x27;s issuance environment seeded its random-number generator with boot time, making serials predictable and reproducible; SECOM replaced the generator on November 5 and said certificates issued afterward were unaffected.

**「Impact」** Operators holding any of the 143,179 still-valid affected certificates must treat them as needing replacement, since SECOM&\#x27;s fix on November 5, 2026 only covers certificates issued afterward. Because the serial numbers were derived from boot-time seeds and are reproducible, relying parties also cannot use serial-number uniqueness as assumed when tracking certificates or matching revocation entries for the affected population.

**Tags**: `#PKI`, `#TLS certificates`, `#security incident`, `#Mozilla`, `#SECOM`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Software Bugs Are Socially Constructed](https://seangoedecke.com/software-bugs-are-socially-constructed/) ⭐️ 6.0/10

rss · Sean Goedecke · Dec 13, 00:00

**「Background」** Sean Goedecke argues that a software bug is not a brute fact about a program, like speed or memory use, but a fact about the relationship between the program and the people who use and maintain it. That distinction matters because it changes who gets to define a bug and why bug-free code is an impossible goal.

**「Solution」** He illustrates this with an onboarding flow he made “smart” by hiding settings users could not edit; users experienced the missing controls as an intermittent visual bug, and the team reverted the change, effectively fixing a bug that had been a deliberate feature. He extends the point to missing features, which users experience as bugs regardless of whether the team failed or never tried, and to professional software like Linux, where only sufficiently skilled users are granted authority to call a mistake a bug. Even obvious failures such as crashes or 500 errors remain socially constructed in his view: they are obvious because people agree they are bugs, not because the category exists independently of human judgment. The decisive question is which humans count: in small projects the developer defines bugs, in larger projects users do, and in large companies owners and managers do, sometimes privileging a major enterprise customer over free users. From this, Goedecke concludes that bug-free code would require perfect alignment among developers, bosses, and users, an impossible condition because it depends on getting humans to agree rather than on any property of the program.

**「Takeaway」** The author’s larger point is that bugs will never be eliminated, though reducing the obvious end of the spectrum remains worthwhile; understanding the social basis of bugs should temper expectations for engineers and for claims about how superhuman AI agents might transform software.

**Tags**: `#software engineering`, `#bug triage`, `#requirements`, `#stakeholder alignment`, `#product management`

---
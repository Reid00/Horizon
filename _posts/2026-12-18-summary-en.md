---
layout: default
title: "Horizon Summary: 2026-12-18 (EN)"
date: 2026-12-18
lang: en
---

> From 43 items, 14 important content pieces were selected

---

**Technology News**
1. [Mistral releases Mistral 5 Nano and Flash](#item-tech-news-1) ⭐️ 8.0/10
2. [Go 1.28 Release Candidate Released With Tooling Changes](#item-tech-news-2) ⭐️ 8.0/10
3. [Anthropic Posts Claude-Generated Scientific Conjectures, Grant Program](#item-tech-news-3) ⭐️ 8.0/10
4. [PHP patches command injection in shell escaping with legacy charsets](#item-tech-news-4) ⭐️ 8.0/10
5. [Linux “Dirty Wrap” kTLS flaw allows local root escalation](#item-tech-news-5) ⭐️ 8.0/10
6. [Terra Security reports 1Password autofill data leak](#item-tech-news-6) ⭐️ 7.0/10
7. [Reported Keycloak Auth Bypass and Account Takeover Under Review](#item-tech-news-7) ⭐️ 7.0/10
8. [Magnolia announces free post-quantum certificate authority in Europe](#item-tech-news-8) ⭐️ 7.0/10
9. [Canada&\#x27;s Bill C-22 Passes, Drawing Privacy and Surveillance Backlash](#item-tech-news-9) ⭐️ 7.0/10
10. [EU fines TikTok €1.91B under DSA over addictive design](#item-tech-news-10) ⭐️ 7.0/10
11. [AMD says Radeon RX 5000/6000 vBIOS flaws won&\#x27;t be fixed](#item-tech-news-11) ⭐️ 7.0/10

**Technology Blog**
1. [Nostalgia for the Old Internet Is Nostalgia for Adolescence](#item-tech-blog-1) ⭐️ 4.0/10

**Financial News**
1. [US Senate passes connected-vehicle bill seeking to bar Chinese automakers until 2042](#item-finance-news-1) ⭐️ 7.0/10
2. [China regulator penalizes Kuaishou 417 million yuan over food-store vetting](#item-finance-news-2) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Mistral releases Mistral 5 Nano and Flash](https://mistral.ai/news/mistral-5/) ⭐️ 8.0/10

Mistral has released Mistral 5 Nano and Flash, a new pair of models in its Mistral 5 family. The supplied material does not include the official announcement, so pricing, context limits, licensing, and availability remain unconfirmed. Community reports describe benchmark gains and improved parameter efficiency over earlier Mistral generations, but those results are anecdotal and not independently verified.

hackernews · terramex · Dec 17, 18:33 · [Discussion](https://news.ycombinator.com/item?id=50940325)

**「Background」** Parameter efficiency is the key comparison here: Mistral&\#x27;s release lists Mistral 5 Nano at 95B parameters with 7B active, while a spec summary lists Mistral 5 Flash at 422B total with 24B active and describes both as open-weight previews. Active parameters are the subset of weights used for each token, so that figure is the relevant one for judging hardware fit and serving cost rather than total parameter count alone.

**「Deployment and cost trade-offs」** Both models are offered as previews under an open-weight license, so teams can evaluate them through Mistral&\#x27;s API or download and quantize the weights for local deployment. On a typical 3:1 input/output token mix, the comparison site modelbank.ai lists Nano at roughly half the price of Flash, which makes the smaller model the practical pick for high-volume, always-on work such as per-commit code scanning — a use case raised by commenters, not a claim from Mistral.

**「Community discussion」** Commenters described the release as a significant parameter-efficiency improvement over earlier Mistral models, with one reporting that Flash scored 41/43 on a data-analytics exam and another arguing that Nano&\#x27;s cybersecurity benchmark score makes it practical for cheap, always-on scanning. Others cautioned that the benchmarks may not reflect real-world use and that Mistral still trails the Pareto frontier on token efficiency.

<details><summary>References</summary>
<ul>
<li><a href="https://mistral.ai/news/mistral-5/">Mistral 5 . Nano and Flash | Mistral</a></li>
<li><a href="https://cellcog.ai/blog/mistral-5-flash-nano/">Mistral 5 Flash and Nano : Specs, Benchmarks , License | CellCog</a></li>
<li><a href="https://mistral.ai/news/mistral-5/">Mistral 5. Nano and Flash</a></li>
<li><a href="https://modelbank.ai/compare/mistral-5-flash-vs-mistral-5-nano">Mistral 5 Flash vs Mistral 5 Nano (Dec 2026) – Price, Context ...</a></li>

</ul>
</details>

**Tags**: `#Mistral 5`, `#LLM release`, `#parameter efficiency`, `#benchmarking`, `#AI industry`

---

<a id="item-tech-news-2"></a>
### [Go 1.28 Release Candidate Released With Tooling Changes](https://go.dev/doc/go1.28) ⭐️ 8.0/10

The Go 1.28 release candidate is available for Go developers to test ahead of the final release. The supplied item does not include full release notes, but the release is described as a major language update with notable tooling changes, including vetfiles and altered gofmt behavior. Because this is a release candidate rather than a final release, it is not the final 1.28 version.

hackernews · typical182 · Dec 17, 17:08 · [Discussion](https://news.ycombinator.com/item?id=50938897)

**「Background」** Go ships a major release roughly every six months, and the previous one, Go 1.27, arrived in August 2026 with most changes in the toolchain, runtime, and libraries while maintaining the Go 1 compatibility promise. The composite-literal shorthand discussed for 1.28 extends an existing Go rule that already permits omitting a literal&\#x27;s type in some contexts, a generalization tracked in golang/go issue \#12854.

**「Impact」** Teams that enforce formatting in CI should run the release candidate&\#x27;s gofmt over their code, because a commenter reports that cmd/gofmt and go fmt no longer rewrite ASCII quote sequences, a change that can alter expected diffs.

**「Community discussion」** Commenters welcomed vetfiles as closing a major library-usability gap, with one saying it makes Go&\#x27;s analysis framework worth sharing rather than building isolated binaries. The new composite-literal shorthand drew pushback from another commenter, who compared it to C++ initialization complexity.

<details><summary>References</summary>
<ul>
<li><a href="https://go.dev/doc/go1.27">Go 1 .27 Release Notes - The Go Programming Language</a></li>
<li><a href="https://github.com/golang/go/issues/12854">spec: type inferred composite literals · Issue #12854 · golang/ go</a></li>

</ul>
</details>

**Tags**: `#Go`, `#programming languages`, `#release candidate`, `#developer tooling`, `#gofmt`

---

<a id="item-tech-news-3"></a>
### [Anthropic Posts Claude-Generated Scientific Conjectures, Grant Program](https://www.anthropic.com/conjectures) ⭐️ 8.0/10

Anthropic has posted a set of scientific conjectures generated by Claude and a related grant program for academic researchers to test them. The company presents the conjectures as evidence that AI can generate research ideas worth pursuing, but the supplied material includes no experimental validation or independent assessment of their novelty. Commenters quote the grant as $120,000 in cash plus $100,000 in Claude credits per conjecture.

hackernews · acossta · Dec 17, 17:05 · [Discussion](https://news.ycombinator.com/item?id=50938868)

**「Background」** Claude Conjectures is an open catalog of several hundred AI-identified biological research candidates, and Anthropic is funding academic and nonprofit researchers to test them experimentally. Accepted projects receive $120,000 in cash—including up to $20,000 for indirect costs—plus $100,000 in Claude credits through Anthropic&\#x27;s AI for Science program, as part of a grant effort of up to $100 million.

**「Impact」** For academic labs, the key constraint is whether the award covers wet-lab validation: a commenter who has worked in both bench and computational biology argues that $120,000 is unlikely to cover consumables for many biology experiments.

**「Community Discussion」** Commenters treated the conjectures as interesting but disputed whether they amount to discovery, with one arguing that data centers cannot do biology and will remain dependent on experimental partners or automated labs. Another questioned the grant&\#x27;s incentives, describing it as a possible way to have academics legitimize Anthropic&\#x27;s models, while a bench scientist focused on the mismatch between the award and wet-lab costs.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/conjectures">Introducing Claude Conjectures \ Anthropic</a></li>
<li><a href="https://www.reuters.com/science/anthropic-offers-scientists-up-100-million-grants-test-biology-conjectures-2026-12-17/">Anthropic offers scientists up to $100 million in grants to ...</a></li>
<li><a href="https://conjectures.claude.com/about">About Claude Conjectures</a></li>

</ul>
</details>

**Tags**: `#AI for science`, `#LLM research`, `#scientific discovery`, `#Anthropic`, `#biology`

---

<a id="item-tech-news-4"></a>
### [PHP patches command injection in shell escaping with legacy charsets](https://github.com/php/php-src/security/advisories/GHSA-8w5p-3fr7-83xp) ⭐️ 8.0/10

PHP has disclosed CVE-2026-128988, a command-injection vulnerability in which shell escaping can be bypassed when legacy character sets are used. Patched PHP releases are available, according to the advisory summary. The issue affects code that depends on PHP&\#x27;s shell-escaping protections with legacy-charset input, where the bypass can allow injected commands to execute. The supplied material does not list the specific patched version numbers.

hackernews · petecooper · Dec 17, 14:22 · [Discussion](https://news.ycombinator.com/item?id=50936130)

**「Background」** PHP&\#x27;s escapeshellarg\(\) and escapeshellcmd\(\), along with the escaping applied to the fifth argument of mail\(\), are intended to make strings safe to pass to a shell. The bypass occurs because those routines copy the bytes of a multibyte character as determined by the LC\_CTYPE locale without checking them for shell metacharacters, and assume that the shell uses the same character set.

**「Affected PHP deployments」** PHP applications that pass request-controlled data to mail\(\)&\#x27;s fifth argument or use escapeshellcmd\(\) before executing a shell command can be exploited without authentication when the process locale uses a multibyte character set such as GBK or GB18030, or when the shell interprets the command line in a different character set than PHP. Administrators should upgrade to a patched PHP release and audit code paths that feed user input into those functions, especially legacy non-UTF-8 CJK deployments.

**「Community discussion」** numpad0 argued that non-UTF-8 locales remain necessary for legacy CJK binaries and pre-UTF-8 APIs that mangle or crash on UTF-8 input, explaining why the legacy-charset path still matters. knuckleheads noted that seven independent reporters were credited and speculated that an LLM may have identified the flaw, while cpriest reported updating six servers in about five minutes.

<details><summary>References</summary>
<ul>
<li><a href="https://app.opencve.io/cve/CVE-2026-128988">CVE-2026-128988 - Vulnerability Details - OpenCVE</a></li>
<li><a href="https://github.com/php/php-src/security/advisories/GHSA-8w5p-3fr7-83xp">Shell escaping bypass with legacy charsets can lead to ...</a></li>
<li><a href="https://access.redhat.com/security/cve/cve-2026-128988">CVE-2026-128988 - Red Hat Customer Portal</a></li>
<li><a href="https://opensec.in/blog/escape2shell-cve-2026-128988">escape2shell (CVE-2026-128988): one byte from PHP shell ...</a></li>

</ul>
</details>

**Tags**: `#PHP`, `#security vulnerability`, `#command injection`, `#character encoding`, `#CVE`

---

<a id="item-tech-news-5"></a>
### [Linux “Dirty Wrap” kTLS flaw allows local root escalation](https://thehackernews.com/2026/12/new-linux-dirty-wrap-exploit-lets.html?hl=zh-CN&amp;amp;m=1) ⭐️ 8.0/10

A security researcher has reportedly published exploit code for a Linux kTLS flaw, tracked as CVE-2026-145930 and nicknamed “Dirty Wrap,” that lets a local user modify read-only file page cache and escalate to root. The report says unpatched Linux v4.20 through v7.4-rc6 and some backports such as RHEL 8.10 are affected, with successful exploitation reported on default configurations across six major distribution series, including RHEL/AlmaLinux/Rocky/Oracle/CloudLinux 8–10, Debian 12/13, and Ubuntu 24.04. Exploitation requires local code execution and a loaded tls module; it is not remotely exploitable, RHEL/CentOS 6/7 are unaffected, and Ubuntu 26.04 is described as generally hard to exploit because it restricts loading the module. The report also warns that a loaded host tls module could permit escape from a default Docker container, but these claims come from a secondary Telegram summary and have not been independently verified.

telegram · zaihuapd · Dec 17, 03:32

**「Background」** kTLS is the Linux kernel&\#x27;s TLS record-processing path for TLS sockets. According to the public oss-security disclosure, Dirty Wrap arises when a cursor in the kTLS send path wraps around after \`splice\` and \`send\` are combined on a TLS socket, allowing a write into the page cache of a file the attacker can only read; that primitive is what enables rewriting a setuid binary in memory and escalating to root.

**「Patch priority and container exposure」** Administrators of affected distributions — RHEL/AlmaLinux/Rocky/Oracle/CloudLinux 8–10, Debian 12/13 and Ubuntu 24.04 — need fixed kernels, and Docker hosts that load the tls module should treat a container compromise as a possible host compromise, since the researcher reported escaping a default container to the host under certain conditions. Where kTLS is not needed, blocking or unloading the tls module removes the exposure; as of the disclosure, exploit code was public but no in-the-wild attacks had been reported.

<details><summary>References</summary>
<ul>
<li><a href="https://computingforgeeks.com/dirty-wrap-cve-2026-145930/">Dirty Wrap CVE-2026-145930: Check and Patch the Linux kTLS ...</a></li>
<li><a href="https://threatdefence.com/article/dirty-wrap-cve-2026-145930-linux-kernel-tls-patching-hunting">Dirty Wrap CVE-2026-145930: Linux Patching and Hunting ...</a></li>
<li><a href="https://thehackernews.com/2026/12/new-linux-dirty-wrap-exploit-lets.html">New Linux &#x27;Dirty Wrap&#x27; Exploit Lets Unprivileged Users Gain ...</a></li>
<li><a href="https://rahulranjan.org/2026/12/17/dirty-wrap-cve-2026-145930-docker-host-fix/">Dirty Wrap (CVE-2026-145930): Check and Fix Docker Hosts</a></li>

</ul>
</details>

**Tags**: `#Linux kernel`, `#privilege escalation`, `#CVE-2026-145930`, `#kTLS`, `#container escape`

---

<a id="item-tech-news-6"></a>
### [Terra Security reports 1Password autofill data leak](https://www.terra.security/blog/1leak-1password-autofill-leak) ⭐️ 7.0/10

A Terra Security blog post reports that 1Password&\#x27;s autofill feature exposed a user&\#x27;s name, email address, and partial card numbers. The report does not make clear which browsers are affected, and the supplied material includes no 1Password response or confirmation. The exact mechanism, affected versions, and browser scope are not established here.

hackernews · mkmk · Dec 17, 17:43 · [Discussion](https://news.ycombinator.com/item?id=50939439)

**「Background」** Password managers commonly use browser extensions to detect form fields and insert stored logins or payment details directly into web pages. That design means autofill security depends on the boundary between the extension and the page; the reported 1Password leak concerns data exposed through that autofill path, and the available account does not establish whether all browsers or extension versions are affected.

**「Who is exposed, and how far」** The leak is tied to 1Password&\#x27;s in-browser autofill menu: according to the researcher&\#x27;s write-up, the menu exposed the user&\#x27;s name, email, and partial card digits to any web page, meaning the page&\#x27;s own scripts — not just 1Password — can receive those values. The published demo only runs in Chromium browsers \(Chrome, Edge, and Brave\), so whether Firefox or Safari users face the same exposure is not established, and the affected browser set should be treated as unresolved. No fix or patch is described in the available material, leaving users to weigh disabling the extension&\#x27;s autofill against the convenience it provides.

**「Community discussion」** Commenters debated whether password-manager browser extensions are inherently riskier than native autofill integrations; one said 1Password moved the full manager into the extension after Manifest V2 deprecation, while another argued the flaw reflects a browser security-model failure rather than a 1Password-specific one. Others asked whether the issue affects all browsers, noting the demo page says its checks run only in Chromium browsers, and compared possible mitigations such as short vault-lock timers and clipboard clearing.

<details><summary>References</summary>
<ul>
<li><a href="https://www.terra.security/blog/1leak-1password-autofill-leak">1 Password Autofill Leaked Name , Email &amp; Card Digits</a></li>
<li><a href="https://news.ycombinator.com/item?id=50939439">1 Password Autofill Leaked Name , Email and Card ... | Hacker News</a></li>

</ul>
</details>

**Tags**: `#security`, `#password-managers`, `#browser-extensions`, `#privacy`, `#vulnerability`

---

<a id="item-tech-news-7"></a>
### [Reported Keycloak Auth Bypass and Account Takeover Under Review](https://nvd.nist.gov/vuln/detail/cve-2026-127227) ⭐️ 7.0/10

A reported Keycloak authentication bypass and account-takeover vulnerability, identified as CVE-2026-127227, is under discussion with a CERT-EU advisory linked as the primary reference. The item does not provide clear affected-version ranges or exploit details, and commenters disagree on scope and severity, including whether passkey and federated-login flows are involved. Teams running Keycloak should verify the report against the advisory and vendor guidance before planning upgrades.

hackernews · mahmoudimus · Dec 17, 20:44 · [Discussion](https://news.ycombinator.com/item?id=50942394)

**「Background」** Keycloak&\#x27;s identity brokering lets a realm delegate authentication to an external identity provider, so the broker login flow is the step that ties the external sign-in back to a Keycloak session. The NVD entry for CVE-2026-127227 says the flaw is in that flow: Keycloak marked the broker login finished in the authentication session without tracking which user completed it, and the attacker needs a valid brokered account. That missing user binding is the prerequisite for the reported session user-switching bypass.

**「What operators must do」** Because the flaw lets anyone holding a valid brokered account switch the session to any local user, including realm administrators, teams that enable identity brokering must treat every external identity provider they trust — Apple, Google, or otherwise — as a potential path to full realm compromise, not just a risk for externally exposed deployments. The fix ships in Keycloak 26.8.3, so affected installations need to upgrade to that release rather than rely on restricting brokering to trusted providers.

**「Community Discussion」** Commenters debated severity and scope: one described it as a user-switching bug affecting passkeys and federated login and said it is less severe for internal-only deployments, while another questioned whether it affects non-Red Hat Keycloak and allows takeover of any account. A separate upgrade report warned that a large EVENT\_ENTITY table can make an index migration lock the database, suggesting truncation or expiry cleanup before upgrading.

<details><summary>References</summary>
<ul>
<li><a href="https://nvd.nist.gov/vuln/detail/cve-2026-127227">NVD-CVE-2026-127227</a></li>
<li><a href="https://blog.ostorlab.co/keycloak-broker-account-takeover-cve-2026-127227.html">Keycloak Identity Brokering Account Takeover (CVE-2026-127227)</a></li>
<li><a href="https://www.uptycs.com/resources/threat-bulletins/20261216/cve-2026-127227-keycloak-account-takeover-via-reusable-post-broker-login-state">CVE-2026-127227: Keycloak Account Takeover via Reusable Post ...</a></li>
<li><a href="https://access.redhat.com/security/cve/cve-2026-127227">CVE-2026-127227 - Red Hat Customer Portal</a></li>

</ul>
</details>

**Tags**: `#Keycloak`, `#security vulnerability`, `#authentication bypass`, `#open source`, `#identity management`

---

<a id="item-tech-news-8"></a>
### [Magnolia announces free post-quantum certificate authority in Europe](https://blog.magnolia-ca.eu/hello/) ⭐️ 7.0/10

Magnolia announced a free post-quantum certificate authority operated in Europe. The announcement does not name the post-quantum algorithms, say whether its roots are in major trust stores, give an issuance start date, or explain how certificates will be validated, so it is a stated plan rather than a demonstrated generally available CA. Hacker News discussion focuses on Merkle Tree Certificates and on how ACME issuance would work if certificates are batched into trees.

hackernews · toomuchtodo · Dec 17, 20:30 · [Discussion](https://news.ycombinator.com/item?id=50942178)

**「Background」** Merkle Tree Certificates \(MTCs\) are a draft specification from the IETF PLANTS working group for compact, efficient post-quantum certificates, an approach aimed at easing the performance burden that larger post-quantum signatures place on the WebPKI. Cloudflare has also described building a post-quantum certificate authority around MTCs, so Magnolia&\#x27;s free European-operated CA arrives amid emerging MTC-based certificate-authority work rather than introducing the format itself.

**「Impact」** For European organizations, Magnolia lowers the cost of experimenting with post-quantum TLS certificates, but the announcement does not establish browser or OS trust-store inclusion, ACME client compatibility, or operational details. Teams should treat it as a test option until those trust and integration questions are confirmed.

**「Community discussion」** Commenters praised the experience of the team behind Magnolia, while one challenged the “post-quantum” label: it means no publicly disclosed classical or quantum attack, not a proof that quantum computers have no advantage. Others asked whether ACME issuance with Merkle Tree Certificates would make clients poll until the next tree head is published, and suggested issuing intermediates to ccTLD operators to spread load and improve resilience.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.cloudflare.com/pq-ca-with-mtcs/">Building a post - quantum certificate authority with Merkle Tree ...</a></li>
<li><a href="https://www.youtube.com/watch?v=3P2kwfp2BRk">Cloudflare Is Building a Post - Quantum CA | Merkle Tree Certificates</a></li>
<li><a href="https://www.encryptionconsulting.com/merkle-tree-certificates/">Merkle Tree Certificates &amp; Post - Quantum WebPKI</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#certificate authorities`, `#Merkle Tree Certificates`, `#PKI`, `#ACME`

---

<a id="item-tech-news-9"></a>
### [Canada&\#x27;s Bill C-22 Passes, Drawing Privacy and Surveillance Backlash](https://openmedia.org/press/item/bill-c-22s-passage-is-a-generational-mistake) ⭐️ 7.0/10

Canada&\#x27;s Bill C-22 has passed, according to OpenMedia&\#x27;s press release, which calls the privacy and lawful-access legislation a &quot;generational mistake&quot; and links to criticism from Michael Geist and to Hacker News threads saying companies are leaving Canada. The supplied item is an advocacy statement rather than a close legal or technical analysis, and it does not lay out the bill&\#x27;s specific obligations, thresholds, or implementation timeline. The linked discussion names Windscribe&\#x27;s departure and raises related concerns about Bill C-34 and AI services.

hackernews · laurex · Dec 17, 14:24 · [Discussion](https://news.ycombinator.com/item?id=50936183)

**「Background」** Bill C-22, introduced in March 2026 as the Lawful Access Act, would amend the Criminal Code and the CSIS Act to require service providers to enable lawful access requests, including examination of computer data. As it cleared its final legislative hurdle, the bill&\#x27;s final version omitted stronger encryption protections, additional limits on metadata retention, and other key safeguards that critics had sought.

**「Service exits hit Canadian users first」** The concrete consequence for Canadian users is reduced access to privacy-focused services: Windscribe has said it is leaving the country, and Signal, NordVPN and Windscribe had warned they would pull out if C-22 passed, according to press coverage. The government&\#x27;s stated position is that these companies are misreading the bill, so organizations planning Canadian deployments should treat the compliance requirements as unsettled rather than resolved.

**「Community discussion」** Commenters split between calls to organize against the bill and frustration that the thread lacks close textual analysis; erentz asked for specific provisions and said much of the criticism reads as allegations, while AlanYx pointed to Bill C-34&\#x27;s safety-reporting and retention requirements and broad &quot;chatbot service&quot; definition as a related risk to zero-data-retention AI services in Canada. dannyobrien argued that legislative overreach can instead spur digital-rights organizing, citing the U.S. Communications Decency Act.

<details><summary>References</summary>
<ul>
<li>Bill C-22 Clears Final Legislative Hurdle - Chamber of Progress</li>
<li>Government Bill (House of Commons) C-22 (45-1) - Lawful Access Act, 2026</li>
<li>The new lawful access bill is better, but C-22 still needs work</li>
<li>canadian tech company leaves the country over carney government&#x27;s ...</li>
<li>Tech Exodus: Why Bill C-22&#x27;s Privacy and Security Risks Will Drive Digital ...</li>

</ul>
</details>

**Tags**: `#privacy legislation`, `#Canada`, `#surveillance`, `#tech policy`, `#AI regulation`

---

<a id="item-tech-news-10"></a>
### [EU fines TikTok €1.91B under DSA over addictive design](https://digital-strategy.ec.europa.eu/en/news/commission-fines-tiktok-eur191-billion-breaching-digital-services-act?hl=zh-CN) ⭐️ 7.0/10

On 17 December, the European Commission fined TikTok €1.91 billion under the Digital Services Act, the largest penalty since the law took effect. The Commission found that infinite scrolling, autoplay and personalized recommendations created serious risks to users&\#x27; health, especially minors, and that TikTok did not take sufficient mitigating measures. It ordered TikTok to submit a remediation plan by the end of May 2027, including disabling addictive features and adding rest reminders. TikTok rejected the decision as politically motivated rather than evidence-based and said it will appeal to the EU courts.

telegram · zaihuapd · Dec 17, 14:32

**「Background」** The Digital Services Act is the EU&\#x27;s platform-accountability rulebook; it requires designated large platforms to assess and mitigate systemic risks, including risks to minors&\#x27; physical and mental well-being. The Commission&\#x27;s decision applies that risk-mitigation framework to product-design features such as infinite scroll and autoplay, rather than to a specific piece of content.

**「Impact」** TikTok must submit a remediation plan by the end of May 2027 that includes disabling addictive features and adding rest reminders, making feed and recommendation design the focus of its DSA compliance. TikTok&\#x27;s announced appeal means the final outcome remains contested.

<details><summary>References</summary>
<ul>
<li><a href="https://digital-strategy.ec.europa.eu/en/news/commission-fines-tiktok-eur191-billion-breaching-digital-services-act">Commission fines TikTok €1.91 billion for breaching the ...</a></li>

</ul>
</details>

**Tags**: `#EU Digital Services Act`, `#TikTok`, `#platform regulation`, `#addictive design`, `#minor safety`

---

<a id="item-tech-news-11"></a>
### [AMD says Radeon RX 5000/6000 vBIOS flaws won&\#x27;t be fixed](https://news.qq.com/rain/a/20261216A07S9B00) ⭐️ 7.0/10

AMD published two security advisories on December 8, 2026, disclosing vulnerabilities in Radeon vBIOS and other firmware, including CVE-2023-20502, rated 8.5 under CVSS 4.0. AMD said RX 5000 and RX 6000 series cards will not receive fixes because hardware limitations prevent firmware updates, while RX 7000 series has fixed firmware and RX 9000 series is unaffected. The vulnerabilities mainly require local access, limiting remote exposure.

telegram · zaihuapd · Dec 17, 15:02

**「Background」** The flaws are in the video BIOS, the low-level GPU firmware; Guru3D reports that the highest-severity issue, CVE-2023-20502, concerns the video boot loader. AMD&\#x27;s advisory AMD-SB-6023 states that mitigation requires the AMD Radeon Firmware Updater tool, making firmware-update support the key distinction between cards that can be patched and those that cannot.

**「What affected users can do」** RX 5000/6000 owners cannot patch the vBIOS flaws, including CVE-2023-20502, so the practical mitigation is limiting local/privileged access; RX 7000 owners can use AMD&\#x27;s Radeon Firmware Updater, but partner-card fixes depend on the board manufacturer.

<details><summary>References</summary>
<ul>
<li><a href="https://www.amd.com/en/resources/product-security/bulletin/amd-sb-6023.html">AMD Video BIOS Vulnerabilities</a></li>
<li><a href="https://www.guru3d.com/story/amd-radeon-vbios-security-flaws-leave-rx-5000-and-rx-6000-owners-without-fixes/">AMD Radeon vBIOS Security Flaws Leave RX 5000 and RX 6000 ...</a></li>
<li><a href="https://www.amd.com/en/resources/product-security/bulletin/amd-sb-6023.html">AMD Video BIOS Vulnerabilities</a></li>
<li><a href="https://thebackroomtech.com/amd-radeon-vbios-vulnerability-limited-fixes/">AMD Radeon vBIOS vulnerability affects multiple GPU ...</a></li>
<li><a href="https://www.guru3d.com/story/amd-radeon-vbios-security-flaws-leave-rx-5000-and-rx-6000-owners-without-fixes/">AMD Radeon vBIOS Security Flaws Leave RX 5000 and RX 6000 ...</a></li>

</ul>
</details>

**Tags**: `#GPU security`, `#AMD Radeon`, `#vBIOS`, `#vulnerability`, `#hardware support`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Nostalgia for the Old Internet Is Nostalgia for Adolescence](https://seangoedecke.com/the-internet-didnt-get-worse-you-just-got-old/) ⭐️ 4.0/10

rss · Sean Goedecke · Dec 18, 00:00

**「Background」** Responding to a new wave of nostalgia prompted by Randall Munroe’s xkcd comic “Internet Friends,” Sean Goedecke questions the premise that the pre-2005 internet was fundamentally better. His essay examines why forums, IRC, and early social media feel lost to those who came of age online.

**「Solution」** Goedecke, who spent his formative years on the 2000s text internet, argues that the qualities people associate with that era—giddy novelty, abundant free time for niche communities, and obsession with inside jokes—were really characteristics of being a teenager. He notes that nostalgic accounts tend to describe first girlfriends, lasting friend groups, and mind-opening ideas, all normal childhood experiences that each generation has through different platforms, from phpBB and IRC to Reddit, YouTube, Discord, and Twitch. He warns that nostalgia whitewashes the old internet’s misogyny, contempt culture, and gatekeeping, including the refrain that “there are no girls on the internet.” If people truly want the old experience, he says, 4chan has operated since 2003 with anonymous niche communities and strict subcultures, but most people avoid it because of regressive norms and worse discussion. He also disputes the idea that niche, feed-free spaces are hard to find today, pointing to Discord, small subreddits, and Bluesky, and attributes his own reduced participation to having other priorities rather than higher barriers.

**「Takeaway」** Goedecke concludes that what people miss is not the old internet but the experience of encountering friends, ideas, and subcultures for the first time as a teenager. That feeling cannot be rebuilt through a better platform; it requires cultivating wonder in the present.

**Tags**: `#internet culture`, `#online communities`, `#nostalgia`, `#gatekeeping`, `#content moderation`

---

## Financial News

<a id="item-finance-news-1"></a>
### [US Senate passes connected-vehicle bill seeking to bar Chinese automakers until 2042](https://m.thepaper.cn/newsDetail_forward_34721527?hl=zh-CN) ⭐️ 7.0/10

The US Senate unanimously passed an amended version of the Connected Vehicle Security Act of 2026 on Dec. 16 that would bar vehicles from Chinese, Russian, Iranian and North Korean automakers from being imported, sold or manufactured in the US until at least 2042, and would phase in limits on connected-vehicle communications hardware and software, with Chinese ownership thresholds raised to 25% before 2029 and 20% from 2030. Chinese Foreign Ministry spokesperson Guo Jiakun urged Washington to stop treating trade issues as political or security matters, saying Beijing would closely monitor the bill, which has returned to the House for another vote and still requires the president&\#x27;s signature to become law.

telegram · zaihuapd · Dec 17, 07:50

**「Background」** The Senate passed the revised bill unanimously on Dec. 16; because it was amended, it must return to the House for another vote and then be signed by the president before it can become law.

**「Who would be affected」** If enacted, the ban would reach beyond imports to vehicles assembled inside the US by Chinese-owned companies and to third-country production, according to an analysis of the bill text, putting Chinese automakers&\#x27; US sales and factory plans at risk; the measure still needs a new House vote and the president&\#x27;s signature.

<details><summary>References</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20261217A0A87A00">美参议院通过《2026年联网汽车安全法案》，禁止关联中国等联网车辆入...</a></li>
<li><a href="https://news.qq.com/rain/a/20261210A0F2MI00">美国给中国车划下15年红线：拆解《2026联网车辆安全法案》</a></li>

</ul>
</details>

**Tags**: `#美国参议院`, `#网联汽车安全法案`, `#中国汽车`, `#中美经贸`, `#汽车进口禁令`

---

<a id="item-finance-news-2"></a>
### [China regulator penalizes Kuaishou 417 million yuan over food-store vetting](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=3951529932942218615) ⭐️ 7.0/10

China&\#x27;s State Administration for Market Regulation said Kuaishou was fined and had a total of 417 million yuan confiscated after it failed to legally review the qualifications of 3,740 online catering stores, and it was ordered to suspend new online food-delivery store registrations for three months.

telegram · zaihuapd · Dec 17, 10:30

**「Background」** The case is part of a broader crackdown on &quot;ghost takeaways&quot; — unlicensed operators who use forged or borrowed permits and fake addresses to pose as legitimate restaurants on delivery apps. In April 2026, the market regulator fined seven platforms a combined 3.597 billion yuan over 67,604 such stores, and new rules require platforms to verify licenses through on-site checks rather than paperwork alone.

<details><summary>References</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20260226A076WW00">如何整治“幽灵外卖”？市场监管总局详解网络餐饮新规_腾讯新闻</a></li>
<li><a href="https://www.cfsn.cn/news/detail/22/345590.html">平台“幽灵外卖”案深度解读——35.97亿罚单背后的法律适用与执法要点</a></li>

</ul>
</details>

**Tags**: `#快手`, `#幽灵外卖`, `#食品安全监管`, `#行政处罚`, `#平台经济`

---
---
layout: default
title: "Horizon Summary: 2026-12-31 (EN)"
date: 2026-12-31
lang: en
---

{% raw %}
> From 35 items, 7 important content pieces were selected

---

**Technology News**
1. [US Agencies Urge Faster Post-Quantum Migration; NIST Sets 2027 Ban](#item-tech-news-1) ⭐️ 8.0/10
2. [Ladybird releases Windows alpha of its independent browser engine](#item-tech-news-2) ⭐️ 7.0/10
3. [40C3 Talk Shows Terminal Emulators Can Be Fingerprinted](#item-tech-news-3) ⭐️ 7.0/10
4. [Open-source UEFI tool reportedly unlocks RTX 40-series GPU cores](#item-tech-news-4) ⭐️ 7.0/10

**Financial News**
1. [Fed Minutes Signal More Rate Hikes, Some Open to 50-Basis-Point Moves](#item-finance-news-1) ⭐️ 9.0/10
2. [China Regulators Inspect Payment Terms at BYD, Seres and Other Automakers](#item-finance-news-2) ⭐️ 7.0/10
3. [China&\#x27;s market regulator issues ten rules on food-delivery platform subsidies](#item-finance-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [US Agencies Urge Faster Post-Quantum Migration; NIST Sets 2027 Ban](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) ⭐️ 8.0/10

Five US government agencies, including the NSA, issued a joint statement on December 30 calling for accelerated migration to post-quantum cryptography. NIST updated its guidance the same day: elliptic-curve algorithms below 384 bits are now deprecated and will be prohibited after December 31, 2027. The statement names DSA, deprecated Diffie-Hellman groups, and pairing-based cryptography as the most vulnerable and requiring immediate mitigation, and lists P-256 and Ed25519 among affected elliptic-curve algorithms. RSA and similar algorithms are deprecated after the end of 2028, with full prohibition planned after the end of 2032.

telegram · zaihuapd · Dec 31, 01:54

**「Context」** Post-quantum cryptography refers to public-key algorithms designed to resist attacks from quantum computers. The NSA&\#x27;s page identifies this as a follow-up joint statement, indicating it builds on an earlier US government advisory on the same migration. Separately, Cloudflare reportedly moved its full post-quantum migration forward to the end of 2027 under Project Quantum Leap, following coordinated advisories from NSA, CISA, ONCD, UK NCSC, and major tech firms.

**「Impact」** Organizations running systems that rely on sub-384-bit elliptic curves, DSA, deprecated Diffie-Hellman groups, or pairing-based cryptography face a hard deadline of December 31, 2027, and must plan RSA replacement before the end of 2028. Commenters also raised how the guidance interacts with FIPS encryption requirements under NIST 800-171 and CMMC 2.0.

**「Community Discussion」** Commenters disagreed on whether the statement is a rehash of the previous announcement: one argued it adds much more specific guidance on algorithm classes and individual algorithms, while another called it a reiteration with greater urgency. Others noted a sharper focus on Diffie-Hellman and pairing-based schemes and questioned the implications for Bitcoin signatures and for FIPS requirements in NIST 800-171 and CMMC 2.0.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post - quantum cryptography - Wikipedia</a></li>
<li><a href="https://codebumble.net/insights/cloudflare-project-quantum-leap-2027-pqc-migration">What Cryptographers Said About Cloudflare PQC 2027 | Codebumble</a></li>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/">USG Follow-Up Joint Statement on Post - Quantum Cryptography</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#NIST`, `#cryptography policy`, `#elliptic curve cryptography`, `#security standards`

---

<a id="item-tech-news-2"></a>
### [Ladybird releases Windows alpha of its independent browser engine](https://ladybird.org/posts/windows-alpha/) ⭐️ 7.0/10

Ladybird has released alpha builds for Windows, extending its from-scratch, non-Chromium browser engine beyond macOS and Linux. The Windows build is an early alpha rather than a stable release, and the announcement does not specify supported Windows versions or feature parity with the other platforms.

hackernews · frabjoused · Dec 30, 16:50 · [Discussion](https://news.ycombinator.com/item?id=51120999)

**「Independent engine context」** Ladybird is an open-source browser built from scratch with its own rendering engine rather than a Chromium or Firefox derivative. Its Windows alpha follows earlier macOS and Linux alpha builds, making the engine available on a third desktop platform.

**「Embedding and testing interest」** Developers interested in embedding a non-Chromium engine now have a Windows build to evaluate, though the alpha status means compatibility and stability should be treated as provisional. Community reports also suggest extension support is already being tested, including a Firefox-signed uBlock Origin package.

**「Community experience」** Commenters described Ladybird as promising for embedding because of its small runtime, APIs, and license, while one macOS tester reported some canvas-heavy sites and a WebAssembly instrument running slower than in Chrome. Another commenter measured memory rising from 112 MB on an empty start to about 1.5 GB with five or six heavy sites, then dropping to 180 MB after closing them, and praised the browser for making no immediate outbound requests on first launch.

<details><summary>References</summary>
<ul>
<li><a href="https://ladybird.org/posts/windows-alpha/">Ladybird is now available for Windows - Ladybird</a></li>
<li><a href="https://xerj.org/science/ladybird-2026-53-0-windows-browser-alpha">Ladybird 2026.53.0: Windows x64 Web Browser Alpha - xerj.org</a></li>

</ul>
</details>

**Tags**: `#browser engines`, `#open source`, `#Windows`, `#web platform`, `#software engineering`

---

<a id="item-tech-news-3"></a>
### [40C3 Talk Shows Terminal Emulators Can Be Fingerprinted](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 7.0/10

A 40C3 conference talk, &quot;Fingerprinting the Terminally Online: Lies, Damned Lies, and Term=Xterm-256color,&quot; demonstrates that terminal emulators can be identified and fingerprinted by sending them crafted escape sequences and observing their responses. The techniques include response timing, such as the latency of automatic Cursor Position Report replies, and Unicode width measurements, where terminals that do not self-identify can still be distinguished by how they render character widths. The talk is a security and privacy deep-dive with working tools rather than a product announcement, and the speaker said the fingerprinting code would be published after the congress.

hackernews · ryan-c · Dec 30, 13:37 · [Discussion](https://news.ycombinator.com/item?id=51118740)

**「Why terminal fingerprinting matters」** Terminals typically advertise themselves through the TERM environment variable, such as xterm-256color, but that value is set by the user or the connecting session and does not necessarily reflect the actual emulator. Fingerprinting instead relies on behavioral differences between emulators, so a remote service can infer which software is running even when the declared TERM value is generic or misleading.

**「Practical implications」** Because the probes are ordinary escape sequences delivered over the terminal stream, a remote server, SSH session, or web-based terminal can collect the identifying signals without the user&\#x27;s cooperation. Commenters noted that auto-detecting color depth through such heuristics is unreliable and arguably a privacy invasion, and one suggested asking the user what output they see instead.

**「Community discussion」** A commenter who has worked on the topic for several years pointed to existing tools for identifying terminals by Unicode width measurements and by Cursor Position Report latency, calling the automatic response times very distinctive. Another commenter said their setup leaks nothing because they use 9term and Acme rather than a conventional terminal emulator, while others asked whether the demo&\#x27;s fingerprinting code would be released and shared a link to an online fingerprinting demo.

**Tags**: `#terminal-emulators`, `#fingerprinting`, `#privacy`, `#security`, `#escape-sequences`

---

<a id="item-tech-news-4"></a>
### [Open-source UEFI tool reportedly unlocks RTX 40-series GPU cores](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 7.0/10

An open-source tool called nv-uefi-unlocker reportedly re-enables soft-disabled compute units on several RTX 40-series GPUs by modifying temporary registers at the UEFI stage, without hardware modification or VBIOS flashing. Community tests cited by the source claim the RTX 4050 mobile gains 20% more cores, reaching 3,072 and a 13% benchmark improvement, while the RTX 4080 reportedly matches the 4080 Super and the RTX 4090 reaches 16,896 cores. The tool cannot bypass physical fuses, does not change memory specifications, and requires adjusting Secure Boot settings; the source recommends it only for hardcore enthusiasts.

telegram · zaihuapd · Dec 31, 00:00

**「Background」** The project&\#x27;s GitHub repository describes nv-uefi-unlocker as a UEFI pre-driver NVIDIA GPU unlocker covering the GTX 16 and RTX 20, 30, and 40 series, with users booting from a USB stick to unlock the GPU before continuing into Windows, Linux, or another operating system. The source frames the approach as a return of GPU core unlocking, which here targets units that are soft-disabled rather than physically fused off.

**「Impact」** Because the change is applied at boot and reverts to factory state after power loss, users would need to repeat the unlock procedure each time and accept altered Secure Boot settings; the reported gains are limited to compute units, since memory specifications are unchanged.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/physicsdolphin/nv-uefi-unlocker">GitHub - physicsdolphin/ nv - uefi - unlocker : UEFI pre-driver NVIDIA...</a></li>
<li><a href="https://github.com/physicsdolphin/nv-uefi-unlocker/blob/main/README.en.md">nv - uefi - unlocker /README.en.md at main...</a></li>

</ul>
</details>

**Tags**: `#GPU hardware`, `#hardware modding`, `#UEFI`, `#open source`, `#NVIDIA RTX 40`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Fed Minutes Signal More Rate Hikes, Some Open to 50-Basis-Point Moves](https://www.cnbc.com/2026/12/30/fed-officials-see-more-rate-hikes-ahead-with-some-open-to-bigger-moves-minutes-show.html) ⭐️ 9.0/10

Federal Reserve officials at their Dec. 8-9 meeting said further interest rate increases would likely be appropriate, with a couple of participants saying a 50-basis-point move could become warranted if inflation failed to show convincing progress toward the 2% target. The committee unanimously raised the federal funds rate to a range of 4%-4.25%, and its updated projections pointed to at least two more increases in 2027.

rss · CNBC Finance · Dec 30, 19:43

**「Background」** The minutes also showed officials raised their collective estimate of the neutral rate — the level that neither restricts nor boosts growth — to 3.4%, up 0.2 percentage point from September and 0.4 point from a year earlier, citing strong investment demand and productivity growth. Most participants judged that progress toward the inflation goal had stalled, attributing persistent price pressures to demand for data center inputs, elevated energy prices and tariff pass-through costs.

**「Impact」** Markets are pricing a high probability of another quarter-point increase at the Jan. 26-27 meeting, and traders see a strong likelihood of a final hike later in 2027 before the Fed pauses to assess the effects on financial conditions.

**Tags**: `#monetary policy`, `#Federal Reserve`, `#interest rates`, `#inflation`, `#FOMC minutes`

---

<a id="item-finance-news-2"></a>
### [China Regulators Inspect Payment Terms at BYD, Seres and Other Automakers](https://www.cls.cn/detail/2577259) ⭐️ 7.0/10

China&\#x27;s Ministry of Industry and Information Technology and the State Administration for Market Regulation sent third-party experts to inspect payment practices at BYD, Seres, SAIC, Sunwoda and CALB, pressing them to pay suppliers on time under the regulation on timely payment to small and medium-sized enterprises. The ministry said it will next set up a standing supervision mechanism that assesses automakers&\#x27; and battery makers&\#x27; payment practices through company reporting, task-force verification, expert review and public release.

telegram · zaihuapd · Dec 30, 10:01

**「Background」** The inspections follow the regulation on ensuring timely payment to small and medium-sized enterprises, which requires companies to pay supplier bills promptly; the source gives no specific payment-cycle figures or penalties.

**「Impact」** Small and medium-sized suppliers to China&\#x27;s auto and battery industries could see faster payment as the inspections and planned public disclosure of payment assessments put pressure on large buyers.

**Tags**: `#China regulation`, `#auto industry`, `#supply chain finance`, `#SME payments`, `#battery sector`

---

<a id="item-finance-news-3"></a>
### [China&\#x27;s market regulator issues ten rules on food-delivery platform subsidies](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=7818677859660477132&amp;amp;channelId=1215) ⭐️ 7.0/10

China&\#x27;s State Administration for Market Regulation issued ten rules on December 30 barring food-delivery platforms from forcing merchants or riders to bear subsidy costs and requiring at least seven days&\#x27; public notice of subsidy terms, including amounts, types and start and end dates.

telegram · zaihuapd · Dec 30, 12:53

**「Background」** The regulator said platforms&\#x27; competition through subsidies, prices and control of traffic harms merchants, riders and consumers and intensifies irrational competition, and the rules also bar long-term, large subsidies that exclude or restrict competition.

**「Impact」** The rules directly affect food-delivery platforms, the merchants and riders on them, and consumers, though the item gives no effective date, penalties or enforcement details.

**Tags**: `#regulation`, `#food-delivery platforms`, `#subsidies`, `#competition policy`, `#China`

---
{% endraw %}

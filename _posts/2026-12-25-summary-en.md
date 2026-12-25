---
layout: default
title: "Horizon Summary: 2026-12-25 (EN)"
date: 2026-12-25
lang: en
---

{% raw %}
> From 31 items, 7 important content pieces were selected

---

**Technology News**
1. [Zero-Click AirDrop Exploit Chain Built From TLS Bug](#item-tech-news-1) ⭐️ 8.0/10
2. [Backdoor Reported in Upstream anacron Versions 2.3-46 to 2.3-53](#item-tech-news-2) ⭐️ 8.0/10
3. [Jensen Huang says Nvidia will become a frontier AI model company](#item-tech-news-3) ⭐️ 7.0/10
4. [Dutch court orders Meta to halt smart glasses sales](#item-tech-news-4) ⭐️ 7.0/10
5. [Arm Hackintosh Runs macOS with Custom Metal Driver for AMD RDNA3](#item-tech-news-5) ⭐️ 7.0/10
6. [Tencent Hunyuan releases and open-sources Hy4.1 flash](#item-tech-news-6) ⭐️ 7.0/10

**Financial News**
1. [Reuters: Dreame Shelves Hong Kong IPO and Cuts About 10,000 Jobs After State Funding Tightens](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Zero-Click AirDrop Exploit Chain Built From TLS Bug](https://calif.io/research/airdrop) ⭐️ 8.0/10

A researcher has published a technical write-up of a full zero-click AirDrop exploit chain that combines a TLS bug with an iOS PDF viewer vulnerability. The TLS flaw lets an attacker impersonate the phone&\#x27;s owner so AirDrop accepts and opens a PDF without user interaction, and the PDF flaw then provides the next stage of the chain. The work is a research disclosure rather than a shipped fix or an independently measured result, and the write-up also describes three critical iOS exploits, including a sandbox escape, that the researcher says are being held back.

hackernews · tech234a · Dec 24, 21:42 · [Discussion](https://news.ycombinator.com/item?id=51043148)

**「Context」** AirDrop relies on identity and trust checks to decide whether to accept a file from a nearby sender, so a flaw in that TLS-based identity check can turn a normally user-approved transfer into an automatic one. The researcher&\#x27;s own account describes a five-stage chain running from AirDrop impersonation to kernel code execution, with the TLS bug letting a laptop pass as the phone&\#x27;s owner so the PDF is accepted and opened.

**「Mitigation and Disclosure Concerns」** Lockdown Mode reduces exposure because the phone asks before accepting a file instead of accepting it automatically, but the forged identity still works, so the request can appear to come from the user&\#x27;s own device or a contact. Commenters also question whether the three held-back iOS exploits, including the sandbox escape, were reported to Apple.

**「Community Discussion」** Commenters argued that iOS is repeatedly susceptible to this class of PDF viewer exploit and asked why the viewer or its library is not sandboxed, while another noted that other platforms are vulnerable to similar PDF flaws and that combining the AirDrop and PDF bugs is especially dangerous. One commenter questioned whether the researcher disclosed the three held-back iOS exploits to Apple or is waiting for a nation state to obtain them.

<details><summary>References</summary>
<ul>
<li><a href="https://calif.io/research/airdrop">A full 0 - click AirDrop chain from a TLS bug , plus a second attack...</a></li>

</ul>
</details>

**Tags**: `#security`, `#iOS`, `#AirDrop`, `#exploit-chain`, `#TLS`

---

<a id="item-tech-news-2"></a>
### [Backdoor Reported in Upstream anacron Versions 2.3-46 to 2.3-53](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

An oss-security report describes a backdoor in upstream anacron affecting versions 2.3-46 through 2.3-53, with the report dated December 24, 2026. The linked report itself was not included in the supplied material, so the technical mechanism and exploitation requirements are not independently confirmed here. Commenters state that Debian stable releases are outside the affected range, while Ubuntu 26.10 and Kali Linux shipped affected packages.

hackernews · amlweems · Dec 24, 19:48 · [Discussion](https://news.ycombinator.com/item?id=51041924)

**「Background」** Anacron is a cron-like scheduler that runs periodic jobs on systems that are not continuously powered on, such as laptops and desktops. The oss-security report says the backdoor was found during an audit of Debian packages and affects versions 2.3-46 through 2.3-53.

**「Impact」** Users of affected anacron versions should treat the package as compromised; commenters report that Ubuntu 26.10 and Kali Linux shipped affected builds, while Debian stable releases such as trixie \(2.3-43\) are outside the range. A commenter also reports that Ubuntu 26.10 desktop and Debian testing live images install anacron by default, so checking the installed version is necessary before assuming a system is unaffected.

**「Community Discussion」** Commenters questioned why a large change to an old, stable package was merged without apparent scrutiny, and debated the backdoor&\#x27;s apparent local-privilege-escalation scope and the need for an attacker to write a payload file under /tmp. One commenter reported that anacron adds mail headers to the payload file, changing its size, and suggested grepping /tmp for a hardcoded Message-ID string instead of relying on a 4096-byte file size.

<details><summary>References</summary>
<ul>
<li>oss-security - backdoor in upstream anacron since Dec 2025</li>

</ul>
</details>

**Tags**: `#security`, `#supply-chain`, `#linux`, `#open-source`, `#vulnerability`

---

<a id="item-tech-news-3"></a>
### [Jensen Huang says Nvidia will become a frontier AI model company](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda) ⭐️ 7.0/10

Jensen Huang said Nvidia will now position itself as a frontier AI model company, according to a brief report that provides no technical details or timeline. Huang also said Nvidia would rent rather than sell chips where end-use questions exist, a shift toward hardware-as-a-service. The report does not specify which models Nvidia will build, how they will be released, or whether the plan is a shipped capability or an announced intention.

hackernews · theanonymousone · Dec 24, 11:33 · [Discussion](https://news.ycombinator.com/item?id=51036170)

**「Context」** Nvidia had already announced open-weight models, including Nemotron 4 for coding and agents, in December 2026, reinforcing its role as a major corporate model developer. Huang&\#x27;s latest statement extends that positioning toward frontier model development while keeping Nvidia&\#x27;s chip business central.

**「Implications」** If Nvidia pursues frontier models, it would compete directly with customers such as OpenAI, Anthropic, and Google, which also buy its GPUs. The rental model for chips where end-use questions exist could change how GPU buyers access hardware, though the report gives no terms or availability details.

**「Community discussion」** Commenters debated the strategic risks: one argued Nvidia would be competing with its own customers, while another said the biggest obstacle to becoming a frontier AI company is recruiting talent. A third commenter said robotics inference is likely to stay on-premises for latency, safety, and continuity reasons, making the robotics angle worth watching.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/01/nvidia-nemotron-4-open-models.html">Nvidia announces Nemotron 4 open models with Huang back as CEO</a></li>
<li>Nvidia Is Now a Frontier AI Model Company</li>

</ul>
</details>

**Tags**: `#Nvidia`, `#AI industry`, `#business strategy`, `#hardware`, `#robotics`

---

<a id="item-tech-news-4"></a>
### [Dutch court orders Meta to halt smart glasses sales](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 7.0/10

A Dutch court has ordered Meta to immediately stop selling its camera-equipped smart glasses in the Netherlands, ruling that the devices enable covert filming and pose an unacceptable threat to privacy. The Amsterdam District Court issued the order on Thursday, according to reports. The supplied item is a headline and link without article text, so the ruling&\#x27;s exact scope, remedies, and any appeal or enforcement details cannot be verified from the source.

hackernews · jacquesm · Dec 24, 11:23 · [Discussion](https://news.ycombinator.com/item?id=51036098)

**「Context」** The ruling targets Meta&\#x27;s camera-equipped smart glasses, which have drawn privacy scrutiny because they can record people without their knowledge or consent. Reports describe the Amsterdam District Court&\#x27;s decision as an immediate sales halt based on that covert-recording risk.

**「Impact」** The order immediately affects Meta&\#x27;s ability to sell the glasses in the Netherlands, and the court&\#x27;s reasoning centers on bystanders being unable to tell whether someone wearing normal-looking glasses is recording them. The supplied material does not establish whether the order covers existing inventory, online sales, or other Meta products.

**「Community discussion」** Commenters debated whether the ruling is justified, with one quoting the court&\#x27;s concern that bystanders must determine whether ordinary-looking glasses are Meta glasses and whether an LED indicates filming. Others argued that covert filming in public is already restricted under Dutch criminal law, while a commenter noted that the lawsuit also named eyewear maker Luxottica and that the glasses are sold under the Ray-Ban brand.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/24/dutch-court-meta-halt-sales-smart-glasses-netherlands.html">Dutch court orders Meta to halt sales of smart glasses in...</a></li>
<li><a href="https://www.aljazeera.com/news/2026/12/24/dutch-court-orders-meta-to-halt-sales-of-smart-glasses-over-privacy-fears">Dutch court orders Meta to halt sales of smart glasses ... | Al Jazeera</a></li>
<li><a href="https://edition.cnn.com/2026/12/24/europe/dutch-court-meta-smart-glasses-intl">Dutch court orders Meta to stop selling smart glasses over privacy...</a></li>

</ul>
</details>

**Tags**: `#smart glasses`, `#privacy`, `#regulation`, `#Meta`, `#surveillance`

---

<a id="item-tech-news-5"></a>
### [Arm Hackintosh Runs macOS with Custom Metal Driver for AMD RDNA3](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 7.0/10

Jeff Geerling documented an Arm-based Hackintosh project that runs macOS on a System76 Thelio Astra and includes a custom Metal driver for AMD RDNA3 GPUs. The write-up describes the driver as a technically novel effort because Metal does not provide public specifications for GPU driver authors. The project is a niche engineering demonstration rather than a shipped product, and the source provides no details on supported macOS versions, stability, or availability.

hackernews · trollied · Dec 24, 15:42 · [Discussion](https://news.ycombinator.com/item?id=51039008)

**「Background」** Hackintosh projects traditionally relied on Intel-based Macs, and the shift to Apple silicon and the eventual end of Intel Mac support raised doubts about whether the practice could continue. Geerling&\#x27;s project extends it to Arm hardware by pairing a Thelio Astra with a custom Metal driver for discrete AMD GPUs, a task complicated by Metal&\#x27;s lack of public driver specifications.

**「Impact」** For developers interested in Metal driver work, the project offers a concrete example of running macOS on non-Apple Arm hardware with discrete AMD graphics, though the source does not establish compatibility with specific macOS releases or production stability.

**「Community Discussion」** Commenter steelbrain noted that Metal is complicated and lacks specifications for GPU driver authors, and offered an extensive conformance suite in metal2vulkan for testing the driver. Other commenters said they had assumed the end of Intel Mac support would end Hackintosh efforts, and one argued that Apple&\#x27;s hardware is strong while its OS is the limiting factor.

**Tags**: `#hackintosh`, `#GPU drivers`, `#Metal`, `#Arm`, `#macOS`

---

<a id="item-tech-news-6"></a>
### [Tencent Hunyuan releases and open-sources Hy4.1 flash](https://mp.weixin.qq.com/s?src=11&amp;amp;timestamp=1798096080&amp;amp;ver=7167) ⭐️ 7.0/10

Tencent&\#x27;s Hunyuan team released and open-sourced Hy4.1 flash on December 24, a multimodal model with 220 billion total parameters and 12 billion active per token, text and image input, and a 1M-token context window. The team claims improved office, front-end development, and computer-operation abilities, including a 74.9% success rate on OSWorld 2.1, up 6.8 percentage points from Hy4 flash, at unchanged pricing. The flagship Hy4 was also updated to reduce overthinking and token use at the same price. These are vendor-reported figures from a brief summary, with no independent verification or technical deep-dive provided.

telegram · zaihuapd · Dec 24, 07:34

**「Context」** Hy4.1 flash is the successor to Hy4 flash, which the project&\#x27;s GitHub repository describes as also accepting text and image inputs with a context window of up to 1M tokens. The new model&\#x27;s repository confirms the same multimodal input and 1M-token context, so the headline changes are the parameter configuration and the claimed computer-use benchmark gain.

**「For developers」** Because the model is open-sourced and priced the same as Hy4 flash, teams already using Hy4 flash for office automation or computer-use agents can evaluate Hy4.1 flash as a drop-in upgrade without a pricing change, though the 74.9% OSWorld 2.1 result is a vendor claim that should be validated on their own tasks.

<details><summary>References</summary>
<ul>
<li>GitHub - Tencent-Hunyuan/Hy4.1-flash · GitHub</li>
<li>GitHub - Tencent-Hunyuan/Hy4-flash · GitHub</li>

</ul>
</details>

**Tags**: `#open-source models`, `#LLM release`, `#computer-use agents`, `#multimodal AI`, `#Tencent Hunyuan`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Reuters: Dreame Shelves Hong Kong IPO and Cuts About 10,000 Jobs After State Funding Tightens](https://www.reuters.com/business/retail-consumer/how-chinas-dreame-went-2-billion-state-pledges-bailout-2026-12-24) ⭐️ 7.0/10

Reuters, citing about 20 people familiar with the matter, reports that Dreame has shelved a planned 2027 Hong Kong IPO, previously valued at about RMB 70 billion, and cut its workforce by roughly 10,000 to 13,000 within four months after local state-fund approvals tightened. The company has wound down its satellite, auto and aviation units and turned to JD for support, with the terms of that support unspecified.

telegram · zaihuapd · Dec 24, 10:17

**「Background」** Dreame&\#x27;s expansion relied heavily on local government money: 23 of 29 funds linked to its Sky Factory unit had local government participation, with cumulative pledges of RMB 14.2 billion invested in more than 80 startups, according to Reuters. Former employees told the outlet the company treated government funds as an alternative revenue source, and founder Yu Hao had pushed for a USD 100 trillion ecosystem and more satellites than Elon Musk.

**「Impact」** The pullback leaves local governments that pledged the RMB 14.2 billion exposed to losses on their investments, and the roughly 10,000 job cuts mark a significant reduction for a large employer.

**Tags**: `#China`, `#state investment`, `#company distress`, `#IPO`, `#layoffs`

---
{% endraw %}

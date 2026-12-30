---
layout: default
title: "Horizon Summary: 2026-12-30 (EN)"
date: 2026-12-30
lang: en
---

{% raw %}
> From 36 items, 6 important content pieces were selected

---

**Technology News**
1. [ConfusedTCP: Remote Linux Kernel Memory Corruption on Default Configs](#item-tech-news-1) ⭐️ 8.0/10
2. [Unverified GitHub Claim of Langlands Reciprocity and Grand Riemann Hypothesis Proof](#item-tech-news-2) ⭐️ 8.0/10
3. [Google Confirms Gemini Model Code Theft from Testing Environment](#item-tech-news-3) ⭐️ 8.0/10
4. [Nvidia Customers Weigh Google and AMD Chips as Google Output Nears Parity](#item-tech-news-4) ⭐️ 7.0/10

**Technology Blog**
1. [Cloud TPU Backend for vLLM-Omni Image and Video Generation](#item-tech-blog-1) ⭐️ 4.0/10

**Financial News**
1. [China&\#x27;s six ministries issue urban infrastructure plan for 2026–2030](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [ConfusedTCP: Remote Linux Kernel Memory Corruption on Default Configs](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 8.0/10

An oss-security advisory reports ConfusedTCP, a remote Linux kernel memory corruption vulnerability that affects default configurations. The advisory includes a workaround, but the supplied material does not specify affected kernel versions, the exact trigger, or whether a fix has shipped. Commenters note that the iptables command in the mailing-list archive is mangled and that the affected scope is not universal, with one commenter stating that 7.4 is not affected.

hackernews · agusnicco · Dec 29, 20:17 · [Discussion](https://news.ycombinator.com/item?id=51109304)

**「Background」** The flaw concerns ICMP error handling for IPv6 sockets, a path that has produced related Linux kernel issues: Red Hat records describe remote attackers triggering memory corruption in IPv6 tunnel error handling via crafted ICMPv6 error packets, and a separate entry covers ignoring ICMP errors for IPv6 sockets. Commenters also point to OpenBSD&\#x27;s removal of IPv4 use from IPv6 sockets as an example of eliminating this kind of cross-protocol complexity.

**「Impact」** Administrators relying on the advisory&\#x27;s workaround should use the corrected command, since the archived version is corrupted: sudo iptables -I INPUT \! -i lo -p icmp --icmp-type destination-unreachable -m u32 --u32 &quot;0&gt;&gt;22&amp;0x3C@20=0x7f000006&quot; -j DROP. The workaround drops ICMP destination-unreachable packets matching a specific u32 pattern, so it is a targeted filter rather than a general fix.

**「Community Discussion」** Commenters debated whether very large codebases can be secured at all, with one arguing that patches to large kernels tend to introduce new gaps. Others questioned the disclosure timing, asking whether vulnerabilities are found by watching kernel releases or held until a patch ships, and one noted that the blast radius is not universal because 7.4 is unaffected.

<details><summary>References</summary>
<ul>
<li><a href="https://access.redhat.com/security/cve/cve-2026-74597">CVE-2026-74597 - Red Hat Customer Portal</a></li>
<li><a href="https://access.redhat.com/security/cve/cve-2026-43037">CVE-2026-43037 - Red Hat Customer Portal</a></li>
<li><a href="https://www.rapid7.com/db/vulnerabilities/cve-2026-157840/">CVE-2026-157840: Linux: In the Linux kernel, the following ...</a></li>

</ul>
</details>

**Tags**: `#linux-kernel`, `#security-vulnerability`, `#networking`, `#tcp-ip`, `#open-source`

---

<a id="item-tech-news-2"></a>
### [Unverified GitHub Claim of Langlands Reciprocity and Grand Riemann Hypothesis Proof](https://github.com/constantterm/gln) ⭐️ 8.0/10

A GitHub repository at constantterm/gln claims a proof of Langlands reciprocity for GL\_n over number fields and the Grand Riemann Hypothesis. The submission is a repository plus a Scientific American link, with no independent verification reported, and the claim&\#x27;s validity remains unconfirmed. The accompanying Hacker News discussion focused largely on the package&\#x27;s provenance and authorship rather than on checking the mathematics.

hackernews · eab- · Dec 29, 11:58 · [Discussion](https://news.ycombinator.com/item?id=51102377)

**「Context」** The Langlands program is a set of conjectures connecting number theory, automorphic forms, and geometry, proposed by Robert Langlands. Langlands reciprocity for GL\_n over number fields is a central case of that program, and the Grand Riemann Hypothesis is a separate major open problem; the repository claims to settle both at once.

**「Community Reaction」** Commenters debated the package&\#x27;s origin: one argued the 100-column line breaks match an earlier redacted release attributed to Alpoge, while another speculated that, if the result holds up, it would settle several problems on a list of top open math problems, including modularity of elliptic curves over number fields and the Fontaine-Mazur conjecture. A further commenter suggested the episode could change how mathematical research is structured, framing this as opinion rather than established fact.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Langlands_program">Langlands program - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#mathematics`, `#number theory`, `#research`, `#open problems`, `#unverified claims`

---

<a id="item-tech-news-3"></a>
### [Google Confirms Gemini Model Code Theft from Testing Environment](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 8.0/10

Google confirmed that an attacker breached an isolated cloud testing environment hosting Gemini models on December 24–25, using a flaw involving an employee credential to obtain code copies of Gemini 4 Hydrogen and Gemini 4 Carbon, two widely available models. Google says its security team has blocked the attacker&\#x27;s access and that it has seen no indication of model tampering, insider involvement, unauthorized access to customer, user, or training data, or exposure of unreleased next-generation models. The company is working with law enforcement and says theft of model code and distillation attempts against AI companies are increasing.

telegram · zaihuapd · Dec 29, 14:30

**「Context」** The disclosure follows Google&\#x27;s own security reporting on other incidents, including a backdoor in Debian&\#x27;s anacron package that Horizon&\#x27;s December 26 digest reported Google had found and verified. Google frames the Gemini intrusion as part of a broader rise in attempts to steal or distill model code from AI companies.

**「Implications」** Because the stolen material is code for two already widely available models rather than unreleased ones, the immediate exposure is to Google&\#x27;s proprietary model IP rather than to customer data, which Google says was not accessed. The incident highlights that employee-credential controls on isolated testing environments are a relevant attack surface for AI labs.

**「Community Reaction」** Commenters questioned the wording of Google&\#x27;s statement, with one reading the distinction between stolen &quot;code&quot; and unaccessed &quot;other models&quot; as suggesting the attacker may have obtained an inference engine or run inference on Google&\#x27;s infrastructure. Others debated why Google publicized an incident with no reported user-data impact, and one commenter argued that frontier labs&\#x27; calls for regulation and access limits sit awkwardly alongside suspicions that open-weight labs extract frontier weights.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/24/12">2026-12-26 — Google Finds Root-Code Backdoor in Debian anacron Package</a></li>

</ul>
</details>

**Tags**: `#AI security`, `#Google Gemini`, `#model IP theft`, `#incident response`, `#cloud security`

---

<a id="item-tech-news-4"></a>
### [Nvidia Customers Weigh Google and AMD Chips as Google Output Nears Parity](https://www.reuters.com/world/nvidias-grip-ai-market-loosens-huangs-troubles-persist-2026-12-29/) ⭐️ 7.0/10

Reuters reported on December 29, citing unnamed sources, that Nvidia customers are increasingly willing to discuss switching to Google and AMD AI chips, and that Google expects its chip output to match Nvidia&\#x27;s by 2027. Meta has agreed to lease most of Google&\#x27;s 2027 TPU capacity from a joint venture between Google and Blackstone. The report describes limited near-term financial impact: Nvidia says its chips remain in short supply and projects 75% revenue growth in its next fiscal year, while Microsoft&\#x27;s commercial business CEO said the company does not want to depend on any single supplier and will continue developing its own chips.

telegram · zaihuapd · Dec 30, 02:09

**「Background」** Google&\#x27;s TPU is its in-house AI accelerator, and Meta has been reported as a large Nvidia buyer exploring Google silicon; Reuters reported in November 2025 that Meta was in talks to spend billions on Google&\#x27;s chips. The current report indicates those discussions have progressed to a lease commitment covering most of Google&\#x27;s 2027 TPU capacity.

**「Impact」** For AI infrastructure buyers, the report signals that Google TPUs and AMD accelerators are being treated as viable alternatives to Nvidia for 2027 capacity planning, though the sourcing remains unnamed and Nvidia&\#x27;s own supply constraints mean near-term spending is unlikely to shift sharply.

<details><summary>References</summary>
<ul>
<li><a href="https://www.reuters.com/business/meta-talks-spend-billions-googles-chips-information-reports-2025-11-25/">Meta in talks to spend billions on Google&#x27;s chips, The ...</a></li>

</ul>
</details>

**Tags**: `#AI hardware`, `#Nvidia`, `#Google TPU`, `#semiconductors`, `#industry analysis`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Cloud TPU Backend for vLLM-Omni Image and Video Generation](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu) ⭐️ 4.0/10

rss · vLLM Blog · Dec 30, 00:00

**「Background」** vLLM-Omni extends vLLM to omni-modality models across text, image, video, and audio, but its serving stack had not yet been brought to Cloud TPU. The new vllm-omni-torchtpu 0.34.0 package builds on vllm-torchtpu to close that gap and aims to match vLLM-Omni&\#x27;s model coverage on TPU.

**「Solution」** The plugin is an out-of-tree platform plugin that sits on vllm-torchtpu-core, so vLLM-Omni&\#x27;s diffusion engine, workers, model runner, schedulers, and OpenAI-compatible API server run unmodified on TPU v7x \(Ironwood\). It supplies the TPU-specific layer underneath: Pallas attention kernels, opt-in compilation, and distributed setup. Pallas flash attention is the default diffusion attention backend with PyTorch SDPA as fallback, and a fused QK-norm and RoPE kernel is provided for Wan; models run in eager mode by default, with torch.compile enabled for FLUX, Qwen-Image, and Wan via VLLM\_OMNI\_COMPILE. Serving scales to up to 8 TPU v7x devices on a single host through tensor, CFG, Ulysses sequence, and ring-attention parallelism, though multi-host serving is not yet supported. The release validates four model families—FLUX, Qwen-Image, Wan, and LTX-2—across text-to-image, image editing, text-to-video, and image-to-video/VACE tasks, with outputs checked against diffusers references in PR CI and nightly single- and multichip jobs. Installation requires Python 3.12 and matching versions of vllm-torchtpu and vllm-omni-torchtpu, and the authors note that TPU compiles the model on the first request at each new resolution, frame count, or step count, so a warm-up request is needed before measuring latency.

**「Takeaway」** The release establishes a working TPU foundation for vLLM-Omni diffusion serving without model-code changes, while multi-host serving, LTX-2 compilation, caching, FP8, and speech support remain on the roadmap.

**Tags**: `#Cloud TPU`, `#vLLM-Omni`, `#diffusion models`, `#distributed inference`, `#release announcement`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China&\#x27;s six ministries issue urban infrastructure plan for 2026–2030](https://www.bjnews.com.cn/detail/1798547765129904.html) ⭐️ 7.0/10

Six Chinese ministries, led by the Ministry of Housing and Urban-Rural Development, jointly issued the national urban infrastructure plan for the 15th Five-Year Plan period, targeting a modernized system by 2030. The plan sets nine development indicators and calls for building or renovating 770,000 km of underground pipe networks, alongside upgrades to transport, parking, water and heating supply, and safety measures for gas, drainage and bridges.

telegram · zaihuapd · Dec 29, 15:00

**「Background」** The plan is a forward-looking policy document covering five key tasks, seven major projects and six areas of supporting measures; the source does not give funding amounts or cost figures.

**Tags**: `#China policy`, `#infrastructure`, `#urban development`, `#construction`, `#15th Five-Year Plan`

---
{% endraw %}

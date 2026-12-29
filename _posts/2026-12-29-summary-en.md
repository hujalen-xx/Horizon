---
layout: default
title: "Horizon Summary: 2026-12-29 (EN)"
date: 2026-12-29
lang: en
---

{% raw %}
> From 35 items, 7 important content pieces were selected

---

**Technology News**
1. [Linux man-pages project halts maintenance over funding shortfall](#item-tech-news-1) ⭐️ 7.0/10
2. [CCC Talk Details Starlink Terminal Hacking and SpaceX&\#x27;s Same-Day Fix](#item-tech-news-2) ⭐️ 7.0/10
3. [China&\#x27;s First Draft AI Law Submitted for Initial NPC Review](#item-tech-news-3) ⭐️ 7.0/10
4. [Critical Cacti flaw allows unauthenticated admin creation under certain nginx setups](#item-tech-news-4) ⭐️ 7.0/10

**Technology Blog**
1. [MAGI-2 on vLLM-Omni: Serving a 482B MoE Diffusion Model](#item-tech-blog-1) ⭐️ 7.0/10
2. [vime v0.4.0: Faster, More Reliable RL Training](#item-tech-blog-2) ⭐️ 7.0/10

**Financial News**
1. [2026 in Six Charts: AI Rally, Oil Shock and a Fed Reversal](#item-finance-news-1) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Linux man-pages project halts maintenance over funding shortfall](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 7.0/10

The Linux man-pages project is no longer being maintained because of a lack of funding, according to a mailing-list announcement. The project supplies the manual pages that document Linux system calls, library interfaces, and kernel behavior for developers and system administrators. The announcement does not specify a restart date or a successor maintainer.

hackernews · LawnGnome · Dec 28, 20:16 · [Discussion](https://news.ycombinator.com/item?id=51093501)

**「Background」** The Linux man-pages project has long been a core reference for Linux interfaces, and commenters note that Michael Kerrisk maintained it from 2004 to 2021 before handing it over. The current halt follows that earlier transition, leaving the project without active maintenance.

**「Impact」** Developers and system administrators who rely on man pages for authoritative interface documentation will need to account for pages that may no longer track kernel and library changes, and should verify details against upstream source or other maintained documentation.

**「Community discussion」** Commenters described the halt as a major loss, with one recalling Kerrisk&\#x27;s contributions and another saying the clear writing style of maintained man pages is hard to replicate. Several reported that AI-generated documentation still required substantial human guidance and produced poorly organized or over-explained material.

**Tags**: `#linux`, `#documentation`, `#open source`, `#funding`, `#man-pages`

---

<a id="item-tech-news-2"></a>
### [CCC Talk Details Starlink Terminal Hacking and SpaceX&\#x27;s Same-Day Fix](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 7.0/10

A Chaos Computer Club \(CCC\) talk, &quot;A SpaceX Odyssey: Hacking the Starlink User Terminal,&quot; documents security research on the Starlink dish, the entry point into the satellite constellation. According to commenters citing the recording, the researchers reported a flaw in the terminal&\#x27;s TFTP daemon and SpaceX fixed it on the same calendar day. Commenters also say SpaceX paid a $100,000 bounty and brought two students to Redmond to harden the rest of the stack with PAC, MDWE, and seccomp. The supplied item is mostly a link and comment thread, so the technical details of the vulnerability are not independently verified here.

hackernews · ersinesen · Dec 28, 13:07 · [Discussion](https://news.ycombinator.com/item?id=51086990)

**「Background」** The Starlink User Terminal, commonly called the Dish, is the entry point into the satellite constellation, and SpaceX uses mTLS with hardware-backed client credentials to prevent unauthorized devices from connecting. The talk&\#x27;s abstract also describes multiple layers of protection, including Secure Boot with signed firmware to prevent unauthorized software from loading.

**「Impact」** The reported response contrasts with typical embedded-device disclosure: commenters note that SpaceX fixed the TFTP daemon the same day and paid $100,000, which a report describes as the maximum SpaceX offers for a Starlink hardware flaw. The researchers&\#x27; group, TU Wien, said the fix came in March on the day the flaw was reported.

**「Community Discussion」** Commenters praised SpaceX&\#x27;s same-day patch, $100,000 payment, and hardening work, with one saying most IoT and router vendors would not reply to an initial email for nine months. Another commenter questioned why the researchers reported the flaw to SpaceX rather than to the Ukrainians, and one noted that the recording link was hard to find on the event page.

<details><summary>References</summary>
<ul>
<li><a href="https://media.ccc.de/v/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal">A SpaceX Odyssey: Hacking the Starlink User Terminal - media. ccc .de</a></li>
<li><a href="https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/">A SpaceX Odyssey: Hacking the Starlink User Terminal - 40C3</a></li>
<li><a href="https://gerfalk.com/briefs/hacking-the-starlink-user-terminal/">Hacking the Starlink User Terminal · Gerfalk</a></li>
<li><a href="https://news.ycombinator.com/item?id=51086990">A SpaceX Odyssey: Hacking the Starlink User Terminal | Hacker News</a></li>
<li><a href="https://thenextweb.com/news/starlink-dish-hack-tu-wien-students-spacex-bounty">SpaceX paid 2 students $ 100 ,000 for a Starlink flaw it fixed in a day</a></li>

</ul>
</details>

**Tags**: `#security`, `#embedded systems`, `#Starlink`, `#vulnerability disclosure`, `#hardware hacking`

---

<a id="item-tech-news-3"></a>
### [China&\#x27;s First Draft AI Law Submitted for Initial NPC Review](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 7.0/10

China&\#x27;s first draft Artificial Intelligence Law was submitted on December 28 for initial review by the 26th session of the 14th National People&\#x27;s Congress Standing Committee. The draft spans 6 chapters and 81 articles, covering AI development, governance, and international cooperation while leaving institutional room for sector-specific applications. It calls for a coordination mechanism, a full-lifecycle safety risk prevention system, tiered and classified governance, and a dynamically adaptive regulatory framework, and it sets out legal liability for failing to meet safety obligations or causing safety risks or serious consequences. The text is only at first reading, and the report does not detail specific obligations, scope, or compliance requirements.

telegram · zaihuapd · Dec 28, 08:18

**「Context」** The draft was submitted to the NPC Standing Committee, the body that reviews national legislation between full NPC sessions, for its first reading at a session running from Monday through Thursday. This is the first national AI law to reach that stage in China, so the framework&\#x27;s structure is being set before any specific duties are finalized.

**「What It Means」** Because the draft proposes tiered and classified governance plus a dynamically adaptive regulatory system, AI developers and deployers in China should expect obligations to vary by risk category and to change over time, but the report gives no specifics on which activities fall into which tier or what compliance steps are required.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Standing_Committee_of_the_National_People&#x27;s_Congress">Standing Committee of the National People&#x27;s Congress - Wikipedia</a></li>
<li><a href="https://www.globaltimes.cn/page/202612/1377019.shtml">China &#x27;s draft AI Law submitted to NPC Standing Committee for 1st...</a></li>
<li><a href="https://www.aa.com.tr/en/economy/china-unveils-landmark-draft-law-on-artificial-intelligence/4173228">China unveils landmark draft law on artificial intelligence</a></li>

</ul>
</details>

**Tags**: `#AI regulation`, `#China policy`, `#AI governance`, `#legislation`

---

<a id="item-tech-news-4"></a>
### [Critical Cacti flaw allows unauthenticated admin creation under certain nginx setups](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 7.0/10

Cacti versions 1.2.0 through 1.2.31 are affected by a critical \(CVSS 9.8\) vulnerability that lets an unauthenticated attacker create a permanent administrator account when nginx passes requests to PHP-FPM without first checking that the requested file exists. The issue is tracked as GHSA-qpc4-4j9q-wc9g, has no CVE identifier or fixed release yet, and has publicly available proof-of-concept code. Researchers reproduced it in a lab and identified three configurations that block the attack; no confirmed exploitation has been reported.

telegram · zaihuapd · Dec 28, 13:57

**「Background」** The flaw depends on how nginx forwards requests to PHP-FPM: when the web server does not verify that the target file exists before handing the request to PHP, a crafted request can reach Cacti&\#x27;s PHP code without authentication. The advisory recommends restricting access, adding a file-existence check to the PHP location block, or setting cgi.fix\_pathinfo=0, and auditing existing accounts and SNMP strings.

**「Impact」** Administrators running affected Cacti versions behind nginx should apply one of the recommended configuration mitigations promptly and review accounts and SNMP strings, since a successful attack creates a persistent administrator account that remains even after the configuration is corrected.

**Tags**: `#security vulnerability`, `#Cacti`, `#nginx`, `#PHP-FPM`, `#network monitoring`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [MAGI-2 on vLLM-Omni: Serving a 482B MoE Diffusion Model](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 7.0/10

rss · vLLM Blog · Dec 29, 00:00

**「Background」** MAGI-2 is a 482B-parameter diffusion transformer that jointly generates video and stereo audio, with 463.86B parameters in routed experts spread across 36 MoE layers. Serving it requires coordinating expert sharding, all-to-all communication, attention over hundreds of thousands of tokens, and GPU memory management, so vLLM-Omni&\#x27;s day-zero integration had to address each of these constraints.

**「Solution」** The integration shards experts by routing head: with eight-way Ulysses, each worker owns two of the 16 heads and all 512 of their experts, so expert selection and reduction happen locally. Activations are exchanged before selection and returned after reduction, keeping each all-to-all payload to one 512-element vector per head per token. FlashInfer groups token rows by expert and batches the matrix multiplications; on eight B300s, switching routed experts from BF16 to NVFP4 cut peak GPU memory from 173.42 to 89.41 GiB, while generation time moved only from 113.36 to 111.58 seconds—a difference the authors caution is not a repeatable speedup because each configuration was timed once. RGB error against native BF16 rose from 1.44 for FlashInfer BF16 to 7.23 for NVFP4, and audio quality and lip sync were not scored. Sol-Attn approximates attention for video blocks while keeping audio, text, and reference blocks dense, reaching 3.55× and 3.31× speedups over dense FlashAttention-2 at 93,795 tokens on RTX PRO 6000 and RTX 5090. Offload experiments showed that keeping 22 rather than 8 layers resident on eight B200s reduced per-step weight traffic by 43.6% but saved only 16.9 ms per 40-layer pass while adding 608.7 ms of initial copies, and prefetch diagnostics on H100s showed Sol-Attn could leave some copies in flight at the wait. On B300, optimized builds reduced mean latency from 131.12 to 120.57 seconds on eight GPUs and from 306.87 to 246.03 seconds on four, though the authors note the GPU-count comparison is confounded by changed decoder layout and weight placement.

**「Takeaway」** The report shows that MAGI-2 can be served across CUDA, Ascend, and other backends through head-sharded MoE routing, quantized experts, sparse attention, and configurable offload, but its measurements also make clear that memory savings, latency gains, and output fidelity must be evaluated together rather than assumed from a single benchmark.

**Tags**: `#MoE inference`, `#diffusion models`, `#quantization`, `#GPU memory optimization`, `#distributed inference`

---

<a id="item-tech-blog-2"></a>
### [vime v0.4.0: Faster, More Reliable RL Training](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 7.0/10

rss · vLLM Blog · Dec 29, 00:00

**「Background」** As reinforcement-learning training clusters grow, rollout scheduling, weight synchronization, and train-rollout mismatches become bottlenecks, and vime v0.4.0 targets these problems while extending support across hardware platforms.

**「Solution」** The release spreads fully asynchronous rollout across Ray nodes, with workers pulling tasks on demand and a global scheduler assembling training batches from completed sample groups. PipelineRL pauses decoding during weight updates while retaining request state and KV cache, so long responses resume without recomputing their prefix; on 2×16 NPUs running GRPO with Qwen3.5-35B-A3B, the authors report rollout time per step falling 15.15% and end-to-end throughput rising 19.22% over a single-worker baseline. Weight updates now use vLLM’s native Weight Transfer framework, and a sparse delta mechanism compares each Megatron worker’s shards bit for bit against a saved snapshot, sending only changed values and indices. On Qwen3-30B-A3B, this cut average payload per update by 99.33% \(56.87 GiB to 0.38 GiB, including indices\) and synchronization time by 60.2% \(31.63 s to 12.58 s\) across the three updates after the initial sync, with unpacked transfers and identical outputs verified against a full checkpoint. Online speculative decoding trains DSpark and EAGLE3 draft models on the Actor’s intermediate features and publishes updated weights to running vLLM engines; on 8 GPUs over 30 GRPO rounds, DSpark reduced mean rollout time from 93.1 s to 46.0 s \(2.02×\) and full step time from 178.3 s to 147.0 s \(1.21×\), while EAGLE3 reached 51.0 s and 157.8 s. For reliability, Weight Checker compares per-parameter checksums after the first sync, Trace Replay holds recorded sequences fixed to locate the first probability divergence, and Score Centering is offered as a correction for train-rollout mismatch; request-level abort and resumption, rollout engine recovery, and checkpoint rollback add fault tolerance. The updated Accelerator interface adds native Ascend NPU support and ROCm improvements, though the post notes that packing sparse updates remains future work.

**「Takeaway」** vime v0.4.0 argues that scaling RL training requires attacking rollout scheduling, weight-transfer volume, and train-rollout consistency together, with the reported gains tied to specific configurations and self-reported benchmarks.

**Tags**: `#reinforcement-learning`, `#vllm`, `#weight-synchronization`, `#speculative-decoding`, `#distributed-training`

---

## Financial News

<a id="item-finance-news-1"></a>
### [2026 in Six Charts: AI Rally, Oil Shock and a Fed Reversal](https://www.cnbc.com/2026/12/28/2026-markets-in-six-charts-sp-500-nvidia-oil-and-the-fed.html) ⭐️ 8.0/10

CNBC&\#x27;s year-in-review charts show the S&amp;P 500 rallying more than 20% from its March lows to a record close of 7,818.93 on Oct. 6 before falling into a correction in November, while the Federal Reserve raised its benchmark rate twice, to a range of 4.00% to 4.25%, after inflation stayed above its 2% target.

rss · CNBC Finance · Dec 28, 17:31

**「Background」** The year also brought an Iran war that began in late February and cut shipping through the Strait of Hormuz by nearly 96% by Dec. 20, pushing U.S. gasoline to $3.98 a gallon by late March from $2.98 in late February, and a November leadership crisis at Nvidia that left the stock down 24% for the year through Dec. 24.

**「Impact」** Higher rates and energy costs fed inflation concerns, while the five largest AI spenders — Amazon, Meta, Alphabet, Microsoft and Oracle — were expected by Goldman Sachs consensus estimates to invest a combined $800 billion in capital spending in 2026 and $1.2 trillion in 2027.

**Tags**: `#Federal Reserve`, `#oil and energy`, `#artificial intelligence`, `#equities`, `#monetary policy`

---
{% endraw %}

---
layout: default
title: "Horizon Summary: 2026-12-28 (EN)"
date: 2026-12-28
lang: en
---

{% raw %}
> From 29 items, 7 important content pieces were selected

---

**Technology News**
1. [Asahi Linux 7.4 Progress Report Details Apple Silicon Work](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenAI Claims AI Proved Stronger Form of BSD Conjecture](#item-tech-news-2) ⭐️ 8.0/10
3. [Dav1d 1.6.0 &quot;Concorde&quot; Reworks Thread Scheduling](#item-tech-news-3) ⭐️ 7.0/10
4. [Reduced-Round SHA-512 Collision Attack Reaches 38 Steps](#item-tech-news-4) ⭐️ 7.0/10
5. [SK Hynix Starts Early HBM4E Mass Production With 8-High 32 GB Stack](#item-tech-news-5) ⭐️ 7.0/10
6. [Trump Declines to Sign Chip Export Bill, Allowing It to Become Law](#item-tech-news-6) ⭐️ 7.0/10

**Financial News**
1. [China&\#x27;s Industrial Profits Rose 14.8% in First 11 Months of 2026](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Asahi Linux 7.4 Progress Report Details Apple Silicon Work](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 8.0/10

Asahi Linux published its 7.4 progress report, covering continued reverse-engineering and hardware-support work for Apple Silicon. The report describes upstream kernel patches, including initial DeviceTrees for M5-family devices that are sufficient to boot to a framebuffer, and work on trackpad and Taptic Engine behavior, sample-rate handling, and palm rejection. It also covers M3 hardware-accelerated virtualization and an MSR video-processing driver, according to secondary coverage of the report. The item is an incremental progress report rather than a new release announcement, and the supplied material does not include the full report text.

hackernews · hjun1052 · Dec 27, 10:13 · [Discussion](https://news.ycombinator.com/item?id=51072336)

**「Background」** Asahi Linux is an open-source effort to port Linux to Apple Silicon Macs, which requires reverse-engineering undocumented hardware components such as the trackpad and Taptic Engine. The 7.4 report follows the project&\#x27;s practice of publishing periodic progress updates alongside kernel upstreaming work.

**「Impact」** The reported M5 DeviceTrees are described as enough to boot to a framebuffer, not as full hardware support, so users should not expect complete M5 functionality from this work. The trackpad, haptics, and sample-rate fixes are relevant to Apple Silicon laptop users who depend on those peripherals under Linux.

**「Community Discussion」** Commenters praised the report&\#x27;s technical depth, particularly its explanation of the Apple trackpad and Taptic Engine and its sample-rate reverse engineering. One user said they prefer Asahi Linux over another Apple Silicon Linux option for NixOS on an M1 Pro, while another said they are holding off installation until Touch ID is supported.

**Tags**: `#Asahi Linux`, `#Apple Silicon`, `#Linux kernel`, `#reverse engineering`, `#open source`

---

<a id="item-tech-news-2"></a>
### [OpenAI Claims AI Proved Stronger Form of BSD Conjecture](https://the-decoder.com/openai-says-its-ai-has-now-solved-the-stronger-version-of-a-millennium-prize-problem/) ⭐️ 8.0/10

OpenAI says its internal AI has proved a stronger form of the Birch and Swinnerton-Dyer \(BSD\) conjecture, one of the seven Millennium Prize problems. The proofs were posted to GitHub six days after the company presented a proof of a weaker form on December 19. Both proofs still require independent review and verification. The model also proposed two new mathematical theories during the work, one of which spans four companion papers.

telegram · zaihuapd · Dec 27, 13:53

**「Context」** The BSD conjecture is one of the seven Millennium Prize problems, and the source describes the new result as a stronger form of the conjecture rather than the original statement. The claim follows OpenAI&\#x27;s December 19 presentation of a proof of a weaker form, which the source says was posted six days earlier.

**「Verification Status」** Because the proofs have not been independently reviewed, the claim should be treated as unverified until mathematicians check the GitHub postings. London mathematics professor Abhishek Saha said the work shows signs resembling recursive self-improvement, according to the source.

**Tags**: `#AI for mathematics`, `#OpenAI`, `#theorem proving`, `#research verification`, `#Millennium Prize problems`

---

<a id="item-tech-news-3"></a>
### [Dav1d 1.6.0 &quot;Concorde&quot; Reworks Thread Scheduling](https://jbkempf.com/blog/2026/dav1d-1.6.0/) ⭐️ 7.0/10

Dav1d 1.6.0, codenamed &quot;Concorde,&quot; is the first release in the decoder&\#x27;s new Concorde series and focuses on threading and wake-up behavior. In 1.5.5, each thread that took a task woke another thread, which then acquired the lock, found the queue empty, and went back to sleep. The 1.6.0 scheduler replaces that pattern with a mostly lock-free design that wakes a thread only when there is real work for it, addressing contention that the release notes say consumed most of the time at 64 threads.

hackernews · ksec · Dec 27, 06:48 · [Discussion](https://news.ycombinator.com/item?id=51071146)

**「Background」** Dav1d is an AV1 decoder used by FFmpeg for AV1 decoding, and its task scheduler distributes decode work across worker threads. The 1.5.5 behavior described in the release notes—waking a peer on every task pickup—caused threads to contend on a single lock and repeatedly sleep without finding work.

**「Impact」** The change targets multithreaded decoding, where the release notes say the old scheduler spent most of its time fighting over one lock at 64 threads; the new design wakes a thread only when work is actually queued.

**「Community Discussion」** Commenters compared the wake-up pattern to PostgreSQL&\#x27;s LISTEN/NOTIFY, which one said spent unnecessary context switches waking threads that found nothing to do before PostgreSQL 19. Others asked how close the code is to a theoretical maximum decoding speed and whether the work will extend to AV2, while one commenter wished more streaming platforms would adopt AV1.

**Tags**: `#AV1`, `#video codecs`, `#dav1d`, `#multithreading`, `#performance optimization`

---

<a id="item-tech-news-4"></a>
### [Reduced-Round SHA-512 Collision Attack Reaches 38 Steps](https://eprint.iacr.org/2026/3595) ⭐️ 7.0/10

A new cryptanalysis paper reports improved collision attacks on reduced-round SHA-512, reaching 38 steps at a much lower claimed cost than earlier work. The methods are also reported to apply to reduced SHA-256 at 38–39 steps. The attack does not break the full 80-step SHA-512 or SHA-256 algorithms, so it has no direct practical impact on standard deployments.

hackernews · quantumauditlab · Dec 27, 11:10 · [Discussion](https://news.ycombinator.com/item?id=51072633)

**「Background」** SHA-512 and SHA-256 are 80-step and 64-step hash functions respectively, and collision attacks on reduced-round variants are a standard way cryptographers measure progress toward weakening the full algorithms. Commenters note that collision attacks on SHA-512 have advanced from 28 steps in 2024 to 38 steps, with the claimed cost of a 38-step collision falling from 2^99 to 2^53.58 \(about 1,479 V100-hours\) within the past year. One co-author, Hongbo Yu, also worked on the 2005 MD5 and SHA-1 collision papers.

**「Impact」** The result is relevant to cryptographers tracking the security margin of SHA-2, not to operators of standard SHA-512 or SHA-256, which remain unbroken at full round counts. Commenters argue that the shrinking margin favors larger security parameters and bigger internal states.

**「Community Discussion」** Commenters pushed back on the headline, stressing that 38 steps is a heavily weakened variant of the 80-step SHA-512 and that known attacks already reach 57 rounds. One commenter noted that MD5 and SHA-1 were broken within about a decade of publication, while SHA-256 and SHA-512 have stood for roughly 25 years, and another asked why the paper uses &quot;steps&quot; rather than the more common &quot;rounds.&quot;

**Tags**: `#cryptography`, `#SHA-512`, `#collision attacks`, `#security`, `#research`

---

<a id="item-tech-news-5"></a>
### [SK Hynix Starts Early HBM4E Mass Production With 8-High 32 GB Stack](https://www.bloomberg.com/news/articles/2026-12-27/sk-hynix-starts-mass-output-of-hbm4e-early-amid-samsung-rivalry) ⭐️ 7.0/10

SK Hynix announced on December 27 that it completed development of HBM4E and began mass production ahead of schedule, starting with an 8-high 32 GB stack made from eight 32 Gb DRAM dies. The company says the product uses sixth-generation 10nm-class DRAM, a 12nm base die, and Advanced MR-MUF packaging, with per-pin speeds above 16 Gbps and more than 20% better power efficiency than HBM4. These are vendor claims from an announcement relayed through a Telegram channel, with no independent measurements reported.

telegram · zaihuapd · Dec 27, 06:06

**「Context」** SK Hynix had already begun sampling a 12-high 48 GB HBM4E version in June, so the 8-high 32 GB stack is the first variant to reach volume production. Bloomberg frames the early start as part of intensifying competition with Samsung Electronics to supply AI accelerator makers.

**「Implications」** AI accelerator designers now have a second HBM4E stack configuration to qualify, but the 8-high 32 GB part offers less capacity per stack than the 12-high 48 GB version already sampling, so system designs will depend on which variant reaches volume availability.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-27/sk-hynix-starts-mass-output-of-hbm4e-early-amid-samsung-rivalry">SK Hynix Starts Mass Output of HBM 4 E Early Amid Samsung Rivalry</a></li>

</ul>
</details>

**Tags**: `#HBM4E`, `#SK Hynix`, `#memory hardware`, `#AI accelerators`, `#semiconductor manufacturing`

---

<a id="item-tech-news-6"></a>
### [Trump Declines to Sign Chip Export Bill, Allowing It to Become Law](https://apnews.com/article/trump-china-chips-nvidia-controls-c71d4ef00d5decd2a4ab04734edd265d) ⭐️ 7.0/10

President Donald Trump said he will not sign the 2026 Export Control Modernization Act, calling it unnecessary and harmful to U.S.-China relations, but he also declined to veto it, so the bill is set to become law on January 1, 2027. According to the AP report, the law would codify AI chip export limits—including performance thresholds such as total processing performance and DRAM bandwidth—into statute, require location-verification mechanisms on controlled chips, license remote cloud access to controlled AI chips, and extend controls to allied fab equipment and maintenance services. The source is a secondary Telegram summary of the AP report, and the detailed provisions have not been independently verified here.

telegram · zaihuapd · Dec 28, 01:01

**「Background」** U.S. restrictions on advanced chips to China have largely rested on Commerce Department administrative rules, which the executive branch can loosen without Congress. The AP report says the new law would move those limits into federal statute, making any relaxation require congressional action; The Hill reports the package combined three chip-focused bills giving Congress more oversight of export policy and restricting sales of high-end chipmaking tools.

**「Impact」** Chipmakers, cloud providers, and fab-equipment suppliers would face licensing requirements for remote compute access, location tracking on exported chips, and controls on servicing already-sold equipment, while allies such as the EU and the Netherlands have objected to the extraterritorial provisions, according to the source summary.

<details><summary>References</summary>
<ul>
<li><a href="https://apnews.com/article/trump-china-chips-nvidia-controls-c71d4ef00d5decd2a4ab04734edd265d">Trump won&#x27;t sign chips export control bill but it will become ...</a></li>
<li><a href="https://thehill.com/homenews/administration/6303235-trump-refuses-sign-export-controll-bill/">Trump says he will not sign AI chip export bill - The Hill</a></li>

</ul>
</details>

**Tags**: `#export controls`, `#AI chips`, `#semiconductors`, `#Nvidia`, `#supply chain`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China&\#x27;s Industrial Profits Rose 14.8% in First 11 Months of 2026](https://www.peopleapp.com/column/30053859878-500007847075) ⭐️ 7.0/10

China&\#x27;s industrial enterprise profits rose 14.8% year-on-year in the first 11 months of 2026 to 7.45 trillion yuan, according to National Bureau of Statistics data released December 27, with profits at electronics equipment manufacturers more than doubling, up 103.1%.

telegram · zaihuapd · Dec 27, 04:27

**「Background」** The statistics bureau attributed the growth to continued demand for artificial-intelligence-related equipment, and said industrial profits rose 4.9% year-on-year in November alone.

**Tags**: `#China economy`, `#industrial profits`, `#electronics`, `#AI demand`, `#economic data`

---
{% endraw %}

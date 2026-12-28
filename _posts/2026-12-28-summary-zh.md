---
layout: default
title: "Horizon Summary: 2026-12-28 (ZH)"
date: 2026-12-28
lang: zh
---

{% raw %}
> 从 29 条内容中筛选出 7 条重要资讯。

---

**科技新闻**
1. [Asahi Linux 7.4 进展报告：触控板与采样率逆向工程](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenAI 称其 AI 已证明 BSD 猜想更强形式](#item-tech-news-2) ⭐️ 8.0/10
3. [dav1d 1.6.0“Concorde”发布：改进线程调度与唤醒](#item-tech-news-3) ⭐️ 7.0/10
4. [SHA-512 缩减轮碰撞攻击推进至 38 步](#item-tech-news-4) ⭐️ 7.0/10
5. [SK 海力士提前量产 HBM4E，八层 32 GB 版本先行](#item-tech-news-5) ⭐️ 7.0/10
6. [特朗普拒签芯片出口管制法案，法案仍将于 1 月 1 日成法](#item-tech-news-6) ⭐️ 7.0/10

**财经新闻**
1. [中国前 11 月工业企业利润增长 14.8%，电子设备利润翻倍](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Asahi Linux 7.4 进展报告：触控板与采样率逆向工程](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 8.0/10

Asahi Linux 发布 Linux 7.4 进展报告，介绍针对 Apple Silicon 的持续逆向工程与硬件支持工作，重点包括 Apple 触控板与 Taptic Engine 的详细拆解，以及采样率相关问题的技术分析。报告还涉及向 Linux 内核邮件列表提交补丁的上游化工作，包括为 M5 系列设备提交的初始 DeviceTree，据称足以启动到帧缓冲显示。该报告属于阶段性进展更新，而非新版本正式发布公告。

hackernews · hjun1052 · 12月27日 10:13 · [社区讨论](https://news.ycombinator.com/item?id=51072336)

**「背景」** Asahi Linux 致力于将 Linux 移植到 Apple Silicon 硬件，由于苹果未公开相关硬件文档，触控板、触觉反馈和音频等组件需要依靠逆向工程实现支持。此次 7.4 进展报告延续了该项目按内核版本周期汇报上游化与硬件支持进展的做法。

**「影响」** 对 Apple Silicon 上的 Linux 用户而言，触控板与 Taptic Engine 的逆向工程细节以及采样率问题的分析，直接关系到输入体验和音频播放的可靠性；而 M5 系列初始 DeviceTree 的上游提交，意味着新机型距离可启动的初步支持更近一步，但报告描述的是补丁提交阶段，尚非完整可用支持。

**「社区讨论」** 评论者普遍称赞报告的技术深度，一位用户认为其对 Apple 触控板的拆解比其见过的任何资料都更深入，另一位则对采样率部分的逆向工程难度表示佩服。也有用户表示在 Touch ID 支持之前会暂缓安装，并希望 M1 Pro 不会在支持列表中过早被移出；另有评论者询问各 ARM Mac Linux 项目的现状对比。

**标签**: `#Asahi Linux`, `#Apple Silicon`, `#Linux kernel`, `#reverse engineering`, `#open source`

---

<a id="item-tech-news-2"></a>
### [OpenAI 称其 AI 已证明 BSD 猜想更强形式](https://the-decoder.com/openai-says-its-ai-has-now-solved-the-stronger-version-of-a-millennium-prize-problem/) ⭐️ 8.0/10

OpenAI 称，其内部 AI 已证明伯奇和斯温纳顿-戴尔猜想（BSD 猜想）的更强形式，该猜想是七大千禧年大奖难题之一。相关证明已发布在 GitHub 上，距其 12 月 19 日提出较弱形式的证明仅隔 6 天。这两份证明仍需独立审查和验证。该模型在过程中提出两个新数学理论，其中一个独自就横跨 4 篇配套长文。

telegram · zaihuapd · 12月27日 13:53

**「背景」** BSD 猜想是千禧年大奖难题之一，其证明的独立审查通常需要较长时间。据外部报道，OpenAI 此前已在 12 月 12 日于其公开数学仓库发布 AI 撰写的论文，声称证明了 abc 猜想和扩展黎曼假设，其中最长一篇约 145 至 150 页。

**「影响」** 若该证明通过独立验证，这将是 AI 产出的千禧年难题相关证明，数学界需审查其两个新理论及 4 篇配套长文；在验证完成前，该结果仍属未确认的声明。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theaitomorrow.com/articles/2026-12-13-openai-claims-ai-proofs-abc-conjecture-riemann-hypothesis">OpenAI posts AI -written papers claiming proofs of the abc conjecture ...</a></li>

</ul>
</details>

**标签**: `#AI for mathematics`, `#OpenAI`, `#theorem proving`, `#research verification`, `#Millennium Prize problems`

---

<a id="item-tech-news-3"></a>
### [dav1d 1.6.0“Concorde”发布：改进线程调度与唤醒](https://jbkempf.com/blog/2026/dav1d-1.6.0/) ⭐️ 7.0/10

dav1d 1.6.0“Concorde”是 Concorde 系列的首个版本，重点改进了多线程调度与线程唤醒机制。据社区评论，1.5.5 中线程每取走一个任务就会唤醒另一个线程，被唤醒者往往加锁后发现队列为空，随即重新休眠；1.6.0 改为仅在确有工作时才唤醒线程，并采用基本无锁的设计。

hackernews · ksec · 12月27日 06:48 · [社区讨论](https://news.ycombinator.com/item?id=51071146)

**「背景」** dav1d 是广泛使用的 AV1 解码器，FFmpeg 也用它进行 AV1 解码。此前版本中，线程间围绕单一锁的争用和无效唤醒是调度开销的来源，1.6.0 针对的正是这一既有行为。

**「影响」** 对依赖 dav1d 进行 AV1 解码的应用和播放器而言，线程调度开销的降低主要影响多核环境下的解码效率；评论者提到，在 64 线程时旧代码大部分时间都在争抢同一把锁。

**「社区讨论」** 有评论者指出，这与 PostgreSQL 19 之前 LISTEN/NOTIFY 中因无效唤醒而浪费上下文切换的问题属于同一类模式。另有评论者询问是否计划将这一改进扩展到 AV2，也有人希望更多流媒体平台采用 AV1。

**标签**: `#AV1`, `#video codecs`, `#dav1d`, `#multithreading`, `#performance optimization`

---

<a id="item-tech-news-4"></a>
### [SHA-512 缩减轮碰撞攻击推进至 38 步](https://eprint.iacr.org/2026/3595) ⭐️ 7.0/10

一篇新论文改进了针对缩减轮 SHA-512 的碰撞攻击，将攻击推进到 38 步，并声称成本大幅降低；据社区评论，38 步碰撞的代价从 2^99 降至 2^53.58（约 1,479 V100 小时）。论文还称该方法适用于 38–39 步的 SHA-256。这些结果针对的是削弱版本，并未攻破完整的 80 步 SHA-512 标准。

hackernews · quantumauditlab · 12月27日 11:10 · [社区讨论](https://news.ycombinator.com/item?id=51072633)

**「背景」** SHA-512 的压缩函数共 80 步，缩减轮攻击通过减少步数来评估密码分析进展，并不等同于对完整算法的实际破解。社区评论指出，碰撞攻击的覆盖步数在 2024 年为 28 步，如今已推进到 38 步，且论文作者之一 Hongbo Yu 也曾参与 2005 年攻破 MD5 和 SHA-1 的研究。

**「实际影响」** 对使用完整 SHA-512 或 SHA-256 的系统而言，这一结果不构成直接威胁，无需据此更换算法；其价值在于衡量缩减轮变体的安全余量，并为密码分析研究提供新的攻击路径。

**「社区讨论」** 评论普遍认为标题夸大了实际影响：有人强调 38 步只是“非常弱化的版本”，也有人指出已知攻击已覆盖 57 轮 SHA-512，距离 80 轮仍很远。另有评论主张选择更大的密钥和内部状态以保留安全余量，并认为 AI 正在加速攻击方法的改进；也有人询问为何哈希文献使用“步”而非“轮”的术语。

**标签**: `#cryptography`, `#SHA-512`, `#collision attacks`, `#security`, `#research`

---

<a id="item-tech-news-5"></a>
### [SK 海力士提前量产 HBM4E，八层 32 GB 版本先行](https://www.bloomberg.com/news/articles/2026-12-27/sk-hynix-starts-mass-output-of-hbm4e-early-amid-samsung-rivalry) ⭐️ 7.0/10

SK 海力士 12 月 27 日宣布完成下一代 AI 用 DRAM“HBM4E”的开发，并比原计划提前启动量产，先行投产八层 32 GB 版本，由 8 颗 32 Gb DRAM 裸片垂直堆叠。该产品采用第六代 10 纳米级工艺 DRAM、12 纳米基底芯片和 Advanced MR-MUF 封装，每引脚速度超过 16 Gbps，能效较上一代 HBM4 提升逾 20%。上述规格与性能数据来自 SK 海力士的厂商公告，尚无独立测试验证。

telegram · zaihuapd · 12月27日 06:06

**「背景」** SK 海力士 6 月已开始 12 层 48 GB 版本送样，此次提前量产的是八层 32 GB 版本。彭博称，此举正值 SK 海力士与三星电子在 AI 加速器存储供应上的竞争加剧。

**「影响」** 对 AI 加速器厂商而言，八层 32 GB HBM4E 的提前量产意味着下一代高带宽内存的供应时间表前移；但公告未披露客户、产能或定价，实际供货规模仍待观察。

**标签**: `#HBM4E`, `#SK Hynix`, `#memory hardware`, `#AI accelerators`, `#semiconductor manufacturing`

---

<a id="item-tech-news-6"></a>
### [特朗普拒签芯片出口管制法案，法案仍将于 1 月 1 日成法](https://apnews.com/article/trump-china-chips-nvidia-controls-c71d4ef00d5decd2a4ab04734edd265d) ⭐️ 7.0/10

美国总统特朗普表示不会签署《2026 年出口管制现代化法案》，称其“没有必要”且损害美中关系，但明确表示不会行使否决权，法案将于 2027 年 1 月 1 日自动生效。据 AP 报道，该法案将把 AI 芯片出口限制从商务部行政规则升级为联邦法律，写入总处理性能（TPP）、DRAM 带宽等性能门槛，并禁止英伟达 Blackwell 级别等顶级 AI 芯片对华出口。法案还要求受管制出口芯片配备位置验证等安全机制，对受关注国家实体远程访问美制受管制 AI 芯片实施许可证管理，并将管制延伸至盟友的半导体制造设备及维护服务。

telegram · zaihuapd · 12月28日 01:01

**「背景」** 此前美国对华芯片限制主要依赖商务部的行政规则，行政部门在放宽或收紧管制上拥有较大裁量权；该法案将具体性能门槛写入法律，意味着未来放松管制需经国会修法。Horizon 12 月 24 日的日报曾报道，美方称美中同意将釜山贸易协议延长六个月至 2027 年 7 月 10 日，维持较低关税和放宽的稀土出口限制，而北京尚未确认该延长。

**「影响」** 对芯片厂商和云服务商而言，法案把“不买芯片、租算力”的远程访问路径纳入许可管理，并要求逐笔申请许可、禁止代工厂将原服务美国客户的产能挪用于对华出口，同型号受控芯片对华及澳门的累计出货量不得超过其在美国境内交付量的 50%。韩国三星电子和 SK 海力士在华运营的存储芯片工厂获得豁免，但仍需每年申请特定设备许可；欧盟委员会及荷兰政府对域外管辖条款表示遗憾和反对。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.zaobao.com.sg/news/world/story20261224-10199781">2026-12-24 — US Says China Agreed to Extend Trade Truce Six Months to July 10, 2027</a></li>

</ul>
</details>

**标签**: `#export controls`, `#AI chips`, `#semiconductors`, `#Nvidia`, `#supply chain`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [中国前 11 月工业企业利润增长 14.8%，电子设备利润翻倍](https://www.peopleapp.com/column/30053859878-500007847075) ⭐️ 7.0/10

国家统计局 12 月 27 日公布的数据显示，2026 年前 11 个月中国工业企业利润同比增长 14.8%，利润总额达 7.45 万亿元人民币；其中电子设备制造商利润同比激增 103.1%。

telegram · zaihuapd · 12月27日 04:27

**「背景」** 国家统计局称，人工智能相关设备的持续需求带动了工业利润增长；11 月当月，工业企业利润同比增长 4.9%。

**标签**: `#China economy`, `#industrial profits`, `#electronics`, `#AI demand`, `#economic data`

---
{% endraw %}

---
layout: default
title: "Horizon Summary: 2026-12-24 (ZH)"
date: 2026-12-24
lang: zh
---

{% raw %}
> 从 32 条内容中筛选出 6 条重要资讯。

---

**科技新闻**
1. [Paged Out 第 10 期：一页一篇的系统编程技术文章](#item-tech-news-1) ⭐️ 7.0/10
2. [Shellvetica：把响应式 Shell 嵌入字体](#item-tech-news-2) ⭐️ 7.0/10
3. [Datasette Edit：浏览器内创建与清理 SQLite 文件](#item-tech-news-3) ⭐️ 7.0/10
4. [苹果修复证书验证漏洞，27.3.1 前版本可被截获流量](#item-tech-news-4) ⭐️ 7.0/10

**财经新闻**
1. [国家发改委就虚拟货币“挖矿”释义公开征求意见](#item-finance-news-1) ⭐️ 7.0/10
2. [美国宣布中美贸易休战协议再延长六个月至 2027 年 7 月 10 日](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Paged Out 第 10 期：一页一篇的系统编程技术文章](https://pagedout.institute/download/PagedOut_010.pdf) ⭐️ 7.0/10

Paged Out 第 10 期以 PDF 形式发布，收录多篇一页篇幅、技术细节密集的短文，主题涵盖 Windows 命名空间与路径处理、Sega Genesis 游戏《Monopoly》中损坏的伪随机数生成器，以及跨语言命令行解析等系统与编程话题。该期在 Hacker News 上引发热烈讨论，读者称其中若干文章的信息密度高于自己过去一个月的日常阅读。

hackernews · todsacerdoti · 12月23日 20:57 · [社区讨论](https://news.ycombinator.com/item?id=51028780)

**「背景」** Paged Out 是一份以“一页一篇文章”为形式的社区技术刊物，内容聚焦系统编程与底层实现细节。有读者提到自己在该刊创刊初期就曾投稿，本期是持续出版的第 10 期。

**「对开发者的意义」** 对 Windows 开发者而言，本期关于命名空间的文章提醒了一个实际兼容性问题：\`\\\\?\\\` 扩展长度前缀可用于大多数 Windows 文件 API，但并非全部，例如用 Win32 的 MoveFile 移动 DLL 后，LoadLibrary 在映射模块时可能无法处理该路径。

**「社区讨论」** 一位读者认为本期关于 Windows 命名空间与设备名的文章勾起了痛苦回忆，并指出长路径前缀在不同 API 间支持不一致。另一位读者在讨论《Monopoly》的 PRNG 缺陷时指出，虽然 \(2,2\) 和 \(3,3\) 无法掷出，但掷出对子（doubles）的比例仍与应有值一致，因此进出监狱的概率不受影响。还有读者特别推荐了《Command Line Parsing as a Cross-Language Idiom》一文。

**标签**: `#systems programming`, `#Windows internals`, `#PRNG`, `#command-line parsing`, `#technical zine`

---

<a id="item-tech-news-2"></a>
### [Shellvetica：把响应式 Shell 嵌入字体](https://eieio.games/shellvetica/) ⭐️ 7.0/10

Shellvetica 是一款把响应式、函数式 Shell 嵌入字体本身的 TrueType 字体，用户可以在渲染出的文本中直接输入命令并看到输出实时更新。据外部报道，开发者 Nolen Royalty 提供了可在 Apple Pages 中运行的下载版字体，以及不使用 JavaScript 的浏览器演示。该实现未使用 HarfBuzz 或 WebAssembly，属于字体工程与系统编程的创意实验，对主流软件工程的实际影响有限。

hackernews · samwho · 12月23日 17:13 · [社区讨论](https://news.ycombinator.com/item?id=51025885)

**「背景」** Shellvetica 被描述为一种运行在字体中、基于 TrueType 字形塑形的类 Unix 操作系统，让熟悉 Unix 的用户可以直接在文本编辑器里使用命令。此前已有 llama.ttf 等项目利用 HarfBuzz 在字体中执行 WebAssembly 代码，而 Shellvetica 的卖点之一是不依赖 HarfBuzz 和 WebAssembly。

**「使用限制」** 交互式浏览器演示对输入格式有要求：评论者报告，使用普通换行时 \`echo hi &gt; example.txt\` 后再 \`cat example.txt\` 会报文件不存在，而改用单行命令（如 \`echo hi &gt; art/example.txt; cd art; cat example.txt\`）即可正常工作。

**「社区讨论」** 有评论者指出，Shellvetica 实际上是一个伪装成 Shell 的函数式、响应式数据模型：修改上游命令中的参数后，下游输出会立即重新计算。也有人对其不依赖 HarfBuzz 和 WebAssembly 的实现表示惊讶，并提到 llama.ttf 作为在字体中执行 WebAssembly 的对照项目。

<details><summary>参考链接</summary>
<ul>
<li>The Shellvetica Font Operating System</li>
<li>Shellvetica lets you run Unix-style commands inside compatible text editors</li>
<li><a href="https://www.linkedin.com/posts/al-khal_llamattf-activity-7211902450130116608-b2fw">llama . ttf | Alex Khalyavin</a></li>

</ul>
</details>

**标签**: `#fonts`, `#systems-hacking`, `#reactive-programming`, `#shell`, `#creative-coding`

---

<a id="item-tech-news-3"></a>
### [Datasette Edit：浏览器内创建与清理 SQLite 文件](https://simonwillison.net/2026/Dec/23/datasette-edit/) ⭐️ 7.0/10

Simon Willison 发布了 Datasette Edit（edit.datasette.io），这是一个用于创建、修改和清理 SQLite 数据库文件的浏览器工具。它由 Datasette Lite 演化而来，沿用 WebAssembly 与 Pyodide 技术栈，编辑工具完全在浏览器中运行，以支持私密的本地文件操作。该工具还可选接入 Datasette Agent 后端，通过用户现有的 OpenRouter 账户提供 AI 驱动的探索与清理操作。

rss · Simon Willison · 12月23日 23:55

**「背景」** Datasette Lite 此前已实现基于 WebAssembly 和 Pyodide 在浏览器中运行 Datasette。Datasette Edit 在此基础上把目标转向文件编辑，并复用 Datasette Agent 与 OpenRouter 作为可选的 AI 后端。

**标签**: `#datasette`, `#sqlite`, `#webassembly`, `#pyodide`, `#ai-tools`

---

<a id="item-tech-news-4"></a>
### [苹果修复证书验证漏洞，27.3.1 前版本可被截获流量](https://support.apple.com/en-mide/150287) ⭐️ 7.0/10

苹果于 12 月 21 日发布多个设备全系列系统更新，修复证书验证漏洞 CVE-2026-114015。苹果表示，处于特权网络位置的攻击者可能借此截获网络流量，新版本已通过改进证书验证机制予以修复。次日，有 GitHub 用户向开源代理工具 mitmproxy 提交 \#8731 号拉取请求，拟加入对该漏洞的支持，相关内容称攻击者可借此对 27.3.1 之前版本的 iOS 和 macOS 实施中间人攻击。

telegram · zaihuapd · 12月23日 15:58

**「背景」** CVE-2026-114015 被列为高危漏洞（CVSS 8.1），影响 macOS 等系统，修复版本包括 iOS 27.3.1、iPadOS 27.3.1、macOS 27.3.1 以及 iOS 18.7.13、iPadOS 18.7.13 等旧分支更新；公开记录称目前尚不知该漏洞已被实际利用。

**「影响」** 仍运行 27.3.1 之前版本 iOS 或 macOS 的用户应尽快升级到最新安全版本，以消除被特权网络攻击者实施中间人攻击的风险。

<details><summary>参考链接</summary>
<ul>
<li>CVE-2026-114015: Apple: A certificate validation issue was addressed with improved certificate validation | Rapid7 Vulnerability Database</li>
<li>CVE Record: CVE-2026-114015</li>
<li>CVE-2026-114015: macOS A certificate validation…, fixed in 27.3.1</li>

</ul>
</details>

**标签**: `#security`, `#apple`, `#vulnerability`, `#mitmproxy`, `#patching`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [国家发改委就虚拟货币“挖矿”释义公开征求意见](https://finance.sina.com.cn/jjxw/2026-12-23/doc-inkfcaxh4239217.shtml) ⭐️ 7.0/10

国家发展改革委会同有关部门起草通知，拟明确虚拟货币“挖矿”活动的释义，并于 2026 年 12 月 22 日至 2027 年 1 月 21 日公开征求意见。征求意见稿拟将“矿机”的进口、生产、销售、使用、维修，“矿池”的搭建、运营，以及“挖矿”程序运行等纳入范围。

telegram · zaihuapd · 12月23日 11:20

**「背景」** 该释义对应《产业结构调整指导目录（2024 年本）》的相关条款，目的是防范和处置虚拟货币风险；目前仍为征求意见稿，尚未成为正式规定。

**标签**: `#cryptocurrency`, `#regulation`, `#China policy`, `#mining`, `#NDRC consultation`

---

<a id="item-finance-news-2"></a>
### [美国宣布中美贸易休战协议再延长六个月至 2027 年 7 月 10 日](https://www.zaobao.com.sg/news/world/story20261224-10199781) ⭐️ 7.0/10

美国财政部长贝森特 12 月 23 日宣布，中美已同意将 2025 年 10 月达成的釜山贸易协议再延长六个月，至 2027 年 7 月 10 日，双方将继续维持较低关税并放宽稀土等出口限制；中方暂未证实这一说法。

telegram · zaihuapd · 12月24日 01:32

**「背景」** 该协议此前已于今年 9 月延期至 2027 年 1 月，美方称此次延长可避免对经济造成不必要的干扰。

**「影响」** 若延期落实，依赖中美贸易和稀土供应的企业可继续按现行较低关税和较宽松的出口限制安排经营，但中方尚未确认，且特朗普正权衡是否签署国会通过的对华芯片出口限制法案，中方称若签署将采取坚决措施。

**标签**: `#US-China trade`, `#tariffs`, `#rare earths`, `#trade policy`, `#export controls`

---
{% endraw %}

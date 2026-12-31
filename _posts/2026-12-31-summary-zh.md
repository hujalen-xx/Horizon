---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: zh
---

{% raw %}
> 从 35 条内容中筛选出 7 条重要资讯。

---

**科技新闻**
1. [美国五机构呼吁加速后量子密码迁移，NIST 设 2027 年禁用期限](#item-tech-news-1) ⭐️ 8.0/10
2. [Ladybird 浏览器引擎推出 Windows 版 Alpha](#item-tech-news-2) ⭐️ 7.0/10
3. [40C3 演讲：用转义序列指纹识别终端模拟器](#item-tech-news-3) ⭐️ 7.0/10
4. [开源工具 nv-uefi-unlocker 在 UEFI 阶段解锁 RTX 40 系软屏蔽核心](#item-tech-news-4) ⭐️ 7.0/10

**财经新闻**
1. [美联储会议纪要：官员预计将继续加息，部分人愿考虑更大幅度](#item-finance-news-1) ⭐️ 9.0/10
2. [工信部、市场监管总局赴比亚迪、赛力斯等企业现场督导优化账期管理](#item-finance-news-2) ⭐️ 7.0/10
3. [市场监管总局发布外卖补贴规范十条](#item-finance-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [美国五机构呼吁加速后量子密码迁移，NIST 设 2027 年禁用期限](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) ⭐️ 8.0/10

美国国家安全局等五家机构于 12 月 30 日发布联合声明，呼吁加速迁往后量子密码。同日，NIST 更新指南，将小于 384 位的椭圆曲线算法列为已弃用，并规定 2027 年 12 月 31 日后禁用。声明点名 DSA、已弃用的 Diffie-Hellman 组、配对密码以及 P-256、Ed25519 等椭圆曲线算法，称前三类最脆弱、需立即缓解；指南还称 RSA 等算法将在 2028 年底后弃用，并拟于 2032 年底后全面禁用。

telegram · zaihuapd · 12月31日 01:54

**「背景」** 后量子密码指被认为可抵御量子计算机攻击的公钥算法，是当前密码迁移工作的目标。据外部报道，Cloudflare 已于 2026 年 12 月 3 日宣布将全面后量子迁移提前两年至 2027 年底，此前 NSA、CISA、ONCD、英国 NCSC 等机构已发布协调一致的指引。

**「影响」** 使用 P-256、Ed25519 等小于 384 位椭圆曲线算法的系统需在 2027 年 12 月 31 日前完成替换，RSA 等算法则面临 2028 年底弃用、2032 年底拟全面禁用的时间表。有评论者提出，这些期限可能影响 NIST 800-171 与 CMMC 2.0 中的 FIPS 加密要求，但该影响尚未得到确认。

**「社区讨论」** 有评论者认为，与上一次公告相比，此次给出了针对具体算法类别的更明确指引，官方来源本身也有价值；也有人认为这只是同一公告的再次强调，但紧迫性更高。另有评论者关注 Diffie-Hellman 与配对密码是否被更集中地强调，并质疑比特币签名能否及时迁移。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post - quantum cryptography - Wikipedia</a></li>
<li><a href="https://codebumble.net/insights/cloudflare-project-quantum-leap-2027-pqc-migration">What Cryptographers Said About Cloudflare PQC 2027 | Codebumble</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#NIST`, `#cryptography policy`, `#elliptic curve cryptography`, `#security standards`

---

<a id="item-tech-news-2"></a>
### [Ladybird 浏览器引擎推出 Windows 版 Alpha](https://ladybird.org/posts/windows-alpha/) ⭐️ 7.0/10

Ladybird 发布了 Windows 平台的 Alpha 版本，使这款从零编写、不依赖 Chromium 或 Firefox 的独立浏览器引擎首次可在 Windows 上运行。该版本面向 x64 架构的 Windows 10 及以上系统，提供 Direct3D 渲染、GPU 视频解码、沙箱和自动更新，但官方将其定位为早期实验性构建，并提示可能存在缺陷。此前 Ladybird 的 Alpha 构建仅支持 macOS 和 Linux。

hackernews · frabjoused · 12月30日 16:50 · [社区讨论](https://news.ycombinator.com/item?id=51120999)

**「背景」** Ladybird 是一个从零构建的浏览器引擎，其渲染引擎不基于 Chromium 或 Firefox，因此被视为浏览器引擎多样性的一个选项。在 Windows 版本之前，该项目已提供 macOS 和 Linux 的 Alpha 构建，Windows 支持则被列为后续阶段的工作。

**「影响」** 对 Windows 开发者而言，这一 Alpha 版本提供了在 x64 Windows 10 及以上系统上试用独立引擎的途径，但早期构建的定位意味着它尚不适合作为生产环境的默认浏览器。社区讨论中有人指出，Ladybird 的许可证、API 和较小运行时使其适合嵌入场景，并预期会出现基于它的 Electron 或 Tauri 类方案。

**「社区讨论」** 有用户报告在 macOS 上测试时，部分高强度 canvas 绘制站点和 WebAssembly 乐器比 Chrome 略慢，延迟约多出 50–100 毫秒，但认为从零编写的独立浏览器能达到这一水平已很可观。另有用户实测内存占用：首次启动约 112MB，打开 Google 约 204MB，播放 YouTube 视频约 570MB，打开五六个重型站点约 1.5GB，关闭后内存会迅速回落；还有用户称这是其首次启动后未立即发起外部请求的浏览器。

**标签**: `#browser engines`, `#open source`, `#Windows`, `#web platform`, `#software engineering`

---

<a id="item-tech-news-3"></a>
### [40C3 演讲：用转义序列指纹识别终端模拟器](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 7.0/10

一场 40C3 演讲演示了如何通过精心构造的转义序列、响应时序以及 Unicode 字符宽度行为来识别和指纹化终端模拟器。演讲者展示了可用的工具，并讨论了检测启发式方法与隐私权衡。

hackernews · ryan-c · 12月30日 13:37 · [社区讨论](https://news.ycombinator.com/item?id=51118740)

**「背景」** 终端模拟器通常通过 TERM 环境变量（如 xterm-256color）声明自身能力，但该变量由用户或程序设置，未必反映实际运行的软件。因此，研究者转向观察终端对特定转义序列的响应、响应延迟和字符宽度测量等行为特征，以识别未主动自报身份的终端。

**「影响」** 对于在浏览器或远程会话中运行终端类应用的用户，这类指纹化意味着访问的网站或服务可能推断出本地终端软件及版本，从而缩小匿名范围；依赖自动检测终端能力的程序也可能因启发式判断失误而输出错误结果。

**「社区讨论」** 评论者 jquast 表示自己多年从事该方向，指出 Unicode 宽度测量和光标位置报告（CPR）的自动响应延迟都是有效的终端识别信号。nuc1e0n 则认为自动检测 256 色或 24 位 ANSI 转义序列的启发式方法并不可靠，主张直接询问用户想要什么输出，并称这类自动探测带有隐私侵犯性质。另有评论者询问指纹化代码是否会公开，并分享了在线演示地址。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://unix.stackexchange.com/questions/118806/tmux-term-and-256-colours-support">terminal - tmux, TERM and 256 colours support - Unix &amp; Linux Stack...</a></li>

</ul>
</details>

**标签**: `#terminal-emulators`, `#fingerprinting`, `#privacy`, `#security`, `#escape-sequences`

---

<a id="item-tech-news-4"></a>
### [开源工具 nv-uefi-unlocker 在 UEFI 阶段解锁 RTX 40 系软屏蔽核心](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 7.0/10

GitHub 开源工具 nv-uefi-unlocker 据称可在 UEFI 阶段修改临时寄存器，唤醒 RTX 40 系显卡中被软屏蔽的计算单元，无需硬件改卡或刷写 VBIOS，断电后即恢复原厂状态。社区实测称，RTX 4050 移动版核心数增加 20% 至 3072 个，跑分提升 13%；RTX 4080 可解锁至追平 4080 Super，RTX 4090 核心数增至 16896 个。这些数据来自社区测试而非厂商确认，且该工具无法绕过物理熔断，显存规格不变，使用时还需调整安全启动设置。

telegram · zaihuapd · 12月31日 00:00

**「背景」** 该工具的项目说明将其定位为面向 GTX 16 及 RTX 20、30、40 系列的 UEFI 预驱动解锁器，用户从 U 盘启动后解锁，再进入 Windows、Linux 等系统。

**「影响」** 对愿意修改安全启动设置的硬核玩家而言，这提供了一种不刷 VBIOS、断电即还原的临时解锁方式；但物理熔断的核心无法恢复，显存规格也不变，因此解锁后的性能提升存在上限。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/physicsdolphin/nv-uefi-unlocker/blob/main/README.en.md">nv - uefi - unlocker /README.en.md at main...</a></li>

</ul>
</details>

**标签**: `#GPU hardware`, `#hardware modding`, `#UEFI`, `#open source`, `#NVIDIA RTX 40`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美联储会议纪要：官员预计将继续加息，部分人愿考虑更大幅度](https://www.cnbc.com/2026/12/30/fed-officials-see-more-rate-hikes-ahead-with-some-open-to-bigger-moves-minutes-show.html) ⭐️ 9.0/10

美联储 12 月 8 日至 9 日会议纪要显示，几乎所有与会官员都认为，在其基准预期下，进一步上调联邦基金利率目标区间可能是合适的；少数官员表示，如果通胀未能令人信服地向 2%目标回落，50 个基点的加息幅度可能变得合适。

rss · CNBC Finance · 12月30日 19:43

**「背景」** 该次会议一致同意加息，将联邦基金利率目标区间上调至 4%-4.25%，会议公布的点阵图显示 2027 年至少还有两次加息；官员还将中性利率的集体估计上调至 3.4%，比 9 月预测高 0.2 个百分点，比一年前高 0.4 个百分点。

**「影响」** 纪要显示多数官员认为通胀进展“已经停滞”，并指出要使政策足够限制性以在合理时间内实现 2%目标，可能伴随劳动力市场一定程度的走软。

**标签**: `#monetary policy`, `#Federal Reserve`, `#interest rates`, `#inflation`, `#FOMC minutes`

---

<a id="item-finance-news-2"></a>
### [工信部、市场监管总局赴比亚迪、赛力斯等企业现场督导优化账期管理](https://www.cls.cn/detail/2577259) ⭐️ 7.0/10

工信部会同市场监管总局近期组织第三方机构专家赴比亚迪、赛力斯、上汽集团、欣旺达、中创新航等企业，现场督导调研优化账期管理，调查企业货款支付方式、管理机制和实际付款周期，督促其落实《保障中小企业款项支付条例》、及时支付供应商账款。

telegram · zaihuapd · 12月30日 10:01

**「背景」** 工信部表示，下一步将会同有关部门建立监督检查机制，常态化推动优化账期，并按“企业报送、专班核查、专家评议、公开发布”的思路，对汽车、动力电池企业账款支付情况开展调研评估。

**标签**: `#China regulation`, `#auto industry`, `#supply chain finance`, `#SME payments`, `#battery sector`

---

<a id="item-finance-news-3"></a>
### [市场监管总局发布外卖补贴规范十条](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=7818677859660477132&amp;amp;channelId=1215) ⭐️ 7.0/10

市场监管总局 12 月 30 日发布《外卖平台补贴行为规范十条》，规定平台不得强制或变相强制平台内经营者参加补贴活动，也不得要求经营者、外卖骑手承担补贴成本。

telegram · zaihuapd · 12月30日 12:53

**「背景」** 市场监管总局称，平台“拼补贴、拼价格、控流量”损害经营者、骑手和消费者利益，加剧非理性竞争。

**「影响」** 规范还要求平台开展补贴须至少提前 7 日公开补贴金额、类型和起止时间等交易规则信息，并不得以长期、大额补贴排除、限制竞争，也不得利用资本优势实施垄断或不正当竞争。

**标签**: `#regulation`, `#food-delivery platforms`, `#subsidies`, `#competition policy`, `#China`

---
{% endraw %}

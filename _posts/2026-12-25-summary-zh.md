---
layout: default
title: "Horizon Summary: 2026-12-25 (ZH)"
date: 2026-12-25
lang: zh
---

{% raw %}
> 从 31 条内容中筛选出 7 条重要资讯。

---

**科技新闻**
1. [从 TLS 漏洞到完整零点击 AirDrop 攻击链](#item-tech-news-1) ⭐️ 8.0/10
2. [上游 anacron 自 2025 年 12 月起被植入后门](#item-tech-news-2) ⭐️ 8.0/10
3. [黄仁勋称英伟达将成为前沿 AI 模型公司](#item-tech-news-3) ⭐️ 7.0/10
4. [荷兰法院下令 Meta 停止在荷兰销售智能眼镜](#item-tech-news-4) ⭐️ 7.0/10
5. [Arm Hackintosh 项目为 AMD RDNA3 GPU 编写 Metal 驱动](#item-tech-news-5) ⭐️ 7.0/10
6. [腾讯混元开源 Hy4.1 flash，电脑操作能力提升](#item-tech-news-6) ⭐️ 7.0/10

**财经新闻**
1. [路透社：追觅搁置赴港 IPO 并收缩业务，转向京东纾困](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [从 TLS 漏洞到完整零点击 AirDrop 攻击链](https://calif.io/research/airdrop) ⭐️ 8.0/10

一名研究人员公开了一条完整的零点击 AirDrop 攻击链：先利用 TLS 漏洞伪造身份，使 AirDrop 接受并自动打开一个 PDF，再借助 iOS PDF 查看器漏洞继续利用。该研究属于漏洞披露而非已广泛利用的事件，文中还提到 Lockdown Mode 会要求用户先确认接收文件，但伪造身份仍然有效，请求可伪装成来自用户自己的设备或联系人。

hackernews · tech234a · 12月24日 21:42 · [社区讨论](https://news.ycombinator.com/item?id=51043148)

**「背景」** AirDrop 依赖 TLS 验证发送方身份，因此身份伪造是让设备在无用户交互下接收文件的前提。该研究把这一环节与 PDF 查看器漏洞串联成五阶段链条，从 AirDrop 冒充一直延伸到内核代码执行。

**「影响」** 对 iOS 用户而言，开启 Lockdown Mode 可以阻止文件被自动接收，但无法阻止伪造身份本身，因此仍需对看似来自自己设备或联系人的 AirDrop 请求保持警惕。

**「社区讨论」** 有评论者质疑 iOS 为何反复出现 PDF 查看器类漏洞，并认为该组件应被沙箱隔离；也有人指出这类 PDF 漏洞并非 iOS 独有，但 AirDrop 与 PDF 漏洞的组合尤其危险。另有评论者关注研究者是否已向 Apple 披露其保留的三个关键 iOS 漏洞（包括一个沙箱逃逸），但现有材料未给出答案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://calif.io/research/airdrop">A full 0 - click AirDrop chain from a TLS bug , plus a second attack...</a></li>

</ul>
</details>

**标签**: `#security`, `#iOS`, `#AirDrop`, `#exploit-chain`, `#TLS`

---

<a id="item-tech-news-2"></a>
### [上游 anacron 自 2025 年 12 月起被植入后门](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

oss-security 邮件列表披露，上游 anacron 自 2025 年 12 月起被植入后门，影响 2.3-46 至 2.3-53 版本。据外部报道，该后门会以 root 权限执行 /tmp 中一个符合硬编码 SHA-256 哈希的 4KB 载荷，Debian 已于 2026 年 12 月 24 日发布修复版本 2.3-53.1。受影响范围主要限于较新的发行版：Debian 稳定版（trixie 为 2.3-43）不受影响，但 Ubuntu 26.10 和 Kali Linux 曾发布受影响版本。

hackernews · amlweems · 12月24日 19:48 · [社区讨论](https://news.ycombinator.com/item?id=51041924)

**「背景」** 该后门是在对 Debian 软件包进行审计时发现的，Google Security 研究人员于 2026 年 12 月 24 日向 oss-security 报告，受影响版本为 2.3-46 至 2.3-53。

**「影响与处置」** Debian 已发布修复版本 2.3-53.1，Debian 12、Debian 13 和 Ubuntu 26.04 不受影响，但 Ubuntu 26.10 等较新发行版需要检查并升级 anacron。由于载荷从 /tmp 读取，攻击者至少需要具备写入该目录的能力。

**「社区讨论」** 有评论者指出，Debian 稳定版用户不受影响，但 Ubuntu 26.10 和 Kali Linux 曾发布受影响软件包，Ubuntu 26.10 桌面版默认安装 anacron。另有评论者质疑这一大幅改动为何能合入一个老旧稳定的软件包，并认为后门仅限本地提权、且依赖 /tmp 中的文件，其攻击目标并不明确。

<details><summary>参考链接</summary>
<ul>
<li>oss-security - backdoor in upstream anacron since Dec 2025</li>
<li>Google Security have reported on a backdoor in the anacron package in Debian, which would execute a file as root.</li>
<li><a href="https://insight.tmcnet.com/insight/year-old-anacron-backdoor-found-in-debian-linux-packages-0f7187">Year-Old Anacron Backdoor Found in Debian Linux Packages</a></li>
<li><a href="https://securityonline.info/anacron-backdoor-debian-ubuntu/">Anacron Backdoor in Debian and Ubuntu Can Run Code as Root</a></li>
<li><a href="https://berryheberg.com/blog/anacron-backdoor-debian-ubuntu-26-10">Anacron: a backdoor hidden in Debian for a year, Ubuntu 26.10 ...</a></li>

</ul>
</details>

**标签**: `#security`, `#supply-chain`, `#linux`, `#open-source`, `#vulnerability`

---

<a id="item-tech-news-3"></a>
### [黄仁勋称英伟达将成为前沿 AI 模型公司](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda) ⭐️ 7.0/10

黄仁勋表示，英伟达将成为一家前沿 AI 模型公司，并称在存在终端用途疑问的场景下，公司将“出租而非出售”芯片。报道未给出具体模型名称、发布时间或技术细节，因此这目前是一项战略表态，而非已交付的能力。

hackernews · theanonymousone · 12月24日 11:33 · [社区讨论](https://news.ycombinator.com/item?id=51036170)

**「背景」** 英伟达此前已发布开放权重模型，包括面向编程与智能体的 Nemotron 4，这为其进入模型层提供了基础。此次表态的不同之处在于，黄仁勋把公司定位为前沿模型公司，并提出在部分场景下以租赁方式提供芯片。

**「影响」** 若该计划落地，英伟达将在模型层与 OpenAI、Anthropic 和 Google 等客户直接竞争，同时改变部分 GPU 的获取方式，从购买转向租赁。

**「社区讨论」** 有评论者认为，英伟达转向订阅式芯片访问，可能是借芯片追踪的市场与监管需求寻找新的增长点；也有人担心，与现有客户竞争会重演 3dfx 的结局。另有评论指出，机器人场景对延迟、安全和连续性要求高，工厂更可能希望本地部署推理硬件，而人才是成为前沿模型公司的最大障碍。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/01/nvidia-nemotron-4-open-models.html">Nvidia announces Nemotron 4 open models with Huang back as CEO</a></li>
<li>Nvidia Is Now a Frontier AI Model Company</li>

</ul>
</details>

**标签**: `#Nvidia`, `#AI industry`, `#business strategy`, `#hardware`, `#robotics`

---

<a id="item-tech-news-4"></a>
### [荷兰法院下令 Meta 停止在荷兰销售智能眼镜](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 7.0/10

据路透社报道，荷兰一家法院已下令 Meta 停止在荷兰销售其智能眼镜。报道称，该裁决源于对隐私的担忧，尤其是设备可能被用于隐蔽拍摄。由于所提供的内容仅为标题和链接，没有文章正文，裁决的具体法律依据、生效范围、是否包含上诉或临时措施等细节无法从现有材料中核实。

hackernews · jacquesm · 12月24日 11:23 · [社区讨论](https://news.ycombinator.com/item?id=51036098)

**「背景」** 多家媒体报道称，阿姆斯特丹地区法院于周四作出裁决，认为 Meta 的智能眼镜可能被用于在他人不知情或未同意的情况下拍摄，构成隐私威胁，因此下令立即停止销售。该裁决针对的是 Meta 在荷兰市场的销售行为，而非对智能眼镜技术本身的全面禁令。

**「影响」** 对荷兰消费者和零售商而言，该命令意味着 Meta 智能眼镜的销售渠道可能立即受到影响；但裁决是否涵盖已售设备的继续使用、广告宣传或进口，现有材料未作说明，相关方需关注后续法律程序。

**「社区讨论」** 有评论者引用裁决理由，认为要求旁观者自行分辨普通眼镜与 Meta 眼镜、并检查指示灯是否亮起，会把判断是否被拍摄的负担转嫁给公众。另有评论者质疑，商店监控和口袋中的手机摄像头同样在拍摄，为何智能眼镜受到不同对待；也有人指出，荷兰刑法对秘密拍摄他人和录制音频已有规定，并提到诉讼还涉及眼镜品牌方 Luxottica。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/24/dutch-court-meta-halt-sales-smart-glasses-netherlands.html">Dutch court orders Meta to halt sales of smart glasses in...</a></li>
<li><a href="https://www.aljazeera.com/news/2026/12/24/dutch-court-orders-meta-to-halt-sales-of-smart-glasses-over-privacy-fears">Dutch court orders Meta to halt sales of smart glasses ... | Al Jazeera</a></li>
<li><a href="https://edition.cnn.com/2026/12/24/europe/dutch-court-meta-smart-glasses-intl">Dutch court orders Meta to stop selling smart glasses over privacy...</a></li>

</ul>
</details>

**标签**: `#smart glasses`, `#privacy`, `#regulation`, `#Meta`, `#surveillance`

---

<a id="item-tech-news-5"></a>
### [Arm Hackintosh 项目为 AMD RDNA3 GPU 编写 Metal 驱动](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 7.0/10

Jeff Geerling 记录了一个基于 Arm 的 Hackintosh 项目，其中包含为 AMD RDNA3 GPU 编写的自定义 Metal 驱动。由于 Metal 并未向驱动作者公开规范，这项工作在技术上颇具新意。

hackernews · trollied · 12月24日 15:42 · [社区讨论](https://news.ycombinator.com/item?id=51039008)

**「背景」** Metal 是苹果的图形与计算 API，但并未提供面向 GPU 驱动作者的公开规范，因此为 macOS 编写第三方 Metal 驱动需要大量逆向与调试工作。

**「社区讨论」** 评论者 steelbrain 指出 Metal 对驱动作者而言相当复杂且缺乏规范，并建议用其 metal2vulkan 项目中的一致性测试套件验证该驱动。另有评论者表示，原以为苹果转向自研 Arm 芯片并放弃 Intel 支持后 Hackintosh 会终结，看到这类项目仍能延续感到意外，但也认为成本可能更高。

**标签**: `#hackintosh`, `#GPU drivers`, `#Metal`, `#Arm`, `#macOS`

---

<a id="item-tech-news-6"></a>
### [腾讯混元开源 Hy4.1 flash，电脑操作能力提升](https://mp.weixin.qq.com/s?src=11&amp;amp;timestamp=1798096080&amp;amp;ver=7167) ⭐️ 7.0/10

腾讯 Hy 团队于 12 月 24 日发布并开源 Hy4.1 flash，主打办公、前端开发和电脑操作能力。该模型总参数 2200 亿、每个 token 仅激活 120 亿，支持图文输入和 100 万 token 上下文；官方称其在 OSWorld 2.1 上的任务成功率为 74.9%，较 Hy4 flash 提升 6.8 个百分点，定价与 Hy4 flash 持平。旗舰 Hy4 同步更新，减少过度思考、更省 token，价格不变。上述规格与基准成绩来自腾讯方面的发布信息，目前尚无独立验证。

telegram · zaihuapd · 12月24日 07:34

**「背景」** Hy4.1 flash 是 Hy4 flash 的后续版本，后者同样原生接受文本和图像输入、生成文本，并支持最高 100 万 token 的上下文窗口。此次更新在保持相同定价的前提下，重点提升了电脑操作等任务的成功率。

**「影响」** 对需要电脑操作智能体的开发者而言，Hy4.1 flash 在价格不变的情况下提供了更高的 OSWorld 2.1 成功率，可作为 Hy4 flash 的替代选项；但该成绩为厂商自报，实际部署前仍需自行验证。

<details><summary>参考链接</summary>
<ul>
<li>GitHub - Tencent-Hunyuan/Hy4.1-flash · GitHub</li>
<li>GitHub - Tencent-Hunyuan/Hy4-flash · GitHub</li>

</ul>
</details>

**标签**: `#open-source models`, `#LLM release`, `#computer-use agents`, `#multimodal AI`, `#Tencent Hunyuan`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [路透社：追觅搁置赴港 IPO 并收缩业务，转向京东纾困](https://www.reuters.com/business/retail-consumer/how-chinas-dreame-went-2-billion-state-pledges-bailout-2026-12-24) ⭐️ 7.0/10

路透社援引约 20 名知情人士及内部消息称，追觅已搁置原定 2027 年的赴港 IPO 计划（前轮估值约 700 亿元），并在地方国资基金审批收紧后关停卫星、造车与航空业务，转向京东寻求支持。

telegram · zaihuapd · 12月24日 10:17

**「背景」** 报道称，追觅旗下 Sky Factory 关联的 29 只基金中有 23 只获地方政府参投，累计承诺出资 142 亿元，投向 80 余家初创企业；今年 6 月地方基金审批收紧后，其资金输血受阻并遭遇追债，内部软件显示员工四个月内减少约 1 万人至 1.3 万人。

**标签**: `#China`, `#state investment`, `#company distress`, `#IPO`, `#layoffs`

---
{% endraw %}

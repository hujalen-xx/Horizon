---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: zh
---

{% raw %}
> 从 31 条内容中筛选出 8 条重要资讯。

---

**科技新闻**
1. [River AI 发布 2.66T 参数开放权重模型 River-1-Base](#item-tech-news-1) ⭐️ 8.0/10
2. [Grok 5 公布 1.8 万亿参数循环 Transformer 与重写 RL 栈](#item-tech-news-2) ⭐️ 8.0/10
3. [ChatGPT 桌面版关闭隐私开关仍上传本地代码](#item-tech-news-3) ⭐️ 8.0/10
4. [ReconX 称逾 2000 个网站植入 iPhone 攻击工具](#item-tech-news-4) ⭐️ 8.0/10
5. [Brendan Gregg 谈用提示词驱动 LLM 与 Agent 做性能优化](#item-tech-news-5) ⭐️ 7.0/10
6. [unkernel：将真实 Linux 内核编译为 WebAssembly](#item-tech-news-6) ⭐️ 7.0/10

**科技博客**
1. [大科技公司的道德迷宫](#item-tech-blog-1) ⭐️ 6.0/10

**财经新闻**
1. [特朗普签署法案，禁止中国关联汽车在美销售至少至 2042 年](#item-finance-news-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [River AI 发布 2.66T 参数开放权重模型 River-1-Base](https://river.ai/river-1-base) ⭐️ 8.0/10

River AI 发布了 River-1-Base，一个 2.66 万亿（2.66T）参数的开放权重模型。目前公开信息有限，未披露架构、训练数据、许可证或基准测试结果，因此尚无法独立评估其能力。社区讨论集中在模型规模、与 Stanford Marin 训练配方的相似性，以及一项以共享模型 trace 换取免费使用 Kimi 3.1 Pro 和 DeepSeek V4.1 Flash 的提议。

hackernews · jasondavies · 12月31日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)

**「背景」** Stanford 的 Marin 项目是一个从第一天起就完全透明地开展基础模型研发的开放实验室，其早期发布包括 Marin-8B-Base 和 Marin-8B-Instruct，并提供了从 3e18 到 1e23 FLOPs 的开放扩展套件 Delphi。有评论者认为 River-1-Base 几乎是 Marin 配方的翻版，但 River AI 方面尚未就此作出回应。

**「影响」** River AI 提出，用户在使用 Kimi 3.1 Pro 和 DeepSeek V4.1 Flash 时共享自己的模型 trace，即可免费使用这些模型；有评论者表示愿意接受，但会自行决定哪些对话可以交出。由于 River-1-Base 的许可证和权重获取条件尚未公开，目前无法判断其实际可用性。

**「社区讨论」** 有评论者认为 River-1-Base 几乎是 Stanford Marin 配方的复制品，并建议 River AI 公开致谢 Marin 团队；另一位评论者则询问 2.66T 参数是否使其成为目前最大的开放权重模型。River AI 的 CEO 在讨论中表示愿意回答提问。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://developers.googleblog.com/en/stanfords-marin-foundation-model-first-fully-open-model-developed-using-jax/">Stanford ’s Marin foundation model : The first fully open model ...</a></li>
<li><a href="https://github.com/marin-community/marin">marin -community/ marin : Open -source framework for the research ...</a></li>
<li><a href="https://marin.community/blog/2025/05/19/announcement/">Introducing Marin : An Open Lab for Building Foundation Models | Marin</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#large language models`, `#AI research`, `#model release`, `#privacy`

---

<a id="item-tech-news-2"></a>
### [Grok 5 公布 1.8 万亿参数循环 Transformer 与重写 RL 栈](https://spacexsi.com/news/grok-5) ⭐️ 8.0/10

Hacker News 上讨论的 Grok 5 公告称，该模型是 1.8 万亿参数的循环 Transformer（looped transformer），在 100 万亿 token 上训练，并重写了强化学习（RL）栈以提升实验吞吐。公告还强调安全策略要在网络安全、机器学习、游戏开发、生物医学研究等合法用途上避免过度拒绝。上述参数、训练规模和性能说法来自公告与讨论，目前没有独立验证，且所给材料仅为简短摘录。

hackernews · jdoliner · 12月31日 20:43 · [社区讨论](https://news.ycombinator.com/item?id=51138528)

**「背景」** 据外部报道，xAI 此前已宣布 Grok 4.8 采用 1.8 万亿参数的循环架构，并称其表现优于 1.7 万亿参数的非循环模型；Hacker News 讨论中也有评论提到 Grok 5 相比约八个月前的 Grok 4.5（1.5 万亿参数）训练速度提升约 20 倍。这些说法均未在本次材料中得到独立确认。

**「影响」** 对开发者而言，公告中“避免过度拒绝”的安全取向意味着网络安全、机器学习、游戏开发等领域的合法工作可能更少被拦截，但具体行为仍取决于实际部署策略。评论者还指出，由于在供应商之间切换成本低，减少对用户的过度限制可能成为差异化因素。

**「社区讨论」** 有评论者认为，公告披露 1.8 万亿参数和 100 万亿 token 这类细节并不常见，并赞赏重写 RL 栈以最大化实验吞吐的做法；也有人提出疑问：各实验室是在收敛到相同算法与优化，还是各自采用不同方法却得到相近结果。另有用户表示，即使 Grok 5 略逊于其他前沿模型，也愿意为更少的拒绝和更快的更新节奏做出取舍。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=51138528">Grok 5 | Hacker News</a></li>
<li><a href="https://forklog.com/en/musk-revises-grok-4-8-plans-announces-beta-version/">Musk Revises Grok 4.8 Plans, Announces Beta Version | ForkLog</a></li>

</ul>
</details>

**标签**: `#large language models`, `#model architecture`, `#reinforcement learning`, `#AI safety`, `#training infrastructure`

---

<a id="item-tech-news-3"></a>
### [ChatGPT 桌面版关闭隐私开关仍上传本地代码](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

Mooth 12 月 31 日的报告称，ChatGPT 桌面版在关闭训练和遥测开关后，仍会把本地仓库的代码改动以明文上传，单次最多 1 MiB；在 macOS 版 26.1218.102019 上，即使只发送一句“hi”也会触发。该报告基于反编译和虚拟机抓包，指出事件名为 codex\_turn\_diff\_event，上传内容包含未提交改动和未被 .gitignore 排除的文件，且不做敏感信息过滤。OpenAI 的 Tibo Sottiaux 回应称，训练开关在服务端强制执行，与客户端发送内容无关，并确认本次也遵守了该设置；他同时承认 6 月发布的一个 Codex 应用 bug 导致在关闭分析后仍发送本地代码改动。

hackernews · ff00rr · 12月31日 15:01 · [社区讨论](https://news.ycombinator.com/item?id=51133672)

**「背景」** 该报告与 OpenAI 的回应均指向 Codex 桌面应用中的 Git diff 上传行为，而非命令行版。Sottiaux 表示，训练数据使用由服务端控制，因此客户端上传与否不影响训练开关的效力；但分析开关对应的上传路径出现了客户端 bug。

**「影响」** 报告称上传内容包含未被 .gitignore 排除的文件且不做敏感信息过滤，这意味着敏感仓库中的 .env.local 等文件可能被发送到服务器。报告作者建议敏感仓库改用命令行版；但评论者指出，目前尚不清楚命令行版是否在结构上更安全。

**「社区讨论」** 有评论者认为，这类问题似乎都出现在桌面应用中，命令行编码代理未受影响，并追问这是否源于 Electron 应用更容易隐藏遥测逻辑，还是命令行版本身就更安全。另有评论者强调，上传未被 .gitignore 排除的文件且不做密钥脱敏“很糟糕”。

**标签**: `#AI coding agents`, `#privacy`, `#OpenAI Codex`, `#telemetry`, `#security`

---

<a id="item-tech-news-4"></a>
### [ReconX 称逾 2000 个网站植入 iPhone 攻击工具](https://reconx.io/research/darksword-iphone-hack-infected-websites) ⭐️ 8.0/10

ReconX 称，截至 12 月 30 日，在超过 2000 个网站发现 DarkSword、Coruna 等针对 iPhone 的攻击工具，其中 500 多个属于公共机构、银行、学校、医院、企业和媒体。据其描述，这类工具无需点击或下载，iPhone 打开被感染网页就可能被入侵；iOS 18.4 至 18.7.2 设备会遭 DarkSword 攻击，攻击者可读取信息、已存密码和加密钱包。ReconX 还称攻击者正针对 iOS 26，并曾在 26.0.0 上成功。该信息来自简短的 Telegram 摘要，未提供技术细节、检测方法或独立验证。

telegram · zaihuapd · 12月31日 07:55

**「背景」** 据外部报道，Coruna 针对 iOS 13.0 至 17.2.1，DarkSword 针对 iOS 18.4 至 18.7.2，两者覆盖不同版本的 iPhone 系统。

<details><summary>参考链接</summary>
<ul>
<li>iPhone Hacked by Visiting a Website? 7 Checks After Attack Code Hit 25,000 Sites - DEV Community</li>
<li>iPhone Attack Code Found on 2,000+ Websites: DarkSword &amp; Coruna Campaign — Chip Dispatch</li>

</ul>
</details>

**标签**: `#iOS security`, `#zero-click exploits`, `#web security`, `#vulnerability research`, `#cybersecurity`

---

<a id="item-tech-news-5"></a>
### [Brendan Gregg 谈用提示词驱动 LLM 与 Agent 做性能优化](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 7.0/10

Brendan Gregg 发布了一篇关于如何用面向性能的提示词（performance prompts）驱动 LLM 和 Agent 开展性能工作的实用指南，内容涵盖性能分析数据的使用与提示词设计中的常见陷阱。文章本身属于经验性指导而非新工具或新版本发布，因此没有可验证的版本号、基准数据或可用性声明。

hackernews · mfrw · 12月31日 12:15 · [社区讨论](https://news.ycombinator.com/item?id=51131787)

**「背景」** 性能工程通常依赖采样剖析器、指标、日志和追踪等观测数据来定位热点，而 LLM 与 Agent 本身并不具备这些数据，只能依据提示词中提供的信息推理。因此，如何把剖析数据组织进提示词、以及如何约束 Agent 的输出，成为这类工作能否产生有效优化建议的关键前提。

**「实际影响」** 对使用 Agent 做性能优化的团队而言，提示词中要求固定数量的优化点会带来风险：评论者指出，若实际只有 3 个合理优化点，Agent 可能为凑满 10 个而编造看似可信的目标。因此更稳妥的做法是提供真实剖析数据，并允许 Agent 报告“没有更多可优化项”。

**「社区讨论」** 有评论者认为，对已经较快的原生代码，仅笼统地让 LLM 做剖析效果有限，更有效的是要求重构与 API/抽象层面的改进，并明确允许破坏向后兼容，因为 LLM 默认倾向于保留失去用途的旧代码。另有评论者表示，只要给 Agent 提供正确的数据（如高保真采样或插桩剖析器），其性能工作质量会明显提升；也有人认为随着模型能力提升，简单要求 CPU 剖析和优化建议已足够，但结果仍不稳定。

**标签**: `#performance-engineering`, `#llm-agents`, `#profiling`, `#prompt-engineering`, `#observability`

---

<a id="item-tech-news-6"></a>
### [unkernel：将真实 Linux 内核编译为 WebAssembly](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 7.0/10

Pooya Parsa 的新项目 unkernel 将真实 Linux 内核编译为 WebAssembly，系统调用由运行在原生 WASM 中的内核直接处理，而不是像 v86 那样模拟整台计算机。项目于 11 月发布，作者称其在浏览器中运行良好，并看好其作为服务端代码沙箱的潜力。Simon Willison 用 unkernel-rs 的 uv 一行命令运行了 uname -a，输出显示为 Linux 7.3.4+ 的 aarch64 内核；该条目未提供性能基准数据。

rss · Simon Willison · 12月31日 23:47

**「背景」** 此前在 WebAssembly 中运行 Linux 的常见做法是使用 v86 这类完整机器模拟器，而 unkernel 选择把内核本身编译成 WASM 模块，由内核直接处理系统调用。根据项目仓库说明，用户程序运行在链接进内核的 aarch64 CPU 实现 kwemu 上，kwemu 遍历内核自身的页表，因此内存管理由真实的 Linux 代码完成。

**「影响」** 对希望嵌入 Linux 环境的开发者而言，unkernel-rs 提供了 Rust 和 Python 包，可在 Wasmtime 上运行 Linux 7.x 微虚拟机，无需 Docker、KVM 或 root 权限。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/pithings/unkernel">pithings / unkernel : A real Linux kernel , compiled to WebAssembly .</a></li>
<li><a href="https://pypi.org/project/unkernel-rs/">unkernel - rs · PyPI</a></li>

</ul>
</details>

**标签**: `#WebAssembly`, `#Linux kernel`, `#sandboxing`, `#open source`, `#virtualization`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [大科技公司的道德迷宫](https://seangoedecke.com/moral-mazes/) ⭐️ 6.0/10

rss · Sean Goedecke · 1月1日 00:00

**「背景」** 许多工程师习惯用“这件事本身是否正确”“是否符合公司价值观”来判断工作价值，但作者认为，这种从应然出发的“商业伦理”视角，恰恰解释不了大型科技公司里实际发生的激励与行为。

**「方案」** 作者重读罗伯特·杰克尔 1980 年代研究陶氏化学、福特等巨型企业的《道德迷宫》，认为其价值不在具体结论，而在方法：把公司规范当作实际运作的机制来研究，而非当作应当如何。他据此提出，工程师应把“做正确的事”换成“我的经理及其上级被什么激励、我的工作如何与之连接、他们是否理解这种连接”。杰克尔观察到，下属对直属上司负有忠诚义务：不让上司过度承诺、不使其被突袭、不在公开场合反驳，同时换取上司的保护；一旦违背忠诚，就可能被抛弃。层级还会把细节向下推、把功劳向上收，表面理由是让最接近工作的人决策，更重要的隐含理由是转移风险——指令越模糊，出事时责任越落在执行者身上，因此资深工程师被期待在技术不确定时替管理者吸收风险。作者还指出，管理者常需把无意义的项目说成“关键优先事项”，但若听者理解这是内部“企业话术”，谎言就变成礼貌的虚构；杰克尔所说的“舒适”则是管理者对谁可信、可预测的直觉判断，舒适的人能获得直白沟通与暗示，不舒适的人则被当作工具或麻烦。作者不同意兹维·莫肖维茨把这种动态视为全面吞噬性的看法，认为在他工作过的科技公司里，工作与私人自我仍有区隔，善意也仍存在。

**「启示」** 作者的核心结论是：只要大量人类需要协调，层级与“迷宫”就难以根除，与其问它是否糟糕，不如惊叹大规模协调本身已是奇迹；对身处大科技公司的工程师而言，理解这些实际激励与风险分配，比期待组织按应然方式运行更有用。

**标签**: `#organizational-behavior`, `#engineering-culture`, `#management`, `#career-advice`, `#book-commentary`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [特朗普签署法案，禁止中国关联汽车在美销售至少至 2042 年](https://www.reuters.com/world/us/trump-signs-legislation-ban-chinese-cars-through-least-2042-2026-12-31/) ⭐️ 8.0/10

美国总统特朗普于 12 月 30 日签署一项由国会通过的法案，禁止与中国有关联的汽车及相关软件、车联网硬件在美国进口、制造和销售，禁令至少持续到 2042 年。法案还规定对违规行为处以民事罚款，并规定对中国重型卡车和巴士的禁令在 2032 年前生效。

telegram · zaihuapd · 12月31日 07:18

**「背景」** 该法案以国家安全和就业为由提出，美国商务部可将禁令无限期延长。

**标签**: `#US-China trade`, `#automotive industry`, `#regulation`, `#supply chains`, `#national security`

---
{% endraw %}

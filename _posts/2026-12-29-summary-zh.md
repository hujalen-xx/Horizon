---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: zh
---

{% raw %}
> 从 35 条内容中筛选出 7 条重要资讯。

---

**科技新闻**
1. [Linux man-pages 因资金不足停止维护](#item-tech-news-1) ⭐️ 7.0/10
2. [CCC 演讲：黑客攻破 Starlink 用户终端](#item-tech-news-2) ⭐️ 7.0/10
3. [中国首部人工智能法草案提请全国人大常委会初次审议](#item-tech-news-3) ⭐️ 7.0/10
4. [Cacti 严重漏洞：特定 nginx 配置下可免登录创建管理员](#item-tech-news-4) ⭐️ 7.0/10

**科技博客**
1. [vLLM-Omni 首日支持 MAGI-2：MoE 扩散模型推理优化](#item-tech-blog-1) ⭐️ 7.0/10
2. [vime v0.4.0：跨硬件平台的高性能可靠 RL 训练](#item-tech-blog-2) ⭐️ 7.0/10

**财经新闻**
1. [2026 年市场回顾：AI 热潮、油价冲击与美联储转向](#item-finance-news-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Linux man-pages 因资金不足停止维护](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 7.0/10

Linux man-pages 项目因缺乏资金而停止维护，这一消息来自邮件列表公告，随后在社区引发讨论。该项目是 Linux 开发者与系统管理员长期依赖的基础文档资源，其停止维护意味着相关手册页将不再获得持续更新。

hackernews · LawnGnome · 12月28日 20:16 · [社区讨论](https://news.ycombinator.com/item?id=51093501)

**「背景」** 据社区评论，Linux man-pages 项目在 2004 年至 2021 年间由 Michael Kerrisk 维护，此后移交他人，如今继任者也已停止维护。

**「影响」** 依赖 man-pages 查阅系统调用、接口与配置说明的开发者和管理员，今后可能需要转向其他文档来源，或自行核对内核与工具的实际行为。

**「社区讨论」** 有评论者认为技术写作岗位受 AI 冲击最严重，并担忧企业裁撤文档工程师后的后果；也有人分享用 Claude 编写文档的体验，称产出混杂了有用信息、错误与过度解释，且需要大量人工指导才能达到可用水平。另有评论者回忆 man-pages 的清晰写作风格，并称其停止维护是巨大损失。

**标签**: `#linux`, `#documentation`, `#open source`, `#funding`, `#man-pages`

---

<a id="item-tech-news-2"></a>
### [CCC 演讲：黑客攻破 Starlink 用户终端](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 7.0/10

CCC 大会的一场演讲记录了针对 Starlink 用户终端（俗称“Dish”）的安全研究。据社区评论，研究人员向 SpaceX 提交报告后，SpaceX 在同一个日历日内修复了终端上的 TFTP 守护进程，并支付了 10 万美元赏金，还邀请两名学生前往雷德蒙德，协助用 PAC、MDWE 和 seccomp 加固其余软件栈。上述修复与赏金细节来自评论和外部报道，演讲本身的技术细节在所提供的材料中并未展开。

hackernews · ersinesen · 12月28日 13:07 · [社区讨论](https://news.ycombinator.com/item?id=51086990)

**「背景」** Starlink 用户终端是接入卫星星座的入口，SpaceX 通过硬件支持的客户端凭据广泛使用 mTLS，并配合签名固件的安全启动等多层防护，防止未授权设备或软件接入。

**「影响」** 据外部报道，SpaceX 在研究人员报告当天就修复了该漏洞，并支付了 10 万美元，这是其 Starlink 硬件漏洞赏金的上限；对终端用户而言，这意味着该缺陷在公开披露前已被修补。

**「社区讨论」** 评论者称赞 SpaceX 的响应速度，认为多数 IoT 和路由器厂商要等九个月才会回复初始邮件；也有人质疑研究人员为何先告知 SpaceX 而非乌克兰方面。另有评论指出，视频约 34:30 处提到 SpaceX 在报告当天就修复了 TFTP 守护进程。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://media.ccc.de/v/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal">A SpaceX Odyssey: Hacking the Starlink User Terminal - media. ccc .de</a></li>
<li><a href="https://gerfalk.com/briefs/hacking-the-starlink-user-terminal/">Hacking the Starlink User Terminal · Gerfalk</a></li>
<li><a href="https://thenextweb.com/news/starlink-dish-hack-tu-wien-students-spacex-bounty">SpaceX paid 2 students $ 100 ,000 for a Starlink flaw it fixed in a day</a></li>

</ul>
</details>

**标签**: `#security`, `#embedded systems`, `#Starlink`, `#vulnerability disclosure`, `#hardware hacking`

---

<a id="item-tech-news-3"></a>
### [中国首部人工智能法草案提请全国人大常委会初次审议](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 7.0/10

《中华人民共和国人工智能法（草案）》于 12 月 28 日提请十四届全国人大常委会第二十六次会议初次审议。草案共 6 章 81 条，从人工智能发展、治理和国际合作等方面作出规定，并为各行业应用发展预留制度空间。草案要求建立人工智能协调机制，构建覆盖全生命周期的安全风险防治体系，并建立分级分类治理机制和动态适应的监管体系，同时对不履行安全义务、导致安全风险或严重后果等行为明确了法律责任。目前草案仅处于初次审议阶段，具体义务、适用范围和合规影响尚未公布。

telegram · zaihuapd · 12月28日 08:18

**「背景」** 全国人大常委会是中国最高国家权力机关的常设机关，负责审议法律草案。据媒体报道，该草案于 12 月 28 日提请十四届全国人大常委会第二十六次会议初次审议，会议会期至周四。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Standing_Committee_of_the_National_People&#x27;s_Congress">Standing Committee of the National People&#x27;s Congress - Wikipedia</a></li>
<li><a href="https://www.globaltimes.cn/page/202612/1377019.shtml">China &#x27;s draft AI Law submitted to NPC Standing Committee for 1st...</a></li>
<li><a href="https://www.aa.com.tr/en/economy/china-unveils-landmark-draft-law-on-artificial-intelligence/4173228">China unveils landmark draft law on artificial intelligence</a></li>

</ul>
</details>

**标签**: `#AI regulation`, `#China policy`, `#AI governance`, `#legislation`

---

<a id="item-tech-news-4"></a>
### [Cacti 严重漏洞：特定 nginx 配置下可免登录创建管理员](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 7.0/10

Cacti 网络监控工具被曝存在严重漏洞（CVSS 9.8），影响 1.2.0 至 1.2.31 版本：当 nginx 未先检查文件是否存在就把请求交给 PHP-FPM 时，攻击者无需登录即可创建永久管理员账户。该问题以 GHSA-qpc4-4j9q-wc9g 跟踪，目前尚无修复版本，也没有 CVE 编号，概念验证代码已公开。研究人员在实验室复现了攻击，并确认三种配置可阻止攻击；目前没有已确认的实际攻击。

telegram · zaihuapd · 12月28日 13:57

**「背景」** 该漏洞的触发条件取决于 nginx 与 PHP-FPM 的配合方式：如果 nginx 在把请求转交给 PHP-FPM 之前不验证目标文件是否存在，攻击者就可能利用路径处理差异访问本不应直接执行的脚本。Cacti 项目在 GitHub 上发布了相关公告，但截至报道时仍未提供修复版本。

**「影响与缓解」** 使用受影响版本且采用上述 nginx 配置的 Cacti 部署面临被创建持久管理员账户的风险，而仅修复配置并不会删除已创建的可疑账户。建议限制对 Cacti 的访问、为 PHP 位置添加文件存在检查或设置 cgi.fix\_pathinfo=0，并审查现有账户与 SNMP 字符串。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html">Critical Cacti Flaw Lets Attackers Create Admin Accounts ...</a></li>
<li><a href="https://1275.ru/vulnerability/oshibka-cacti-za-nginx-dayot-sozdat-administratora-bez-vhoda_66702">Ошибка Cacti за nginx даёт создать администратора без входа</a></li>

</ul>
</details>

**标签**: `#security vulnerability`, `#Cacti`, `#nginx`, `#PHP-FPM`, `#network monitoring`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM-Omni 首日支持 MAGI-2：MoE 扩散模型推理优化](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 7.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** MAGI-2 是 Sand.ai 的 482B 参数扩散 Transformer，可联合生成视频与立体声音频；其 36 个 MoE 层包含 463.86B 路由专家参数，单次前向仍激活约 26.72B 参数。vLLM-Omni 团队在八张 B300 上以同一段十秒咖啡馆提示词，比较了路由专家的不同精度与实现，目标是让这一超大 MoE 扩散模型在首日即可部署。

**「方案」** 作者按路由头切分专家：八路 Ulysses 下每个 worker 持有两个路由头及其 512 个专家，先做一次 all-to-all 把完整序列送到各头，再在本地完成 top-8 选择与加权求和，第二次 all-to-all 返回结果；每次交换每 token 每头只传一个 512 维向量。FlashInfer 将同一专家的 token 行分组复用权重，并把 gate/up 投影与 clamped SwiGLU 融合。实测中，FlashInfer BF16 的峰值显存为 173.42 GiB，MXFP8 降至 114.73 GiB，NVFP4 降至 89.41 GiB（较 BF16 减少 48.4%），而生成时间分别为 113.36、114.15 和 111.58 秒，三者相差不到三秒；作者明确说明每个配置只计时一次，因此不把 1.78 秒的差异当作可复现加速。相对原生 BF16 的 RGB 平均绝对误差从 1.44 升到 7.23，且未评估音频质量或口型同步。注意力方面，Sol-Attn 以 64 token 块为单位，对视频块用块摘要近似、对含音频/文本/参考 token 的块保持稠密；在约 23/24 为视频 token 的合成输入上，93,795 token 时 RTX PRO 6000 与 RTX 5090 分别获得 3.55× 和 3.31× 的算子级加速，但 B300 视频基准仍使用稠密注意力。作者还报告了 H100 上预取与计算重叠的诊断、B200 上 8 与 22 个常驻层的权衡，以及 B300 上八卡与四卡离线延迟的对比，并指出四卡与八卡比较因解码布局和权重放置不同而无法单独归因于 GPU 数量。

**「启示」** 作者的核心结论是：对 MAGI-2 这类超大 MoE 扩散模型，按路由头切分专家并配合低精度路由专家，可以在几乎不牺牲生成时间的前提下大幅降低显存占用；但量化会改变输出像素，且单次计时、算子级加速与不同 GPU 数量的对比都需要谨慎解读。

**标签**: `#MoE inference`, `#diffusion models`, `#quantization`, `#GPU memory optimization`, `#distributed inference`

---

<a id="item-tech-blog-2"></a>
### [vime v0.4.0：跨硬件平台的高性能可靠 RL 训练](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 7.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** 在异步强化学习训练中，推理集群扩大后，单个 worker 调度请求和处理结果会成为瓶颈；同时，每次策略更新都要同步全部权重，长序列在权重更新时还会因清空 KV cache 而重复计算。vime v0.4.0 针对这些效率与可靠性问题，扩展了分布式异步 rollout、稀疏增量权重同步和在线投机解码，并新增一致性诊断工具与硬件支持。

**「方案」** 分布式完全异步 rollout 把请求调度、打分和样本过滤分散到多个 Ray 节点，由全局调度器从各节点收集的样本组中动态组装训练批次；配合 PipelineRL 在权重同步时暂停解码并保留请求状态与 KV cache，避免恢复生成时重算前缀。作者在 2×16 NPU（16 Actor + 16 Rollout）、全局 batch 256、16K 响应上限下运行 GRPO，Qwen3.5-35B-A3B 的平均响应约 14.6K token，单步 rollout 时间从 451.65 s 降至 383.24 s（−15.15%），端到端吞吐从 5,576 升至 6,648 token/s（+19.22%）。权重更新接入 vLLM 原生 Weight Transfer 框架，将协调与张量传输解耦；稀疏增量同步在首次同步时保存各 Megatron worker 的权重分片快照，之后逐位比较，只发送变化的值和索引并在 rollout 引擎原地应用。在 Qwen3-30B-A3B 上，稀疏 NCCL 将每次更新的平均载荷从 56.87 GiB 降至 0.38 GiB（−99.33%，含索引），在两种方法均关闭打包时，平均同步时间从 31.63 s 降至 12.58 s（−60.2%），测量覆盖首次同步后的三次更新；与同一步的完整 checkpoint 对比，输出 token 序列、逐 token 对数概率和结束原因一致。作者也指出当前稀疏传输未打包，打包多次更新可能进一步降低开销。在线投机解码方面，DSpark 和 EAGLE3 草稿模型复用 Actor 的计算资源，在 Actor 旧对数概率计算阶段收集的中间特征上用自己的优化器训练，并在发布步骤把草稿权重快照直接发送给运行中的 vLLM 引擎。在 8×GPU、Qwen3-30B-A3B、30 轮 GRPO、k=3 的测试中，标准解码的平均 rollout 时间为 93.1 s（总步长 178.3 s），DSpark 降至 46.0 s（2.02×），EAGLE3 降至 51.0 s（1.83×），端到端步长分别降至 147.0 s（1.21×）和 157.8 s（1.13×）；DSpark 的平均接受长度和接受率（3.00、66.6%）高于 EAGLE3（2.59、53.1%）。在 4×NPU、Qwen3-4B 的冻结与在线草稿对比中，在线 EAGLE3 的接受指标随训练改善而冻结模型下降，两者差距从首尾五轮的 0.11 扩大到 0.25 token、从 3.7 扩大到 8.3 个百分点。可靠性方面，Weight Checker 在首次同步前记录引擎侧逐参数校验和并清零目标权重，同步后重新计算比对，测试中识别出错误参数并阻止用错误权重生成样本；Trace Replay 固定记录的输入输出序列，在相同前缀下比较对数概率以定位首次分歧，流式与非流式回放均复现了原始逐 token 对数概率；Score Centering 利用 rollout 记录的候选 token 概率减少策略梯度漂移，并可与截断重要性采样配合。此外，请求级中止与恢复、rollout 引擎隔离重启、训练恢复与 checkpoint 回滚支持长任务中断后的续跑。硬件方面，更新后的 Accelerator 接口让各后端处理设备管理、资源调度和通信，统一覆盖 NVIDIA CUDA、Ascend NPU 和 AMD ROCm；Ascend 支持覆盖 dense、MoE 和多模态模型及共置与分离部署，ROCm 新增专用 CI 和 ROCm 7.15 镜像构建配方，并修复了共置部署中的进程间通信与 NIXL 加载问题。

**「启示」** 作者认为，把异步 rollout 扩展到多节点、利用权重更新的稀疏性只传输增量，并让草稿模型随策略在线更新，可以在保持训练一致性的同时显著缩短 RL 训练步长；配合权重校验、轨迹回放和故障恢复工具，vime 正把同一套 RL 训练流程推广到更多加速器平台。

**标签**: `#reinforcement-learning`, `#vllm`, `#weight-synchronization`, `#speculative-decoding`, `#distributed-training`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [2026 年市场回顾：AI 热潮、油价冲击与美联储转向](https://www.cnbc.com/2026/12/28/2026-markets-in-six-charts-sp-500-nvidia-oil-and-the-fed.html) ⭐️ 8.0/10

CNBC 的六张图表回顾显示，2026 年标普 500 指数从 3 月低点上涨逾 20%，于 10 月 6 日创下 7,818.93 点的收盘纪录，随后在 11 月进入回调；美联储在 9 月和 12 月两次加息，将基准利率区间上调至 4.00%至 4.25%。

rss · CNBC Finance · 12月28日 17:31

**「背景」** 伊朗战争于 2 月底爆发，霍尔木兹海峡航运量到 12 月 20 日较战前下降近 96%，美国汽油价格从 2 月底的每加仑 2.98 美元升至 3 月底的 3.98 美元，圣诞前夜回落至 3.35 美元，仍比一年前高 50 美分。

**「影响」** 据高盛汇总的共识估计，亚马逊、Meta、Alphabet、微软和甲骨文 2026 年合计资本支出预计为 8,000 亿美元，2027 年为 1.2 万亿美元；甲骨文股价截至 12 月 24 日年内下跌逾 38%，英伟达同期下跌 24%。

**标签**: `#Federal Reserve`, `#oil and energy`, `#artificial intelligence`, `#equities`, `#monetary policy`

---
{% endraw %}

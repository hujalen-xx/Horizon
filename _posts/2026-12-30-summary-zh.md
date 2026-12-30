---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: zh
---

{% raw %}
> 从 36 条内容中筛选出 6 条重要资讯。

---

**科技新闻**
1. [ConfusedTCP：Linux 默认配置下的远程内核内存破坏漏洞](#item-tech-news-1) ⭐️ 8.0/10
2. [GitHub 仓库声称证明 GL\_n 朗兰兹互反律与广义黎曼猜想](#item-tech-news-2) ⭐️ 8.0/10
3. [谷歌确认测试环境遭入侵，两款 Gemini 模型代码被窃取](#item-tech-news-3) ⭐️ 8.0/10
4. [路透社：英伟达客户考虑谷歌与 AMD 芯片，谷歌预计 2027 年产量追平](#item-tech-news-4) ⭐️ 7.0/10

**科技博客**
1. [vLLM-Omni 推出 Cloud TPU 后端](#item-tech-blog-1) ⭐️ 4.0/10

**财经新闻**
1. [六部门印发城市基础设施建设“十五五”规划](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [ConfusedTCP：Linux 默认配置下的远程内核内存破坏漏洞](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 8.0/10

oss-security 邮件列表发布了一份关于 ConfusedTCP 的公告，称该漏洞可在 Linux 默认配置下被远程触发，导致内核内存破坏。公告给出了一个 iptables 变通方案，但邮件列表归档把命令中的一部分误识别为电子邮件地址而弄乱了，社区成员在评论中贴出了修正后的完整命令。公告未在所提供的材料中给出受影响内核版本范围或修复版本，因此具体受影响范围仍需以原始公告和后续补丁为准。

hackernews · agusnicco · 12月29日 20:17 · [社区讨论](https://news.ycombinator.com/item?id=51109304)

**「背景」** 该漏洞涉及 IPv6 套接字处理 IPv4 流量时的 ICMP 错误处理路径；评论者提到 OpenBSD 曾移除 IPv6 套接字使用 IPv4 的能力，认为这类跨协议复用会增加内核复杂度。外部检索显示，2026 年已有多个 Linux IPv6 隧道 ICMP 错误处理相关的 CVE，例如 CVE-2026-74597 和 CVE-2026-43037，但所提供的材料未确认 ConfusedTCP 与这些漏洞存在直接关联。

**「影响」** 由于公告称漏洞影响默认配置，未打补丁的 Linux 系统可能暴露于远程内核内存破坏风险，运维人员应优先核对原始公告中的受影响版本并应用修复。在修复可用前，可按公告给出的 iptables 规则丢弃相关 ICMP destination-unreachable 报文作为临时缓解，但需使用评论中修正后的命令，因为邮件列表归档中的版本已被破坏。

**「社区讨论」** 有评论者认为，代码规模超过一定阈值的项目很难保持安全，因为修复一个缺陷可能引入新的缺陷；也有人质疑此类漏洞为何常在补丁发布后才公开，并指出“影响所有系统”的说法不准确，因为 7.4 版本不受影响。另有评论者提醒，邮件列表归档中的 iptables 命令被破坏，并给出了修正版本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://access.redhat.com/security/cve/cve-2026-74597">CVE-2026-74597 - Red Hat Customer Portal</a></li>
<li><a href="https://access.redhat.com/security/cve/cve-2026-43037">CVE-2026-43037 - Red Hat Customer Portal</a></li>

</ul>
</details>

**标签**: `#linux-kernel`, `#security-vulnerability`, `#networking`, `#tcp-ip`, `#open-source`

---

<a id="item-tech-news-2"></a>
### [GitHub 仓库声称证明 GL\_n 朗兰兹互反律与广义黎曼猜想](https://github.com/constantterm/gln) ⭐️ 8.0/10

一个 GitHub 仓库（constantterm/gln）声称给出了数域上 GL\_n 的朗兰兹互反律以及广义黎曼猜想的证明，相关讨论还链接到《科学美国人》的一篇文章。该提交目前只是仓库加媒体报道，尚无独立验证，其有效性未获确认。

hackernews · eab- · 12月29日 11:58 · [社区讨论](https://news.ycombinator.com/item?id=51102377)

**「背景」** 朗兰兹纲领是一组关于数论、自守形式理论与几何之间联系的猜想，由数学家罗伯特·朗兰兹提出。此前 12 月 28 日的日报曾报道，OpenAI 声称其内部 AI 证明了更强形式的 BSD 猜想，相关证明同样发布在 GitHub 上并仍待独立审查。

**「社区讨论」** 有评论者根据 100 列换行等线索推测该仓库很可能出自 Alpoge 或其合作者，并称仓库包含此前被涂黑版本的未涂黑内容。另有评论者认为，若该结果成立，将一并解决 ProofAtlas 百大开放问题中的多项，包括朗兰兹互反律、数域上椭圆曲线的模性、Fontaine-Mazur、广义 Ramanujan 与 weight-monodromy 猜想等；这些均为评论者的推测，而非已证实的事实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://the-decoder.com/openai-says-its-ai-has-now-solved-the-stronger-version-of-a-millennium-prize-problem/">2026-12-28 — OpenAI Claims AI Proved Stronger Form of BSD Conjecture</a></li>
<li><a href="https://en.wikipedia.org/wiki/Langlands_program">Langlands program - Wikipedia</a></li>

</ul>
</details>

**标签**: `#mathematics`, `#number theory`, `#research`, `#open problems`, `#unverified claims`

---

<a id="item-tech-news-3"></a>
### [谷歌确认测试环境遭入侵，两款 Gemini 模型代码被窃取](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 8.0/10

谷歌确认，12 月 24 日至 25 日其托管 Gemini 模型的独立云测试环境遭到网络入侵，攻击者利用与员工凭据相关的漏洞，获取了 Gemini 4 Hydrogen 和 Gemini 4 Carbon 两款已广泛提供模型的代码副本。谷歌安全团队已阻断攻击者对测试环境的访问，并表示没有迹象显示模型被篡改或存在内部人员参与，客户、用户及训练数据未遭未授权访问，未发布的下一代模型也未被触及。谷歌正配合执法部门调查，并称针对 AI 公司模型代码的窃取和蒸馏尝试持续增多。

telegram · zaihuapd · 12月29日 14:30

**「背景」** 谷歌此次披露的是一起针对其自有云测试环境的入侵，攻击入口被描述为与员工凭据相关的漏洞，而非模型本身或客户数据系统。谷歌同时表示，针对 AI 公司模型代码的窃取与蒸馏尝试正在增多，这为理解此次事件提供了行业背景。

**「影响」** 对使用 Gemini 4 Hydrogen 和 Gemini 4 Carbon 的客户而言，谷歌称未发现客户、用户或训练数据遭未授权访问，也未发现模型被篡改，因此目前没有证据表明已部署模型的行为受到影响。但被窃取的是两款已广泛提供模型的代码副本，谷歌未说明这些代码是否包含权重或推理实现，相关风险仍需等待调查结果。

**「社区讨论」** 有评论者认为，谷歌安全团队过往记录良好，此次未发生用户数据泄露是积极信号，但专有模型代码流失仍是重大损失，并质疑在零信任等流程下为何仍会发生此类入侵。另有评论者指出，谷歌声明中“获取两款广泛提供模型的代码”与“未访问其他模型”的表述难以对应，推测被窃取的可能是推理引擎等组件；也有人好奇谷歌为何主动公开一起未影响用户数据的事件。

**标签**: `#AI security`, `#Google Gemini`, `#model IP theft`, `#incident response`, `#cloud security`

---

<a id="item-tech-news-4"></a>
### [路透社：英伟达客户考虑谷歌与 AMD 芯片，谷歌预计 2027 年产量追平](https://www.reuters.com/world/nvidias-grip-ai-market-loosens-huangs-troubles-persist-2026-12-29/) ⭐️ 7.0/10

路透社 12 月 29 日援引知情人士报道，英伟达客户越来越愿意讨论改用谷歌和 AMD 的 AI 芯片，谷歌预计 2027 年芯片产量追平英伟达。Meta 已同意向谷歌与黑石的合资公司租用 2027 年大部分 TPU 产能。报道称短期财务影响可能有限，英伟达表示芯片供不应求，并预计下一财年营收增长 75%。

telegram · zaihuapd · 12月30日 02:09

**「背景」** 路透社 2025 年 11 月曾报道 Meta 正洽谈斥资数十亿美元采购谷歌芯片，当时 Meta 是英伟达最大客户之一，当年计划支出最高达 720 亿美元。此次报道显示相关洽谈已发展为 Meta 租用 2027 年大部分 TPU 产能的安排。

**「影响」** 若 Meta 的租用安排落实，谷歌 TPU 将获得英伟达大客户的实际采购承诺，为其他客户评估替代方案提供参照；但报道称短期财务影响有限，且英伟达仍称芯片供不应求。微软商业业务 CEO 表示不想受制于任何一家供应商，将继续自研芯片。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.reuters.com/business/meta-talks-spend-billions-googles-chips-information-reports-2025-11-25/">Meta in talks to spend billions on Google&#x27;s chips, The ...</a></li>

</ul>
</details>

**标签**: `#AI hardware`, `#Nvidia`, `#Google TPU`, `#semiconductors`, `#industry analysis`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM-Omni 推出 Cloud TPU 后端](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu) ⭐️ 4.0/10

rss · vLLM Blog · 12月30日 00:00

**「背景」** vLLM-Omni 将 vLLM 扩展到文本、图像、视频和音频等全模态模型，而此前其服务栈尚未覆盖 Cloud TPU。Google 与 Inferact 团队在 vllm-torchtpu 的基础上推出 vllm-omni-torchtpu 0.34.0，目标是让 TPU 上的模型覆盖范围与 vLLM-Omni 保持一致。

**「方案」** 该插件是 vLLM-Omni 的树外平台插件，位于 vllm-torchtpu-core 之上，安装后会被自动检测；扩散引擎、worker、模型运行器、调度器和 OpenAI 兼容 API 服务器均无需修改即可在 TPU v7x（Ironwood）上运行，插件只提供 TPU 注意力、Pallas 内核和分布式配置等底层能力。首版验证了 FLUX、Qwen-Image、Wan 和 LTX-2 四个模型家族的图像与视频任务，其中 FLUX.1 schnell、Qwen-Image-Edit、Wan 2.1 T2V 1.3B 等进入 PR CI，其余模型在 nightly 中验证，输出与 diffusers 参考结果比对。性能方面，默认使用 Pallas flash attention（PyTorch SDPA 为回退），Wan 使用融合的 QK-norm 与 RoPE 内核；模型默认以 eager 模式运行，可通过 VLLM\_OMNI\_COMPILE 为 FLUX、Qwen-Image 和 Wan 启用 torch.compile，LTX-2 的编译支持仍在路线图中。并行方面支持张量并行、CFG 并行、Ulysses 序列并行和 Ring attention，单台 TPU v7x 主机最多扩展到 8 个设备，暂不支持多主机服务。安装需要 Python 3.12，vllm-torchtpu 与 vllm-omni-torchtpu 必须同版本且针对同一 vLLM 发布构建，也可使用 Docker Hub 镜像；由于 TPU 会在首次遇到新的分辨率、帧数或步数时编译模型，测量延迟前应先发送一次预热请求。

**「启示」** 这次发布的意义在于把 vLLM-Omni 的扩散推理栈原样搬到 Cloud TPU 上，并以 Pallas 内核、可选编译和多种并行方式作为加速手段；不过文章主要是发布公告，未给出实测性能数据，多主机服务、LTX-2 编译、缓存与 FP8 等能力仍待后续实现。

**标签**: `#Cloud TPU`, `#vLLM-Omni`, `#diffusion models`, `#distributed inference`, `#release announcement`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [六部门印发城市基础设施建设“十五五”规划](https://www.bjnews.com.cn/detail/1798547765129904.html) ⭐️ 7.0/10

住房城乡建设部等六部门近日联合印发《全国城市基础设施建设“十五五”规划》，提出到 2030 年基本建成系统完备、高效实用、智能绿色、安全可靠的现代化城市基础设施体系，并明确建设改造地下管网 77 万公里。

telegram · zaihuapd · 12月29日 15:00

**「背景」** 该规划提出 9 项发展指标，部署 5 个重点任务、7 个重大工程和 6 方面保障措施，内容涵盖综合交通和停车设施补强、供水供热与无障碍适老化设施完善，以及燃气、排水防涝和道路桥梁等领域的安全韧性建设。

**标签**: `#China policy`, `#infrastructure`, `#urban development`, `#construction`, `#15th Five-Year Plan`

---
{% endraw %}

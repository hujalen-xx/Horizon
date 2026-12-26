---
layout: default
title: "Horizon Summary: 2026-12-26 (ZH)"
date: 2026-12-26
lang: zh
---

{% raw %}
> 从 30 条内容中筛选出 3 条重要资讯。

---

**科技新闻**
1. [谷歌发现 Debian anacron 软件包后门，可获 root 权限](#item-tech-news-1) ⭐️ 8.0/10
2. [vLLM v0.36.0 发布：新增多硬件模型支持与 KV 缓存优化](#item-tech-news-2) ⭐️ 7.0/10
3. [Freenet 1.0 发布：Rust 重写的去中心化网络首个稳定版](#item-tech-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [谷歌发现 Debian anacron 软件包后门，可获 root 权限](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

谷歌安全团队称，在审计 Debian 软件包时发现 anacron 被植入后门，影响 2.3-46 至 2.3-53 版本，攻击者可借此以 root 权限运行一个 4 KB 的特定载荷。该后门自 2025 年 12 月起存在，藏在一项错误修复代码中；载荷内容未知，推测用于加载更多代码。团队已在本地验证后门可用，并于 12 月 23 日通报 Debian。以上为谷歌方面的说法，目前尚未独立验证。

telegram · zaihuapd · 12月25日 04:40

**「背景」** 该后门被追踪为 CVE-2026-159651，据 CVE.org 描述，它可由能够创建与特定 SHA-256 哈希匹配的 /tmp 内容的用户触发，属于本地代码执行后门。受影响版本通过 Debian 的 unstable、testing 和 experimental 分支分发，并随 Ubuntu 26.10 Desktop 发布；Debian 当前稳定版 Debian 13（Trixie）搭载的是 2.3-43，不受影响。

**「影响」** 据 Tenable 的说明，受影响版本还进入了 Kali Linux，而 Debian 稳定版和 Ubuntu 长期支持版未受影响；运行这些发行版的用户应检查 anacron 版本是否落在 2.3-46 至 2.3-53 区间，并升级或禁用 anacron。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html">Google Uncovers Linux Backdoor Hidden in Anacron Package...</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/google-finds-year-old-anacron-backdoor-affecting-debian-ubuntu-kali-linux/">Google finds year-old Anacron backdoor affecting Debian , Ubuntu...</a></li>
<li><a href="https://www.tenable.com/blog/cve-2026-159651-frequently-asked-questions-about-the-anacron-supply-chain-backdoor">CVE-2026-159651: anacron backdoor FAQ (Debian, Kali, Ubuntu ...</a></li>
<li><a href="https://computingforgeeks.com/anacron-backdoor-debian-check-fix/">Anacron Backdoor CVE-2026-159651: Check Debian, Ubuntu and ...</a></li>

</ul>
</details>

**标签**: `#security`, `#supply-chain`, `#debian`, `#open-source`, `#linux`

---

<a id="item-tech-news-2"></a>
### [vLLM v0.36.0 发布：新增多硬件模型支持与 KV 缓存优化](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 7.0/10

vLLM 发布 v0.36.0，包含 1,055 个提交和 427 名贡献者（其中 107 名为新贡献者）。该版本新增 Qwen4 MoE 在 NVIDIA、AMD ROCm 和 Intel XPU 上的支持，以及 Amazon-FMR Ergo、Molmo3、Cohere Transcribe 2.0、SigLIP2 NaFlex 等模型与多模态能力。引擎侧加入 Hopper SM90 上基于 FlashAttention 4 的原生 FP8-KV 注意力、全注意力 NVFP4 KV 缓存与滑动窗口层 FP8 的组合、\`--attention-backend CAKE\` 后端，以及 Intel XPU 的 \`XPU\_ATTN\` 后端和可扩展 KV 缓存。发布提供 CUDA 13.2、ROCm 10.1、CPU 和 XPU 的 wheel 与 Docker 镜像，其中 CUDA 13.2 为默认平台。

github · khluu · 12月25日 10:21

**「背景」** vLLM 是开源的大语言模型推理与服务框架，通过 PagedAttention 和 KV 缓存管理支持高吞吐部署。此次发布延续了其按版本迭代模型支持、注意力后端和硬件平台适配的节奏，并首次将 Rust 前端扩展至 Anthropic \`/v1/messages\` 与 \`/v1/responses/render\` 等接口。

**「影响」** 使用 Hopper GPU 的部署方可通过原生 FP8-KV 注意力和 NVFP4 KV 缓存降低显存占用，但需确认所用模型与注意力后端组合受支持；AMD ROCm 10.1 镜像已升级至 PyTorch 2.14 和 AITER v0.1.31.post1，升级前应核对依赖兼容性。Rust 前端新增的 Anthropic 兼容接口和 gRPC KV 缓存事件流为现有 API 客户端与分布式部署提供了新的接入方式。

**标签**: `#vllm`, `#llm-inference`, `#gpu-acceleration`, `#kv-cache`, `#open-source`

---

<a id="item-tech-news-3"></a>
### [Freenet 1.0 发布：Rust 重写的去中心化网络首个稳定版](https://freenet.org/about/news/freenet-1-0/) ⭐️ 7.0/10

Freenet 1.0 是原 Freenet/Hyphanet 项目继任者的首个稳定版本，采用 Rust 重写，定位为去中心化的万维网替代方案，允许开发者在不依赖服务器的情况下构建实时应用，且应用创建者也不对用户拥有固有控制权。该版本基于 WebAssembly，开发者可在其中定义数据更新规则。目前公开信息未披露具体的兼容性、性能数据或可用平台细节。

hackernews · theanonymousone · 12月25日 18:01 · [社区讨论](https://news.ycombinator.com/item?id=51052051)

**「背景」** Freenet 最初于 1999 年作为早期去中心化网络实验出现，其原始架构后来被拆分并更名为 Hyphanet，而新架构项目 Locutus 则改用 Freenet 这一名称。据 Freenet 官方历史页面，这一更名与拆分是在一年多讨论后由创始人 Ian Clarke 决定的，目的是将资源集中到新架构上。

**「影响」** 对开发者而言，Freenet 1.0 提供了一种以 WebAssembly 编写应用规则、无需自建服务器的部署方式；但评论者报告，在 macOS 上执行 \`freenet service uninstall\` 并关闭应用后服务仍在运行，且安装过程留下了 root 所有的符号链接，需要手动清理，因此在当前状态下卸载与清理并不彻底。

**「社区讨论」** 有评论者认为，如果 Freenet 无法提供强匿名性，它相对于其运行所依赖的现有互联网就缺乏独特价值，并指出匿名性同时带来有害内容与真正的言论自由。另有用户对白皮书难以理解表示困惑，也有人指出新 Freenet 与早期同名项目并非同一实现，而是同一作者主导的 Rust 重写版本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://freenet.org/about/history/">Freenet&#x27;s History | Freenet</a></li>
<li><a href="https://daily.steinslab.io/en/events/2026-12-26-freenet-1-0-decentralized-network/">Freenet 1.0 Released: A New Take on Decentralized Networks</a></li>

</ul>
</details>

**标签**: `#decentralized networks`, `#anonymity`, `#privacy`, `#Rust`, `#open source`

---
{% endraw %}

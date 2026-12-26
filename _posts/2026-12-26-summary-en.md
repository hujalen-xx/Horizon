---
layout: default
title: "Horizon Summary: 2026-12-26 (EN)"
date: 2026-12-26
lang: en
---

{% raw %}
> From 30 items, 3 important content pieces were selected

---

**Technology News**
1. [Google Finds Root-Code Backdoor in Debian anacron Package](#item-tech-news-1) ⭐️ 8.0/10
2. [vLLM v0.36.0 adds model, hardware, and KV-cache support](#item-tech-news-2) ⭐️ 7.0/10
3. [Freenet 1.0: Rust Rewrite Reaches Stable Release](#item-tech-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Google Finds Root-Code Backdoor in Debian anacron Package](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

Google&\#x27;s security team says it found a backdoor in Debian&\#x27;s anacron package, affecting versions 2.3-46 through 2.3-53, that lets an attacker run a specific 4 KB payload with root privileges. The team says the backdoor has been present since December 2025, hidden inside an error-fix code change, and that the payload&\#x27;s contents are unknown but likely intended to load further code. Google verified the backdoor locally and notified Debian on December 23; the report comes from a brief Telegram summary and has not been independently verified here.

telegram · zaihuapd · Dec 25, 04:40

**「Context」** The flaw is tracked as CVE-2026-159651 and is described as a local code-execution backdoor exploitable by a user able to create /tmp content matching a specific SHA-256 hash. Affected versions were distributed through Debian&\#x27;s unstable, testing, and experimental branches and reached Kali Linux and Ubuntu 26.10 Desktop, while Debian&\#x27;s stable release \(Trixie, which ships 2.3-43\) and Ubuntu&\#x27;s LTS releases were not affected.

**「Impact」** Administrators of Debian testing or unstable systems, Kali Linux, and Ubuntu 26.10 Desktop should check whether anacron is at version 2.3-46 to 2.3-53 and upgrade or disable it; Debian removed the backdoor on December 24, 2026, and Ubuntu on December 25.

<details><summary>References</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html">Google Uncovers Linux Backdoor Hidden in Anacron Package...</a></li>
<li><a href="https://www.tenable.com/blog/cve-2026-159651-frequently-asked-questions-about-the-anacron-supply-chain-backdoor">CVE- 2026 -159651: anacron backdoor FAQ ( Debian , Kali...) | Tenable</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/google-finds-year-old-anacron-backdoor-affecting-debian-ubuntu-kali-linux/">Google finds year-old Anacron backdoor affecting Debian , Ubuntu...</a></li>
<li><a href="https://www.tenable.com/blog/cve-2026-159651-frequently-asked-questions-about-the-anacron-supply-chain-backdoor">CVE-2026-159651: anacron backdoor FAQ (Debian, Kali, Ubuntu ...</a></li>
<li><a href="https://computingforgeeks.com/anacron-backdoor-debian-check-fix/">Anacron Backdoor CVE-2026-159651: Check Debian, Ubuntu and ...</a></li>
<li><a href="https://ransomnews.com/debian-anacron-backdoor-cve-2026-159651-2026/">Debian anacron backdoor: Ubuntu 26.10 and Kali fixes are out</a></li>

</ul>
</details>

**Tags**: `#security`, `#supply-chain`, `#debian`, `#open-source`, `#linux`

---

<a id="item-tech-news-2"></a>
### [vLLM v0.36.0 adds model, hardware, and KV-cache support](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 7.0/10

vLLM v0.36.0 is a release of 1,055 commits from 427 contributors, including 107 new contributors. It adds model and multimodal support across NVIDIA, AMD ROCm, and Intel XPU, including Qwen4 MoE, Amazon-FMR Ergo, Molmo3, Cohere Transcribe 2.0, and SigLIP2 NaFlex embeddings. The release also adds native FP8-KV attention on Hopper SM90 via FlashAttention 4, an NVFP4 KV cache for full attention paired with FP8 for sliding-window layers, and a \`--attention-backend CAKE\` option. Wheels and Docker images are published for CUDA 13.2, ROCm 10.1, CPU, and XPU.

github · khluu · Dec 25, 10:21

**「Context」** vLLM is an open-source LLM serving engine, and its releases bundle model integrations, attention and KV-cache backends, and platform-specific builds. This release continues that pattern with new hardware-specific kernels and packaging for NVIDIA, AMD, and Intel platforms.

**「Practical impact」** Operators serving on Hopper SM90 can enable native FP8-KV attention through FlashAttention 4, while users of full-attention models with sliding-window layers can pair an NVFP4 KV cache with FP8 for the sliding-window layers. The release also changes packaging: wheels are tagged \`cp311-abi3\`, and the default CUDA image and PyPI wheel target CUDA 13.2 with Python 3.14, so deployments pinned to older CUDA or Python environments should check compatibility before upgrading.

**Tags**: `#vllm`, `#llm-inference`, `#gpu-acceleration`, `#kv-cache`, `#open-source`

---

<a id="item-tech-news-3"></a>
### [Freenet 1.0: Rust Rewrite Reaches Stable Release](https://freenet.org/about/news/freenet-1-0/) ⭐️ 7.0/10

Freenet 1.0 is the first stable release of the Rust-based successor to the original Freenet/Hyphanet project, according to the project&\#x27;s announcement. The release is positioned as a decentralized replacement for the World Wide Web that lets developers build real-time applications without servers and without giving anyone, including the application&\#x27;s creator, inherent control over users. The supplied source material contains no further release details, such as supported platforms, installation requirements, or compatibility notes.

hackernews · theanonymousone · Dec 25, 18:01 · [Discussion](https://news.ycombinator.com/item?id=51052051)

**「Background」** The original Freenet project, founded by Ian Clarke, was renamed Hyphanet after the decision to rebrand the newer Locutus architecture as Freenet, a move made to focus resources on the new design. The 1.0 release is the stable version of that Rust rewrite, which implements the same general goal as the older Java-based system.

**「Impact」** Developers evaluating Freenet 1.0 should note that the project describes its model as a programmable distributed hash table, with application developers specifying in WebAssembly the rules governing how data can be updated. That design choice means application behavior and data rules are defined by the developer&\#x27;s WebAssembly module rather than by a central server.

**「Community Discussion」** Commenters questioned whether Freenet offers strong enough anonymity to justify its existence, with one arguing that without it the project has little advantage over the existing internet. Another reported that uninstalling the service on macOS left it running and required manual removal of root-owned symlinks, calling the installation behavior too intrusive; a separate commenter praised the WebAssembly foundation but noted that host platforms use incompatible ABIs.

<details><summary>References</summary>
<ul>
<li><a href="https://freenet.org/about/history/">Freenet&#x27;s History | Freenet</a></li>
<li><a href="https://news.ycombinator.com/item?id=51052051">Freenet 1 . 0 | Hacker News</a></li>

</ul>
</details>

**Tags**: `#decentralized networks`, `#anonymity`, `#privacy`, `#Rust`, `#open source`

---
{% endraw %}

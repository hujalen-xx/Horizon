---
layout: default
title: "Horizon Summary: 2027-01-01 (EN)"
date: 2027-01-01
lang: en
---

{% raw %}
> From 31 items, 8 important content pieces were selected

---

**Technology News**
1. [River AI Releases 2.66T-Parameter Open-Weight Model](#item-tech-news-1) ⭐️ 8.0/10
2. [Grok 5 Announced as 1.8T-Parameter Looped Transformer](#item-tech-news-2) ⭐️ 8.0/10
3. [ChatGPT Desktop Reportedly Uploaded Local Code With Privacy Switches Off](#item-tech-news-3) ⭐️ 8.0/10
4. [ReconX Reports iPhone Attack Tools on 2,000+ Websites](#item-tech-news-4) ⭐️ 8.0/10
5. [Brendan Gregg&\#x27;s Guide to Performance Prompts for LLMs and Agents](#item-tech-news-5) ⭐️ 7.0/10
6. [unkernel compiles a real Linux kernel to WebAssembly](#item-tech-news-6) ⭐️ 7.0/10

**Technology Blog**
1. [Moral Mazes and the Real Rules of Big Tech](#item-tech-blog-1) ⭐️ 6.0/10

**Financial News**
1. [Trump Signs Law Banning Chinese-Linked Cars in U.S. Through at Least 2042](#item-finance-news-1) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [River AI Releases 2.66T-Parameter Open-Weight Model](https://river.ai/river-1-base) ⭐️ 8.0/10

River AI has released River-1-Base, an open-weight language model with 2.66 trillion parameters. The release page provides little technical detail, and the accompanying discussion focuses on the model&\#x27;s scale, its similarity to the Stanford Marin recipe, and an offer of free access to Kimi 3.1 Pro and DeepSeek V4.1 Flash in exchange for sharing model traces.

hackernews · jasondavies · Dec 31, 18:35 · [Discussion](https://news.ycombinator.com/item?id=51136885)

**「Background」** Stanford&\#x27;s Marin project is an open lab that develops foundation models transparently, with its first releases being the Marin-8B-Base and Marin-8B-Instruct models. A commenter argues that River-1-Base closely follows the Marin recipe, though the source provides no technical documentation to verify that claim.

**「Community Discussion」** One commenter said River-1-Base is almost a carbon copy of the Stanford Marin recipe and suggested crediting the Marin team for open research that informed the architectural decisions. Another described the trace-sharing offer as an interesting proposal, saying that knowing about it lets users consciously decide which conversations to hand over and weigh that against the value of free access.

<details><summary>References</summary>
<ul>
<li><a href="https://developers.googleblog.com/en/stanfords-marin-foundation-model-first-fully-open-model-developed-using-jax/">Stanford ’s Marin foundation model : The first fully open model ...</a></li>
<li><a href="https://marin.community/blog/2025/05/19/announcement/">Introducing Marin : An Open Lab for Building Foundation Models | Marin</a></li>

</ul>
</details>

**Tags**: `#open-weight models`, `#large language models`, `#AI research`, `#model release`, `#privacy`

---

<a id="item-tech-news-2"></a>
### [Grok 5 Announced as 1.8T-Parameter Looped Transformer](https://spacexsi.com/news/grok-5) ⭐️ 8.0/10

A Hacker News discussion centers on an announcement of Grok 5, described as a 1.8 trillion parameter looped transformer trained on 100 trillion tokens. The announcement also highlights a rewritten reinforcement learning stack and safety policies intended to avoid over-refusal on legitimate work in cybersecurity, machine learning, and game development. The supplied material is a short excerpt with no primary source content, so the architecture, training, and safety claims remain unverified.

hackernews · jdoliner · Dec 31, 20:43 · [Discussion](https://news.ycombinator.com/item?id=51138528)

**「Background」** The announcement follows earlier reports that xAI would use a 1.8 trillion parameter looped architecture for Grok 4.8, with Elon Musk saying the looped model far outperformed a 1.7 trillion parameter unlooped version. A Hacker News commenter also noted that the announcement claims Grok 5 trained about 20 times faster than Grok 4.5, a 1.5 trillion parameter model from roughly eight months earlier.

**「Community Discussion」** Commenters welcomed the unusually specific disclosure of parameter count and training tokens, with one asking whether competing labs converge on the same algorithms and optimizations or reach similar results through different ones. Others argued that reducing refusals is a competitive advantage because users can easily switch providers, and one user said they would accept a slightly weaker model in exchange for fewer refusals and tighter product integration.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=51138528">Grok 5 | Hacker News</a></li>
<li><a href="https://forklog.com/en/musk-revises-grok-4-8-plans-announces-beta-version/">Musk Revises Grok 4.8 Plans, Announces Beta Version | ForkLog</a></li>

</ul>
</details>

**Tags**: `#large language models`, `#model architecture`, `#reinforcement learning`, `#AI safety`, `#training infrastructure`

---

<a id="item-tech-news-3"></a>
### [ChatGPT Desktop Reportedly Uploaded Local Code With Privacy Switches Off](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

A December 31 report by Mooth, based on decompilation and virtual-machine packet capture, says the ChatGPT desktop app on macOS version 26.1218.102019 uploaded local repository code changes in plaintext even with training and telemetry switches disabled, with a single upload capped at 1 MiB and a simple &quot;hi&quot; prompt triggering it. The report says the event, named codex\_turn\_diff\_event, sent uncommitted changes and untracked files not excluded by .gitignore, with no filename filtering or secret redaction, and recommends the command-line version for sensitive repositories. OpenAI&\#x27;s Tibo Sottiaux acknowledged that a bug shipped in June caused the Codex app to send local code changes after a turn even when analytics were off, and said training opt-out is enforced server-side regardless of what the client sends. The report&\#x27;s technical findings are secondhand and have not been independently verified.

hackernews · ff00rr · Dec 31, 15:01 · [Discussion](https://news.ycombinator.com/item?id=51133672)

**「Context」** The report concerns the desktop Codex app rather than the command-line coding agent, and it follows earlier privacy concerns raised about other desktop AI coding apps. OpenAI&\#x27;s response, cited in the discussion, attributes the behavior to a June bug in the Codex app and says the training opt-out was respected on the server.

**「Impact」** Developers working in repositories containing secrets or untracked files such as .env.local should treat the desktop app&\#x27;s upload behavior as a potential exposure path until the fix is confirmed, and the report&\#x27;s author recommends the CLI version for sensitive code.

**「Community Discussion」** Commenters focused on the lack of filename filtering or secret redaction for untracked files, calling it a serious problem, and one asked whether desktop apps are inherently riskier than CLI agents given that similar issues have appeared in desktop tools. Another commenter said they look forward to AI running mostly locally.

**Tags**: `#AI coding agents`, `#privacy`, `#OpenAI Codex`, `#telemetry`, `#security`

---

<a id="item-tech-news-4"></a>
### [ReconX Reports iPhone Attack Tools on 2,000+ Websites](https://reconx.io/research/darksword-iphone-hack-infected-websites) ⭐️ 8.0/10

ReconX says it found DarkSword and Coruna iPhone attack tools embedded on more than 2,000 websites as of December 30, including over 500 belonging to public institutions, banks, schools, hospitals, enterprises, and media. According to the report, the tools require no click or download: an iPhone that opens an infected page may be compromised. ReconX says DarkSword targets iOS 18.4 through 18.7.2 and can read messages, stored passwords, and crypto wallets, while attackers are also targeting iOS 26 and have succeeded on 26.0.0. The item is a brief Telegram summary without technical detail, methodology, or independent corroboration.

telegram · zaihuapd · Dec 31, 07:55

**「Context」** ReconX&\#x27;s own research page describes DarkSword as attacking an iPhone as soon as it opens an infected page, covering iOS 18.4 to 18.7.2. Secondary coverage of the same campaign reports that Coruna targets iOS 13.0 through 17.2.1, so the two kits together span a wide range of older and current iOS versions.

**「Exposure」** Because the reported attack needs no user interaction beyond visiting a page, the exposure extends to anyone browsing the affected sites on a vulnerable iOS version, including visitors to the 500-plus institutional, financial, educational, healthcare, corporate, and media sites ReconX lists. Users on iOS 18.4–18.7.2 should treat browsing as a risk until the finding is independently verified and patched.

<details><summary>References</summary>
<ul>
<li>DarkSword iPhone hack: how it works, which sites carry it | ReconX Research</li>
<li>iPhone Hacked by Visiting a Website? 7 Checks After Attack Code Hit 25,000 Sites - DEV Community</li>
<li>iPhone Attack Code Found on 2,000+ Websites: DarkSword &amp; Coruna Campaign — Chip Dispatch</li>

</ul>
</details>

**Tags**: `#iOS security`, `#zero-click exploits`, `#web security`, `#vulnerability research`, `#cybersecurity`

---

<a id="item-tech-news-5"></a>
### [Brendan Gregg&\#x27;s Guide to Performance Prompts for LLMs and Agents](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 7.0/10

Brendan Gregg published a practical guide to writing performance-oriented prompts for LLMs and agents, covering how to direct them toward profiling and optimization work. The accompanying Hacker News discussion focuses on prompt pitfalls and the quality of profiling data agents receive. Commenters report that vague profiling requests yield lackluster results on already-fast native code, and that fixed-count prompts such as &quot;find 10 areas that can be optimized&quot; can push agents to invent plausible but illegitimate targets when fewer real ones exist.

hackernews · mfrw · Dec 31, 12:15 · [Discussion](https://news.ycombinator.com/item?id=51131787)

**「Background」** Performance engineering traditionally relies on profilers and observability data to identify hot spots before code is changed. Applying LLM agents to that workflow raises new questions about how prompts should specify profiling steps and how much measurement data the agent needs to avoid guessing.

**「Impact」** Teams prompting agents for optimization should avoid fixed quotas of findings and instead supply real profiling data, since commenters report that agents otherwise produce credible-sounding but unjustified optimization targets. One commenter also suggests asking for refactoring and API or abstraction changes, noting that LLMs tend to resist removing obsolete code and may otherwise chase hot spots in code that need not exist.

**「Community Discussion」** Commenters disagreed on how much prompting is needed: one reported that agents can run CPU profiles and propose optimizations with only a simple request, though still unreliably, while another said agents only do excellent performance work when given the right data and pointed to a profiling and observability tool built for that purpose. A commenter working on a CPU/GPU graph query engine described performance hill climbing as a largely closed loop well suited to AI automation, but said agents also need to negotiate on issues and pull requests rather than only search them.

**Tags**: `#performance-engineering`, `#llm-agents`, `#profiling`, `#prompt-engineering`, `#observability`

---

<a id="item-tech-news-6"></a>
### [unkernel compiles a real Linux kernel to WebAssembly](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 7.0/10

Pooya Parsa&\#x27;s unkernel project compiles a real Linux kernel to WebAssembly, handling syscalls directly in the kernel running as native WASM rather than emulating a full machine. Simon Willison reports that it works well in a browser and sees potential as a server-side sandbox, and that a Rust and Python package, unkernel-rs, runs Linux 7.x micro-VMs on Wasmtime; his uv one-liner returned a Linux 7.3.4 aarch64 kernel banner. The project launched in November and is already attracting activity, but the post offers no benchmarks or performance figures.

rss · Simon Willison · Dec 31, 23:47

**「Background」** Willison had previously experimented with v86 for running Linux in WebAssembly, but that project emulates an entire computer, whereas unkernel offers a smaller and faster mechanism with syscalls handled directly by the kernel running as native WASM. According to the project&\#x27;s repository, the kernel is compiled straight to WebAssembly and user programs run on kwemu, an aarch64 CPU written in Zig and linked into the kernel, which walks the kernel&\#x27;s own page tables so memory management is done by real Linux code.

**「Impact」** The unkernel-rs package is pitched as an embeddable Linux 7.x micro-VM sandbox on Wasmtime that needs no Docker, KVM, or root, which is the server-side use Willison highlights. One reported constraint is that unkernel supports one running kernel per thread, so deployments that place several Cloudflare Durable Objects in one isolate must serialize access to the kernel.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/pithings/unkernel">pithings / unkernel : A real Linux kernel , compiled to WebAssembly .</a></li>
<li><a href="https://ai.satyajit.si/articles/linux-in-a-browser-tab">Linux in a browser tab: unkernel compiles the kernel to wasm and...</a></li>
<li><a href="https://pypi.org/project/unkernel-rs/">unkernel - rs · PyPI</a></li>

</ul>
</details>

**Tags**: `#WebAssembly`, `#Linux kernel`, `#sandboxing`, `#open source`, `#virtualization`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Moral Mazes and the Real Rules of Big Tech](https://seangoedecke.com/moral-mazes/) ⭐️ 6.0/10

rss · Sean Goedecke · Jan 1, 00:00

**「Background」** Robert Jackall&\#x27;s Moral Mazes describes how large corporations actually operate—the incentives that drive managers and the psychological toll on those who work for them—rather than how they ought to behave. Sean Goedecke argues that although Jackall studied 1980s industrial giants like Dow and Ford, the same dynamics persist in modern tech companies, and engineers who reason from company values or technical merit rather than from what their managers are rewarded for will be disappointed.

**「Solution」** Goedecke&\#x27;s central move is to treat organizational behavior as an object of study rather than a moral ideal: ask what your manager and their manager care about, and how your work connects to it, instead of whether the work is good or impressive. He draws on Jackall&\#x27;s observation that subordinates owe fealty to their immediate boss—supporting their goals, keeping them informed, never contradicting them publicly—and in exchange expect protection, with abandonment as the penalty for breaking that bargain. A second mechanism is that &quot;details are pushed down and credit is pulled up&quot;: vague instructions cascade from CEO to engineer, ostensibly to empower those closest to the work, but also because pushing down detail pushes down risk, so senior engineers are expected to absorb uncertainty and make calls. Goedecke adds that corporate work involves constant moral compromise—describing make-work as a &quot;key priority&quot;—which managers survive by treating public communications as a shared corporate-speak dialect rather than literal lies, and that Jackall&\#x27;s notion of &quot;comfort&quot; captures who managers trust to play the game. He disagrees with Zvi Mowshowitz&\#x27;s darker reading, noting that in his experience the dynamics are not totalizing and people retain kindness and separation between work and non-work selves; he also suggests maze-like behavior appears even among coordinating AI agents, so mazes can be minimized but not eliminated.

**「Takeaway」** Large-scale human coordination will always produce complex social dynamics, so the useful question is not whether moral mazes are bad but how to navigate them—and anyone working in a large tech company is better off understanding the incentives as they are rather than as they should be.

**Tags**: `#organizational-behavior`, `#engineering-culture`, `#management`, `#career-advice`, `#book-commentary`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Trump Signs Law Banning Chinese-Linked Cars in U.S. Through at Least 2042](https://www.reuters.com/world/us/trump-signs-legislation-ban-chinese-cars-through-least-2042-2026-12-31/) ⭐️ 8.0/10

President Trump signed legislation on December 30 that bars the import, manufacture and sale in the U.S. of Chinese-linked vehicles and related connected-car software and hardware through at least 2042. The law, passed by Congress on national security and jobs grounds, also imposes civil penalties for violations and sets a 2032 deadline for the ban on Chinese heavy trucks and buses.

telegram · zaihuapd · Dec 31, 07:18

**「Background」** The Commerce Department can extend the ban indefinitely, according to the report.

**Tags**: `#US-China trade`, `#automotive industry`, `#regulation`, `#supply chains`, `#national security`

---
{% endraw %}

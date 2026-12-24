---
layout: default
title: "Horizon Summary: 2026-12-24 (EN)"
date: 2026-12-24
lang: en
---

{% raw %}
> From 32 items, 6 important content pieces were selected

---

**Technology News**
1. [Paged Out Issue \#10 Collects One-Page Systems Deep Dives](#item-tech-news-1) ⭐️ 7.0/10
2. [Shellvetica: a reactive shell embedded in a font](#item-tech-news-2) ⭐️ 7.0/10
3. [Datasette Edit brings private SQLite editing to the browser](#item-tech-news-3) ⭐️ 7.0/10
4. [Apple fixes certificate-validation flaw in iOS and macOS](#item-tech-news-4) ⭐️ 7.0/10

**Financial News**
1. [China&\#x27;s NDRC Seeks Public Input on Broader Definition of Crypto Mining](#item-finance-news-1) ⭐️ 7.0/10
2. [US Says China Agreed to Extend Trade Truce Six Months to July 10, 2027](#item-finance-news-2) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Paged Out Issue \#10 Collects One-Page Systems Deep Dives](https://pagedout.institute/download/PagedOut_010.pdf) ⭐️ 7.0/10

Paged Out has published issue \#10 as a PDF, collecting short, technically detailed one-page articles on systems and programming topics. The issue includes deep dives on Windows namespace and path quirks, a broken PRNG in a Sega Genesis game, and command-line parsing as a cross-language idiom. The release is a new issue of an existing technical zine rather than a product or platform announcement.

hackernews · todsacerdoti · Dec 23, 20:57 · [Discussion](https://news.ycombinator.com/item?id=51028780)

**「Background」** Paged Out is a technical zine built around compact, one-page articles, and issue \#10 continues that format. A commenter notes having contributed to the zine when it first came out, indicating this is a later issue in an established publication.

**「Community Discussion」** Readers praised the issue&\#x27;s density: one commenter said a few of its one-page articles taught them more about computing than the previous month of Hacker News, and another called the command-line parsing article a gem. A commenter with Windows experience described the namespace article as painful but familiar, noting that the \`\\\\?\\\` extended-length prefix works in most Windows file APIs but not all, so a DLL can be moved with \`MoveFile\` yet fail to load via \`LoadLibrary\`. Another commenter found it amusing that the broken Monopoly PRNG makes rolling \(2, 2\) and \(3, 3\) impossible while leaving the proportion of doubles—and thus jail-related outcomes—unchanged.

**Tags**: `#systems programming`, `#Windows internals`, `#PRNG`, `#command-line parsing`, `#technical zine`

---

<a id="item-tech-news-2"></a>
### [Shellvetica: a reactive shell embedded in a font](https://eieio.games/shellvetica/) ⭐️ 7.0/10

Shellvetica is a font that embeds a reactive, functional shell, so users can type commands into rendered text and watch outputs update live as earlier lines are edited. The project ships a working interactive browser demo and, according to coverage, a downloadable TrueType font that runs in compatible text editors such as Apple Pages, without HarfBuzz or WebAssembly. The shell is a functional data model that imitates a shell rather than a real one: commenters note that editing an earlier command, such as changing a filename in a redirect, immediately updates later output, and that the browser demo requires one-liners rather than normal newlines.

hackernews · samwho · Dec 23, 17:13 · [Discussion](https://news.ycombinator.com/item?id=51025885)

**「Background」** Shellvetica is described as a Unix-like operating system that runs inside a font using TrueType shaping, and its browser demo reportedly uses no JavaScript. It follows earlier font-as-computer experiments such as llama.ttf, which relied on HarfBuzz allowing WebAssembly execution inside a font file; Shellvetica&\#x27;s authors avoided both HarfBuzz and WebAssembly.

**「Practical impact」** Because the shell lives in font shaping rather than a runtime, behavior depends on the host application: the browser demo does not handle normal newlines, so multi-step examples must be written as one-liners such as \`echo hi &gt; art/example.txt; cd art; cat example.txt\`.

**「Community discussion」** Commenters called the project &quot;unhinged&quot; and impressive, with one walking through how editing \`echo foo\` to \`fooooo\` or changing a redirect target immediately updates later output. Another initially reported that \`echo hi &gt; example.txt\` followed by \`cat example.txt\` failed in the browser demo, then found that one-liners work once the newline limitation is accounted for.

<details><summary>References</summary>
<ul>
<li>The Shellvetica Font Operating System</li>
<li>Shellvetica lets you run Unix-style commands inside compatible text editors</li>
<li><a href="https://www.linkedin.com/posts/al-khal_llamattf-activity-7211902450130116608-b2fw">llama . ttf | Alex Khalyavin</a></li>

</ul>
</details>

**Tags**: `#fonts`, `#systems-hacking`, `#reactive-programming`, `#shell`, `#creative-coding`

---

<a id="item-tech-news-3"></a>
### [Datasette Edit brings private SQLite editing to the browser](https://simonwillison.net/2026/Dec/23/datasette-edit/) ⭐️ 7.0/10

Simon Willison has introduced Datasette Edit at edit.datasette.io, a browser-based tool for creating, modifying, and cleaning SQLite database files. It evolved from Datasette Lite&\#x27;s WebAssembly and Pyodide stack, but now focuses on private file manipulation using editing tools that run entirely in the browser. Optional AI-powered exploration and cleaning operations use a Datasette Agent backend connected to an existing OpenRouter account.

rss · Simon Willison · Dec 23, 23:55

**「Background」** Datasette Lite runs Datasette in the browser using WebAssembly and Pyodide. Datasette Edit builds on that approach while shifting its goal toward local SQLite file editing.

**「Impact」** Users can edit SQLite files without sending them to a server, while those who want AI-assisted exploration or cleaning must connect a Datasette Agent backend to their own OpenRouter account.

**Tags**: `#datasette`, `#sqlite`, `#webassembly`, `#pyodide`, `#ai-tools`

---

<a id="item-tech-news-4"></a>
### [Apple fixes certificate-validation flaw in iOS and macOS](https://support.apple.com/en-mide/150287) ⭐️ 7.0/10

Apple released system updates on December 21 that fix certificate-validation vulnerability CVE-2026-114015, which Apple says could let an attacker in a privileged network position intercept network traffic. The fix improves certificate validation and applies to iOS and macOS versions before 27.3.1. The next day, a GitHub user submitted mitmproxy pull request \#8731 proposing support for the flaw, which the submission describes as enabling man-in-the-middle attacks against iOS and macOS before 27.3.1. Affected users should update to the latest security release.

telegram · zaihuapd · Dec 23, 15:58

**「Background」** CVE-2026-114015 is rated high severity \(CVSS 8.1\) and is listed as fixed in macOS 27.3.1, with the CVE record also naming iOS 27.3.1, iPadOS 27.3.1, iOS 18.7.13, iPadOS 18.7.13, iPadOS 17.7.12, iPadOS 26.7.5, Safari 27.3.1, and HomeView Software 27.3.1 among the affected products. The CVE record states the issue is not known to be actively exploited.

**「Impact」** Users on iOS or macOS versions before 27.3.1 remain exposed to traffic interception by a privileged network attacker until they install the update; the mitmproxy pull request indicates that tooling to exercise the flaw is already being proposed.

<details><summary>References</summary>
<ul>
<li>CVE-2026-114015: Apple: A certificate validation issue was addressed with improved certificate validation | Rapid7 Vulnerability Database</li>
<li>CVE Record: CVE-2026-114015</li>
<li>CVE-2026-114015: macOS A certificate validation…, fixed in 27.3.1</li>

</ul>
</details>

**Tags**: `#security`, `#apple`, `#vulnerability`, `#mitmproxy`, `#patching`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China&\#x27;s NDRC Seeks Public Input on Broader Definition of Crypto Mining](https://finance.sina.com.cn/jjxw/2026-12-23/doc-inkfcaxh4239217.shtml) ⭐️ 7.0/10

China&\#x27;s National Development and Reform Commission \(NDRC\), working with other departments, opened a public consultation from December 22, 2026 to January 21, 2027 on a draft definition of virtual-currency &quot;mining&quot; that would cover miner imports, production, sales, use and repair, as well as the building and operation of mining pools.

telegram · zaihuapd · Dec 23, 11:20

**「Background」** The draft definition is tied to relevant clauses in the 2024 edition of the government&\#x27;s Industrial Structure Adjustment Guidance Catalogue, a list that classifies industries for policy treatment, and is intended to help prevent and address virtual-currency risks.

**「Impact」** If finalized, the definition would extend the scope of China&\#x27;s virtual-currency mining restrictions to hardware makers, sellers and repairers and to mining-pool operators, not just to people running mining machines.

**Tags**: `#cryptocurrency`, `#regulation`, `#China policy`, `#mining`, `#NDRC consultation`

---

<a id="item-finance-news-2"></a>
### [US Says China Agreed to Extend Trade Truce Six Months to July 10, 2027](https://www.zaobao.com.sg/news/world/story20261224-10199781) ⭐️ 7.0/10

US Treasury Secretary Bessent said on December 23 that the US and China agreed to extend the Busan trade agreement by six months, to July 10, 2027, keeping lower tariffs and relaxed rare-earth export limits in place; Beijing has not confirmed the extension.

telegram · zaihuapd · Dec 24, 01:32

**「Background」** The agreement was reached in October 2025 and was previously extended in September to January 2027. The US says the extension avoids unnecessary disruption to the economy, while Trump is weighing whether to sign a China chip export restriction bill passed by Congress, which China says would draw firm countermeasures.

**Tags**: `#US-China trade`, `#tariffs`, `#rare earths`, `#trade policy`, `#export controls`

---
{% endraw %}

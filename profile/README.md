<div align="center">

![header](https://capsule-render.vercel.app/api?type=waving&color=0:6366F1,100:22D3EE&height=220&section=header&text=ArcVault%20AI&fontSize=58&fontColor=ffffff&animation=fadeIn&desc=Intelligent%20Knowledge%20Infrastructure&descSize=20&descAlignY=67&fontAlignY=42)

<img src="./logo.svg" width="90" height="90" alt="ArcVault AI Logo"/>

<br/>

### Turn your organization's documents into a live, conversational knowledge layer.
#### Powered by RAG. Built for teams that move fast.

<br/>

[![Python](https://img.shields.io/badge/Python_3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![OpenAI](https://img.shields.io/badge/GPT--4o--mini-412991?style=for-the-badge&logo=openai&logoColor=white)](https://openai.com)
[![Slack](https://img.shields.io/badge/Slack_Socket_Mode-4A154B?style=for-the-badge&logo=slack&logoColor=white)](https://slack.com)
[![ChromaDB](https://img.shields.io/badge/ChromaDB-Vector_Store-FF6B6B?style=for-the-badge&logoColor=white)](https://trychroma.com)
[![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)](https://sqlite.org)

</div>

---

## What We Build

ArcVault is an enterprise knowledge infrastructure platform that transforms static document libraries — PDFs, decks, spreadsheets, wikis, images — into a live intelligence layer your team can query in plain English, right inside Slack.

No more digging through shared drives. No more pinging the one person who knows. ArcVault finds the answer, cites the source, and remembers the conversation.

---

## ⚡ ArcVault KB — Flagship Product

<table>
<tr>
<td valign="top" width="50%">

**Retrieval Pipeline**
- 🔍 Hybrid BM25 + vector similarity search
- 🎯 Cross-encoder reranking via FlashRank
- 🔄 Multi-query expansion for broader coverage
- 🔗 Adjacency stitching for richer context windows
- 📊 Confidence threshold filtering

</td>
<td valign="top" width="50%">

**Intelligence & Safety**
- 🤖 GPT-4o-mini with grounded, cited responses
- 🧠 Per-thread conversation memory (SQLite / Redis)
- 📸 Vision support — images and diagrams indexed at ingest
- 🛡️ Indirect injection filtering & rate limiting
- 🔒 Path traversal protection on all file operations

</td>
</tr>
<tr>
<td valign="top" width="50%">

**Operations**
- 🩺 HTTP health check endpoints (`/health`, `/ready`)
- 📈 Error rate alerting with rolling window
- 📋 Append-only audit log with structured events
- 🔥 Reranker warmup at startup (zero cold-start)

</td>
<td valign="top" width="50%">

**Integrations**
- 💬 Slack — threads, DMs, channels
- 🔄 `@ArcVault refresh` for on-demand re-ingest
- 🌊 Streaming responses with live thinking indicator
- 📦 14 file formats supported out of the box

</td>
</tr>
</table>

---

## 📄 Supported Formats

<div align="center">

`PDF` &nbsp;`DOCX` &nbsp;`XLSX` &nbsp;`PPTX` &nbsp;`CSV` &nbsp;`TXT` &nbsp;`HTML` &nbsp;`PNG` &nbsp;`JPG` &nbsp;`JSON` &nbsp;`YAML` &nbsp;`XML` &nbsp;`SRT` &nbsp;`VTT`

</div>

---

## 🛠 Stack

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6B6B?style=flat-square&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Slack](https://img.shields.io/badge/Slack-4A154B?style=flat-square&logo=slack&logoColor=white)
![FlashRank](https://img.shields.io/badge/FlashRank-Reranker-7C3AED?style=flat-square)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white)

</div>

---

## 📦 Repositories

| Repository | Description |
|---|---|
| [**arcvault-kb**](https://github.com/arcvault-ai/arcvault-kb) | Core knowledge base system — ingest pipeline, hybrid retrieval, Slack bot, health & observability |

---

<div align="center">

**Built for teams who want answers, not search results.**

<br/>

[![Email](https://img.shields.io/badge/Contact-sean@techpatton.com-6366F1?style=flat-square&logo=gmail&logoColor=white)](mailto:sean@techpatton.com)

<br/>

![footer](https://capsule-render.vercel.app/api?type=waving&color=0:6366F1,100:22D3EE&height=100&section=footer)

</div>

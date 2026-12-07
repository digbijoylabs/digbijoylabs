# Digbijoy Labs — Open Engineering Tools, Benchmarks & Technical Monographs

**Digbijoy Labs** (*Digbijoy Labs Publications*) publishes deterministic open-source engineering tools, reproducible empirical benchmarks, open industrial datasets, and technical monographs by **Jay Thorne** and **Victor Brooks**.

- **Canonical Home:** [https://digbijoylabs.com/](https://digbijoylabs.com/)
- **Authors:** [Jay Thorne (Systems, AI & Payments)](https://digbijoylabs.com/authors/jay-thorne/) · [Victor Brooks (AI Supply-Chain Economics)](https://digbijoylabs.com/authors/victor-brooks/)
- **Global 11-Language Hubs:** [Global Index](https://digbijoylabs.com/global/) · [Asia (JA / KO / HI / ZH)](https://digbijoylabs.com/global/asia/) · [Europe (DE / FR / ES / RU)](https://digbijoylabs.com/global/europe/) · [LATAM & MEA (PT / ES / AR / SW)](https://digbijoylabs.com/global/latam-mea/)
- **Contact & Errata:** `contact@digbijoylabs.com`

---

## Open-Source Benchmarks, Tools & Datasets (MIT License)

| Project | Author | What It Does | Free Field Manual / Release |
| :--- | :--- | :--- | :--- |
| **[double-charge-bench](https://github.com/digbijoylabs/double-charge-bench)** | Jay Thorne | 23-scenario AI agent payment idempotency benchmark across 6 complete LLMs (showing bare HTTP 500/502 retries drop from `12/12` unsafe to `0/12` with structured `OUTCOME UNKNOWN` contracts) | [v1.1.0 + AI Agent Idempotency Field Manual](https://github.com/digbijoylabs/double-charge-bench/releases/tag/v1.1.0) |
| **[iso8583-comp3-inspector](https://github.com/digbijoylabs/iso8583-comp3-inspector)** | Jay Thorne | Zero-dependency ISO 8583 bitmap/DE39 retry classifier, COBOL `COMP-3` packed-decimal codec, and IBM Z 4HRA MSU estimator (Node CLI, Python package, and VS Code extension) | [v1.0.0 + Payments & Mainframe Debug Manual](https://github.com/digbijoylabs/iso8583-comp3-inspector/releases/tag/v1.0.0) |
| **[ai-chokepoints-dataset](https://github.com/digbijoylabs/ai-chokepoints-dataset)** | Victor Brooks | 16-layer physical AI & semiconductor supply-chain dataset (indicative 2025–2026 public-source shares, `$452.5B` indicative capex, HHI & country-disruption CLI) | [v1.0.0 + Global AI Chokepoints 2026 Briefing](https://github.com/digbijoylabs/ai-chokepoints-dataset/releases/tag/v1.0.0) |
| **[systems-mcp](https://github.com/digbijoylabs/systems-mcp)** | Jay Thorne | Zero-dependency Model Context Protocol (MCP) stdio server exposing 6 deterministic tools for ISO 8583, COBOL `COMP-3`, instant payment rails, agent budgets, and AI BOM inspection | [v1.0.0 Release](https://github.com/digbijoylabs/systems-mcp/releases/tag/v1.0.0) |
| **[anatomy-of-a-payment](https://github.com/digbijoylabs/anatomy-of-a-payment)** | Jay Thorne | Interactive browser simulator for card acquiring, ISO 8583, instant payment rails (UPI, Pix, SEPA Instant, FedNow), and 5-scenario Payment Outage Debug Challenge | [Live Workbench](https://digbijoylabs.github.io/anatomy-of-a-payment/) |
| **[iron-silicon-bridge](https://github.com/digbijoylabs/iron-silicon-bridge)** | Jay Thorne | COBOL `COMP-3`, EBCDIC CP037 collation, CICS/Db2 equivalence blueprints, and IBM Z 4HRA MSU simulator | [Live Workbench](https://digbijoylabs.github.io/iron-silicon-bridge/) |
| **[zenn-books-ja](https://github.com/digbijoylabs/zenn-books-ja)** | Jay Thorne | Free Japanese companion engineering book (Zenn Books format) covering AI agent idempotency, ISO 8583, and COBOL `COMP-3` | [Japanese Chapters](https://github.com/digbijoylabs/zenn-books-ja) |

---

## Published Technical Monographs

| # | Title & Author | Primary Focus | Reference Hub & Global Editions |
| :--- | :--- | :--- | :--- |
| **#001** | **Beyond the Prompt** (*Jay Thorne* · 432p) | Bounded AI statecharts, context budgets, idempotent tool execution & formal guardrails | [Overview](https://digbijoylabs.com/books/beyond-the-prompt/) · [Attention Lab](https://digbijoylabs.com/interactive/attention-sandbox/) · [Zenodo DOI](https://doi.org/10.5281/zenodo.24100423) · [Wikidata Q142203106](https://www.wikidata.org/wiki/Q142203106) · [Amazon US](https://www.amazon.com/dp/B0HJZ1BY9P) · [IN](https://www.amazon.in/dp/B0HJZ1BY9P) · [JP](https://www.amazon.co.jp/dp/B0HJZ1BY9P) |
| **#002** | **The Sovereign Illusion** (*Victor Brooks* · 276p) | Multipolar AI stacks, EUV/CoWoS/HBM3E chokepoints & the Four Sovereignty Invariants | [Overview](https://digbijoylabs.com/books/the-sovereign-illusion/) · [Google Play Books (75+ Countries)](https://play.google.com/store/books/details?id=H6AGY99ZKQF) · [Zenodo DOI](https://doi.org/10.5281/zenodo.24100427) · [Wikidata Q142203213](https://www.wikidata.org/wiki/Q142203213) · [Amazon US](https://www.amazon.com/dp/B0HMS4JJ1R) · [IN](https://www.amazon.in/dp/B0HMS4JJ1R) |
| **#003** | **The Physics of Payments** (*Jay Thorne* · 242p) | Card rails, ISO 8583/20022, UPI/Pix/SEPA Instant/FedNow, settlement & double-entry ledgers | [Overview](https://digbijoylabs.com/books/the-physics-of-payments/) · [ISO 8583 Reference](https://digbijoylabs.com/reference/iso-8583-response-codes/) · [Zenodo DOI](https://doi.org/10.5281/zenodo.24444210) · [Wikidata Q142246444](https://www.wikidata.org/wiki/Q142246444) · [Amazon US](https://www.amazon.com/dp/B0HSFWVZ99) · [IN](https://www.amazon.in/dp/B0HSFWVZ99) |
| **#004** | **The Iron–Silicon Bridge** (*Jay Thorne* · 259p) | Mainframe modernization, COBOL `COMP-3`, EBCDIC parity, OIDC-to-RACF airlocks & 4HRA MSU | [Overview](https://digbijoylabs.com/books/the-iron-silicon-bridge/) · [COMP-3 Reference](https://digbijoylabs.com/reference/cobol-comp3-packed-decimal/) · [Zenodo DOI](https://doi.org/10.5281/zenodo.24243905) · [Wikidata Q142203096](https://www.wikidata.org/wiki/Q142203096) · [Amazon US](https://www.amazon.com/dp/B0HRP64YPB) · [JP](https://www.amazon.co.jp/dp/B0HRP64YPB) |

---

## Channels & Open Curriculum

- **YouTube:** [The Neural Blueprint](https://www.youtube.com/@TheNeuralBlueprintLab) · [The Mind Blueprint](https://www.youtube.com/@TheMindBlueprintLab)
- **Open Curriculum (CC BY 4.0):** [https://digbijoylabs.com/curriculum/](https://digbijoylabs.com/curriculum/)
- **RSS / OPDS Feeds:** [RSS Feed](https://digbijoylabs.com/feed.xml) · [OPDS 1.2 Catalog](https://digbijoylabs.com/opds.xml) · [llms.txt](https://digbijoylabs.com/llms.txt)
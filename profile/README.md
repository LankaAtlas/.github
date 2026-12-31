# LankaAtlas · ලංකා ඇට්ලස්

[![License: MIT](https://img.shields.io/badge/License-MIT-0f766e.svg)](https://github.com/LankaAtlas/lankaatlas-portal/blob/main/LICENSE)
[![Portal: Live](https://img.shields.io/badge/lankaatlas.org-Live-16a34a.svg)](https://lankaatlas.org/)
[![MCP: Public Read-Only](https://img.shields.io/badge/MCP-mcp.lankaatlas.org-2563eb.svg)](https://mcp.lankaatlas.org/api/mcp)
[![AI Discovery: llms.txt](https://img.shields.io/badge/AI%20Discovery-llms.txt-7c3aed.svg)](https://lankaatlas.org/llms.txt)

**Open-source, MIT-licensed, citation-first digital humanities, historical geography, Buddhist textual research, and AI infrastructure for Sri Lanka.**

**ශ්‍රී ලංකාවේ ඓතිහාසික භූගෝල විද්‍යාව, පාලි හා සිංහල ත්‍රිපිටක සහ ජාතක ග්‍රන්ථාවලිය, ශිලාලේඛන සහ මූලාශ්‍ර-පාදක පර්යේෂණ සඳහා වූ විවෘත (MIT) ඩිජිටල් මානවශාස්ත්‍ර සහ AI යටිතල පහසුකම් පද්ධතිය.**

LankaAtlas unites primary Buddha Jayanthi Tipiṭaka (Pāli & Sinhala) editions, the 550-title Sinhala Jātaka catalogue, classical South & Southeast Asian Buddhist historical geography, Sri Lankan epigraphy, and anti-hallucination AI research tools under one unified, evidence-tiered ecosystem — keeping early canonical text, commentarial/chronicle tradition, archaeological evidence, and editorial notes strictly separated.

**[Open LankaAtlas Portal →](https://lankaatlas.org/)** · [DhammaAtlas](https://dhamma.lankaatlas.org/) · [Quote Verifier](https://dhamma.lankaatlas.org/verify/) · [Tipiṭaka Cosmos](https://tipitaka.lankaatlas.org/) · [Jātaka Cosmos](https://jataka.lankaatlas.org/) · [Historical Atlas](https://history.lankaatlas.org/)

---

## Live Platforms & Ecosystem Repositories (`*.lankaatlas.org`)

| Platform / Subdomain | Status | Pillar | Description | Repository |
| --- | --- | --- | --- | --- |
| [**lankaatlas.org**](https://lankaatlas.org/) | ![Live](https://img.shields.io/badge/Live-16a34a) | Core Portal | Bilingual (English / සිංහල) ecosystem gateway, subdomain constellation, and AI discovery hub (`llms.txt`, `llms-full.txt`, `ecosystem.json`). | [LankaAtlas/lankaatlas-portal](https://github.com/LankaAtlas/lankaatlas-portal) |
| [**dhamma.lankaatlas.org**](https://dhamma.lankaatlas.org/) | ![Live](https://img.shields.io/badge/Live-16a34a) | Canon & Dhamma | Unified DhammaAtlas portal with universal search, [Quote & Passage Verifier](https://dhamma.lankaatlas.org/verify/), Study Pathways, Daily Folio, and citation generator. | [DhammaAtlas/dhamma-atlas](https://github.com/DhammaAtlas/dhamma-atlas) |
| [**tipitaka.lankaatlas.org**](https://tipitaka.lankaatlas.org/) | ![Live](https://img.shields.io/badge/Live-16a34a) | Canon & Dhamma | Interactive 3D/2D Buddha Jayanthi Tipiṭaka (Pāli & Sinhala) knowledge graph with SHA-256-verified bilingual receipts. | [DhammaAtlas/tipitaka-knowledge-graph](https://github.com/DhammaAtlas/tipitaka-knowledge-graph) |
| [**jataka.lankaatlas.org**](https://jataka.lankaatlas.org/) | ![Live](https://img.shields.io/badge/Live-16a34a) | Canon & Dhamma | Sinhala-first Puskola Jātaka library uniting the 550-title catalogue, illustrated readers, and commentary-scoped Saṃsāra Thread. | [DhammaAtlas/jataka-knowledge-graph](https://github.com/DhammaAtlas/jataka-knowledge-graph) |
| [**history.lankaatlas.org**](https://history.lankaatlas.org/) | ![Live](https://img.shields.io/badge/Live-16a34a) | History & Geography | Evidence-tiered Buddhist Historical Atlas mapping 30 South & Southeast Asian sites and a 9-stop Councils & Tipiṭaka transmission overlay. | [DhammaAtlas/buddhist-historical-atlas](https://github.com/DhammaAtlas/buddhist-historical-atlas) |
| [**mcp.lankaatlas.org/api/mcp**](https://mcp.lankaatlas.org/api/mcp) | ![Live](https://img.shields.io/badge/Live-16a34a) | Core, API & MCP | Public, stateless, read-only Streamable HTTP & stdio MCP gateway (no API key required) spanning ontology, Tipiṭaka, Jātaka, history, and quote verification. | [DhammaAtlas/dhamma-research-mcp](https://github.com/DhammaAtlas/dhamma-research-mcp) |
| [`puredhamma.lankaatlas.org`](https://github.com/DhammaAtlas/puredhamma-cosmos) | ![In Development](https://img.shields.io/badge/In%20Development-d97706) | Canon & Dhamma | Interactive 3D/2D knowledge cosmos and scholarly reader for PureDhamma.net English essays aligned with `dhamma-ontology`. | [DhammaAtlas/puredhamma-cosmos](https://github.com/DhammaAtlas/puredhamma-cosmos) |
| [`maps.lankaatlas.org`](https://github.com/LankaAtlas/lankaatlas-core) | ![In Development](https://img.shields.io/badge/In%20Development-d97706) | History & Geography | Core Sri Lankan ancient geography, historical maps, and shared spatial open-data primitives. | [LankaAtlas/lankaatlas-core](https://github.com/LankaAtlas/lankaatlas-core) |
| [`manuscripts.lankaatlas.org`](https://github.com/DhammaAtlas/manuscript-intelligence-platform) | ![In Development](https://img.shields.io/badge/In%20Development-d97706) | Manuscripts & AI | Evidence-first multilingual Buddhist manuscript research: image provenance, OCR/HTR benchmarks, witness alignment, and scholarly review. | [DhammaAtlas/manuscript-intelligence-platform](https://github.com/DhammaAtlas/manuscript-intelligence-platform) |
| [`research.lankaatlas.org`](https://github.com/DhammaAtlas/dhamma-research-agents) | ![In Development](https://img.shields.io/badge/In%20Development-d97706) | Manuscripts & AI | Local-first Dhamma research evidence harness with read-only MCP adapters, provenance verification, and human review gates. | [DhammaAtlas/dhamma-research-agents](https://github.com/DhammaAtlas/dhamma-research-agents) |
| [`api.lankaatlas.org`](https://github.com/DhammaAtlas/dhamma-ontology) | ![In Development](https://img.shields.io/badge/In%20Development-d97706) | Core, API & MCP | SHA-256-pinned canonical Buddhist concept ontology and multilingual headword lookup package (`@dhamma-atlas/ontology`). | [DhammaAtlas/dhamma-ontology](https://github.com/DhammaAtlas/dhamma-ontology) |
| **Inscription Knowledge Graph** | ![In Development](https://img.shields.io/badge/In%20Development-d97706) | History & Epigraphy | Citation-first Sri Lankan epigraphic and historical inscription knowledge graph (`lanka:inscription/<id>`). | [LankaAtlas/inscription-knowledge-graph](https://github.com/LankaAtlas/inscription-knowledge-graph) |
| **Tipiṭaka Release Assets** | ![Live Data](https://img.shields.io/badge/Open%20Data-0284c7) | Core, API & MCP | Immutable, quote-free, SHA-256-verified public graph datasets powering Tipiṭaka Cosmos and downstream tools. | [DhammaAtlas/tipitaka-release-assets](https://github.com/DhammaAtlas/tipitaka-release-assets) |

---

## AI Agents & MCP Quickstart

Connect any Model Context Protocol (MCP) client directly to our public, read-only Streamable HTTP endpoint — **no API key or account required**:

- **MCP Endpoint:** `https://mcp.lankaatlas.org/api/mcp`
- **Health Check:** `https://mcp.lankaatlas.org/healthz`
- **AI Discovery Files:** [`llms.txt`](https://lankaatlas.org/llms.txt) · [`llms-full.txt`](https://lankaatlas.org/llms-full.txt) · [`ecosystem.json`](https://lankaatlas.org/ecosystem.json) · [`sitemap.xml`](https://lankaatlas.org/sitemap.xml)

### Copy-Paste MCP Client Config (Claude Desktop / Cursor / Windsurf / MCP Clients)

```json
{
  "mcpServers": {
    "lankaatlas": {
      "url": "https://mcp.lankaatlas.org/api/mcp"
    }
  }
}
```

### CLI One-Liners

```sh
# Claude Code
claude mcp add --transport http --scope user lankaatlas https://mcp.lankaatlas.org/api/mcp

# Codex CLI
codex mcp add lankaatlas --url https://mcp.lankaatlas.org/api/mcp
```

### Stable URN Grammar

Every indexed entity across the LankaAtlas and DhammaAtlas ecosystem resolves deterministically via stable URNs:

- `dhamma:concept/<id>` — Canonical Pāli/Sinhala doctrinal concept (e.g. `dhamma:concept/nibbana`)
- `dhamma:tipitaka/<sutta_uid>` — Buddha Jayanthi Tipiṭaka passage or segment receipt (e.g. `dhamma:tipitaka/ud1.1#s02`)
- `dhamma:jataka/<id>` — Jātaka catalogue slot or verified story (e.g. `dhamma:jataka/ja28`)
- `dhamma:place/<id>` — Evidence-tiered historical site in the gazetteer (e.g. `dhamma:place/anuradhapura`)
- `lanka:inscription/<id>` — Sri Lankan epigraphic / inscription record

---

## Editorial & Scholarly Principles

- **Evidence first:** Every link, receipt, and historical site carries cryptographic provenance (`SHA-256`) and explicit evidence tiers (`attested_in_canon`, chronicle/commentary, archaeological status).
- **Quote-free public snapshots:** Public graph assets never republish copyrighted verse text; they cite pinned primary editions (Tipitaka.lk / Buddha Jayanthi Tipiṭaka, SuttaCentral Bilara CC0, 1895 public-domain Chalmers/Cowell Jātaka).
- **Honest scope disclosure:** Absence from an indexed snapshot reflects current coverage only and never proves absence from historical or Buddhist literature.
- **Sister Organization:** Explore our dedicated Buddhist textual research repositories at [**github.com/DhammaAtlas**](https://github.com/DhammaAtlas).

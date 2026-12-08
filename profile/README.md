<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/naturalstateintel/.github/main/profile/assets/org-banner-dark.webp">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/naturalstateintel/.github/main/profile/assets/org-banner-light.webp">
    <img alt="Natural State Intelligence: Open-source legislative intelligence for state capitols" src="https://raw.githubusercontent.com/naturalstateintel/.github/main/profile/assets/org-banner-light.webp" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://stategov.io"><img alt="StateGov" src="https://img.shields.io/badge/StateGov-stategov.io-D9A23C?style=flat-square"></a>
  <a href="https://github.com/naturalstateintel/stategov/blob/main/LICENSE"><img alt="License: AGPL-3.0" src="https://img.shields.io/badge/license-AGPL--3.0-18181B?style=flat-square"></a>
  <a href="https://x.com/StateGovHQ"><img alt="X @StateGovHQ" src="https://img.shields.io/badge/X-@StateGovHQ-18181B?style=flat-square&logo=x&logoColor=white"></a>
  <a href="https://www.linkedin.com/company/natural-state-intelligence/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Natural%20State%20Intelligence-18181B?style=flat-square"></a>
  <a href="https://www.facebook.com/profile.php?id=61596198451616"><img alt="Facebook" src="https://img.shields.io/badge/Facebook-StateGov-18181B?style=flat-square&logo=facebook&logoColor=white"></a>
</p>

<p align="center">
  <a href="#the-stategov-stack"><b>Repositories</b></a> ·
  <a href="#architecture"><b>Architecture</b></a> ·
  <a href="#self-host-quickstart"><b>Quickstart</b></a> ·
  <a href="https://github.com/naturalstateintel/stategov/blob/main/docs/state-adapters.md"><b>Bring Your State</b></a> ·
  <a href="https://stategov.io"><b>StateGov Cloud</b></a>
</p>

---

**Natural State Intelligence** builds open-source legislative intelligence software from Russellville, Arkansas. Every bill, amendment, roll-call vote, and committee hearing transcript in **StateGov** links directly back to its primary public record, with zero narrative and zero bias.

Everything below is licensed under **GNU AGPLv3** so civic technologists, journalists, universities, associations, and statehouse teams can inspect the code, self-host the entire stack, and adapt it to any of the 50 states.

---

## The StateGov Stack

| Repository | What it does | Stack | Release |
|---|---|---|---|
| [**`stategov`**](https://github.com/naturalstateintel/stategov) | Core legislative workspace web app: bills, roll-call votes, calendars, searchable hearings, watch lists, reports, and the **Bring Your State** adapter kit. Zero build step, offline-ready. | Vanilla HTML / CSS / JS · Docker | [![CI](https://github.com/naturalstateintel/stategov/actions/workflows/oss-ci.yml/badge.svg)](https://github.com/naturalstateintel/stategov/actions/workflows/oss-ci.yml) |
| [**`stategov-mcp`**](https://github.com/naturalstateintel/stategov-mcp) | 52-tool Model Context Protocol (MCP) server over Streamable HTTP for Claude, ChatGPT, Grok, Cursor, and custom agents. Self-hosted Postgres mode included. | TypeScript · Drizzle · PostgreSQL | [![CI](https://github.com/naturalstateintel/stategov-mcp/actions/workflows/oss-ci.yml/badge.svg)](https://github.com/naturalstateintel/stategov-mcp/actions/workflows/oss-ci.yml) |
| [**`stategov-asr`**](https://github.com/naturalstateintel/stategov-asr) | Local legislative hearing transcription, word-level timestamp alignment, speaker diarization (`faster-whisper large-v3`, `wav2vec2`, `pyannote` ONNX, SpeechBrain ECAPA), and FastAPI media API. | Python · FastAPI · pgvector | [![CI](https://github.com/naturalstateintel/stategov-asr/actions/workflows/oss-ci.yml/badge.svg)](https://github.com/naturalstateintel/stategov-asr/actions/workflows/oss-ci.yml) |
| [**`stategov-platform`**](https://github.com/naturalstateintel/stategov-platform) | Self-hosted workspace backend, Arkansas & Mississippi legislative scrapers, line-level bill version diffing, global semantic search, and polite local-government Docket collectors. | Python · FastAPI · pgvector | [![CI](https://github.com/naturalstateintel/stategov-platform/actions/workflows/oss-ci.yml/badge.svg)](https://github.com/naturalstateintel/stategov-platform/actions/workflows/oss-ci.yml) |

---

## Architecture

```mermaid
flowchart LR
  subgraph ingest["Public Record Ingestion"]
    SCR["State Scrapers<br/>&amp; Local Dockets"]
    ASR["stategov-asr<br/>Whisper · wav2vec2 · pyannote"]
  end

  subgraph data["Self-Hosted APIs (PostgreSQL + pgvector)"]
    PLAT["stategov-platform<br/>Workspace, Search &amp; Diffs"]
    MEDIA["stategov-asr API<br/>Transcripts &amp; Speakers"]
  end

  subgraph clients["Interfaces"]
    WEB["stategov<br/>Zero-Build Web App"]
    MCP["stategov-mcp<br/>52-Tool MCP Server"]
  end

  SCR --> PLAT
  ASR --> MEDIA
  PLAT --> WEB
  MEDIA --> WEB
  PLAT --> MCP
  MEDIA --> MCP
```

---

## Self-Host Quickstart

Run the standalone web app in 30 seconds on the bundled Arkansas legislative session (zero sign-in, zero outbound network calls):

```bash
git clone https://github.com/naturalstateintel/stategov.git
cd stategov
docker compose up --build
```

Open **http://localhost:8080**. To spin up the full 4-service stack (`stategov` + `stategov-platform` + `stategov-asr` + `stategov-mcp` + PostgreSQL/pgvector), see [`stategov/deploy/self-host-stack/`](https://github.com/naturalstateintel/stategov/tree/main/deploy/self-host-stack).

---

## Bring Your State

StateGov separates the UI from state-specific ingestion. To bring Texas, Missouri, Oklahoma, or any other state online:

1. Read the [State Adapter Spec](https://github.com/naturalstateintel/stategov/blob/main/docs/state-adapters.md) and JSON Schemas in `stategov/adapters/schema/`.
2. Start from [`adapters/starter-template/build-state.mjs`](https://github.com/naturalstateintel/stategov/blob/main/adapters/starter-template/build-state.mjs).
3. Validate with `node adapters/validate.mjs /path/to/your-state-data` and open a pull request.

---

## Open Source & StateGov Cloud

Prefer zero infrastructure and around-the-clock live Arkansas coverage? **[StateGov Cloud](https://stategov.io)** is free for one person, with managed Pro and Enterprise workspaces, hosted MCP (`mcp.stategov.io`), live hearing video processing, and procurement-ready documentation.

---

## Contributing, Security & License

- **License:** All four repositories are licensed under **GNU AGPLv3**. See `TRADEMARK.md` for Natural State Intelligence and StateGov brand rules.
- **Contributing:** Commits require a DCO sign-off (`git commit -s`). See [CONTRIBUTING.md](https://github.com/naturalstateintel/.github/blob/main/CONTRIBUTING.md) and [CLA.md](https://github.com/naturalstateintel/.github/blob/main/CLA.md).
- **Security:** Report vulnerabilities privately to **security@naturalstateintel.com**. See [SECURITY.md](https://github.com/naturalstateintel/.github/blob/main/SECURITY.md).

<p align="center"><sub>Built in Russellville, Arkansas by <a href="https://stategov.io">Natural State Intelligence LLC</a>.</sub></p>

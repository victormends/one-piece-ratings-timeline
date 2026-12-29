# One Piece Ratings Timeline

<p align="center">
  <a href="https://victormends.github.io/one-piece-ratings-timeline/"><strong>Open Live Timeline</strong></a> ·
  <a href="#what-it-does">Features</a> ·
  <a href="#data-pipeline--architecture">Data Pipeline</a> ·
  <a href="https://github.com/victormends/one-piece-ratings-timeline/issues/new">Report a bug</a>
</p>

<p align="center">
  <a href="https://github.com/victormends/one-piece-ratings-timeline/actions"><img src="https://img.shields.io/github/actions/workflow/status/victormends/one-piece-ratings-timeline/ci.yml?label=CI&style=flat" alt="CI"></a>
  <a href="DATA_LICENSE.md"><img src="https://img.shields.io/badge/Code_License-MIT-yellow?style=flat" alt="Code License: MIT"></a>
</p>

Interactive **One Piece** ratings explorer across every saga, sub-saga, TV episode, movie, special, OVA, and recap — combining **IMDb** and **MyAnimeList** scores with **manga chapter adaptations** and boolean search, refreshed automatically every 6 hours.

![One Piece Ratings Timeline live interface](docs/screenshot.png)

> Unofficial fan research project. Not affiliated with One Piece, Toei Animation, IMDb, Series Graph, MyAnimeList, or Jikan.

## What It Does

- **Full Saga & Watch-Order View:** Groups TV episodes and non-TV media by saga, sub-saga, type, and rating tier (`Absolute Cinema 9.6+` down to `<5.0`).
- **Context-Preserving Filters:** Keeps filtered-out entries dimmed instead of hiding them so arc pacing and timeline shape stay visible.
- **Manga Chapter Links:** Maps each TV episode to the manga chapter(s) and page ranges it adapts.
- **Structured Search:** Supports boolean operators, exclusions, episode ranges, saga aliases, and audited character/faction tags in EN/PT.
- **Source Links:** Links every entry directly to IMDb (TV) or MyAnimeList (movies, specials, OVAs).

## Data Pipeline & Architecture

```mermaid
flowchart TD
  A[Series Graph / IMDb ratings + dates] --> B[scripts/build-base.ps1]
  B --> C[Base TV dataset + saga metadata]
  D[Jikan / MyAnimeList metadata] --> E[scripts/generate.ps1]
  C --> E
  F[Reviewed notes & appearance tags] --> E
  T[Wiki Template:WC chapter mapping] --> E
  E --> H[docs/index.html + GitHub Pages]
```

- **Scheduled refresh:** GitHub Actions runs every 6 hours, rejects partial provider responses or coverage regressions, and commits only when the validated HTML changes.
- **Normalized SQLite + FTS5 gate:** `scripts/build_catalog_db.py` builds `data/generated/one-piece-catalog.sqlite` with `FOREIGN KEY` / `CHECK` / `integrity_check` validation and FTS5 latency benchmarks.
- **Pipeline SLOs:** `scripts/export-pipeline-slo.ps1` tracks snapshot freshness (see [`docs/OPERATIONS.md`](docs/OPERATIONS.md)).

<details>
<summary>Local rebuild commands & repository layout</summary>

```powershell
powershell -NoProfile -File scripts\generate.ps1
powershell -NoProfile -File scripts\generate.ps1 -RefreshRatings
powershell -NoProfile -File scripts\generate.ps1 -UseCachedRatings
powershell -NoProfile -File scripts\validate-original-notes.ps1 -PublicFile
powershell -NoProfile -File scripts\validate-generated-data.ps1
powershell -NoProfile -File scripts\verify-appearance-tags.ps1
```

```text
docs/index.html                  generated GitHub Pages artifact
docs/OPERATIONS.md               pipeline recovery & SQLite artifact runbook
scripts/build-base.ps1           base TV dataset builder
scripts/generate.ps1             final static page generator
scripts/build_catalog_db.py      normalized SQLite + FTS5 builder & integrity gate
scripts/export-pipeline-slo.ps1  snapshot freshness SLO & step-summary exporter
data/original-entry-notes.json   reviewed public synopsis data
data/appearance-audits.json      audited character/faction metadata
data/chapter-adaptations.json    chapter/page mappings with source revision
```

</details>

## Data Sources, Limitations & License

- **Sources & Governance:** [`sources.md`](sources.md), [`DATA_LICENSE.md`](DATA_LICENSE.md), [`SUMMARY_POLICY.md`](SUMMARY_POLICY.md).
- **Limitations:** TV (IMDb/Series Graph) and non-TV (MyAnimeList) ratings come from different scales; non-episode watch-order placement is practical guidance rather than strict canon continuity.
- **License:** Code and original documentation are MIT-licensed; upstream ratings, metadata, and source-derived synopses remain subject to their upstream sources.

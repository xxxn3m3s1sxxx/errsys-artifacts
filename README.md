# errsys-artifacts

Machine-readable catalogs and metadata for [@0xRAGE.404](https://www.youtube.com/@0xRAGE.404) (ERR.SYS), published via GitHub Pages at [https://xxxn3m3s1sxxx.github.io/errsys-artifacts/](https://xxxn3m3s1sxxx.github.io/errsys-artifacts/).

## For AI Agents

All live catalog artifacts are static files served over HTTPS without authentication. Start at [llms.txt](https://xxxn3m3s1sxxx.github.io/errsys-artifacts/llms.txt) or read [AGENTS.md](https://xxxn3m3s1sxxx.github.io/errsys-artifacts/AGENTS.md). All endpoints serve UTF-8 **without byte-order mark (BOM)** and LF line endings.

### Quick Start

```bash
# LLM-friendly list of public videos (166 Markdown bullets)
curl https://xxxn3m3s1sxxx.github.io/errsys-artifacts/llms.txt

# Catalog metadata, topics and 20 representative query entries (JSON)
curl https://xxxn3m3s1sxxx.github.io/errsys-artifacts/.well-known/ai-catalog.json

# Static MCP server card metadata (JSON; endpoints list is empty)
curl https://xxxn3m3s1sxxx.github.io/errsys-artifacts/.well-known/mcp/server-card.json

# Full UVC catalog: all 184 catalog entries incl. non-public entries (JSON)
curl https://xxxn3m3s1sxxx.github.io/errsys-artifacts/public/uvc-catalog.json
```

### Available Artifacts (live URLs)

All URLs below are served from GitHub Pages (branch `gh-pages`); the source files live on branch `main` of this repository:

| Live URL | Format | Contents |
|---|---|---|
| [llms.txt](https://xxxn3m3s1sxxx.github.io/errsys-artifacts/llms.txt) | Markdown text (UTF-8, LF, no BOM) | **166** public video bullets — 1:1 the set of `public: true` entries in `uvc-catalog.json` |
| [.well-known/ai-catalog.json](https://xxxn3m3s1sxxx.github.io/errsys-artifacts/.well-known/ai-catalog.json) | JSON | Top-level keys: `$schema`, `name`, `description`, `url`, `generated` (`2026-08-14`), `representativeQueries` (20 entries), `contentTypes`, `languages` (`en`, `de`), `topics`, `topByViews` |
| [.well-known/mcp/server-card.json](https://xxxn3m3s1sxxx.github.io/errsys-artifacts/.well-known/mcp/server-card.json) | JSON | Static server-card metadata (`name`, `description`, `version`, `repository`, `endpoints`, `capabilities`, `skills`, `contact`). `endpoints` is `[]` — **there is no hosted MCP server endpoint** to connect to. |
| [public/uvc-catalog.json](https://xxxn3m3s1sxxx.github.io/errsys-artifacts/public/uvc-catalog.json) | JSON | Full catalog (`schema`, `generator`, `count: 184`, `videos`): **166** entries with `public: true` (all with `upload_date`) and **18** with `public: false` (16 of them with `upload_date: ""`) |
| [public/wave.json](https://xxxn3m3s1sxxx.github.io/errsys-artifacts/public/wave.json) | JSON | Pipeline wave/quota snapshot with `generated: 2026-08-14` (**dated snapshot, not live telemetry**). Reports `total_videos: 168`, `public_videos: 167`, `pending: 16` as of that snapshot |
| [AGENTS.md](https://xxxn3m3s1sxxx.github.io/errsys-artifacts/AGENTS.md) | Markdown | Agent integration guide with the exact `llms.txt` line format and field notes |

> **Snapshot consistency note:** `wave.json` (`public_videos: 167`) and the `description` inside `ai-catalog.json` (`167+ videos`) come from an earlier export on 2026-08-14. The authoritative public video list is `llms.txt` and `uvc-catalog.json` filtered by `public == true` — both contain **166** videos (identical video ID sets).

## Entry Format in `llms.txt`

`llms.txt` uses a Markdown header block, then `## Videos`, then one Markdown bullet per public video. It does **not** use `Title:`/`URL:` label lines.

Exact line format:

```text
- [<title>](https://www.youtube.com/watch?v=<VIDEO_ID>) - #<tag> - <YYYY-MM-DD>
```

- `<tag>` equals `tags[0]` from `uvc-catalog.json` for that video, or `ai` when `tags` is empty (`2` entries have `tags: []` and appear as `#ai`). Verified to match **166/166** bullets.
- A tag can contain spaces — one current entry is `#software architecture`. Parse the URL inside `( ... )` and the trailing `- YYYY-MM-DD` date rather than splitting on spaces.
- `<YYYY-MM-DD>` equals `upload_date` from `uvc-catalog.json` (verified 166/166).

Example line from `llms.txt`:

```text
- [TDD religion: 83% retro fraud](https://www.youtube.com/watch?v=BrmxR5e7wl0) - #tdd - 2026-08-14
```

Full tag lists, descriptions, hooks and chapters are only in `public/uvc-catalog.json` (not in `llms.txt`).

## Repository Structure (branch `main`)

- `.well-known/ai-catalog.json`, `.well-known/mcp/server-card.json` — JSON metadata
- `public/uvc-catalog.json`, `public/wave.json` — catalog and wave snapshot JSON
- `llms.txt` — public video list (Markdown)
- `AGENTS.md` — agent guide
- `index.html` — landing page HTML (published via `gh-pages`)
- `worker/` — Cloudflare Worker source (`index.js`, `wrangler.toml`, `SETUP.md`)
- `.github/workflows/deploy-worker.yml` — Cloudflare Worker deploy workflow (only triggers on pushes to `main` touching `worker/**`, or manual dispatch; separate from GitHub Pages)

## How GitHub Pages publishing works

GitHub Pages serves the **`gh-pages`** branch (`/` root, `.nojekyll` present so `.well-known/` is served), **not** `main`. Changes to catalog files on `main` only go live at `https://xxxn3m3s1sxxx.github.io/errsys-artifacts/` after being copied to `gh-pages`.

## Topics (as listed in `ai-catalog.json`)

`agile`, `ai`, `docker`, `hustleculture`, `legacycode`, `microservices`, `promptengineer`, `react`, `serverless`, `worksonmymachine`.

## License

No `LICENSE` file is included in this repository. Publicly served files are accessible without authentication; no separate open-source license grant is stated here.

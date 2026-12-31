# ERR.SYS Artifacts — Agent Guide

Base URL for all live artifacts: **https://xxxn3m3s1sxxx.github.io/errsys-artifacts/**
GitHub repository: https://github.com/xxxn3m3s1sxxx/errsys-artifacts (source branch `main`; GitHub Pages serves branch `gh-pages`).

## For AI Agents

This repository publishes static, machine-readable catalogs from the [@0xRAGE.404](https://www.youtube.com/@0xRAGE.404) YouTube channel (ERR.SYS). All listed URLs below are unauthenticated HTTPS GET endpoints. All listed files are encoded UTF-8 **without BOM** with LF line endings.

**No hosted MCP endpoint:** `server-card.json` has `endpoints: []` (even though its `capabilities` object contains `"tools": true` and `"resources": true`). There is **no MCP server URL** to send JSON-RPC requests to; treat `server-card.json` as descriptive metadata only. Its `skills` (`video-research`, `script-generation`, `seo-optimization`) describe the upstream video production pipeline, not remotely callable tools.

### Available Artifacts (live)

| Full URL | Format | Contents |
|------|--------|----------|
| https://xxxn3m3s1sxxx.github.io/errsys-artifacts/llms.txt | UTF-8 text (LF, no BOM) | Public video list — **166** bullets, 1:1 matching the `public: true` entries of `uvc-catalog.json` |
| https://xxxn3m3s1sxxx.github.io/errsys-artifacts/.well-known/ai-catalog.json | JSON | Top-level keys: `$schema`, `name`, `description`, `url`, `generated` (`"2026-08-14"`), `representativeQueries` (20 entries), `contentTypes` (`["video", "transcript", "metadata"]` — category labels in metadata, not download URLs for transcripts), `languages` (`["en", "de"]`), `topics` (10 topic strings), `topByViews` |
| https://xxxn3m3s1sxxx.github.io/errsys-artifacts/.well-known/mcp/server-card.json | JSON | Keys: `$schema`, `name` (`"ERR.SYS Video Pipeline"`), `description`, `version` (`"1.0.0"`), `repository`, `endpoints` (`[]`), `capabilities`, `skills`, `contact` (`{"name": "ERR.SYS", "url": "https://www.youtube.com/@0xRAGE.404"}`) |
| https://xxxn3m3s1sxxx.github.io/errsys-artifacts/public/uvc-catalog.json | JSON | Full UVC catalog (`schema` = `"suckz://schema/ai_catalog.json"`, `generator` = `"suckz.uvc_artifacts"`, `count` = `184`, `videos` array of 184 objects): `166` with `public: true` and `18` with `public: false` |
| https://xxxn3m3s1sxxx.github.io/errsys-artifacts/public/wave.json | JSON | Keys: `generated` (`"2026-08-14"`), `channel`, `channel_url`, `site`, `total_videos` (`168`), `public_videos` (`167`), `pending` (`16`), `pending_files`, `wave`, `quota`, `uploads_per_day` — **dated snapshot, not live telemetry** |

### Exact `llms.txt` Format

`llms.txt` is a UTF-8 Markdown file (LF line endings, no byte-order mark) consisting of this header block followed by one Markdown bullet per public video:

```text
# ERR.SYS

> @0xRAGE.404 - daily rage-bait tech shorts.
> Channel: https://youtube.com/@0xRAGE.404
> Generated: 2026-08-14
> 166 public videos

## Videos
```

Bullet pattern (ASCII hyphen separators, single space around ` - `):

```text
- [<title>](https://www.youtube.com/watch?v=<VIDEO_ID>) - #<tag> - <YYYY-MM-DD>
```

Verified rules against `uvc-catalog.json` (166/166 bullets match):
- `<tag>` is `tags[0]` from the corresponding `uvc-catalog.json` video object, or `ai` when `tags` is `[]` (2 entries fall back to `#ai`).
- A tag may contain spaces — one current entry is `#software architecture`. Do not split the whole line on spaces.
- `<YYYY-MM-DD>` is the video's `upload_date` field.

Real line from `llms.txt`:
```text
- [TDD religion: 83% retro fraud](https://www.youtube.com/watch?v=BrmxR5e7wl0) - #tdd - 2026-08-14
```

### `uvc-catalog.json` Video Object Fields

Every element of `videos` has these keys (verified across all 184 entries):
- `video_id` (string, 11-char YouTube ID, or `""` for 16 pending entries), `url` (`https://youtu.be/<video_id>`, or `""` for those 16)
- `title` (string), `topic` (string), `description` (string), `hook` (string, may be `""`)
- `tags` (array of tag strings — full tag list, unlike the single tag in `llms.txt`), `chapters` (array)
- `upload_date` (`"YYYY-MM-DD"` string, or `""` for 16 of the `public: false` entries)
- `public` (boolean), `file` (source asset stem), `week` (string, may be `""`), `source` (string/provenance field)

### Recommended Usage

1. **Quick list of public video URLs:** fetch `https://xxxn3m3s1sxxx.github.io/errsys-artifacts/llms.txt` and extract URLs with regex `https://www\.youtube\.com/watch\?v=[A-Za-z0-9_-]{11}` (166 matches).
2. **Rich filtering (all tags, topic, chapters, public flag):** fetch `https://xxxn3m3s1sxxx.github.io/errsys-artifacts/public/uvc-catalog.json` and filter `videos` by `v["public"] is True` and your criteria on `v["tags"]` / `v["topic"]` / `v["title"]` / `v["description"]`.
3. **Query/topic hints:** read `representativeQueries` (20 entries) and `topics` (10 strings) from `https://xxxn3m3s1sxxx.github.io/errsys-artifacts/.well-known/ai-catalog.json`.
4. **Snapshot counts:** for current public-video counts use `llms.txt` / `uvc-catalog.json` (`166`), not `wave.json` (`167` as of its snapshot) or `ai-catalog.json`'s free-text `description` (`"167+ videos"`).

### Contact

- YouTube: https://www.youtube.com/@0xRAGE.404
- GitHub: https://github.com/xxxn3m3s1sxxx/errsys-artifacts

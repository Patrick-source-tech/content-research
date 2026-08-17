# RESUME — Content Research Workspace

> Read this first at the start of every session. It records where work left off.

Last updated: 2026-08-17

## Current State

- Workspace structure created and committed.
- MediaCrawler installed and verified (`uv sync` + `uv run main.py --help` works).
- Playwright Chromium (headless shell 149.0.7827.55) downloaded to `/root/.cache/ms-playwright/chromium_headless_shell-1228`.
- IELTS research skeleton created (`research/ielts-speaking/`).
- NewsCrawler installed as the lightweight `news-extractor` Agent Skill and verified end-to-end (BBC article extracted successfully).
- **No actual crawling started yet** — `RoadToRetire` crawl is the next independent task.

## Installed Tools

### MediaCrawler

- Repo: `NanmiCoder/MediaCrawler` (cloned shallow, depth 1)
- Path: `external/MediaCrawler`
- Commit: `d6f7c5bb906b6dac40ddf343ef9e26438a3de092` (2026-08-14)
- Environment: uv-managed venv at `external/MediaCrawler/.venv`
  - Python: 3.11.2
  - uv: 0.12.5 (installed via `pip install uv`)
- System packages installed for opencv: `libgl1`, `libglib2.0-0` (apt)
- Verified command: `uv run main.py --help` (works; CLI shows xhs platform, search/detail/creator types)
- Playwright Chromium: `uv run playwright install chromium` (background)

### NewsCrawler

- Repo: `NanmiCoder/NewsCrawler` (cloned shallow, depth 1)
- Path: `external/NewsCrawler`
- Commit: `25fb3b4a20186905f5ce38f7a7f854050d402253` (2026-08-08)
- Install method: **lightweight Agent Skill** (official recommendation). Deps installed via `uv sync` in `.claude/skills/news-extractor/` — no Docker / Web UI / MCP.
- Environment: uv venv at `external/NewsCrawler/.claude/skills/news-extractor/.venv`
- Verified commands:
  ```bash
  cd external/NewsCrawler/.claude/skills/news-extractor
  uv run scripts/extract_news.py --list-platforms   # lists 12 platforms
  uv run scripts/extract_news.py "URL" --format markdown   # end-to-end OK
  ```
- Verification result: BBC article extracted (title, author, publish time, 34 paragraphs, 1 image) → `output/`.
- Note: a harmless deprecation warning about `tool.uv.dev-dependencies` may appear.

## Authentication

- Xiaohongshu: not logged in
- Other platforms: not logged in
- Login method to use when needed: QR code (`--lt qrcode`) — **will need user to scan a QR code**
- NewsCrawler: no auth required for most platforms; WeChat may need cookies, protected Twitter posts need cookies

## Working Commands

```bash
# MediaCrawler CLI (from external/MediaCrawler)
uv run main.py --help

# XHS keyword search (requires login)
uv run main.py --platform xhs --lt qrcode --type search --keywords "IELTS口语"

# XHS creator profile (requires login + xsec_token in URL)
uv run main.py --platform xhs --lt qrcode --type creator --creator_id "<full creator profile URL with xsec_token>"
```

```bash
# NewsCrawler (URL -> clean text, from skill dir)
cd external/NewsCrawler/.claude/skills/news-extractor
uv run scripts/extract_news.py "URL" --format markdown
uv run scripts/extract_news.py "URL" --format json --output ./output
```

## Output Locations

- Raw scraped data: `outputs/` (git-ignored)
- Research analysis: `research/ielts-speaking/`
- Scripts: `scripts/`
- Config notes: `config/`

## Known Problems

- `uv run main.py --help` initially failed with `ImportError: libGL.so.1` — fixed by installing `libgl1` + `libglib2.0-0`.
- Default CDP mode (`ENABLE_CDP_MODE = True` in `config/base_config.py`) expects a local Chrome browser with remote debugging — NOT available in this headless environment. For crawling, switch to Playwright mode (`ENABLE_CDP_MODE = False`) and use the installed Chromium. Verify this before the next crawl task.
- XHS creator/detail modes require note/creator URLs that carry `xsec_token` and `xsec_source` parameters (see `config/xhs_config.py`).
- `news-extractor` prints a harmless deprecation warning about `tool.uv.dev-dependencies`.

## Next Action

1. `RoadToRetire` crawl (next independent task, see below).
2. When crawling XHS: switch `ENABLE_CDP_MODE = False` in `config/base_config.py` (Playwright mode, Chromium already installed), then run login flow. Confirm this works before starting.
3. Do NOT start large-scale crawling without explicit instruction.

## Next big research task (deferred)

- Crawl Xiaohongshu creator `RoadToRetire` — IELTS speaking / new-teacher onboarding / lesson design topics.
- Requires: XHS login via QR (user action), `xsec_token` URL, Playwright mode (CDP off), conservative rate (no high-frequency, low `CRAWLER_MAX_NOTES_COUNT`, sleep limits).

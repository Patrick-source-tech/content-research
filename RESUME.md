# RESUME — Content Research Workspace

> Read this first at the start of every session. It records where work left off.

Last updated: 2026-08-17

## Current State

- Workspace structure created and committed.
- MediaCrawler installed and verified (`uv sync` + `uv run main.py --help` works).
- IELTS research skeleton created (`research/ielts-speaking/`).
- NewsCrawler: not yet installed (next action).
- Playwright Chromium browser install: running in background at time of writing — confirm it completed.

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

- Path: `external/NewsCrawler`
- Status: NOT INSTALLED YET

## Authentication

- Xiaohongshu: not logged in
- Other platforms: not logged in
- Login method to use when needed: QR code (`--lt qrcode`) — **will need user to scan a QR code**

## Working Commands

```bash
# MediaCrawler CLI (from external/MediaCrawler)
uv run main.py --help

# XHS keyword search (requires login)
uv run main.py --platform xhs --lt qrcode --type search --keywords "IELTS口语"

# XHS creator profile (requires login + xsec_token in URL)
uv run main.py --platform xhs --lt qrcode --type creator --creator_id "<full creator profile URL with xsec_token>"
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

## Next Action

1. Confirm Playwright Chromium background install finished.
2. Install NewsCrawler: read `external/NewsCrawler/README.md`, clone to `external/NewsCrawler`, use its currently recommended (lightweight) install, run its official minimal verification.
3. Update this RESUME with NewsCrawler status.
4. Commit.
5. Next independent task: formal crawl of `RoadToRetire` on Xiaohongshu (do NOT start in this session unless explicitly asked).

## Next big research task (deferred)

- Crawl Xiaohongshu creator `RoadToRetire` — IELTS speaking / new-teacher onboarding / lesson design topics.
- Requires: XHS login via QR (user action), `xsec_token` URL, Playwright mode (CDP off), conservative rate (no high-frequency, low `CRAWLER_MAX_NOTES_COUNT`, sleep limits).

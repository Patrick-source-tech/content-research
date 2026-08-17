# external/ — External open-source tool clones

Clones are **not committed** to this repo (see `.gitignore`). They are reproducible
via the recorded commit hashes below. Re-clone commands are listed for each.

## MediaCrawler

- Upstream: https://github.com/NanmiCoder/MediaCrawler
- Clone: `git clone --depth 1 https://github.com/NanmiCoder/MediaCrawler.git external/MediaCrawler`
- Commit at install: `d6f7c5bb906b6dac40ddf343ef9e26438a3de092` (2026-08-14)
- Install: `uv sync` (uv 0.12.5, Python 3.11.2)
- Verify: `uv run main.py --help`
- System deps needed: `libgl1`, `libglib2.0-0`

## NewsCrawler

- Upstream: https://github.com/NanmiCoder/NewsCrawler
- Clone: `git clone --depth 1 https://github.com/NanmiCoder/NewsCrawler.git external/NewsCrawler`
- Commit at install: `25fb3b4a20186905f5ce38f7a7f854050d402253` (2026-08-08)
- Install: `uv sync` inside `.claude/skills/news-extractor/` (lightweight Agent Skill path; no Docker/WebUI/MCP)
- Verify:
  ```bash
  cd external/NewsCrawler/.claude/skills/news-extractor
  uv run scripts/extract_news.py --list-platforms
  ```
- End-to-end test: BBC article extracted OK (`--format markdown`)

See `../RESUME.md` for the authoritative session state.

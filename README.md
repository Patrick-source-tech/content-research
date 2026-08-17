# Content Research Workspace

This is a **Content Research Workspace**, not a fork of MediaCrawler or NewsCrawler.
External open-source tools are dependencies only — they live under `external/`.

## Research focus

IELTS Speaking / English teaching / Teacher training / Course design.
First target account: Xiaohongshu creator `RoadToRetire`.

## Directory layout

```text
content-research/
├── external/       # cloned open-source tools (own deps, own venvs)
├── outputs/        # raw scraped data (git-ignored)
├── research/       # our analysis + knowledge base
│   └── ielts-speaking/
├── scripts/        # our helper scripts
├── config/         # config templates / notes
├── RESUME.md       # session-state handoff doc (IMPORTANT)
└── README.md
```

## Tools

| Tool | Location | Purpose |
|---|---|---|
| MediaCrawler | `external/MediaCrawler` | Social media content collection (XHS, DY, KS, Bili, WB, Zhihu...) |
| NewsCrawler | `external/NewsCrawler` | Article / URL -> clean text extraction |

## Workflow

```text
Social media
    ↓
MediaCrawler
    ↓
raw outputs  (outputs/)
    ↓
analysis
    ↓
research knowledge base  (research/)

Articles / official sources
    ↓
NewsCrawler
    ↓
clean text
    ↓
analysis
    ↓
research knowledge base  (research/)
```

## Safety policy

Tools are used only for personal learning, teaching research, and technical experiments:

- No high-frequency requests, no large-scale concurrency
- No captcha bypass, no bypassing platform security measures
- No infinite crawl loops, no automatic bulk downloading
- If login requires scanning a QR code or manual verification: **stop and ask the user**

## Session state

Read `RESUME.md` before starting any new session — it records exactly where work left off.

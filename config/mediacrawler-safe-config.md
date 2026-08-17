# MediaCrawler Safe Configuration Template

Applies to `external/MediaCrawler/config/base_config.py`. Values below are the conservative
settings to use for personal learning / teaching research only. Do not raise these for bulk use.

## Copy these values

```python
# Rate / volume (be conservative)
CRAWLER_MAX_NOTES_COUNT = 15        # per run
CRAWLER_MAX_COMMENTS_COUNT_SINGLENOTES = 10
MAX_CONCURRENCY_NUM = 1             # keep at 1
CRAWLER_MAX_SLEEP_SEC = 2           # do not lower below 2

# Media / comments
ENABLE_GET_MEIDAS = False           # no image/video bulk download
ENABLE_GET_COMMENTS = True
ENABLE_GET_SUB_COMMENTS = False
ENABLE_GET_WORDCLOUD = False

# Proxy / SSL
ENABLE_IP_PROXY = False
DISABLE_SSL_VERIFY = False

# Login state
SAVE_LOGIN_STATE = True             # keeps cookies locally, never commit
HEADLESS = False                    # show browser if manual verification needed
```

## Headless environment notes

- `ENABLE_CDP_MODE = True` (default) needs a local Chrome with remote debugging — not available here.
- For this environment use Playwright mode: set `ENABLE_CDP_MODE = False`, then run `uv run playwright install chromium`.

## Hard rules

- No captcha/verification bypass. If a QR code or manual step appears: stop, ask the user.
- No infinite loops, no high-frequency or concurrent requests.
- Never commit cookies / browser profiles / `*_user_data_dir`.

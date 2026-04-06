<div align="center">

<h1>CDP Scraper</h1>

<p><strong>Scrape any website — Cloudflare, DataDome, PerimeterX — using your real Chrome browser.</strong><br>
No Selenium. No chromedriver. No browser patches. One dependency.</p>

[![PyPI version](https://img.shields.io/pypi/v/cdp-scraper?color=blue&label=PyPI)](https://pypi.org/project/cdp-scraper/)
[![Downloads](https://img.shields.io/github/downloads/GabHST/cdp-scraper/total?color=brightgreen)](https://github.com/GabHST/cdp-scraper/releases)
[![Stars](https://img.shields.io/github/stars/GabHST/cdp-scraper?style=flat&color=yellow)](https://github.com/GabHST/cdp-scraper/stargazers)
[![License](https://img.shields.io/github/license/GabHST/cdp-scraper?color=lightgrey)](LICENSE)
[![Python](https://img.shields.io/badge/python-3.8+-blue)](https://www.python.org/downloads/)

</div>

---

## Why CDP Scraper?

Most scraping tools get blocked because they inject detectable signals into the browser: automation flags, missing APIs, synthetic TLS fingerprints. **CDP Scraper takes a different approach** — it drives *your real Chrome binary* over its built-in DevTools Protocol (CDP) WebSocket, leaving zero automation artifacts for anti-bot systems to catch.

| Feature | CDP Scraper | Playwright | Selenium | undetected-chromedriver | FlareSolverr |
|---------|:-----------:|:----------:|:--------:|:-----------------------:|:------------:|
| Bypasses Cloudflare | ✅ | ⚠️ | ❌ | ⚠️ | ✅ |
| Real Chrome binary | ✅ | ❌ | ❌ | ⚠️ | ✅ |
| No chromedriver | ✅ | ✅ | ❌ | ❌ | ✅ |
| No browser patching | ✅ | ❌ | ❌ | ❌ | ❌ |
| Cookie caching | ✅ | ❌ | ❌ | ❌ | ❌ |
| Single file | ✅ | ❌ | ❌ | ❌ | ❌ |
| One pip dependency | ✅ | ❌ | ❌ | ❌ | ❌ |
| Self-hosted | ✅ | ✅ | ✅ | ✅ | ✅ |

---

## Features

✅ **Zero automation fingerprint** — drives real Chrome with no modified browser flags  
✅ **Cloudflare bypass** — solve the challenge once; the session cookie is cached for future runs  
✅ **Cookie caching** — `cf_clearance` persisted to disk so repeat runs skip the challenge entirely  
✅ **Multi-page scraping** — paginated threads, articles, or any sequential URL pattern  
✅ **Custom JS extraction** — pass any JavaScript expression via API or `--extract-js` flag  
✅ **Smart resume** — skips pages that already have output files; safe to interrupt and restart  
✅ **Progress bar with ETA** — `[####----] 40% (17/42)  ETA 1m 02s`  
✅ **Cross-platform** — auto-detects Chrome on Windows, macOS, and Linux  
✅ **Single file, one dependency** — drop `cdp_scraper.py` into any project  

---

## Quick Start

**Step 1 — Clone or copy the single file:**

```bash
git clone https://github.com/GabHST/cdp-scraper.git
cd cdp-scraper
```

**Step 2 — Install the one dependency:**

```bash
pip install websocket-client
```

**Step 3 — Scrape:**

```bash
# One page
python cdp_scraper.py --url "https://example.com/article"

# 42 pages with progress bar
python cdp_scraper.py --url "https://forum.example.com/thread" \
    --pages 42 --pattern "{base}-{page}.html" --progress
```

> Google Chrome must be installed. No other setup required.

---

## Python API

### Simple — scrape one page, get the text back

```python
from cdp_scraper import CDPScraper

scraper = CDPScraper()
text = scraper.scrape_single_page("https://example.com/article")
print(text[:500])
```

### Multi-page — paginated forum thread

```python
from cdp_scraper import CDPScraper

scraper = CDPScraper(output_dir="./output", show_progress=True)
scraper.scrape_pages(
    base_url="https://forum.example.com/thread",
    url_pattern="{base}-{page}.html",   # page 2 → thread-2.html
    total_pages=42,
    delay=0.8,                           # seconds between pages
)
```

### Advanced — custom JavaScript extractor

```python
from cdp_scraper import CDPScraper

extract_js = """
(function() {
    return Array.from(document.querySelectorAll('article'))
        .map(el => el.innerText)
        .join('\\n---\\n');
})()
"""

scraper = CDPScraper(output_dir="./output", cache_cookies=True)
scraper.scrape_pages(
    base_url="https://news.example.com/archive",
    url_pattern="{base}?page={page}",
    total_pages=20,
    extract_js=extract_js,
    load_wait=2.0,   # extra wait for JS-rendered content
)
```

### Single page with file output + cookie caching disabled

```python
content = scraper.scrape_single(
    url="https://example.com/protected-page",
    extract_js="document.querySelector('main').innerText",
    output_file="./output/result.txt",
    load_wait=3.0,
)
```

---

## CLI Reference

```
usage: cdp_scraper.py --url URL [options]

required:
  --url URL             Base URL to scrape

options:
  --pages N             Number of pages to scrape (default: 1)
  --pattern PATTERN     URL template — {base} and {page} are substituted
                        (default: "{base}-{page}.html")
  --output DIR          Output directory (default: ./output)
  --delay SECS          Delay between pages in seconds (default: 0.8)
  --extract-js JS       Custom JavaScript expression for content extraction.
                        Must return a string. Applied to every page.
  --headless            Run Chrome in headless mode (faster, less stealthy)
  --progress            Show progress bar with percentage and ETA
  --retries N           Retry attempts per page on failure (default: 3)
  --port PORT           Chrome CDP debug port (default: 9222 or $CDP_PORT)
  --no-cookie-cache     Disable Cloudflare cf_clearance caching between runs
```

**Examples:**

```bash
# Scrape a single page and print character count
python cdp_scraper.py --url "https://example.com/article"

# 42 pages, 0.5 s delay, progress bar
python cdp_scraper.py --url "https://forum.example.com/thread" \
    --pages 42 --pattern "{base}-{page}.html" --delay 0.5 --progress

# Custom JS extraction — pull only <article> bodies
python cdp_scraper.py --url "https://news.example.com" --pages 10 \
    --extract-js "Array.from(document.querySelectorAll('article')).map(e=>e.innerText).join('\n---\n')"

# Headless mode (great for sites without anti-bot protection)
python cdp_scraper.py --url "https://example.com" --headless --pages 5

# Override Chrome path
CHROME_PATH="/opt/google/chrome/chrome" python cdp_scraper.py --url "..."

# Custom CDP port
CDP_PORT=9333 python cdp_scraper.py --url "..."
```

---

## How It Works

Anti-bot systems fingerprint browsers for automation signals:

- Presence of `navigator.webdriver`
- Suspicious chrome runtime properties
- Synthetic TLS/HTTP fingerprints (JA3, HTTP/2 APLN order)
- Headless-mode detection via missing APIs or GPU info
- Timing and interaction patterns

CDP Scraper avoids **all of them**:

```
Your script  →  CDP WebSocket (localhost)  →  Real Chrome binary
                                                     │
                                               Real IP address
                                               Real TLS stack
                                               Real fingerprint
                                               Real cookies / session
```

The only thing that changes is *which tab Chrome focuses on* — indistinguishable from a human clicking a link.

### Cloudflare Challenge Flow

```
1. Chrome opens the target URL
2. Cloudflare shows a JS challenge or CAPTCHA
3. You solve it once (or it auto-clears)        ← 5 minute timeout
4. cf_clearance cookie is saved to disk
5. Scraper starts navigating pages
6. Next run: cached cookie is injected → no challenge
```

---

## Architecture

```
cdp_scraper.py
│
├── _find_chrome()              # cross-platform Chrome auto-detection
├── _load_cookie_cache()        # read .cf_cookie_cache.json
├── _save_cookie_cache()        # write .cf_cookie_cache.json
├── _ETATracker                 # ETA computation for progress bar
│
└── CDPScraper
    ├── __init__()              # config, mkdir, signal handlers
    │
    ├── CDP layer
    │   ├── _get_tabs()         # HTTP /json → tab list
    │   ├── _evaluate_js()      # Runtime.evaluate over WebSocket
    │   └── _navigate()         # Page.navigate over WebSocket
    │
    ├── Cookie layer
    │   ├── _read_cf_clearance()    # JS cookie read from active tab
    │   ├── _inject_cf_clearance()  # JS cookie write into active tab
    │   ├── _maybe_restore_cookies() # inject from cache before load
    │   └── _maybe_save_cookies()   # save to cache after challenge
    │
    ├── Chrome lifecycle
    │   ├── _launch_chrome()    # subprocess.Popen with --remote-debugging-port
    │   └── _wait_for_page()    # poll until challenge clears
    │
    └── Public API
        ├── scrape_single_page()  # one-liner convenience method
        ├── scrape_single()       # single page with optional file output
        ├── scrape_pages()        # multi-page with resume + progress
        └── close()               # terminate Chrome
```

---

## Output Structure

```
output/
├── page001.txt          ← extracted text for page 1
├── page002.txt          ← extracted text for page 2
├── ...
└── _chrome_profile/     ← Chrome's temporary profile (safe to delete)

.cf_cookie_cache.json    ← cached Cloudflare cookies (auto-managed)
```

Pages are skipped if their output file already exists with more than 500 bytes — making interrupted runs safe to resume with no extra flags.

---

## Configuration

| Variable | Default | Description |
|----------|---------|-------------|
| `CHROME_PATH` | auto | Override Chrome binary location |
| `CDP_PORT` | `9222` | Override Chrome remote debugging port |

Chrome is auto-detected from standard install paths. Set `CHROME_PATH` if Chrome lives somewhere non-standard or you want to use Chromium instead.

---

## FAQ

**Q: Do I need to be at the keyboard when it runs?**  
A: Only for the first run on a Cloudflare-protected site. After the challenge is solved, the `cf_clearance` cookie is cached on disk and injected automatically on future runs. Fully unattended from run 2 onward.

**Q: Will this break my normal Chrome profile?**  
A: No. CDP Scraper uses a dedicated `_chrome_profile/` directory inside your output folder. Your personal bookmarks, passwords, and history are never touched.

**Q: Can I use this headlessly on a server?**  
A: Yes, with `--headless` — but only for sites that don't use Cloudflare or similar challenges. Headless Chrome is detectable by advanced bot systems. For protected sites, you need a display (or a virtual framebuffer like Xvfb on Linux).

**Q: Is this legal?**  
A: That depends on your jurisdiction and the site's Terms of Service. CDP Scraper is a tool; whether using it on a particular site is permitted is your responsibility. Always check `robots.txt` and the site's ToS before scraping.

**Q: Why not just use Playwright or Puppeteer?**  
A: Both modify the Chrome binary or inject detectable runtime properties. Cloudflare can fingerprint both. CDP Scraper talks to an *already running* Chrome without modifying it in any way.

**Q: The scraper is stuck waiting for the challenge to clear.**  
A: Solve the CAPTCHA or JS challenge in the Chrome window that opened. The script waits up to 5 minutes. If the challenge auto-clears and you still see the wait message, check that the page title doesn't contain one of the challenge words (`moment`, `challenge`, `checking`, `just a`, `ddos-guard`).

**Q: Can I extract structured data instead of plain text?**  
A: Yes. Pass any JavaScript expression via `extract_js` / `--extract-js`. Return a JSON string from your JS and parse it in Python:

```python
extract_js = "JSON.stringify(Array.from(document.querySelectorAll('h2')).map(h=>h.textContent))"
text = scraper.scrape_single_page(url, extract_js=extract_js)
titles = json.loads(text)
```

---

## Contributing

Contributions are welcome. Please:

1. Fork the repository and create a feature branch
2. Keep changes to `cdp_scraper.py` — it is intentionally a single file
3. Do not add dependencies beyond `websocket-client`
4. Add a note to the README if you add a new flag or public method
5. Open a pull request with a clear description of the change

For bugs, open an issue with your OS, Chrome version, and the full error output.

---

## License

MIT License — Copyright (c) 2025 [GabHST](https://github.com/GabHST)

See [LICENSE](LICENSE) for the full text.

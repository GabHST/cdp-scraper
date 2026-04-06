# CDP Scraper

**Scrape any website — including Cloudflare and DataDome protected ones — using your real Chrome browser.**

CDP Scraper controls Chrome through its built-in [DevTools Protocol](https://chromedevtools.github.io/devtools-protocol/) (CDP) over a local WebSocket connection. Because it drives an unmodified, real Chrome binary with your existing browser fingerprint, anti-bot systems have no reliable way to distinguish it from a human visitor.

---

## Why it works

Most bot-detection systems (Cloudflare, DataDome, PerimeterX, Shape Security) fingerprint the browser environment looking for signs of automation: missing browser APIs, suspicious navigator properties, chromedriver markers, headless flags, and dozens of other signals. CDP Scraper avoids all of them:

- Launches the **real Chrome binary** — no modified or patched browser
- Uses a **separate user-data directory** so your main profile is untouched
- Passes **zero automation flags** (no `--disable-blink-features=AutomationControlled`, no `--no-sandbox`, nothing)
- Your **real IP, TLS fingerprint, and HTTP/2 stack** are preserved

If Cloudflare shows a challenge, you solve it once manually. The session cookie is retained for all subsequent pages.

---

## Requirements

- Google Chrome installed (auto-detected on Windows, macOS, and Linux)
- Python 3.8+
- One dependency:

```bash
pip install websocket-client
```

No chromedriver. No Selenium. No Playwright. No browser patches.

---

## Installation

```bash
git clone https://github.com/GabHST/cdp-scraper.git
cd cdp-scraper
pip install websocket-client
```

Or just copy `cdp_scraper.py` into your project — it has no internal dependencies beyond `websocket-client`.

---

## Usage

### Python API

**Scrape a single page:**

```python
from cdp_scraper import CDPScraper

scraper = CDPScraper(output_dir="./output")
text = scraper.scrape_single("https://example.com/article")
print(text[:500])
```

**Scrape a paginated thread (42 pages):**

```python
from cdp_scraper import CDPScraper

scraper = CDPScraper(output_dir="./output", show_progress=True)
scraper.scrape_pages(
    base_url="https://forum.example.com/thread",
    url_pattern="{base}-{page}.html",   # page 2 -> thread-2.html
    total_pages=42,
    extract_js="document.body.innerText",
    delay=1.0,
)
```

**Custom JavaScript extractor:**

```python
extract_js = """
(function() {
    return Array.from(document.querySelectorAll('article'))
        .map(el => el.innerText)
        .join('\\n---\\n');
})()
"""
scraper.scrape_pages(base_url="...", total_pages=10, extract_js=extract_js)
```

### Command-line interface

```
usage: cdp_scraper.py --url URL [options]

options:
  --url URL          Base URL to scrape (required)
  --pages N          Number of pages (default: 1)
  --pattern PATTERN  URL template, e.g. "{base}-{page}.html" (default)
  --output DIR       Output directory (default: ./output)
  --delay SECS       Delay between pages in seconds (default: 1.0)
  --headless         Run Chrome in headless mode (faster, less stealthy)
  --progress         Show an ASCII progress bar
  --retries N        Retry attempts per page on failure (default: 3)
  --port PORT        Chrome CDP port (default: 9222, or $CDP_PORT)
```

**Examples:**

```bash
# Scrape one page
python cdp_scraper.py --url "https://example.com/article"

# Scrape 42 pages with a progress bar and 0.5 s delay
python cdp_scraper.py --url "https://forum.example.com/thread" \
    --pages 42 --pattern "{base}-{page}.html" --delay 0.5 --progress

# Headless mode for sites without anti-bot
python cdp_scraper.py --url "https://example.com" --headless --pages 5

# Custom Chrome path
CHROME_PATH="/opt/google/chrome/chrome" python cdp_scraper.py --url "..."
```

---

## Configuration

| Environment variable | Default | Description |
|----------------------|---------|-------------|
| `CHROME_PATH`        | auto    | Override Chrome binary path |
| `CDP_PORT`           | `9222`  | Override CDP debug port |

Chrome is auto-detected from standard installation paths on Windows, macOS, and Linux. Set `CHROME_PATH` if Chrome lives somewhere non-standard.

---

## How it compares

| Tool | Detectable? | Requires chromedriver? | Solves CAPTCHA? | One dependency? |
|------|-------------|------------------------|-----------------|-----------------|
| **CDP Scraper** | No | No | Manual (once) | Yes |
| Selenium | Yes | Yes | No | No |
| Playwright | Yes (headless) | No | No | No |
| undetected-chromedriver | Partially | Yes | No | No |
| requests / httpx | Yes | No | No | No |

---

## How it handles anti-bot challenges

1. Chrome launches and opens the target URL.
2. If Cloudflare (or similar) shows a challenge, **you solve it once** in the browser window. The script waits up to 5 minutes.
3. Once the real page title appears, the script starts navigating and extracting.
4. Session cookies are preserved across all pages — no more challenges.

For fully automated runs on sites without challenges, use `--headless`.

---

## Output

Each page is saved as a numbered text file:

```
output/
  page001.txt
  page002.txt
  ...
  _chrome_profile/   (Chrome's temporary profile — safe to delete)
```

Pages are skipped if their output file already exists and is non-empty (safe to resume interrupted runs).

---

## License

MIT — see [LICENSE](LICENSE).

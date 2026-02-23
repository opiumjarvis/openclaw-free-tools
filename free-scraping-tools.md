# Free Web Scraping Tools

## Web Scraper (Chrome Extension)

**Free Tier Limits:**
- Unlimited pages on free version
- No cloud scraping (local only)
- Export to CSV/JSON

**How to Set Up:**
1. Install from [Chrome Web Store](https://chrome.google.com/webstore/detail/web-scraper-free-web-scra/nbreckelcjcikhimnpbedcmfhcmbcmpl)
2. Open DevTools → Web Scraper tab
3. Select element → Create selector → Start scraping

**Alternatives:** DataMiner, ScraperAPI

---

## Instant Data Scraper

**Free Tier Limits:**
- Free for Chrome/Firefox
- Extracts data from tables and lists
- No coding required

**How to Set Up:**
1. Install from [Chrome Web Store](https://chrome.google.com/webstore/detail/instant-data-scraper/afaobknodicpjcnmhndfdbppajllfjlp)
2. Navigate to target page
3. Click extension → Auto-detect data → Export

**Alternatives:** Octoparse, ParseHub

---

## ZenRows

**Free Tier Limits:**
- 1,000 free URLs on signup
- No credit card required
- Anti-bot bypassing included

**How to Set Up:**
1. Sign up at [zenrows.com](https://www.zenrows.com)
2. Get API key
3. Make requests:
```python
import requests
response = requests.get(
    "https://api.zenrows.com/v1",
    params={"url": "https://example.com", "apikey": "YOUR_KEY"}
)
```

**Alternatives:** ScraperAPI, Bright Data

---

## ScrapingBee

**Free Tier Limits:**
- 1,000 free API calls (15-day trial)
- No credit card required
- JavaScript rendering included

**How to Set Up:**
1. Sign up at [scrapingbee.com](https://www.scrapingbee.com)
2. Get API key
3. Scrape with JS support:
```python
import requests
response = requests.get(
    "https://app.scrapingbee.com/api/v1/",
    params={"api_key": "YOUR_KEY", "url": "https://example.com"}
)
```

**Alternatives:** ScraperAPI, ZenRows

---

## Bardeen AI

**Free Tier Limits:**
- Free Chrome extension
- Pre-built automation playbooks
- No-code workflows

**How to Set Up:**
1. Install from [Chrome Web Store](https://chrome.google.com/webstore/detail/bardeen-ai-open-web-aut/aofbgkjpcmhpmpghdlbdfcgpmpcjmgfb)
2. Browse to target site
3. Use pre-built scrapers or create custom

**Alternatives:** Browse.ai, BrowseGPT

---

## Python Libraries (Self-Hosted Free)

### Beautiful Soup
```python
from bs4 import BeautifulSoup
import requests
r = requests.get("https://example.com")
soup = BeautifulSoup(r.text, "html.parser")
data = soup.select(".target-class")
```

### Playwright
```python
from playwright.sync_api import sync_playwright
with sync_playwright() as p:
    browser = p.chromium.launch()
    page = browser.new_page()
    page.goto("https://example.com")
    data = page.content()
    browser.close()
```

### Selenium (Free with Chrome)
```python
from selenium import webdriver
driver = webdriver.Chrome()
driver.get("https://example.com")
data = driver.page_source
```

**Alternatives:** Scrapy, Puppeteer (Node.js)

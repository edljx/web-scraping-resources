[![License: CC0-1.0](https://img.shields.io/badge/License-CC0%201.0-lightgrey.svg)](http://creativecommons.org/publicdomain/zero/1.0/)
[![Contributions Welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg)](CONTRIBUTING.md)

<div align="center">
  <img src="assets/edljxtp.PNG" alt="edljx logo" width="200" />
  <h1>Web Scraping Resources</h1>
  <p><strong>Ditch the subscription, keep the productivity.</strong></p>
</div>

### About edljx
We are a friendly, scrappy tech hub dedicated to helping curious builders replace expensive subscriptions with practical, affordable alternatives. We believe technology should empower, not bankrupt. Whether you're a student, indie creator, or just a tinkerer, we're here to share honest guides and real-world tools that respect your wallet.

🌐 **Website:** [edljx.com](https://edljx.com)  
📧 **Community:** [more4less.edljx.com](https://more4less.edljx.com)

---

### 📖 360° Overview
**Why is this helpful?**  
This repository serves as a centralized knowledge base for this topic. Instead of scattered bookmarks, we provide a curated, maintained directory.

**Who is this for?**  
Learners and professionals seeking verified, high-quality resources.

### 🌍 Impact on the Everyday Person & Tech Enthusiast
**For the Everyday Person:**  
This isn't just "computer code"; it's about autonomy. By understanding and using these tools, you stop being a passive consumer who pays monthly rent for digital life. You become an owner. It means keeping your family photos safe without paying Apple/Google, working from anywhere without restriction, or learning a skill that can double your income.

**For the Tech Enthusiast:**  
This is your playground. These resources remove the guardrails found in commercial software. You get to see "how the sausage is made," tweak every config file, and build systems that are faster, more private, and uniquely yours. It's the difference between driving an automatic sedan and tuning a manual racecar.

**How to use this safely:**  
We verify links, but the internet changes. Always check the credibility of 3rd party resources before downloading files.

### ✨ Specific Benefits to Your Life
Saves you dozens of hours of research. We cut through the noise to find the signal.

### 📚 Additional Reading
- *No specific reading linked yet. Check the main list above.*

---


---

# Web Scraping Resources

A comprehensive guide to **ethical web scraping** with a focus on FOSS tools. Learn to gather data responsibly.

[![License: CC0-1.0](https://img.shields.io/badge/License-CC0%201.0-lightgrey.svg)](http://creativecommons.org/publicdomain/zero/1.0/)
[![Contributions Welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg)](CONTRIBUTING.md)

---

## 📋 Table of Contents

- [Ethics & Legal](#ethics--legal)
- [FOSS Scraping Tools](#foss-scraping-tools)
- [Browser Automation](#browser-automation)
- [Parsing Libraries](#parsing-libraries)
- [Headless Browsers](#headless-browsers)
- [Proxy & Anti-Detection](#proxy--anti-detection)
- [Data Pipeline](#data-pipeline)
- [APIs First](#apis-first)
- [Languages & Frameworks](#languages--frameworks)
- [Tutorials & Learning](#tutorials--learning)

---

## Ethics & Legal

### Before You Scrape

> ⚠️ **Always check these first:**

1. **Check robots.txt** - Respect disallowed paths
2. **Read Terms of Service** - Some sites prohibit scraping
3. **Look for an API** - Official APIs are always better
4. **Rate limit requests** - Don't overwhelm servers
5. **Identify yourself** - Use proper User-Agent
6. **Don't scrape personal data** - GDPR, CCPA compliance

### What's Generally Acceptable

| ✅ Allowed | ❌ Avoid |
|-----------|---------|
| Public data | Personal information |
| With rate limiting | Aggressive scraping |
| Respecting robots.txt | Bypassing paywalls |
| Non-commercial research | Competitive harm |
| Cached copies | Real-time mirroring |

### robots.txt Example

```
# Check https://example.com/robots.txt
User-agent: *
Disallow: /private/
Disallow: /api/
Crawl-delay: 10  # Wait 10 seconds between requests
```

### Legal Cases to Know

- **hiQ Labs v. LinkedIn** - Public data can be scraped
- **Facebook v. Power Ventures** - Don't bypass auth
- **CFAA considerations** - Computer Fraud and Abuse Act

---

## FOSS Scraping Tools

### Command-Line Tools

#### wget 🆓 ⭐
- Download files/websites
- Recursive downloading
- Built into most Linux
- **License:** GPL v3

```bash
# Download a page
wget https://example.com/page.html

# Mirror a website
wget --mirror --convert-links --wait=2 https://example.com/

# Respect robots.txt
wget -e robots=on https://example.com/
```

#### curl 🆓 ⭐
- Transfer data
- Multiple protocols
- **License:** MIT/X

```bash
# GET request
curl https://api.example.com/data

# With headers
curl -H "User-Agent: MyBot/1.0" https://example.com/

# Save output
curl -o output.html https://example.com/
```

#### HTTPie 🆓 ⭐
- Human-friendly curl
- Beautiful output
- **Website:** https://httpie.io/
- **License:** BSD

```bash
# GET request
http https://api.example.com/data

# POST with JSON
http POST https://api.example.com/data name=value
```

### Web Scraping Frameworks

#### Scrapy 🆓 ⭐ (Python)
- Most powerful Python scraper
- Built-in crawling
- Middleware support
- Export to JSON, CSV, etc.
- **Website:** https://scrapy.org/
- **License:** BSD

```python
import scrapy

class MySpider(scrapy.Spider):
    name = 'myspider'
    start_urls = ['https://quotes.toscrape.com']
    
    def parse(self, response):
        for quote in response.css('div.quote'):
            yield {
                'text': quote.css('span.text::text').get(),
                'author': quote.css('small.author::text').get(),
            }
        
        # Follow pagination
        next_page = response.css('li.next a::attr(href)').get()
        if next_page:
            yield response.follow(next_page, self.parse)
```

#### Colly 🆓 ⭐ (Go)
- Fast Go scraping framework
- Concurrent by default
- **Website:** https://go-colly.org/
- **License:** Apache 2.0

```go
package main

import (
    "fmt"
    "github.com/gocolly/colly"
)

func main() {
    c := colly.NewCollector()
    
    c.OnHTML("h1", func(e *colly.HTMLElement) {
        fmt.Println(e.Text)
    })
    
    c.Visit("https://example.com")
}
```

#### Katana 🆓 (Go)
- Next-gen crawling framework
- By ProjectDiscovery
- **Website:** https://github.com/projectdiscovery/katana
- **License:** MIT

#### Heritrix 🆓
- Internet Archive's crawler
- Enterprise-grade
- **Website:** https://github.com/internetarchive/heritrix3
- **License:** Apache 2.0

---

## Browser Automation

### Playwright 🆓 ⭐
- Microsoft's browser automation
- Python, Node.js, Java, .NET
- Chromium, Firefox, WebKit
- Auto-waits for elements
- **Website:** https://playwright.dev/
- **License:** Apache 2.0

```python
from playwright.sync_api import sync_playwright

with sync_playwright() as p:
    browser = p.chromium.launch()
    page = browser.new_page()
    page.goto('https://quotes.toscrape.com')
    
    # Wait for element and extract
    quotes = page.query_selector_all('.quote')
    for quote in quotes:
        text = quote.query_selector('.text').inner_text()
        print(text)
    
    browser.close()
```

### Puppeteer 🆓 ⭐
- Chrome automation
- Node.js
- **Website:** https://pptr.dev/
- **License:** Apache 2.0

```javascript
const puppeteer = require('puppeteer');

(async () => {
    const browser = await puppeteer.launch();
    const page = await browser.newPage();
    await page.goto('https://quotes.toscrape.com');
    
    const quotes = await page.$$eval('.quote .text', 
        nodes => nodes.map(n => n.innerText)
    );
    console.log(quotes);
    
    await browser.close();
})();
```

### Selenium 🆓
- Classic browser automation
- Multiple languages
- **Website:** https://www.selenium.dev/
- **License:** Apache 2.0

```python
from selenium import webdriver
from selenium.webdriver.common.by import By

driver = webdriver.Chrome()
driver.get('https://quotes.toscrape.com')

quotes = driver.find_elements(By.CLASS_NAME, 'quote')
for quote in quotes:
    text = quote.find_element(By.CLASS_NAME, 'text').text
    print(text)

driver.quit()
```

### Comparison

| Tool | Speed | JS Support | Ease | Best For |
|------|-------|------------|------|----------|
| **Playwright** ⭐ | Fast | Full | Easy | Modern default |
| **Puppeteer** | Fast | Chrome | Easy | Chrome only |
| **Selenium** | Slow | Full | Medium | Legacy |

---

## Parsing Libraries

### Python

#### BeautifulSoup 🆓 ⭐
- HTML/XML parsing
- Easy to use
- **License:** MIT

```python
from bs4 import BeautifulSoup
import requests

html = requests.get('https://example.com').text
soup = BeautifulSoup(html, 'html.parser')

# Find elements
title = soup.find('h1').text
links = soup.find_all('a')

# CSS selectors
items = soup.select('.item .title')
```

#### lxml 🆓
- Fast XML/HTML parsing
- XPath support
- **License:** BSD

```python
from lxml import html
import requests

page = requests.get('https://example.com')
tree = html.fromstring(page.content)

# XPath
titles = tree.xpath('//h1/text()')
```

#### Parsel 🆓
- Scrapy's parsing library
- CSS + XPath
- **License:** BSD

### Node.js

#### Cheerio 🆓 ⭐
- jQuery-like parsing
- Fast, no browser
- **License:** MIT

```javascript
const cheerio = require('cheerio');
const axios = require('axios');

async function scrape() {
    const { data } = await axios.get('https://example.com');
    const $ = cheerio.load(data);
    
    $('h1').each((i, el) => {
        console.log($(el).text());
    });
}
```

#### JSDOM 🆓
- Full DOM implementation
- **License:** MIT

### Go

#### goquery 🆓
- jQuery-like for Go
- **License:** BSD

### Rust

#### scraper 🆓
- HTML parsing
- CSS selectors
- **License:** MIT

---

## Headless Browsers

### Running Headless Chrome

```bash
# Chrome headless
google-chrome --headless --disable-gpu --dump-dom https://example.com

# Firefox headless
firefox --headless --screenshot https://example.com
```

### Browserless 🆓
- Headless browser as a service
- Self-hosted option
- **Website:** https://www.browserless.io/
- **License:** Elastic (SSPL for self-host)

### Splash 🆓
- JavaScript rendering service
- Scrapy integration
- **Website:** https://splash.readthedocs.io/
- **License:** BSD

---

## Proxy & Anti-Detection

### Free Proxy Lists

> ⚠️ Free proxies are often unreliable and potentially malicious

| Source | Type |
|--------|------|
| Free Proxy Lists | Highly variable |
| Rotating residential | Paid services |

### Self-Hosted Proxy 🆓

#### mitmproxy 🆓 ⭐
- Interactive proxy
- HTTPS inspection
- **Website:** https://mitmproxy.org/
- **License:** MIT

#### Squid 🆓
- Caching proxy
- **Website:** http://www.squid-cache.org/
- **License:** GPL

### Anti-Detection Techniques

```python
import requests
from fake_useragent import UserAgent

ua = UserAgent()

headers = {
    'User-Agent': ua.random,
    'Accept': 'text/html,application/xhtml+xml',
    'Accept-Language': 'en-US,en;q=0.9',
    'Accept-Encoding': 'gzip, deflate, br',
    'Connection': 'keep-alive',
}

# Rate limiting
import time
time.sleep(2)  # Wait between requests

response = requests.get(url, headers=headers)
```

### Playwright Stealth 🆓

```python
from playwright.sync_api import sync_playwright
from playwright_stealth import stealth_sync

with sync_playwright() as p:
    browser = p.chromium.launch()
    page = browser.new_page()
    stealth_sync(page)
    page.goto('https://example.com')
```

---

## Data Pipeline

### Storage Options

#### Databases

| Database | Best For | FOSS |
|----------|----------|------|
| **PostgreSQL** | Structured data | Yes 🆓 |
| **MongoDB** | JSON documents | SSPL |
| **SQLite** | Local storage | Yes 🆓 |
| **Redis** | Caching | BSD |

#### File Formats

```python
import json
import csv

# JSON
with open('data.json', 'w') as f:
    json.dump(data, f)

# CSV
with open('data.csv', 'w') as f:
    writer = csv.DictWriter(f, fieldnames=['title', 'url'])
    writer.writeheader()
    writer.writerows(data)
```

### Data Cleaning

#### pandas 🆓

```python
import pandas as pd

df = pd.DataFrame(scraped_data)
df = df.drop_duplicates()
df = df.dropna(subset=['required_field'])
df['price'] = df['price'].str.replace('$', '').astype(float)
```

### Scheduling

#### Cron (Linux) 🆓

```bash
# Run daily at 2am
0 2 * * * /usr/bin/python3 /path/to/scraper.py
```

#### Apache Airflow 🆓
- Workflow orchestration
- **Website:** https://airflow.apache.org/
- **License:** Apache 2.0

---

## APIs First

### Always Check for APIs

Before scraping, look for:
- REST API endpoints
- GraphQL endpoints
- RSS feeds
- Sitemap.xml
- Public datasets

### Free API Resources

| Resource | Description |
|----------|-------------|
| **Public APIs** | https://github.com/public-apis/public-apis |
| **RapidAPI** | API marketplace |
| **API List** | https://apilist.fun/ |

### Example: Using API Instead

```python
# Instead of scraping weather...
import requests

# Use OpenWeather API (free tier)
api_key = 'your_key'
city = 'London'
url = f'https://api.openweathermap.org/data/2.5/weather?q={city}&appid={api_key}'

response = requests.get(url)
weather = response.json()
```

---

## Languages & Frameworks

### Python Stack 🆓 ⭐

```bash
# Full scraping setup
pip install scrapy beautifulsoup4 requests lxml playwright selenium
```

**Why Python?**
- Best ecosystem for scraping
- Easy to learn
- Excellent libraries

### Node.js Stack 🆓

```bash
npm install puppeteer cheerio axios playwright
```

### Go Stack 🆓

```bash
go get github.com/gocolly/colly/v2
go get github.com/PuerkitoBio/goquery
```

### Rust Stack 🆓

```bash
cargo add reqwest scraper tokio
```

---

## Tutorials & Learning

### Practice Sites

| Site | Purpose |
|------|---------|
| **quotes.toscrape.com** ⭐ | Basic scraping |
| **books.toscrape.com** | E-commerce practice |
| **httpbin.org** | HTTP testing |

### Learning Resources

| Resource | Type |
|----------|------|
| **Scrapy Tutorial** | Official docs |
| **Web Scraping with Python** (book) | O'Reilly book |
| **Playwright Docs** | Official docs |

### Example Projects

1. **Price tracker** - Monitor product prices
2. **Job scraper** - Aggregate job listings
3. **News aggregator** - Collect headlines
4. **Research data** - Academic paper metadata

---

## FOSS Stack Summary

| Need | Tool |
|------|------|
| **Simple HTTP** | curl, wget, HTTPie |
| **Python Framework** | Scrapy ⭐ |
| **Go Framework** | Colly |
| **Parsing** | BeautifulSoup, lxml |
| **Browser Automation** | Playwright ⭐ |
| **Headless Rendering** | Splash |
| **Proxy** | mitmproxy, Squid |
| **Storage** | PostgreSQL, SQLite |
| **Scheduling** | Cron, Airflow |

---

## Contributing

Contributions welcome! See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](http://creativecommons.org/publicdomain/zero/1.0/)

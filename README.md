# 🕷️ AnyCrawl

High-performance web scraping, crawling, and search API for OpenClaw.

## Features

- 🔍 **Google Search** - Structured SERP results
- 📄 **Single Page Scrape** - Convert any URL to markdown/html/json
- 🕸️ **Full Site Crawl** - Async crawling with depth control
- ⚡ **Multi-engine** - Cheerio (fast), Playwright/Puppeteer (JS rendering)

## Quick Start

```bash
# Use it!
anycrawl_search({ query: "AI news", limit: 5 })
anycrawl_scrape({ url: "https://example.com" })
```

## API Functions

| Function | Description |
|----------|-------------|
| `anycrawl_search` | Google search with structured results |
| `anycrawl_scrape` | Scrape single URL to markdown/html |
| `anycrawl_crawl_start` | Start async website crawl |
| `anycrawl_crawl_status` | Check crawl progress |
| `anycrawl_crawl_results` | Get crawled pages |
| `anycrawl_search_and_scrape` | Search + auto-scrape top results |

## Docs

Full documentation in [SKILL.md](./SKILL.md)

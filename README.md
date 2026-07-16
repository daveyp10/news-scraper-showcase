# News Scraper — Showcase

A working demo of a Python news scraper: give it a list of article URLs, it returns
clean, structured data — ready for a data pipeline.

## What it extracts

For every article URL:

- Headline
- Full body text
- Author byline (when the source publishes one)
- Publication date
- Source URL

## What it handles

- Loops through any list of article URLs automatically
- Respects each site's `robots.txt` before fetching
- Rotates user agents, with optional proxy rotation to avoid blocks
- Random delay between requests
- Retries on timeout; logs anything that fails so it can be rerun
- Falls back to a headless-browser render for JavaScript-heavy pages
- Exports to CSV and JSON
- New sites are added without touching the core scraping logic

## Sample output

[`sample_preview.json`](./sample_preview.json) — 5 of the 54 articles from a real run
against AP News and NPR (article bodies truncated here; full text is included in the
delivered output). All 54 articles came back with headline, body, and date populated.

## Get the full script

This repo is a preview, not the deliverable — the working scraper (`main.py`),
site configuration, and full sample dataset (54+ articles, CSV + JSON, README covering
setup/config/extending to new sites) are provided to clients directly.

Interested in the full script or a custom version for your own sites? Reach out.

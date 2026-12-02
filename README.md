# SneakerCompare — Multi-Marketplace Sneaker Price Aggregator

A full-stack sneaker price comparison platform that concurrently queries live resale marketplaces, filters for verified brand-new in-stock inventory, and provides persistent user accounts with search history and saved favorites.

## Team & Roles
* **Yunzhe Yu** — Backend Architecture, Async Scraping Engine, SQLite Persistence, DevOps & Automated Testing
* **Disha** — Frontend UI/UX Architecture & Responsive Design System
* **Anurag Reddy Alla** — Business Analysis, Requirements, Market Rules & Documentation

## Architecture & Tech Stack
* **Backend API:** Python 3.11, Flask (`flask[async]`, `asgiref`), `flask-cors`
* **Scraping & Concurrency:** `asyncio`, `curl_cffi` (Chrome TLS fingerprint impersonation)
* **Database & Auth:** SQLite (`sneaker_compare.db`), salted password hashing (`werkzeug.security`), 64-char bearer tokens
* **Frontend:** HTML5, CSS3 (`Clash Display` / `Satoshi`), Vanilla JavaScript (`Fetch API`, `AbortController`)
* **Testing:** `pytest`, `unittest.mock` (`AsyncMock`), isolated `tmp_path` SQLite fixtures

## Supported Marketplaces & Failover Policy
* **GOAT:** Algolia `product_variants_v2` index + `buy_bar_data` filtered strictly for `new_no_defects`, `good_condition` boxes, and active US sizes.
* **Stadium Goods:** Shopify `/search/suggest.json` + live product variant manifest parsing.
* **Flight Club:** Canonical slug mapping + `application/ld+json` structured offer extraction.
* **StockX Failover:** StockX enforces PerimeterX client-side JS challenges. Per project data-integrity rules, blocked requests are cleanly suppressed rather than displaying unverified fallback estimates or 404 links.

## Local Setup & Running the App

1. **Clone the repository and create a virtual environment:**
   ```bash
   git clone [https://github.com/EzioA666/SDLC.git](https://github.com/EzioA666/SDLC.git)
   cd SDLC
   python3 -m venv .venv
   source .venv/bin/activate
# How to Scrape Amazon Product Data With Python (2026 Edition)

> This repository intentionally keeps the structure **minimal**: a single `README.md` and an `images/` folder.  
> All code examples and explanations live in this file.  
> The examples were tested around **2026‑02‑25**, but Amazon’s HTML and anti‑bot measures change frequently, so treat this as a starting point, not a guaranteed long‑term solution.

This guide is split into two parts, with a strong focus on the **free how‑to tutorial**:

- **Part 1 (≈80%) – 100% free, manual scraping approach (teaching first)** using `requests + BeautifulSoup + lxml + pandas`.  
  We build a script that can fetch **title, rating, price, image URL, description**, and multiple products from listing pages, then export them to CSV.
- **Part 2 (≈20%) – Optional easier approach with [Thordata](https://www.thordata.com/?ls=github&lk=flora-thordata)** using [Thordata’s Web Scraper API](https://www.thordata.com/products/web-scraper?op=flora&from=github) & Python SDK, where IP rotation, retries, and HTML parsing are handled in the cloud and you receive clean JSON.

If you just want the final full script, jump to:

- [🎯 Final manual scraper script](#-final-manual-scraper-script)
- [🚀 Easier solution with Thordata](#-easier-solution-with-thordata)

---

## Contents

- [Setup](#setup)
  - [Create a virtual environment](#create-a-virtual-environment)
  - [Install dependencies](#install-dependencies)
- [Free manual scraping approach (Requests + BeautifulSoup)](#free-manual-scraping-approach-requests--beautifulsoup)
  - [1. First request will likely be blocked – why?](#1-first-request-will-likely-be-blocked--why)
  - [2. Sending browser-like headers](#2-sending-browser-like-headers)
  - [3. Extracting product details (title/price/rating/image/description)](#3-extracting-product-details-titlepriceratingimagedescription)
  - [4. Parsing product listing pages (search / category)](#4-parsing-product-listing-pages-search--category)
  - [5. Handling pagination](#5-handling-pagination)
  - [6. Exporting to CSV](#6-exporting-to-csv)
  - [7. Adding basic retry and random delays](#7-adding-basic-retry-and-random-delays)
  - [🎯 Final manual scraper script](#-final-manual-scraper-script)
- [Legal and compliance notice](#legal-and-compliance-notice)
- [🚀 Easier solution with Thordata](#-easier-solution-with-thordata)
  - [1. Installation and authentication](#1-installation-and-authentication)
  - [2. Example 1: Get product details by ASIN](#2-example-1-get-product-details-by-asin)
  - [3. Example 2: Search products by keyword](#3-example-2-search-products-by-keyword)
  - [4. Example 3: Reviews and seller information](#4-example-3-reviews-and-seller-information)
  - [5. Manual vs. Thordata comparison](#5-manual-vs-thordata-comparison)
- [Related Thordata projects](#related-thordata-projects)

---

## Part 0 – Setup

### Create a virtual environment

**macOS / Linux:**

```bash
python3 -m venv .env
source .env/bin/activate
```

**Windows:**

```bash
python -m venv .env
.env\Scripts\activate
```

> Tip: it's a good idea to create a dedicated folder for this tutorial:
>
> ```bash
> mkdir amazon-tutorial && cd amazon-tutorial
> ```

### Install dependencies

We only use a few common free libraries:

```bash
pip install requests beautifulsoup4 lxml pandas
```

Quick sanity check:

```bash
python -c "import requests, bs4, lxml, pandas; print('ok')"
```

---

## Part 1 – Free manual scraping approach (Requests + BeautifulSoup)

This part focuses on **how you would scrape Amazon manually** with nothing but free Python libraries.  
It is intentionally explicit and “low‑level” so you can see all the moving parts.

### 1. First request will likely be blocked – why?

Create a file `amazon_manual.py` with the simplest possible request:

```python
import requests

url = "https://www.amazon.com/dp/B098FKXT8L"
resp = requests.get(url)

print(resp.status_code)
print(resp.text[:500])
```

Run it:

```bash
python amazon_manual.py
```

Common results:

- HTTP status is `503`, `403`, `302`, etc.
- The response body may contain text like:

```text
To discuss automated access to Amazon data, please contact api-services-support@amazon.com.
```

This happens because:

- Amazon can tell this is a “script” request, not a real browser.
- No typical browser headers / cookies / language information are sent.

### 2. Sending browser-like headers

Open a real browser (Chrome / Edge) and:

1. Press `F12` to open DevTools.
2. Open the **Network** tab.
3. Refresh any Amazon product page.
4. Click the main document request and inspect **Headers**.

Copy at least:

- `User-Agent`
- `Accept-Language`
- `Accept`
- `Referer`

Now add them to your script:

```python
import requests

url = "https://www.amazon.com/dp/B098FKXT8L"

HEADERS = {
    "User-Agent": (
        "Mozilla/5.0 (Windows NT 10.0; Win64; x64) "
        "AppleWebKit/537.36 (KHTML, like Gecko) "
        "Chrome/121.0.0.0 Safari/537.36"
    ),
    "Accept-Language": "en-US,en;q=0.9",
    "Accept": (
        "text/html,application/xhtml+xml,application/xml;q=0.9,"
        "image/avif,image/webp,image/apng,*/*;q=0.8"
    ),
    "Referer": "https://www.google.com/",
}

resp = requests.get(url, headers=HEADERS, timeout=30)
print(resp.status_code)
print(resp.text[:500])
```

At this point:

- If you are on a residential IP (or at least not a heavily abused datacenter IP) and your frequency is low, you often get the **real product HTML**.
- If you still see 503/403 or bot pages, try:
  - Changing User‑Agent;
  - Switching network (e.g., phone hotspot);
  - Reducing request frequency.

> ⚠️ Pure header spoofing is only viable for **small‑scale, low‑frequency experiments**.  
> For anything serious or large‑scale, use a dedicated scraping solution (see the Thordata section below).

### 3. Extracting product details (title/price/rating/image/description)

Use DevTools Elements panel to inspect the product page and copy CSS selectors.

Around early 2026, common selectors (these may change over time) are:

- Title: `#productTitle`
- Price: `span.a-offscreen` (you may need to filter to the correct one)
- Rating: `#acrPopover` `title` attribute (e.g. `"4.6 out of 5 stars"`)
- Main image: `#landingImage` `src`
- Description: `#productDescription` text (some categories also use A+ content blocks)

We can parse these fields with `BeautifulSoup`:

```python
from bs4 import BeautifulSoup
import requests

HEADERS = {
    "User-Agent": (
        "Mozilla/5.0 (Windows NT 10.0; Win64; x64) "
        "AppleWebKit/537.36 (KHTML, like Gecko) "
        "Chrome/121.0.0.0 Safari/537.36"
    ),
    "Accept-Language": "en-US,en;q=0.9",
}


def get_product_info(url: str) -> dict | None:
    """Fetch basic product details from a single product page."""
    resp = requests.get(url, headers=HEADERS, timeout=30)
    if resp.status_code != 200:
        print(f"[WARN] HTTP {resp.status_code} for {url}")
        return None

    soup = BeautifulSoup(resp.text, "lxml")

    # Title
    title_el = soup.select_one("#productTitle")
    title = title_el.get_text(strip=True) if title_el else None

    # Price – prefer the main buy-box price, then fall back to any visible price
    price_el = soup.select_one('span.a-price[data-a-color=\"price\"] span.a-offscreen')
    if not price_el:
        for cand in soup.select(\"span.a-offscreen\"):
            parent_classes = \" \".join(cand.parent.get(\"class\", []))
            if \"a-text-price\" in parent_classes:  # likely a strikethrough/list price
                continue
            price_el = cand
            break
    price = price_el.get_text(strip=True) if price_el else None

    # Rating
    rating_el = soup.select_one(\"#acrPopover\")
    rating_text = rating_el.get(\"title\") if rating_el else None
    rating = (
        rating_text.replace(\"out of 5 stars\", \"\").strip()
        if rating_text
        else None
    )

    # Main image
    img_el = soup.select_one(\"#landingImage\")
    image = img_el.get(\"src\") if img_el else None

    # Description – try the long description, fall back to feature bullets
    desc_el = soup.select_one(\"#productDescription\")
    description = desc_el.get_text(strip=True) if desc_el else None
    if not description:
        bullet_spans = soup.select(\"#feature-bullets ul li span\")
        bullets = [b.get_text(strip=True) for b in bullet_spans if b.get_text(strip=True)]
        if bullets:
            description = \" \".join(bullets)

    return {
        "title": title,
        "price": price,
        "rating": rating,
        "image": image,
        "description": description,
        "url": url,
    }


if __name__ == "__main__":
    test_url = "https://www.amazon.com/dp/B098FKXT8L"
    info = get_product_info(test_url)
    print(info)
```

If you see a dictionary printed with title / price / rating, the **product‑detail parsing is working**.

### 4. Parsing product listing pages (search / category)

Search and category result pages usually contain many products, each within a `div` that has a `data-asin` attribute, with the clickable title in a normal product link (`a.a-link-normal.s-link-style.a-text-normal`).

Typical selector:

```css
[data-asin][data-component-type="s-search-result"] a.a-link-normal.s-link-style.a-text-normal
```

Example:

```python
from urllib.parse import urljoin
from bs4 import BeautifulSoup
import requests

HEADERS = {
    "User-Agent": (
        "Mozilla/5.0 (Windows NT 10.0; Win64; x64) "
        "AppleWebKit/537.36 (KHTML, like Gecko) "
        "Chrome/121.0.0.0 Safari/537.36"
    ),
    "Accept-Language": "en-US,en;q=0.9",
}


def parse_listing(listing_url: str) -> list[dict]:
    """Parse a single listing page and fetch details for each product found."""
    resp = requests.get(listing_url, headers=HEADERS, timeout=30)
    print(f"[INFO] Listing status {resp.status_code} for {listing_url}")
    if resp.status_code != 200:
        return []

    soup = BeautifulSoup(resp.text, "lxml")
    # On some layouts Amazon uses grid cards, on others list view rows.
    # In both cases the main title link looks like:
    # <a class="a-link-normal ... s-link-style a-text-normal" href="...">...</a>
    link_elements = soup.select(
        '[data-asin][data-component-type="s-search-result"] '
        'a.a-link-normal.s-link-style.a-text-normal'
    )

    from time import sleep
    from random import uniform

    page_data: list[dict] = []
    visited: set[str] = set()

    for link in link_elements:
        href = link.get("href")
        if not href:
            continue
        full_url = urljoin(listing_url, href)
        if full_url in visited:
            continue
        visited.add(full_url)

        print(f"[INFO] Scraping product from {full_url[:120]}...")
        info = get_product_info(full_url)
        if info:
            page_data.append(info)

        # Important: throttle between products to reduce block risk
        sleep(uniform(2, 5))

    return page_data
```

> Many beginners only sleep between pages but hammer dozens of product pages in a row without any delay, which looks extremely suspicious to anti‑bot systems. Make sure you also sleep **between products**.

### 5. Handling pagination

The “Next” button is usually an `<a>` with class `s-pagination-next`:

```css
a.s-pagination-next
```

We can extend `parse_listing` to follow the next page link recursively:

```python
def parse_listing(listing_url: str, max_pages: int = 3, page_index: int = 1) -> list[dict]:
    # ... main body as before ...

    # page_data = [...]  # products for current page

    # Find next page
    next_btn = soup.select_one("a.s-pagination-next:not(.s-pagination-disabled)")
    if next_btn and page_index < max_pages:
        next_href = next_btn.get("href")
        if next_href:
            next_url = urljoin(listing_url, next_href)
            print(f"[INFO] Scraping next page: {next_url}")
            from time import sleep
            from random import uniform

            sleep(uniform(5, 10))  # longer wait between pages
            page_data += parse_listing(
                next_url,
                max_pages=max_pages,
                page_index=page_index + 1,
            )

    return page_data
```

Now you can start from a search URL and fetch multiple pages:

```python
if __name__ == "__main__":
    search_url = "https://www.amazon.com/s?k=bose&rh=n%3A12097479011&ref=nb_sb_noss"
    all_products = parse_listing(search_url, max_pages=2)
    print(f"Total products: {len(all_products)}")
```

### 6. Exporting to CSV

`pandas` makes exporting to CSV straightforward:

```python
import pandas as pd


def save_to_csv(products: list[dict], filename: str = "products.csv") -> None:
    if not products:
        print("[WARN] No products to save.")
        return
    df = pd.DataFrame(products)
    df.to_csv(filename, index=False)
    print(f"[INFO] Saved {len(products)} products to {filename}")
```

In your `main()`:

```python
def main():
    search_url = "https://www.amazon.com/s?k=bose&rh=n%3A12097479011&ref=nb_sb_noss"
    products = parse_listing(search_url, max_pages=2)
    save_to_csv(products, "bose_headphones.csv")


if __name__ == "__main__":
    main()
```

### 7. Adding basic retry and random delays

The biggest practical issues with manual scraping are **rate limiting** and **intermittent failures**.

Recommendations:

- Use a shared `requests.Session()` with a simple retry loop.
- Sleep randomly between **every** HTTP call, not just pages.
- Keep concurrency low (ideally single‑threaded for experiments).

Minimal retry wrapper:

```python
import random
from time import sleep

import requests

HEADERS = {...}  # same as before


session = requests.Session()


def safe_get(url: str, max_retries: int = 3) -> requests.Response | None:
    for attempt in range(1, max_retries + 1):
        try:
            resp = session.get(url, headers=HEADERS, timeout=30)
            if resp.status_code == 200:
                return resp
            print(f"[WARN] HTTP {resp.status_code} for {url}, attempt {attempt}")
        except requests.RequestException as e:
            print(f"[ERROR] Network error on {url}, attempt {attempt}: {e}")

        # Exponential backoff + random jitter
        sleep_time = random.uniform(2, 4) * attempt
        sleep(sleep_time)

    print(f"[ERROR] Failed to fetch {url} after {max_retries} attempts")
    return None
```

Then simply swap `requests.get` for `safe_get` in `get_product_info` and `parse_listing`.

---

### 🎯 Final manual scraper script

Below is a **complete** script that combines:

- Browser‑like headers
- Product detail parsing
- Listing page parsing
- Pagination
- Simple retry and random delays
- CSV export

> ⚠️ This script is designed for **low‑frequency, small‑scale experiments only**.  
> For production‑grade, large‑scale, and more stable scraping, use Thordata’s Scraper API instead.

```python
"""
amazon_manual_full.py

Minimal Amazon product scraper example using requests + BeautifulSoup
(tested conceptually around 2026‑02‑25 as a baseline).

Features:
- Start from a search URL
- Parse multiple listing pages
- Fetch title / price / rating / main image / description for each product
- Export data to CSV
"""

from __future__ import annotations

import random
from dataclasses import dataclass, asdict
from time import sleep
from urllib.parse import urljoin

import pandas as pd
import requests
from bs4 import BeautifulSoup


HEADERS = {
    "User-Agent": (
        "Mozilla/5.0 (Windows NT 10.0; Win64; x64) "
        "AppleWebKit/537.36 (KHTML, like Gecko) "
        "Chrome/121.0.0.0 Safari/537.36"
    ),
    "Accept-Language": "en-US,en;q=0.9",
    "Accept": (
        "text/html,application/xhtml+xml,application/xml;q=0.9,"
        "image/avif,image/webp,image/apng,*/*;q=0.8"
    ),
    "Referer": "https://www.google.com/",
}


session = requests.Session()


def safe_get(url: str, max_retries: int = 3) -> requests.Response | None:
    """GET wrapper with basic retry and random backoff."""
    for attempt in range(1, max_retries + 1):
        try:
            resp = session.get(url, headers=HEADERS, timeout=30)
            if resp.status_code == 200:
                return resp
            print(f"[WARN] HTTP {resp.status_code} for {url}, attempt {attempt}")
        except requests.RequestException as e:
            print(f"[ERROR] Network error on {url}, attempt {attempt}: {e}")

        sleep_time = random.uniform(2, 4) * attempt
        print(f"[INFO] Sleep {sleep_time:.1f}s before retry...")
        sleep(sleep_time)

    print(f"[ERROR] Failed to fetch {url} after {max_retries} attempts")
    return None


@dataclass
class Product:
    title: str | None
    price: str | None
    rating: str | None
    image: str | None
    description: str | None
    url: str


def parse_product(url: str) -> Product | None:
    resp = safe_get(url)
    if not resp:
        return None

    soup = BeautifulSoup(resp.text, "lxml")

    # Title
    title_el = soup.select_one("#productTitle")
    title = title_el.get_text(strip=True) if title_el else None

    # Price – prefer the main buy-box price, then fall back to any visible price
    price_el = soup.select_one('span.a-price[data-a-color="price"] span.a-offscreen')
    if not price_el:
        for cand in soup.select("span.a-offscreen"):
            parent_classes = " ".join(cand.parent.get("class", []))
            if "a-text-price" in parent_classes:
                continue
            price_el = cand
            break
    price = price_el.get_text(strip=True) if price_el else None

    # Rating
    rating_el = soup.select_one("#acrPopover")
    rating_text = rating_el.get("title") if rating_el else None
    rating = (
        rating_text.replace("out of 5 stars", "").strip()
        if rating_text
        else None
    )

    # Main image
    img_el = soup.select_one("#landingImage")
    image = img_el.get("src") if img_el else None

    # Description – try the long description, fall back to feature bullets
    desc_el = soup.select_one("#productDescription")
    description = desc_el.get_text(strip=True) if desc_el else None
    if not description:
        bullet_spans = soup.select("#feature-bullets ul li span")
        bullets = [b.get_text(strip=True) for b in bullet_spans if b.get_text(strip=True)]
        if bullets:
            description = " ".join(bullets)

    return Product(
        title=title,
        price=price,
        rating=rating,
        image=image,
        description=description,
        url=url,
    )


def parse_listing(listing_url: str, max_pages: int = 2) -> list[Product]:
    visited: set[str] = set()
    results: list[Product] = []

    def _parse(url: str, page_idx: int) -> None:
        print(f"[INFO] Listing page {page_idx}: {url}")
        resp = safe_get(url)
        if not resp:
            return

        soup = BeautifulSoup(resp.text, "lxml")

        # Rough check for bot/blocked pages
        body_text = soup.get_text(" ", strip=True)
        if "api-services-support@amazon.com" in body_text or "To discuss automated access to Amazon data" in body_text:
            print("[WARN] This listing page looks like a bot-protection page, no products will be parsed.")

        # Grid and list layouts both use this style for the main title link
        links = soup.select(
            '[data-asin][data-component-type="s-search-result"] '
            'a.a-link-normal.s-link-style.a-text-normal'
        )
        print(f"[INFO] Found {len(links)} candidate product links on this page.")

        # If nothing matched, dump a debug HTML snapshot
        if not links:
            debug_name = f"debug_listing_page_{page_idx}.html"
            try:
                with open(debug_name, "w", encoding="utf-8") as f:
                    f.write(resp.text)
                print(f"[INFO] Saved debug HTML to {debug_name}")
            except Exception as e:
                print(f"[WARN] Failed to save debug HTML: {e}")

        for link in links:
            href = link.get("href")
            if not href:
                continue
            full_url = urljoin(url, href)
            if full_url in visited:
                continue
            visited.add(full_url)

            print(f"[INFO]  -> Scraping product {full_url[:120]}")
            prod = parse_product(full_url)
            if prod:
                results.append(prod)

            sleep(random.uniform(2, 5))

        # Pagination
        if page_idx >= max_pages:
            return
        nxt = soup.select_one("a.s-pagination-next:not(.s-pagination-disabled)")
        if not nxt:
            return
        href = nxt.get("href")
        if not href:
            return
        next_url = urljoin(url, href)
        print(f"[INFO] Going to next page: {next_url}")
        sleep(random.uniform(5, 10))
        _parse(next_url, page_idx + 1)

    _parse(listing_url, 1)
    return results


def save_products(products: list[Product], filename: str = "products.csv") -> None:
    if not products:
        print("[WARN] No products to save.")
        return
    df = pd.DataFrame([asdict(p) for p in products])
    df.to_csv(filename, index=False)
    print(f"[INFO] Saved {len(products)} products to {filename}")


def main() -> None:
    search_url = "https://www.amazon.com/s?k=bose&rh=n%3A12097479011&ref=nb_sb_noss"
    products = parse_listing(search_url, max_pages=1)
    save_products(products, "bose_headphones.csv")


if __name__ == "__main__":
    main()
```

---

## Legal and compliance notice

- The code in this repository is for **technical learning and research only**.
- Always respect the target website’s **Terms of Service** and applicable laws.
- Keep your scraping frequency low, use appropriate `User-Agent` and `Accept-Language` headers, and avoid putting excessive load on the target site.
- For commercial, large‑scale, or mission‑critical use cases, strongly consider using a compliant, specialized scraping service (such as Thordata’s Scraper API).

---

## Part 2 – 🚀 Easier solution with Thordata (optional)

The manual approach above has several inherent drawbacks:

- Easy to get blocked: you must manage IPs, headers, cookies, and request rates yourself.
- Fragile parsing: a single HTML change can break your selectors.
- Hard to extend: supporting multiple regions, complex filters, reviews, and sellers requires a lot of custom code.

Thordata hides most of this complexity behind a **Web Scraper API** and **Python SDK**.  
You send scraping parameters (ASINs, URLs, keywords, etc.), wait a short time, and receive **clean JSON**.

Existing local repositories you can refer to:

- Amazon scraper example (local): `/d:/Thordata_Work/amazon-product-scraper-python`
- Thordata Python SDK (local): `/d:/Thordata_Work/thordata-python-sdk`

> ⚠️ The examples below are based on the Thordata Python SDK and Amazon scraping spiders available around **2026‑02‑25**. APIs may evolve over time; always check the official Thordata documentation and SDK for the latest details.

### 1. Installation and authentication

**Install the SDK:**

```bash
pip install thordata
```

**Configure credentials (recommended):**

Create a `.env` file in your project (or use system environment variables):

```ini
THORDATA_SCRAPER_TOKEN=your_scraper_token
THORDATA_PUBLIC_TOKEN=your_public_token
THORDATA_PUBLIC_KEY=your_public_key
```

You can reuse the `.env.example` format from `amazon-product-scraper-python`.

### 2. Example 1: Get product details by ASIN

With the manual approach we had to:

- Construct headers;
- Fetch HTML;
- Extract fields via CSS selectors;
- Handle 503/403 and other anti‑bot issues;
- Maintain parsing logic.

With Thordata, you only need to say “I want the details for this ASIN”:

```python
"""
Example: use Thordata to fetch product details by ASIN.
"""

import os
import requests
from dotenv import load_dotenv
from thordata import ThordataClient


load_dotenv()


def scrape_product_by_asin(asin: str) -> dict:
    client = ThordataClient(
        scraper_token=os.getenv("THORDATA_SCRAPER_TOKEN"),
        public_token=os.getenv("THORDATA_PUBLIC_TOKEN"),
        public_key=os.getenv("THORDATA_PUBLIC_KEY"),
    )

    # spider_id and spider_name correspond to your Thordata configuration
    result_url = client.run_task(
        file_name=f"amazon_product_{asin}",
        spider_id="amazon_product_by-asin",
        spider_name="amazon.com",
        parameters={"asin": asin},
        max_wait=600,
        initial_poll_interval=3,
    )

    # SDK returns a URL to the result file; just download the JSON
    resp = requests.get(result_url, timeout=60)
    resp.raise_for_status()
    return resp.json()


if __name__ == "__main__":
    asin = "B0BZYCJK89"
    data = scrape_product_by_asin(asin)
    from pprint import pprint

    # Pretty-print only a few key fields from the first (and only) product object
    product = data[0] if isinstance(data, list) and data else data
    pprint(
        {
            "title": product.get("title"),
            "asin": product.get("asin"),
            "final_price": product.get("final_price"),
            "currency": product.get("currency"),
            "rating": product.get("rating"),
            "reviews_count": product.get("reviews_count"),
            "categories": product.get("categories"),
        }
    )
```

If your credentials are set correctly and your network can reach Thordata, you should see a compact JSON snippet similar to:

```json
[
  {
    "title": "Owala FreeSip Insulated Stainless Steel Water Bottle with Straw, BPA-Free Sports Water Bottle, Great for Travel, 24 Oz, Denim",
    "asin": "B0BZYCJK89",
    "final_price": 29.99,
    "currency": "USD",
    "rating": 4.7,
    "reviews_count": 110537,
    "categories": [
      "Home & Kitchen",
      "Kitchen & Dining",
      "Storage & Organization",
      "Thermoses",
      "Insulated Beverage Containers",
      "Thermoses"
    ]
  }
]
```

You no longer need to:

- Maintain complex request headers;
- Fight with IP blocks, captchas, and 503 responses;
- Write or update parsing logic for every HTML change.

### 3. Example 2: Search products by keyword

The `amazon-product-scraper-python` repository already supports a CLI like:

```bash
git clone https://github.com/Thordata/amazon-product-scraper-python.git
cd amazon-product-scraper-python
pip install -r requirements.txt

python main.py product keywords "Apple Watch" --page-turning 2 --lowest-price 1 --highest-price 1000
```

If you prefer to call the SDK directly in your own project (for spider `amazon_product_by-keywords`):

```python
import os
import requests
from dotenv import load_dotenv
from thordata import ThordataClient


load_dotenv()


def search_products_by_keywords(keyword: str, page_turning: int = 1) -> list[dict]:
    client = ThordataClient(
        scraper_token=os.getenv("THORDATA_SCRAPER_TOKEN"),
        public_token=os.getenv("THORDATA_PUBLIC_TOKEN"),
        public_key=os.getenv("THORDATA_PUBLIC_KEY"),
    )

    params = {
        "keyword": keyword,
        "page_turning": str(page_turning),
    }

    result_url = client.run_task(
        file_name=f"amazon_keywords_{keyword}",
        spider_id="amazon_product_by-keywords",
        spider_name="amazon.com",
        parameters=params,
        max_wait=600,
        initial_poll_interval=3,
    )

    resp = requests.get(result_url, timeout=60)
    resp.raise_for_status()
    data = resp.json()
    # Typically this is a list of product objects
    return data
```

On top of this you can easily:

- Filter by price;
- Filter by brand;
- Restrict categories;
- Save results into databases or BI tools.

### 4. Example 3: Reviews and seller information

The `amazon-product-scraper-python` repo also includes spiders such as:

- Product reviews: `amazon_comment_by-url` (configured as `reviews_by_url`)
- Seller information: `amazon_seller_by-url`

Usage is similar:

```python
def scrape_reviews(client: ThordataClient, product_url: str) -> dict:
    result_url = client.run_task(
        file_name="amazon_reviews",
        spider_id="amazon_comment_by-url",
        spider_name="amazon.com",
        parameters={"url": product_url},
        max_wait=600,
        initial_poll_interval=3,
    )
    resp = requests.get(result_url, timeout=60)
    resp.raise_for_status()
    return resp.json()


def scrape_seller(client: ThordataClient, seller_url: str) -> dict:
    result_url = client.run_task(
        file_name="amazon_seller",
        spider_id="amazon_seller_by-url",
        spider_name="amazon.com",
        parameters={"url": seller_url},
        max_wait=600,
        initial_poll_interval=3,
    )
    resp = requests.get(result_url, timeout=60)
    resp.raise_for_status()
    return resp.json()
```

### 5. Manual vs. Thordata comparison

| Aspect              | Manual free approach (this README, first 80%)            | Thordata Scraper API approach                                            |
|---------------------|----------------------------------------------------------|---------------------------------------------------------------------------|
| Anti‑bot handling   | Depends on your IP, headers, timing strategy             | IP pool, retries, rate limiting, and anti‑bot handling are built in      |
| Parsing maintenance | HTML change ⇒ you update selectors and parsing logic     | Thordata maintains the parsers; you keep consuming stable JSON           |
| Dev effort          | You write requests, retries, parsing, and export logic   | You focus on “what to fetch” and “how to use the JSON”                   |
| Learning value      | High – you learn HTTP, HTML structure, anti‑bot basics   | Medium – focuses on real‑world, production‑like usage                    |
| Best use cases      | Small experiments, personal learning                     | Commercial use, large‑scale scraping, stability and compliance required  |

A common workflow is:

1. **Prototype quickly** with the manual scripts in this README to confirm the fields you care about.
2. Once you’re confident in your data model, **switch to Thordata’s Scraper API** for reliable, large‑scale collection.
3. For more advanced use cases, study the official Thordata GitHub repositories such as `thordata-python-sdk` and the Amazon scraper examples.

---

## Related Thordata resources

- **Thordata GitHub organization**: [`github.com/Thordata`](https://github.com/Thordata)
- **Python SDK**: [`thordata-python-sdk`](https://github.com/Thordata/thordata-python-sdk)
- **Amazon product scraper (official example)**: [`amazon-product-scraper-python`](https://github.com/Thordata/amazon-product-scraper-python)
- **Amazon Scraper API product page**: [`thordata.com/products/web-scraper/amazon`](https://www.thordata.com/products/web-scraper/amazon)
- These resources include additional examples, documentation, and product details that show more advanced and up‑to‑date usage patterns for Amazon and other web data sources.



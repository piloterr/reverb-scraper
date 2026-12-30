<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=reverb-scraper"><img src="images/banner.png" alt="Reverb Scraper API by Piloterr – scrape Reverb data as JSON" width="100%"></a>
</p>

# Reverb Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=reverb-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr Reverb Scraper API** lets you extract public data from Reverb as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **Reverb Product API** — Get one Reverb listing from its URL or id: price, condition, year, finish, photos, description, shop and stock as structured JSON.
- **Reverb Search API** — Search Reverb music gear listings by keyword: title, make, model, year, price, condition, photo, shop and pagination.

Use it for price monitoring, assortment tracking, competitor analysis, product research or catalog enrichment.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [Reverb Product API](#reverb-product-api) | `/v2/reverb/product` | 200 | Get one Reverb listing from its URL or id |
| [Reverb Search API](#reverb-search-api) | `/v2/reverb/search` | 200 | Search Reverb music gear listings by keyword |

## Table of contents

- [How it works](#how-it-works)
- [Reverb Product API](#reverb-product-api)
- [Reverb Search API](#reverb-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=reverb-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## Reverb Product API

Get one Reverb listing from its URL or id: price, condition, year, finish, photos, description, shop and stock as structured JSON.

`GET | POST https://api.piloterr.com/v2/reverb/product` · **200 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Reverb listing URL or numeric listing id. |
| `return_page_source` | boolean | — | When `true`, return the raw HTML page source as `{"result": "..."}` instead of structured JSON. Defaults to `false`. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/reverb/product",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "96933467",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type ReverbProduct = {
  url?: string;
  make?: string;
  shop?: {
    name?: string;
    slug?: unknown;
    shop_id?: string;
    location?: unknown;
    feedback_percentage?: unknown;
  };
  year?: number;
  model?: string;
  price?: number;
  state?: string;
  title?: string;
  finish?: string;
  images?: string[];
  currency?: string;
  condition?: string;
  image_url?: string;
  inventory?: number;
  listing_id?: string;
  description?: string;
  price_display?: string;
  offers_enabled?: boolean;
};

const params = new URLSearchParams({
  "query": "96933467",
});

const response = await fetch(`https://api.piloterr.com/v2/reverb/product?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as ReverbProduct;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/reverb/product
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "96933467"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "url": "https://reverb.com/item/105280600",
  "make": "Fender",
  "shop": {
    "name": "The Bonfires Vintage",
    "slug": null,
    "shop_id": "24133",
    "location": null,
    "feedback_percentage": null
  },
  "year": 1972,
  "model": "Telecaster precision bass",
  "price": 4995,
  "state": "Live",
  "title": "Fender Telecaster precision bass 1972 - Maple original vintage USA tele",
  "finish": "Maple",
  "images": [
    "https://rvb-img.reverb.com/i/s--le_VKUEn--/quality=medium-low,height=800,width=800,fit=contain/ea805a14-8c4a-40e5-9337-c6d539627843.jpeg",
    "https://rvb-img.reverb.com/i/s--5dukgwp2--/quality=medium-low,height=800,width=800,fit=contain/fdf0843c-09cf-4029-8374-c28f1fe8e979.jpeg"
  ],
  "currency": "USD",
  "condition": "Good",
  "image_url": "https://rvb-img.reverb.com/i/s--le_VKUEn--/quality=medium-low,height=800,width=800,fit=contain/ea805a14-8c4a-40e5-9337-c6d539627843.jpeg",
  "inventory": 1,
  "listing_id": "105280600",
  "description": "<p>Worldwide Shipping!</p><p>Original vintage 1972 Fender telecaster bass, complete with original case!</p><p>Killer playing 100% origina…",
  "price_display": "$4,995",
  "offers_enabled": true
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `url` | string | Listing URL |
| `make` | string | Brand |
| `shop` | object | Seller shop |
| `shop.name` | string |  |
| `shop.slug` | null |  |
| `shop.shop_id` | string |  |
| `shop.location` | null |  |
| `shop.feedback_percentage` | null |  |
| `year` | integer | Year of the instrument |
| `model` | string | Model |
| `price` | integer | Price |
| `state` | string | Listing state |
| `title` | string | Listing title |
| `finish` | string | Finish or colour |
| `images` | string[] | All photos |
| `currency` | string | Currency code |
| `condition` | string | Item condition |
| `image_url` | string | Main photo |
| `inventory` | integer | Units left |
| `listing_id` | string | Reverb listing id |
| `description` | string | Seller description in HTML |
| `price_display` | string | Formatted price |
| `offers_enabled` | boolean | Whether offers are accepted |

## Reverb Search API

Search Reverb music gear listings by keyword: title, make, model, year, price, condition, photo, shop and pagination.

`GET | POST https://api.piloterr.com/v2/reverb/search` · **200 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Search keyword, a query=keyword string, or a Reverb marketplace or shop URL. Only the keyword and page number of a keyword search are applied, other filters are ignored. |
| `page` | number | — | Page number, starting at 1. Defaults to the page of the URL, else 1. |
| `return_page_source` | boolean | — | When true, return the HTML of the search page in a result field instead of parsed data. Defaults to false. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/reverb/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "guitar",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type ReverbSearch = {
  results?: {
    url?: string;
    make?: string;
    shop?: {
      name?: string;
      slug?: string;
      shop_id?: string;
      location?: unknown;
      feedback_percentage?: unknown;
    };
    year?: number;
    model?: string;
    price?: number;
    state?: string;
    title?: string;
    finish?: string;
    currency?: string;
    condition?: string;
    image_url?: string;
    inventory?: number;
    listing_id?: string;
    price_display?: string;
    offers_enabled?: boolean;
  }[];
  pagination?: {
    next?: string;
    page?: number;
    per_page?: number;
    total_pages?: number;
    total_results?: number;
  };
};

const params = new URLSearchParams({
  "query": "guitar",
});

const response = await fetch(`https://api.piloterr.com/v2/reverb/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as ReverbSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/reverb/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "guitar"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "url": "https://reverb.com/item/104301484",
      "make": "Gibson",
      "shop": {
        "name": "Six String Brokerage LLC",
        "slug": "six-string-brokerage-llc",
        "shop_id": "127669",
        "location": null,
        "feedback_percentage": null
      },
      "year": 2007,
      "model": "Guitar of the week Les Paul Classic Antique",
      "price": 2299,
      "state": "Live",
      "title": "2007 Gibson Guitar of the week Les Paul Classic Antique Faded Cherry",
      "finish": "Faded Cherry",
      "currency": "USD",
      "condition": "Very Good",
      "image_url": "https://rvb-img.reverb.com/i/s--SCn7pqHd--/quality=medium-low,height=800,width=800,fit=contain/85ba9c44-b41e-4a44-8c23-99f1c9c8535e.jpg",
      "inventory": 1,
      "listing_id": "104301484",
      "price_display": "$2,299",
      "offers_enabled": true
    }
  ],
  "pagination": {
    "next": "https://reverb.com/marketplace?query=guitar&page=2",
    "page": 1,
    "per_page": 24,
    "total_pages": 50,
    "total_results": 812450
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] | Listings: listing_id, title, url, make, model, year, finish, price, price_display, currency, condition, state, image_url, offers_enabled, inventory, shop. |
| `results[].url` | string |  |
| `results[].make` | string |  |
| `results[].shop` | object |  |
| `results[].year` | integer |  |
| `results[].model` | string |  |
| `results[].price` | integer |  |
| `results[].state` | string |  |
| `results[].title` | string |  |
| `results[].finish` | string |  |
| `results[].currency` | string |  |
| `results[].condition` | string |  |
| `results[].image_url` | string |  |
| `results[].inventory` | integer |  |
| `results[].listing_id` | string |  |
| `results[].price_display` | string |  |
| `results[].offers_enabled` | boolean |  |
| `pagination` | object | page, per_page, total_results, total_pages and next (URL of the next page, or null). |
| `pagination.next` | string |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | integer |  |
| `pagination.total_results` | integer |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Product | Search |
|---|---|---|
| cURL (Bash) | [`product`](examples/curl/product.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`product`](examples/php/product.php) | [`search`](examples/php/search.php) |
| C# | [`product`](examples/csharp/Product.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`product`](examples/go/product.go) | [`search`](examples/go/search.go) |
| Java | [`product`](examples/java/ProductExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`product`](examples/ruby/product.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`product`](examples/nodejs/product.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Price monitoring** — Track prices, promotions and availability over time to react to competitors.
- **Assortment & catalog tracking** — Follow new products, delisted items and category changes.
- **Competitor analysis** — Benchmark ranges, brands and positioning across retailers.
- **Product research** — Spot best-sellers and trends from search results.
- **Catalog enrichment** — Pull titles, images and attributes into your PIM or marketplace listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — Reverb plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=reverb-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape Reverb?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/reverb/product` **200**, `/v2/reverb/search` **200**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=reverb-scraper) for plans.

### What data does the Reverb API return?

Each endpoint returns structured JSON: **Reverb Product** — `url`, `make`, `shop`, `shop.name`, `shop.slug`, `shop.shop_id`; **Reverb Search** — `results[]`, `results[].url`, `results[].make`, `results[].shop`, `results[].year`, `results[].model`.

### How do I paginate Reverb results?

Use the `page` parameter and keep requesting while the response indicates more results.

### Can I get the raw HTML instead of JSON?

Yes. Set `return_page_source=true` and the response becomes `{"result": "..."}` with the page source.

### Which languages are supported?

Any language that can make an HTTP request. This README shows Python and TypeScript; the [`examples/`](examples) folder contains cURL, PHP, C#, Go, Java, Ruby and Node.js.

## Official SDKs

Use Piloterr from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@piloterr/sdk`](https://www.npmjs.com/package/@piloterr/sdk) | `npm install @piloterr/sdk` |
| Python | [`piloterr`](https://pypi.org/project/piloterr/) | `pip install piloterr` |
| Go | [`piloterr-go`](https://pkg.go.dev/github.com/piloterr/piloterr-go) | `go get github.com/piloterr/piloterr-go` |
| .NET | [`Piloterr`](https://www.nuget.org/packages/Piloterr) | `dotnet add package Piloterr` |
| Ruby | [`piloterr`](https://rubygems.org/gems/piloterr) | `gem install piloterr` |
| PHP | [`piloterr/sdk`](https://packagist.org/packages/piloterr/sdk) | `composer require piloterr/sdk` |
| Java | [`piloterr-java`](https://github.com/piloterr/piloterr-java) | build from source, see its README |
| CLI | [`@piloterr/cli`](https://www.npmjs.com/package/@piloterr/cli) | `npm install -g @piloterr/cli` |
| MCP server | [`@piloterr/mcp`](https://www.npmjs.com/package/@piloterr/mcp) | `npx -y @piloterr/mcp` |

## Related scrapers

- [About You Scraper API](https://github.com/piloterr/aboutyou-scraper)
- [Action Scraper API](https://github.com/piloterr/action-scraper)
- [Adidas Scraper API](https://github.com/piloterr/adidas-scraper)
- [Aeromotors Scraper API](https://github.com/piloterr/aeromotors-scraper)
- [Aldi Scraper API](https://github.com/piloterr/aldi-scraper)
- [Alibaba Scraper API](https://github.com/piloterr/alibaba-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=reverb-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=reverb-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=reverb-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=reverb-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>Reverb is a trademark of its respective owner. This repository is not affiliated with or endorsed by Reverb. Examples are released under the MIT license.</sub>

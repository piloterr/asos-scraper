<p align="center">
  <a href="https://www.piloterr.com"><img src="images/banner.png" alt="ASOS Scraper API by Piloterr – scrape ASOS data as JSON" width="100%"></a>
</p>

# ASOS Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr ASOS Scraper API** lets you extract public data from ASOS as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **ASOS Product API** — Read an ASOS product, including the selling price and sizes in stock.
- **ASOS Search API** — Search ASOS by keyword and return product cards with the current selling price.

Use it for price monitoring, assortment tracking, competitor analysis, product research or catalog enrichment.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [ASOS Product API](#asos-product-api) | `/v2/asos/product` | 100 | Read an ASOS product, including the selling price and sizes in stock. |
| [ASOS Search API](#asos-search-api) | `/v2/asos/search` | 100 | Search ASOS by keyword and return product cards with the current selling price. |

## Table of contents

- [How it works](#how-it-works)
- [ASOS Product API](#asos-product-api)
- [ASOS Search API](#asos-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## ASOS Product API

Read an ASOS product, including the selling price and sizes in stock.

`GET | POST https://api.piloterr.com/v2/asos/product` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | ASOS product URL (/prd/{id}) or a numeric product id. |
| `country` | string | — | Store used when query is a numeric id. fr (default), gb, uk, es, de, au, dk, it, nl, pl, us, se. A full URL keeps its own store. |
| `return_page_source` | boolean | — | Return the page HTML instead of the parsed product. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/asos/product",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://www.asos.com/fr/asos-design/asos-design-robe-courte-a-motif-fleuri-floque-avec-manches-evasees-noir/prd/209342097",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type AsosProduct = {
  sku?: string;
  url?: string;
  brand?: string;
  image?: string;
  price?: number;
  sizes?: {
    sku?: string;
    size?: string;
    is_in_stock?: boolean;
    is_low_in_stock?: boolean;
  }[];
  title?: string;
  colour?: string;
  images?: string[];
  country?: string;
  currency?: string;
  product_id?: number;
  description?: string;
  colour_way_id?: number;
  price_display?: string;
  compare_at_price?: unknown;
  product_group_id?: number;
};

const params = new URLSearchParams({
  "query": "https://www.asos.com/fr/asos-design/asos-design-robe-courte-a-motif-fleuri-floque-avec-manches-evasees-noir/prd/209342097",
});

const response = await fetch(`https://api.piloterr.com/v2/asos/product?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as AsosProduct;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/asos/product
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://www.asos.com/fr/asos-design/asos-design-robe-courte-a-motif-fleuri-floque-avec-manches-evasees-noir/prd/209342097"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "sku": "150530032",
  "url": "https://www.asos.com/fr/asos-design/asos-design-robe-courte-a-motif-fleuri-floque-avec-manches-evasees-noir/prd/209342097",
  "brand": "ASOS DESIGN",
  "image": "https://images.asos-media.com/products/asos-design-robe-courte-a-motif-fleuri-floque-avec-manches-evasees-noir/209342097-1-black",
  "price": 37.99,
  "sizes": [
    {
      "sku": "150530034",
      "size": "XS - EU 32-34",
      "is_in_stock": true,
      "is_low_in_stock": false
    },
    {
      "sku": "150530036",
      "size": "S - EU 36-38",
      "is_in_stock": true,
      "is_low_in_stock": false
    }
  ],
  "title": "ASOS DESIGN - Robe courte à motif fleuri floqué avec manches évasées - Noir",
  "colour": "Noir",
  "images": [
    "https://images.asos-media.com/products/asos-design-robe-courte-a-motif-fleuri-floque-avec-manches-evasees-noir/209342097-1-black",
    "https://images.asos-media.com/products/asos-design-robe-courte-a-motif-fleuri-floque-avec-manches-evasees-noir/209342097-2"
  ],
  "country": "fr",
  "currency": "EUR",
  "product_id": 209342097,
  "description": "Robes par ASOS DESIGN Encolure bateau Manches évasées Coupe classique",
  "colour_way_id": 209342103,
  "price_display": "37,99 €",
  "compare_at_price": null,
  "product_group_id": 210770058
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `sku` | string |  |
| `url` | string |  |
| `brand` | string |  |
| `image` | string |  |
| `price` | number |  |
| `sizes[]` | object[] |  |
| `sizes[].sku` | string |  |
| `sizes[].size` | string |  |
| `sizes[].is_in_stock` | boolean |  |
| `sizes[].is_low_in_stock` | boolean |  |
| `title` | string |  |
| `colour` | string |  |
| `images` | string[] |  |
| `country` | string |  |
| `currency` | string |  |
| `product_id` | integer |  |
| `description` | string |  |
| `colour_way_id` | integer |  |
| `price_display` | string |  |
| `compare_at_price` | null |  |
| `product_group_id` | integer |  |

## ASOS Search API

Search ASOS by keyword and return product cards with the current selling price.

`GET | POST https://api.piloterr.com/v2/asos/search` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Keyword or an ASOS search URL. |
| `country` | string | — | Store. fr (default), es, de, au, dk, it, nl, pl, us, se. gb and uk are the UK store with no path prefix. |
| `page` | number | — | Page number, starting at 1. Overrides the page already present in a search URL. |
| `return_page_source` | boolean | — | Return the page HTML instead of the parsed search. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/asos/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "robe",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type AsosSearch = {
  results?: {
    url?: string;
    image?: string;
    price?: number;
    title?: string;
    currency?: string;
    product_id?: number;
    colour_way_id?: number;
    price_display?: string;
    compare_at_price?: unknown;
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
  "query": "robe",
});

const response = await fetch(`https://api.piloterr.com/v2/asos/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as AsosSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/asos/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "robe"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "url": "https://www.asos.com/fr/asos-design/asos-design-robe-courte-a-motif-fleuri-floque-avec-manches-evasees-noir/prd/209342097",
      "image": "https://images.asos-media.com/products/asos-design-robe-courte-a-motif-fleuri-floque-avec-manches-evasees-noir/209342097-1-black/?$n_480w…",
      "price": 37.99,
      "title": "ASOS DESIGN - Robe courte à motif fleuri floqué avec manches évasées - Noir",
      "currency": "EUR",
      "product_id": 209342097,
      "colour_way_id": 209342103,
      "price_display": "37,99 €",
      "compare_at_price": null
    }
  ],
  "pagination": {
    "next": "https://www.asos.com/fr/search/?page=2&q=robe",
    "page": 1,
    "per_page": 72,
    "total_pages": 299,
    "total_results": 21485
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] |  |
| `results[].url` | string |  |
| `results[].image` | string |  |
| `results[].price` | number |  |
| `results[].title` | string |  |
| `results[].currency` | string |  |
| `results[].product_id` | integer |  |
| `results[].colour_way_id` | integer |  |
| `results[].price_display` | string |  |
| `results[].compare_at_price` | null |  |
| `pagination` | object |  |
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
- **One API key, hundreds of sources** — ASOS plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape ASOS?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/asos/product` **100**, `/v2/asos/search` **100**. See the [Piloterr website](https://www.piloterr.com) for plans.

### What data does the ASOS API return?

Each endpoint returns structured JSON: **ASOS Product** — `sku`, `url`, `brand`, `image`, `price`, `sizes[]`; **ASOS Search** — `results[]`, `results[].url`, `results[].image`, `results[].price`, `results[].title`, `results[].currency`.

### How do I paginate ASOS results?

Use the `page` parameter and keep requesting while the response indicates more results.

### Can I target a specific country or language?

Yes, use `country` — see the parameter tables above for accepted values.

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
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library).
- 🔑 [Get your API key](https://app.piloterr.com).

---

<p align="center">
  <a href="https://www.piloterr.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>ASOS is a trademark of its respective owner. This repository is not affiliated with or endorsed by ASOS. Examples are released under the MIT license.</sub>

<p align="center">
  <a href="https://www.pricebell.dev?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=google-shopping-price-alerts-api"><img src="images/banner.png" alt="Google Shopping Price Alerts API by PriceBell" width="100%"></a>
</p>

# Google Shopping Price Alerts API

[![Get API key](https://img.shields.io/badge/PriceBell-Get%20an%20API%20key-111827)](https://www.pricebell.dev/signup?utm_source=github&utm_medium=referral&utm_campaign=google-shopping-price-alerts-api) [![API docs](https://img.shields.io/badge/Docs-API%20reference-0EA5E9)](https://www.pricebell.dev/docs?utm_source=github&utm_medium=referral&utm_campaign=google-shopping-price-alerts-api) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **PriceBell Google Shopping Price Alerts API** adds a product with a target price and changes its alerts later. PriceBell emails the account owner when the price drops, reaches the target or the product is offered again.

- **Track a Product with a Target Price** — Adds a product ID or a Google Shopping link to your watchlist.
- **Change Alerts** — Target price, drop alerts, check interval, or pause.

Use it to add price alerts to your own product, for buying decisions or to watch restocks.

| Endpoint | Request | Cost |
|---|---|---|
| [Track a Product with a Target Price](#track-a-product-with-a-target-price) | `POST /products` | 1 credit per price check |
| [Change Alerts](#change-alerts) | `PATCH /products/{id}` | No credit |

## Table of contents

- [How it works](#how-it-works)
- [Track a Product with a Target Price](#track-a-product-with-a-target-price)
- [Change Alerts](#change-alerts)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Use cases](#use-cases)
- [Why PriceBell?](#why-pricebell)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related repositories](#related-repositories)
- [Support](#support)

## How it works

1. **[Create a PriceBell account](https://www.pricebell.dev/signup?utm_source=github&utm_medium=referral&utm_campaign=google-shopping-price-alerts-api)** and copy your API key from [your account](https://www.pricebell.dev/app?utm_source=github&utm_medium=referral&utm_campaign=google-shopping-price-alerts-api#api).
2. **Call `https://www.pricebell.dev/api/v1`** with the header `Authorization: Bearer YOUR_API_KEY`.
3. **Use the result** in your app, or let PriceBell email you when a price moves.

```bash
export PRICEBELL_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

## Track a Product with a Target Price

Adds a product ID or a Google Shopping link to your watchlist. A product ID alone works only for a product PriceBell already knows in that country (a search result, or one added by its link before): otherwise send its Google Shopping link. The first check runs in the background within seconds (checking is true until then): poll GET /products/{id}, or send wait: true to get the answer once it's done (up to 45 seconds). Each price check of a tracked product in one country costs 1 credit; a product checked daily uses about 30 credits a month. Each alert email costs 1 credit, whatever the plan; without enough credits, the alert isn't sent. Without credits the product is added and its first check waits. What Google Shopping answers shows on the product (last_error), never as an error here. Adding a product you already track returns it unchanged, with status 200.

`POST https://www.pricebell.dev/api/v1/products` · **1 credit per price check** · [API reference](https://www.pricebell.dev/docs?utm_source=github&utm_medium=referral&utm_campaign=google-shopping-price-alerts-api)

### Request parameters

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `product` | body | string | ✅ | product ID (6883422599141817139) or Google Shopping product link. A product ID alone works only for a product PriceBell already knows in that country (a search result, or one added by its link before): otherwise send its… |
| `marketplace` | body | string (`us`, `gb`, `fr`, `de`, `es`, `it`) | — | Country whose Google Shopping results are read, in its currency, e.g. us (US): us (USD), gb (GBP), fr (EUR), de (EUR), es (EUR), it (EUR), nl (EUR), be (EUR), at (EUR), ch (CHF), ie (EUR), pt (EUR), pl (PLN), se (SEK), d… |
| `target_price` | body | number | — | Email the owner when the price goes at or below this amount (on the free plan, for the first 5 products with an alert). null removes it. |
| `interval_minutes` | body | integer (`5`, `30`, `60`, `360`, `720`, `1440`) | — | Minutes between two checks (1440 = daily). Checks faster than daily need a plan or a credit pack: every 60 minutes with a pack or Starter, 30 with Pro, 30 with Business, 5 with Scale, 5 with Volume, 5 with Enterprise. |
| `wait` | body | boolean | — | Answer once the first check is done (up to 45 seconds). Counts as a history read (600 per hour). |

### Python example

```python
import os

import requests

API_KEY = os.environ["PRICEBELL_API_KEY"]
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

response = requests.post(
    "https://www.pricebell.dev/api/v1/products",
    headers=HEADERS,
    json={'product': 'https://www.google.com/search?ibp=oshop&q=airpods+pro+2&prds=catalogid:6883422599141817139&gl=us&udm=28', 'target_price': 179, 'wait': True},
    timeout=120,
)
response.raise_for_status()

data = response.json()
print(data)
```

### TypeScript example

```typescript
type TrackAProductWithATargetPrice = {
  product_id?: string;
  google_product_id?: string;
  marketplace?: string;
  url?: string;
  title?: string;
  image?: string;
  brand?: string;
  currency?: string;
  price?: number;
  first_price?: number;
  lowest_price?: number;
  highest_price?: number;
  in_stock?: boolean;
  stock?: string;
  coupon?: string;
  seller?: string;
  best_sellers_rank?: string;
  target_price?: number;
  alert_on_drop?: boolean;
  alerts_paused?: boolean;
  interval_minutes?: number;
  status?: string;
  pause_reason?: string;
  last_error?: string;
  found_on?: string[];
  [key: string]: unknown;
};

const headers = { Authorization: `Bearer ${process.env.PRICEBELL_API_KEY!}`, "Content-Type": "application/json" };

const response = await fetch("https://www.pricebell.dev/api/v1/products", {
  method: "POST",
  headers,
  body: JSON.stringify({
  "product": "https://www.google.com/search?ibp=oshop&q=airpods+pro+2&prds=catalogid:6883422599141817139&gl=us&udm=28",
  "target_price": 179,
  "wait": true
}),
});
if (!response.ok) throw new Error(`HTTP ${response.status}: ${await response.text()}`);

const data = (await response.json()) as TrackAProductWithATargetPrice;
console.log(data);
```

### Output example

Example response from the API reference, abridged.

```json
{
  "product_id": "8f0b3c7e-2a4d-4e51-9c1a-6d2f1b9e7a30",
  "google_product_id": "6883422599141817139",
  "marketplace": "us",
  "url": "https://www.pricebell.dev/go/6883422599141817139?m=us",
  "title": "Apple AirPods Pro 2nd Generation with MagSafe Charging Case",
  "image": "https://www.pricebell.dev/api/images/0123456789abcdef0123456789abcdef.webp",
  "brand": "Apple",
  "currency": "USD",
  "price": 199.99,
  "first_price": 249,
  "lowest_price": 189.99,
  "highest_price": 249,
  "in_stock": true,
  "stock": "12 sellers",
  "coupon": null,
  "seller": "example",
  "best_sellers_rank": null,
  "target_price": 179,
  "alert_on_drop": true,
  "alerts_paused": false,
  "interval_minutes": 1440,
  "status": "active",
  "pause_reason": null,
  "last_error": null,
  "found_on": []
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `product_id` | string | Id of this watchlist entry |
| `google_product_id` | string | The product's Google Shopping id: the number after catalogid: in a Google Shopping link, or the id a search result was returned with |
| `marketplace` | string | Google Shopping store |
| `url` | string | Product page on Google Shopping |
| `title` | string | null until the first check |
| `image` | string | Main product image |
| `brand` | string | Brand shown by Google Shopping |
| `currency` | string | ISO code, e.g. USD, EUR, JPY |
| `price` | number | Latest price; null when there is no offer |
| `first_price` | number | Price at the first check. It starts over, like lowest_price and highest_price, if the price's currency changes. A price the store converted to another currency  |
| `lowest_price` | number | Lowest price seen |
| `highest_price` | number | Highest price seen |
| `in_stock` | boolean | null until the first check |
| `stock` | string | Google Shopping's availability text |
| `coupon` | string | Always null: Google Shopping pages show no coupons |
| `seller` | string | Seller of the offer shown (Buy Box) |
| `best_sellers_rank` | string | Always null: Google Shopping has no Best Sellers Rank |
| `target_price` | number | Alert threshold |
| `alert_on_drop` | boolean | Email when the price drops or the product is offered again (on the free plan, for the first 5 products with an alert) |
| `alerts_paused` | boolean | true when the product has an alert set (alert_on_drop or target_price) but no email goes: past the free plan's 5 products with an alert. A plan or a credit pack |
| `interval_minutes` | integer | Minutes between two checks |
| `status` | string | Paused products aren't checked |
| `pause_reason` | string | Who paused it: user (you, resumed with paused: false) or team (our team: only we resume it, write to us; paused: false answers paused_by_team). null while activ |
| `last_error` | string | Why the last check didn't go through, if it didn't |
| `found_on` | string[] | Always empty: there is no other marketplace to find it on |

## Change Alerts

Target price, drop alerts, check interval, or pause. Send only what changes. On the free plan, alerts (price drop, offered again, target price) email for the first 5 products added among the active ones with an alert set; the others stay tracked, without emails (alerts_paused: true), until one of those has its alert turned off or is paused. A plan or a credit pack alerts on every product. alert_on_drop and target_price can be set on any product either way.

`PATCH https://www.pricebell.dev/api/v1/products/{id}` · **No credit** · [API reference](https://www.pricebell.dev/docs?utm_source=github&utm_medium=referral&utm_campaign=google-shopping-price-alerts-api)

### Request parameters

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | string | ✅ | product_id returned when the product was added |
| `target_price` | body | number | — | Email the owner when the price goes at or below this amount (on the free plan, for the first 5 products with an alert). null removes it. |
| `interval_minutes` | body | integer (`5`, `30`, `60`, `360`, `720`, `1440`) | — | Minutes between two checks (1440 = daily). Checks faster than daily need a plan or a credit pack: every 60 minutes with a pack or Starter, 30 with Pro, 30 with Business, 5 with Scale, 5 with Volume, 5 with Enterprise. |
| `alert_on_drop` | body | boolean | — | Email when the price drops or the product is offered again (on the free plan, for the first 5 products with an alert) |
| `paused` | body | boolean | — | Stop checking (and charging) for now; false resumes, unless our team paused it (paused_by_team) |

### Python example

```python
import os

import requests

API_KEY = os.environ["PRICEBELL_API_KEY"]
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

response = requests.patch(
    "https://www.pricebell.dev/api/v1/products/8f0b3c7e-2a4d-4e51-9c1a-6d2f1b9e7a30",
    headers=HEADERS,
    json={'target_price': 169.99, 'alert_on_drop': True},
    timeout=120,
)
response.raise_for_status()

data = response.json()
print(data)
```

### TypeScript example

```typescript
type ChangeAlerts = {
  product_id?: string;
  google_product_id?: string;
  marketplace?: string;
  url?: string;
  title?: string;
  image?: string;
  brand?: string;
  currency?: string;
  price?: number;
  first_price?: number;
  lowest_price?: number;
  highest_price?: number;
  in_stock?: boolean;
  stock?: string;
  coupon?: string;
  seller?: string;
  best_sellers_rank?: string;
  target_price?: number;
  alert_on_drop?: boolean;
  alerts_paused?: boolean;
  interval_minutes?: number;
  status?: string;
  pause_reason?: string;
  last_error?: string;
  found_on?: string[];
  [key: string]: unknown;
};

const headers = { Authorization: `Bearer ${process.env.PRICEBELL_API_KEY!}`, "Content-Type": "application/json" };

const response = await fetch("https://www.pricebell.dev/api/v1/products/8f0b3c7e-2a4d-4e51-9c1a-6d2f1b9e7a30", {
  method: "PATCH",
  headers,
  body: JSON.stringify({
  "target_price": 169.99,
  "alert_on_drop": true
}),
});
if (!response.ok) throw new Error(`HTTP ${response.status}: ${await response.text()}`);

const data = (await response.json()) as ChangeAlerts;
console.log(data);
```

### Output example

Example response from the API reference, abridged.

```json
{
  "product_id": "8f0b3c7e-2a4d-4e51-9c1a-6d2f1b9e7a30",
  "google_product_id": "6883422599141817139",
  "marketplace": "us",
  "url": "https://www.pricebell.dev/go/6883422599141817139?m=us",
  "title": "Apple AirPods Pro 2nd Generation with MagSafe Charging Case",
  "image": "https://www.pricebell.dev/api/images/0123456789abcdef0123456789abcdef.webp",
  "brand": "Apple",
  "currency": "USD",
  "price": 199.99,
  "first_price": 249,
  "lowest_price": 189.99,
  "highest_price": 249,
  "in_stock": true,
  "stock": "12 sellers",
  "coupon": null,
  "seller": "example",
  "best_sellers_rank": null,
  "target_price": 179,
  "alert_on_drop": true,
  "alerts_paused": false,
  "interval_minutes": 1440,
  "status": "active",
  "pause_reason": null,
  "last_error": null,
  "found_on": []
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `product_id` | string | Id of this watchlist entry |
| `google_product_id` | string | The product's Google Shopping id: the number after catalogid: in a Google Shopping link, or the id a search result was returned with |
| `marketplace` | string | Google Shopping store |
| `url` | string | Product page on Google Shopping |
| `title` | string | null until the first check |
| `image` | string | Main product image |
| `brand` | string | Brand shown by Google Shopping |
| `currency` | string | ISO code, e.g. USD, EUR, JPY |
| `price` | number | Latest price; null when there is no offer |
| `first_price` | number | Price at the first check. It starts over, like lowest_price and highest_price, if the price's currency changes. A price the store converted to another currency  |
| `lowest_price` | number | Lowest price seen |
| `highest_price` | number | Highest price seen |
| `in_stock` | boolean | null until the first check |
| `stock` | string | Google Shopping's availability text |
| `coupon` | string | Always null: Google Shopping pages show no coupons |
| `seller` | string | Seller of the offer shown (Buy Box) |
| `best_sellers_rank` | string | Always null: Google Shopping has no Best Sellers Rank |
| `target_price` | number | Alert threshold |
| `alert_on_drop` | boolean | Email when the price drops or the product is offered again (on the free plan, for the first 5 products with an alert) |
| `alerts_paused` | boolean | true when the product has an alert set (alert_on_drop or target_price) but no email goes: past the free plan's 5 products with an alert. A plan or a credit pack |
| `interval_minutes` | integer | Minutes between two checks |
| `status` | string | Paused products aren't checked |
| `pause_reason` | string | Who paused it: user (you, resumed with paused: false) or team (our team: only we resume it, write to us; paused: false answers paused_by_team). null while activ |
| `last_error` | string | Why the last check didn't go through, if it didn't |
| `found_on` | string[] | Always empty: there is no other marketplace to find it on |

## Code examples in other languages

Ready-to-run examples live in [`examples/`](examples); each reads your key from `PRICEBELL_API_KEY`.

| Language | `create-alert` | `update-alert` |
|---|---|---|
| cURL (Bash) | [create_alert.sh](examples/curl/create_alert.sh) | [update_alert.sh](examples/curl/update_alert.sh) |
| PHP | [create_alert.php](examples/php/create_alert.php) | [update_alert.php](examples/php/update_alert.php) |
| C# | [CreateAlert.cs](examples/csharp/CreateAlert.cs) | [UpdateAlert.cs](examples/csharp/UpdateAlert.cs) |
| Go | [create_alert.go](examples/go/create_alert.go) | [update_alert.go](examples/go/update_alert.go) |
| Java | [CreateAlertExample.java](examples/java/CreateAlertExample.java) | [UpdateAlertExample.java](examples/java/UpdateAlertExample.java) |
| Ruby | [create_alert.rb](examples/ruby/create_alert.rb) | [update_alert.rb](examples/ruby/update_alert.rb) |
| Node.js | [create_alert.mjs](examples/nodejs/create_alert.mjs) | [update_alert.mjs](examples/nodejs/update_alert.mjs) |

## Use cases

- **Target prices** — Get an email once a product reaches the price you want to pay.
- **Drop alerts** — Hear about every price drop with `alert_on_drop`.
- **Restocks** — Know when a product is offered again.

## Why PriceBell?

- **A watchlist that runs on its own** — each product is checked on schedule, from every 5 minutes to every 24 hours depending on the plan.
- **34 Google Shopping countries** — from the US, the UK and the euro area to Canada, Brazil, India, Australia and the UAE, each priced in its own currency.
- **Every seller at once** — the offers of a product as sold new, cheapest first, with struck-through prices and the median price.
- **Compare countries** — track the same product in several countries and see where it's cheapest, converted at the day's reference rates.
- **Price history for any product ID** — read every price PriceBell has seen, free and without tracking the product.
- **Pay for what you check** — each price check costs 1 credit (about 30 credits a month for a product checked daily) and failed checks are refunded. Free for 5 products.
- **Copy-paste examples** — Python and TypeScript in each README, 7 more languages in `examples/`.

## FAQ

### How do I authenticate?

[Create a PriceBell account](https://www.pricebell.dev/signup?utm_source=github&utm_medium=referral&utm_campaign=google-shopping-price-alerts-api), copy your API key from [your account](https://www.pricebell.dev/app?utm_source=github&utm_medium=referral&utm_campaign=google-shopping-price-alerts-api#api) and send it as `Authorization: Bearer YOUR_API_KEY` with every request to `https://www.pricebell.dev/api/v1`. Keys start with `pb_`.

### How much does it cost?

`POST /products`: 1 credit per price check, `PATCH /products/{id}`: No credit. PriceBell is free for 5 products; a product checked daily in one country uses about 30 credits a month, each alert email costs 1 credit and failed checks are refunded. See [PriceBell pricing](https://www.pricebell.dev/pricing?utm_source=github&utm_medium=referral&utm_campaign=google-shopping-price-alerts-api).

### Who receives the alerts?

The owner of the account, by email. Each alert email costs 1 credit. On the free plan, alerts email for the first 5 products with an alert set; a plan or a credit pack alerts on every product.

### How do I remove a target price?

Send `"target_price": null` with `PATCH /products/{id}`.

### Which countries are supported?

34: `us`, `gb`, `fr`, `de`, `es`, `it`, `nl`, `be`, `at`, `ch`, `ie`, `pt`, `pl`, `se`, `dk`, `no`, `fi`, `cz`, `hu`, `ro`, `gr`, `tr`, `ca`, `mx`, `br`, `ar`, `cl`, `co`, `au`, `nz`, `in`, `sg`, `ae` and `za`, each in its own currency.

### Where do I find the product ID?

It is the `catalogid` in a Google Shopping link, or the `google_product_id` returned by `GET /search`. A product ID alone works only for a product PriceBell already knows in that country: otherwise send its Google Shopping link.

### Which languages are supported?

Any language that can make an HTTP request. This README shows Python and TypeScript; the [`examples/`](examples) folder contains cURL, PHP, C#, Go, Java, Ruby and Node.js.

## Official SDKs

Use PriceBell from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@pricebell/sdk`](https://www.npmjs.com/package/@pricebell/sdk) | `npm install @pricebell/sdk` |
| Python | [`pricebell`](https://pypi.org/project/pricebell/) | `pip install pricebell` |
| Go | [`pricebell-go`](https://pkg.go.dev/github.com/pricebelldev/pricebell-go) | `go get github.com/pricebelldev/pricebell-go` |
| .NET | [`PriceBell`](https://www.nuget.org/packages/PriceBell) | `dotnet add package PriceBell` |
| Ruby | [`pricebell`](https://rubygems.org/gems/pricebell) | `gem install pricebell` |
| PHP | [`pricebell/sdk`](https://packagist.org/packages/pricebell/sdk) | `composer require pricebell/sdk` |
| Java | [`pricebell-java`](https://github.com/pricebelldev/pricebell-java) | build from source, see its README |
| CLI | [`@pricebell/cli`](https://www.npmjs.com/package/@pricebell/cli) | `npm install -g @pricebell/cli` |
| MCP server | [`@pricebell/mcp`](https://www.npmjs.com/package/@pricebell/mcp) | `npx -y @pricebell/mcp` |

## Related repositories

- [Google Shopping Price Tracker API](https://github.com/pricebelldev/google-shopping-price-tracker-api)
- [Google Shopping Price History API](https://github.com/pricebelldev/google-shopping-price-history-api)
- [Google Shopping Search API](https://github.com/pricebelldev/google-shopping-search-api)
- [Google Shopping Sellers API](https://github.com/pricebelldev/google-shopping-sellers-api)
- [Google Shopping Price Comparison API](https://github.com/pricebelldev/google-shopping-price-comparison-api)
- [All PriceBell repositories](https://github.com/pricebelldev)

## Support

- 📚 Read the [API reference](https://www.pricebell.dev/docs?utm_source=github&utm_medium=referral&utm_campaign=google-shopping-price-alerts-api).
- ✉️ Write to [contact@pricebell.dev](mailto:contact@pricebell.dev).
- 🔑 [Get your API key](https://www.pricebell.dev/signup?utm_source=github&utm_medium=referral&utm_campaign=google-shopping-price-alerts-api).

---

<p align="center">
  <a href="https://www.pricebell.dev?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=google-shopping-price-alerts-api">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="PriceBell" height="28">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.pricebell.dev?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=google-shopping-price-alerts-api">PriceBell</a>. Examples are released under the MIT license.</sub>
</p>

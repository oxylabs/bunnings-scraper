# Bunnings Scraper API

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=bunnings-scraper&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=bunnings-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=bunnings-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=bunnings-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>

This repository shows how to collect public Bunnings data with Oxylabs’ [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=bunnings-scraper&groupid=877): the request below points the API’s Universal source at a Bunnings URL, and the API handles proxy selection, rendering and retries before returning the page. There is no dedicated Bunnings endpoint — Universal is the supported route, and the code examples below are ready to run.

- [What is the Bunnings Scraper?](#what-is-the-bunnings-scraper)
- [How it works](#how-it-works)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What is the Bunnings Scraper?

Bunnings is a hardware and home improvement retailer across Australia and New Zealand, and its
pricing is explicitly local: prices and stock are quoted against a chosen store, and the site asks
you to pick one before it can answer properly. A request with no store set returns a default view,
which is a real answer to a different question.

The catalogue is also trade-weighted — timber, fixings, tools and building materials sold in
quantities and units that vary by product, so unit of measure belongs in the record next to the
price. Australian and New Zealand sites are separate, in their own currencies. There is no
dedicated Bunnings endpoint, so the example below uses Web API's Universal source.

> **About this guide:** Web Scraper API is currently available to existing customers only — the documentation now lists it as *Web Scraper API (Classic)*. It is kept for customers who already use Web Scraper API. If you are new to Oxylabs, use [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=bunnings-scraper&groupid=877) and the [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=bunnings-scraper&groupid=877) instead.

## How it works

You can get Bunnings results by providing your own URLs to our service. We can return the HTML for any page you like.

### Python code example

The example below illustrates how you can get HTML of Bunnings page.

```python
import requests
from pprint import pprint

# Structure payload.
payload = {
    'source': 'universal',
    'url': 'https://www.bunnings.com.au/products/tools'
}

# Get response.
response = requests.request(
    'POST',
    'https://realtime.oxylabs.io/v1/queries',
    auth=('user', 'pass1'),
    json=payload,
)

# Instead of response with job status and results url, this will return the
# JSON response with the result.
pprint(response.json())
```
Find code examples for other programming languages [**here**](https://github.com/oxylabs/bunnings-scraper/tree/main/code%20examples)

### Output Example
```json
{
  "results": [
    {
      "content": "<!DOCTYPE html><html data-theme=\"retail\" lang=\"en\"><head><meta charSet=\"utf-8\"/><meta content=\"initi ... </html>",
      "created_at": "2025-02-20 12:16:19",
      "updated_at": "2025-02-20 12:16:24",
      "page": 1,
      "url": "https://www.bunnings.com.au/products/tools",
      "job_id": "7165680569370571777",
      "status_code": 200
    }
  ]
}
```
Using our specialized Bunnings Scraper, you can seamlessly gather public data from your chosen Bunnings web pages. This allows you to acquire important product details, like cost, user feedback, and product specifications, in order to perform market analysis and maintain a competitive edge. For any assistance or inquiries, engage with our customer service team through live chat or send us an email at support@oxylabs.io.

## Practical use cases

| Use case | What you collect |
| --- | --- |
| Store-level price monitoring | Prices tied to specific stores rather than a national average |
| Trade category benchmarking | Building materials and tool pricing across regions |
| Availability tracking | Stock at chosen stores for products that move seasonally |
| Range research | Which brands and products are carried in a category over time |
| Promotion tracking | Catalogue and clearance pricing against the preceding regular price |
| Product detail collection | Specifications and descriptions, for catalogue matching against other retailers |

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **Built for scale:** the same infrastructure behind millions of daily requests, with a 195+ country proxy pool underneath.
- **Output you can use:** Markdown, HTML, structured JSON or a screenshot, chosen per request.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=bunnings-scraper&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### Do I need to set a store?

For accurate price and stock, yes. Bunnings quotes against a selected store, and without one you get a default view that may not match any particular location.

### Can I collect both Australia and New Zealand?

Yes, but they are separate sites with separate catalogues and currencies. Request the one you want and geo-target to match.

### How do I handle units?

Store the unit of measure with the price. Bunnings sells by item, length, pack and volume depending on the product, and prices are not comparable without it.

### Does it render JavaScript?

Yes. Store-aware pricing and stock load client-side, so request a rendered page. The example below uses the Universal source.

### Is scraping Bunnings legal?

Collecting publicly available information is generally permitted, but it depends on your jurisdiction, the data and your use of it. Review the site's terms and take your own legal advice.

## Learn more

- [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=bunnings-scraper&groupid=877) — the product this example calls, and its Universal source
- [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=bunnings-scraper&groupid=877) — parameters, sources and response formats
- [E-commerce scraping targets](https://oxylabs.io/products/web-api/scrape/ecommerce?utm_source=github&utm_medium=referral&utm_content=bunnings-scraper&groupid=877) — retailers with a dedicated endpoint
- [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=bunnings-scraper&groupid=877) — usage, credentials and live chat

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=bunnings-scraper&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.

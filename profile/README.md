<p align="center">
  <a href="https://www.asin.dev?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=org-profile"><img src="https://raw.githubusercontent.com/asindotdev/.github/main/profile/banner.png" alt="Asin – Amazon Price Tracker API prices, history and alerts" width="100%"></a>
</p>

<p align="center">

[![Website](https://img.shields.io/badge/Website-asin.dev-111827)](https://www.asin.dev?utm_source=github&utm_medium=referral&utm_campaign=org-profile) [![Get API key](https://img.shields.io/badge/Get%20an%20API%20key-111827)](https://www.asin.dev/signup?utm_source=github&utm_medium=referral&utm_campaign=org-profile) [![API docs](https://img.shields.io/badge/Docs-API%20reference-0EA5E9)](https://www.asin.dev/docs?utm_source=github&utm_medium=referral&utm_campaign=org-profile)

</p>

**Asin** tracks **Amazon prices and products**: add an ASIN or an Amazon link to your watchlist, Asin checks it on schedule, keeps every check as price history and emails you when the price drops, reaches your target or the product is back in stock. Everything in the app is available through a REST API, an MCP server and a Chrome extension.

### Why Asin?

- **A watchlist that runs on its own** — each product is checked on schedule, from every 5 minutes to every 24 hours depending on the plan.
- **Price history for any ASIN** — read every price Asin has seen, free and without tracking the product.
- **Alerts by email** — price drops, target prices and products back in stock.
- **Pay for what you check** — each price check costs 1 credit (about 30 credits a month for a product checked daily) and failed checks are refunded. Free for 50 products.
- **Use it your way** — the same API key works with the REST API, the MCP server and the Chrome extension, with official SDKs in 7 languages.
- **Copy-paste examples** — Python and TypeScript in each README, 7 more languages in `examples/`.

```bash
curl -G https://www.asin.dev/api/v1/history \
  -H "Authorization: Bearer $ASIN_API_KEY" \
  --data-urlencode "asin=B09DFCB66S"
```

### Official SDKs

Use Asin from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@asindev/sdk`](https://www.npmjs.com/package/@asindev/sdk) | `npm install @asindev/sdk` |
| Python | [`asindotdev`](https://pypi.org/project/asindotdev/) | `pip install asindotdev` |
| Go | [`asin-go`](https://pkg.go.dev/github.com/asindotdev/asin-go) | `go get github.com/asindotdev/asin-go` |
| .NET | [`Asin`](https://www.nuget.org/packages/Asin) | `dotnet add package Asin` |
| Ruby | [`asindotdev`](https://rubygems.org/gems/asindotdev) | `gem install asindotdev` |
| PHP | [`asindotdev/sdk`](https://packagist.org/packages/asindotdev/sdk) | `composer require asindotdev/sdk` |
| Java | [`asin-java`](https://github.com/asindotdev/asin-java) | build from source, see its README |
| CLI | [`@asindev/cli`](https://www.npmjs.com/package/@asindev/cli) | `npm install -g @asindev/cli` |
| MCP server | [`@asindev/mcp`](https://www.npmjs.com/package/@asindev/mcp) | `npx -y @asindev/mcp` |

### Repositories

- [**Amazon Offers API**](https://github.com/asindotdev/amazon-offers-api) — Who sells an Amazon product and at what price
- [**Amazon Price Alerts API**](https://github.com/asindotdev/amazon-price-alerts-api) — Get an email when an Amazon price drops or reaches your target
- [**Amazon Price History API**](https://github.com/asindotdev/amazon-price-history-api) — Every price Asin read for an ASIN, with lowest, highest and average
- [**Amazon Price Tracker API**](https://github.com/asindotdev/amazon-price-tracker-api) — A watchlist of Amazon products, checked on schedule
- [**Amazon Search API**](https://github.com/asindotdev/amazon-search-api) — Find the ASIN of any Amazon product by keyword

### Tools

[MCP server](https://www.asin.dev/api/mcp) · [Claude plugin](https://github.com/asindotdev/asin-plugin) · [API docs](https://www.asin.dev/docs?utm_source=github&utm_medium=referral&utm_campaign=org-profile) · [OpenAPI](https://www.asin.dev/openapi.json)

---

📚 [API reference](https://www.asin.dev/docs?utm_source=github&utm_medium=referral&utm_campaign=org-profile) · 🔑 [Get your API key](https://www.asin.dev/signup?utm_source=github&utm_medium=referral&utm_campaign=org-profile) · 🌐 [www.asin.dev](https://www.asin.dev?utm_source=github&utm_medium=referral&utm_campaign=org-profile)

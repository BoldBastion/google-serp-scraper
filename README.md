[Google Serp Scraper](https://apify.com/alizarin_refrigerator-owner/google-serp-scraper?fpr=data)

Scrape Google search results including organic listings, local pack, featured snippets, People Also Ask with answers, Knowledge Panel, sitelinks, shopping ads, and emphasized keywords. Multi-page pagination, CAPTCHA detection, top/bottom ad tracking. Uses Camoufox stealth browser.

---

## Quick Start

### Test with Demo Mode (free, no API key needed)

```
{
  "demoMode": true
}
```

### Run with real data

```
{
  "demoMode": false,
  "queries": [
    "best pizza near me"
  ],
  "location": "United States",
  "language": "en",
  "device": "desktop",
  "maxResults": 10,
  "maxPagesPerQuery": 1,
  "includeAds": false,
  "includeShoppingAds": false,
  "includePAA": true,
  "expandPAAAnswers": true,
  "includeLocalPack": true,
  "includeFeaturedSnippet": true,
  "includeKnowledgePanel": true,
  "includeRelatedSearches": true,
  "includeSitelinks": true,
  "includeEmphasizedKeywords": true,
  "maxRetries": 3,
  "proxyConfiguration": {
    "useApifyProxy": true,
    "apifyProxyGroups": [
      "GOOGLE_SERP"
    ]
  }
}
```

---

## Input Parameters

| Parameter | Type | Default | Required | Description |
| --- | --- | --- | --- | --- |
| `queries` | array | `["best pizza near me"]` | No | List of search queries to scrape (one per line or comma-separated) |
| `location` | string | `"United States"` | No | Geographic location for localized results (e.g., 'New York, NY, USA') |
| `language` | string | `"en"` | No | Search language code |
| `device` | string | `"desktop"` | No | Emulate desktop or mobile search |
| `maxResults` | integer | `10` | No | Number of organic results to extract per page (Google typically shows 10) |
| `maxPagesPerQuery` | integer | `1` | No | Number of Google result pages to scrape per query (1-10). Page 2 = results 11-20, etc. |
| `includeAds` | boolean | `false` | No | Extract paid text ads with top/bottom placement tracking |
| `includeShoppingAds` | boolean | `false` | No | Extract product/shopping ads with prices, ratings, and merchant info |
| `includePAA` | boolean | `true` | No | Extract People Also Ask questions |
| `expandPAAAnswers` | boolean | `true` | No | Click each PAA question to extract the full answer text and source URL (slower but much more valuable for content strategy) |
| `includeLocalPack` | boolean | `true` | No | Extract local business results (map pack) with ratings, reviews, categories |
| `includeFeaturedSnippet` | boolean | `true` | No | Extract featured snippet content (paragraph, list, or table type) |
| `includeKnowledgePanel` | boolean | `true` | No | Extract Knowledge Panel data: entity info, attributes (founded, CEO, etc.), social profiles |
| `includeRelatedSearches` | boolean | `true` | No | Extract related search suggestions at bottom of SERP |
| `includeSitelinks` | boolean | `true` | No | Extract sitelinks (sub-links) under organic results with titles, URLs, and descriptions |
| `includeEmphasizedKeywords` | boolean | `true` | No | Extract bolded/emphasized words from result descriptions — shows exact keyword matches Google uses |
| `maxRetries` | integer | `3` | No | Maximum retry attempts per request when CAPTCHA or errors occur (1-5) |
| `proxyConfiguration` | object | `{"useApifyProxy":true,"apifyProxyGroups":["GOOGLE_SERP"]}` | No | Proxy settings — GOOGLE_SERP group recommended for best results |
| `demoMode` | boolean | `true` | No | Return realistic sample data without actual scraping (free, no proxy usage) |
| `webhookUrl` | string | - | No | Optional webhook URL to receive results in real-time as each query completes |

---

## Pricing

This actor uses **pay-per-event** billing:

| Event | Description | Price |
| --- | --- | --- |
| SERP Scraped | Each Google SERP page scraped (includes organic, ads, PAA, Knowledge Panel, sitelinks, shopping) | $0.05 |

**Demo mode is free** -- no charges for sample data.

---

## Troubleshooting

### "API error 429" or "Rate limit"

Too many requests. Wait a minute and try again, or reduce the number of items per run.

### No results or empty dataset

Check the run log for error messages. Common causes:

- Invalid input format (check the examples above)
- The target data doesn't exist or is too small to track

### How do I test without an API key?

Enable **Demo Mode** in the input. This returns realistic sample data so you can verify the output format works for your workflow.

---

**Built by John Rippy | [Actor Arsenal](https://actorarsenal.com)**
[Google Serp Scraper](https://apify.com/google-serp-scraper-api/google-serp-scraper?fpr=data)

Apify actor for:

- Google Search results
- Google Autocomplete suggestions
- Google News results
- Related searches
- People also ask questions
- Batch keyword runs

## Input

- `query` - single search keyword
- `queries` - batch of keywords
- `mode` - `search`, `suggest`, or `news`
- `language` - e.g. `en`
- `country` - e.g. `us`
- `maxResults` - 1 to 20

## Output

For `search`:

- `query`
- `organic[]`
- `relatedSearches[]`
- `peopleAlsoAsk[]`
- `count`
- `scrapedAt`

For `suggest`:

- `query`
- `suggestions[]`
- `scrapedAt`

For `news`:

- `query`
- `organic[]`
- `count`
- `scrapedAt`
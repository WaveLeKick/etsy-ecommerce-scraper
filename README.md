[Etsy Ecommerce Scraper](https://apify.com/fatihai-tools/etsy-ecommerce-scraper?fpr=data)

# Etsy Ecommerce Scraper - Extract Shop and Listing Data

This scraper extracts shop and listing data from Etsy's public pages, providing valuable insights for market research and price monitoring. It's ideal for businesses looking to analyze competitors, track prices, and identify trends in the ecommerce market.

## Features

- Fast and efficient scraping using got-scraping
- Built-in proxy support to avoid blocks
- Automatic pagination handling
- Pay-per-result pricing (only pay for what you get)
- Rate limiting to respect target site
- Retry logic for reliability

## Output Data

Each result contains:

- **shopName**
- **listingName**
- **price**
- **description**
- **shopUrl**
- **listingUrl**

## Use Cases

- Market research
- Price monitoring
- Competitor analysis

## Input Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `searchQuery` | string | Search term to find items |
| `maxItems` | integer | Maximum results (default: 100) |
| `proxy` | object | Proxy configuration |

## Example Output

```
{
    "shopName": "example value",
    "listingName": "example value",
    "price": "example value",
    "description": "example value",
    "shopUrl": "example value",
    "listingUrl": "example value",
    "scrapedAt": "2026-02-22T12:00:00.000Z"
}
```

## Pricing

This actor uses pay-per-result pricing:

- **$0.01 per result** - you only pay for scraped data
- **$0.05 per actor start**

## Tips

- Start with a small `maxItems` (10-20) to test
- Use proxy for best results and to avoid rate limits
- The scraper respects rate limits automatically

## Support

If you have any issues, please open an issue on the actor page.
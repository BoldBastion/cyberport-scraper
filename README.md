[Cyberport Scraper](https://apify.com/studio-amba/cyberport-scraper?fpr=data)

# Cyberport Scraper

Extracts product data from Cyberport.de, Germany's premium online electronics retailer focused on laptops, PCs, monitors, and networking gear.

## How it works

The scraper handles both listing pages (search results, category pages) and individual product pages. Product cards are extracted from multiple CSS selector patterns, and detail pages are parsed through JSON-LD with enrichment from HTML elements (specs tables, breadcrumbs, delivery info).

German price formats (`1.299,00 EUR`) are parsed correctly.

## Input

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `categoryUrl` | String | No | e.g. `https://www.cyberport.de/notebook-und-tablet/notebooks` |
| `searchQuery` | String | No | Default: `laptop` |
| `maxResults` | Integer | No | Default: 100 |
| `scrapeDetails` | Boolean | No | Visit each product page (default: true) |
| `proxyConfiguration` | Object | No | Proxy settings |

## Output

| Field | Type | Example |
| --- | --- | --- |
| `name` | String | `"Lenovo ThinkPad X1 Carbon Gen 11"` |
| `brand` | String | `"Lenovo"` |
| `price` | Number | `1549.00` |
| `currency` | String | `"EUR"` |
| `originalPrice` | Number | `1799.00` |
| `ean` | String | `"0196801547897"` |
| `sku` | String | `"4D-23L5-001"` |
| `inStock` | Boolean | `true` |
| `deliveryInfo` | String | `"Sofort ab Lager, Lieferzeit 1-2 Werktage"` |
| `rating` | Number | `4.6` |
| `reviewCount` | Number | `31` |
| `description` | String | Product description |
| `specs` | Object | `{"Prozessor": "Intel Core i7-1365U", "RAM": "16 GB"}` |
| `categories` | Array | `["Notebook & Tablet", "Notebooks"]` |
| `language` | String | `"de"` |

## Cost

~1 CU per 1,000 with detail pages. ~0.3 CU listing-only.

## Notes

- German-language content with German price formatting
- Search URL pattern: `/?EVENT=search&q={query}`
- Stock status is extracted from German keywords: "lagernd", "lieferbar", "sofort"
- Handles 403/429 responses gracefully
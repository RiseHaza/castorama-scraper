[Castorama Scraper](https://apify.com/studio-amba/castorama-scraper?fpr=data)

# Castorama Scraper -- French DIY & Home Improvement (Kingfisher Group)

Scrape products, prices, ratings, specifications, and availability from castorama.fr -- France's second-largest DIY retailer and a key brand in the Kingfisher group (alongside B&Q and Brico Depot). Full product detail extraction with EAN codes, image galleries, and category data.

## What is Castorama Scraper?

Castorama is a major force in French home improvement retail, operating over 90 stores across France. As part of the Kingfisher group (the third-largest home improvement retailer worldwide), Castorama shares several private-label brands with B&Q (UK) and Brico Depot -- including GoodHome, Erbauer, and Magnusson. This makes Castorama data particularly valuable for anyone tracking the Kingfisher group's pan-European pricing and product strategy.

The scraper extracts data primarily from JSON-LD structured data embedded in Castorama's pages, with HTML fallback for product links and pricing. It visits individual product detail pages for the richest data extraction including full specs, descriptions, and stock status.

- **French DIY market competitive analysis** -- Monitor Castorama alongside Leroy Merlin to understand the pricing dynamics of France's two dominant home improvement retailers
- **Kingfisher group brand intelligence** -- Track how private-label brands (GoodHome, Erbauer, Magnusson, Diall) are positioned and priced across the Kingfisher portfolio
- **Renovation cost estimation** -- Pull current prices on paint, flooring, tiles, plumbing, and electrical supplies for project budgeting at scale
- **Product launch tracking** -- Monitor new product introductions across Castorama's key departments to stay ahead of market trends
- **Supplier shelf-share analysis** -- Measure how brands like Bosch, Makita, Grohe, Dulux Valentine, and V33 are represented in Castorama's catalog compared to competitors

## What data does Castorama Scraper extract?

- 🪛 **Product name** -- Full French product title
- 💰 **Price & promotions** -- Current price, original/crossed price when discounted
- 🏷️ **Brand** -- Manufacturer name (Bosch, Makita, GoodHome, Erbauer, V33, Grohe, etc.)
- 📦 **Stock availability** -- InStock, InStoreOnly, OnlineOnly, or PreOrder status
- ⭐ **Ratings & reviews** -- Customer rating and review count
- 🖼️ **Product images** -- Primary image and complete image gallery
- 📐 **Technical specifications** -- Specs from product attribute tables
- 📋 **Product description** -- Full description text (HTML stripped)
- 🔗 **Product URL** -- Canonical URL on castorama.fr
- 📂 **Category breadcrumbs** -- Navigation path from homepage to product
- 🏗️ **Product identifiers** -- EAN/GTIN barcode and SKU reference
- 🌐 **Language** -- Always `fr` (French)

## How to scrape Castorama

| Field | Type | Description |
| --- | --- | --- |
| `searchQuery` | String | Search keyword -- e.g., `"perceuse"`, `"peinture"`, `"parquet"`, `"robinet"` |
| `categoryUrl` | String | Category page URL from castorama.fr |
| `startUrls` | Array | List of product or category URLs to scrape directly |
| `maxResults` | Integer | Maximum products to return (default: 100, max: 50,000) |
| `proxyConfiguration` | Object | Proxy settings (Apify proxy used automatically when running on platform) |

**Tips:**

- `searchQuery` is the simplest entry point -- the actor converts it to a search URL automatically
- Castorama product URLs end with `.prd` -- the actor recognizes these as product detail pages
- Category pagination works automatically up to 20+ products per page
- Proxy is enabled by default on Apify platform. No special geo-IP requirements (unlike Leroy Merlin)
- The actor enqueues product detail pages from listing results for full data extraction

## Output

```
{
    "name": "Perceuse-visseuse sans fil Erbauer EXT 18V - 2 batteries 4.0Ah",
    "brand": "Erbauer",
    "price": 149.00,
    "currency": "EUR",
    "url": "https://www.castorama.fr/perceuse-visseuse-sans-fil-erbauer-ext-18v-2-batteries/3663602856214.prd",
    "scrapedAt": "2026-04-03T16:00:00.000Z",
    "sku": "3663602856214",
    "ean": "3663602856214",
    "inStock": true,
    "rating": 4.4,
    "reviewCount": 93,
    "imageUrl": "https://media.castorama.fr/is/image/Castorama/perceuse-erbauer-ext.jpg",
    "imageUrls": [
        "https://media.castorama.fr/is/image/Castorama/perceuse-erbauer-ext.jpg",
        "https://media.castorama.fr/is/image/Castorama/perceuse-erbauer-ext-2.jpg"
    ],
    "description": "Perceuse-visseuse sans fil de la gamme Erbauer EXT, avec moteur brushless et 2 batteries Li-Ion 4.0 Ah.",
    "category": "Perceuse visseuse sans fil",
    "categories": ["Outillage", "Outillage electroportatif", "Perceuse visseuse sans fil"],
    "language": "fr"
}
```

A bathroom fixture example:

```
{
    "name": "Mitigeur lavabo Grohe Eurosmart bec haut chrome",
    "brand": "Grohe",
    "price": 79.90,
    "originalPrice": 99.90,
    "currency": "EUR",
    "url": "https://www.castorama.fr/mitigeur-lavabo-grohe-eurosmart-bec-haut-chrome/3614514783456.prd",
    "scrapedAt": "2026-04-03T16:00:00.000Z",
    "sku": "3614514783456",
    "ean": "3614514783456",
    "inStock": true,
    "rating": 4.6,
    "reviewCount": 215,
    "imageUrl": "https://media.castorama.fr/is/image/Castorama/grohe-eurosmart.jpg",
    "description": "Le mitigeur lavabo Grohe Eurosmart avec bec haut offre un debit genereux et une technologie ceramique pour un fonctionnement fluide.",
    "category": "Robinetterie lavabo",
    "categories": ["Salle de bains", "Robinetterie", "Robinetterie lavabo"],
    "language": "fr"
}
```

## How much does it cost?

Castorama Scraper visits product detail pages for full extraction, using CheerioCrawler (no browser).

| Scenario | Products | Est. cost |
| --- | --- | --- |
| Quick search | 50 | ~$0.25 |
| Category export | 200 | ~$0.70 |
| Department scan | 500 | ~$1.50 |
| Large catalog | 1,000 | ~$3.00 |

Standard Apify proxy is included. No residential proxy required.

## Can I integrate?

- **JSON, CSV, Excel** -- Direct dataset download
- **Google Sheets** -- Auto-sync via Apify
- **Webhooks** -- Trigger downstream actions on completion
- **API** -- Programmatic access (see below)
- **Zapier / Make** -- 5,000+ integrations
- **Amazon S3, Google Cloud Storage** -- Cloud export

## Can I use it as an API?

**Python:**

```
from apify_client import ApifyClient

client = ApifyClient("YOUR_API_TOKEN")

run = client.actor("studio-amba/castorama-scraper").call(run_input={
    "searchQuery": "peinture murale",
    "maxResults": 100
})

for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(f"{item['name']} - EUR {item['price']}")
```

**JavaScript:**

```
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_API_TOKEN' });

const run = await client.actor('studio-amba/castorama-scraper').call({
    searchQuery: 'peinture murale',
    maxResults: 100,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

## FAQ

**What is the Kingfisher group and why does it matter?**
Kingfisher is the world's third-largest home improvement retailer, owning Castorama (France), B&Q (UK), and Brico Depot (France/Iberia). They develop shared private-label brands like GoodHome, Erbauer, and Magnusson sold across all their banners. Tracking Castorama gives you insight into Kingfisher's pricing strategy and brand positioning across Europe.

**How does Castorama compare to Leroy Merlin?**
Leroy Merlin is larger (140+ stores vs. Castorama's 90+) and generally has a deeper catalog. Castorama differentiates with strong private-label brands (GoodHome for kitchens/bathrooms, Erbauer for power tools) and competitive promotional pricing. For full French DIY market coverage, scrape both.

**Which private-label brands does Castorama carry?**
Key Kingfisher own brands include: GoodHome (kitchen, bathroom, decorating), Erbauer (power tools, accessories), Magnusson (hand tools), Diall (consumables, fixings), and Colours (paint, wallpaper). The scraper's brand detection covers all of these.

**Can I scrape Brico Depot with this?**
No. Brico Depot (bricodepot.fr) is a separate Kingfisher banner with its own website and structure. This scraper is built specifically for castorama.fr.

**Does Castorama have anti-bot protection?**
Castorama does not use the aggressive DataDome protection that Leroy Merlin employs. Standard Apify proxy works well. No French residential proxies are needed.

**Are the product descriptions in HTML or plain text?**
The scraper strips HTML from descriptions and returns clean plain text. Original HTML formatting (lists, bold text) is converted to readable text.

## Limitations

- Targets castorama.fr (France) only
- Product specs extraction depends on how individual product pages are structured; not all products have detailed attribute tables
- Some products may only have listing-level data if the detail page fails to load (the scraper uses listing data as fallback)
- Pagination is heuristic-based (continues if 20+ products on a page) -- very small categories may not trigger pagination
- Product URLs must contain `.prd` to be recognized as product detail pages

## Other DIY & home improvement scrapers

Complete your French and European DIY market analysis:

- **[Leroy Merlin Scraper](https://apify.com/studio-amba/leroymerlin-scraper)** -- France's #1 DIY retailer (Castorama's main competitor)
- **[GAMMA Scraper](https://apify.com/studio-amba/gamma-scraper)** -- Belgium, Intergamma group
- **[Brico Scraper](https://apify.com/studio-amba/brico-scraper)** -- Belgium's largest DIY chain
- **[Hubo Scraper](https://apify.com/studio-amba/hubo-scraper)** -- Belgian neighborhood DIY
- **[Praxis Scraper](https://apify.com/studio-amba/praxis-scraper)** -- Netherlands, Maxeda DIY Group
- **[OBI Scraper](https://apify.com/studio-amba/obi-scraper)** -- Germany's leading DIY chain
- **[Hornbach Scraper](https://apify.com/studio-amba/hornbach-scraper)** -- German/EU DIY megastore
- **[Bauhaus Scraper](https://apify.com/studio-amba/bauhaus-scraper)** -- German/EU professional hardware
- **[Toom Scraper](https://apify.com/studio-amba/toom-scraper)** -- Germany, REWE group DIY

## Your feedback

Questions, bugs, or feature requests? Open an issue on the actor's page or contact us through Apify. We keep this scraper updated based on community feedback.
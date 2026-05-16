# How to Scrape TikTok Shop Products in Node.js

A minimal Node.js example that shows how to scrape TikTok Shop product data — title, price, ratings, variants, seller info, and more — using the [TikTok Shop Product Scraper](https://apify.com/piotrv1001/tiktok-shop-product-scraper) Apify actor.

![TikTok Shop scraping results](./tiktok_shop_results.png)

This is not a from-scratch scraper. It calls a maintained Apify actor that handles the browser automation, anti-bot challenges, and parsing for you, so you can focus on consuming the data.

## What this example does

- Calls the `piotrv1001/tiktok-shop-product-scraper` actor on Apify
- Passes a TikTok Shop product URL as input
- Waits for the actor run to finish
- Fetches the results from the run's dataset
- Prints each product to the console

## Prerequisites

- Node.js 18+ installed
- An [Apify account](https://console.apify.com/sign-up) (free tier works)
- An Apify API token — find it under **Settings → Integrations** in the Apify Console

## Installation

```bash
npm install
```

## Environment setup

Copy the example env file and add your token:

```bash
cp .env.example .env
```

Then edit `.env`:

```env
APIFY_TOKEN=your_apify_token_here
```

## Usage

```bash
npm start
```

## Code example

```js
import { ApifyClient } from 'apify-client';
import 'dotenv/config';

// Initialize the ApifyClient with your Apify API token
// Set APIFY_TOKEN in your .env file (copy .env.example to get started)
const client = new ApifyClient({
    token: process.env.APIFY_TOKEN,
});

// Prepare Actor input
const input = {
    "startUrls": [
        {
            "url": "https://www.tiktok.com/shop/pdp/x/1729587769570529799"
        }
    ],
    "sellerIds": []
};

// Run the Actor and wait for it to finish
const run = await client.actor("piotrv1001/tiktok-shop-product-scraper").call(input);

// Fetch and print Actor results from the run's dataset (if any)
console.log('Results from dataset');
console.log(`💾 Check your data here: https://console.apify.com/storage/datasets/${run.defaultDatasetId}`);
const { items } = await client.dataset(run.defaultDatasetId).listItems();
items.forEach((item) => {
    console.dir(item);
});

// 📚 Want to learn more 📖? Go to → https://docs.apify.com/api/client/js/docs
```

## Example output

See [`sample-output.json`](./sample-output.json) for a full example response. Each scraped product includes:

- `productId`, `sellerId`, `url`, `countryCode`
- `title`, `brand`, `categoryPath`
- `price`, `originalPrice`, `discountPercent`, `currency`
- `soldCount`, `availableQuantity`
- `ratingScore`, `ratingCount`, `ratingDistribution`
- `images` — array of product image URLs
- `variants` — SKU-level breakdown with `skuId`, `skuName`, `propertyPairs`, stock, pre-order status
- `shop` — seller info including `shopName`, `shopRating`, `soldCount`, `followersCount`, `region`
- `scrapedAt` — ISO timestamp

## Use cases

- **Price & discount monitoring** — track price drops and promotional discounts on TikTok Shop products
- **Competitor research** — analyze top-selling products, rating distributions, and seller performance
- **Catalog ingestion** — pull product data into your own ecommerce dashboards or BI tools
- **Trend discovery** — find viral products by sold count, follower growth, and review velocity
- **Affiliate & dropshipping** — sync product details, images, and stock into your storefront

## Try the actor on Apify

**[Open the TikTok Shop Product Scraper on Apify](https://apify.com/piotrv1001/tiktok-shop-product-scraper)**

## Related resources

- Full guide: [How to scrape TikTok Shop products](https://www.falconscrape.com/blog/how-to-scrape-tiktok-shop-products)

## License

MIT

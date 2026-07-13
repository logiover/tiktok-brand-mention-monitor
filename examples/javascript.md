# JavaScript examples — TikTok Brand Mention Monitor

Call the [TikTok Brand Monitoring & Mention Tracker](https://apify.com/logiover/tiktok-brand-mention-monitor) from Node.js with the official `apify-client`.

## Install

```bash
npm install apify-client
```

## Run and collect all mentions

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_TOKEN' });

const run = await client.actor('logiover/tiktok-brand-mention-monitor').call({
    keywords: ['nike', 'adidas', 'new balance'],
    maxVideosPerKeyword: 100,
    maxAgeDays: 1,
    sortBy: 'recent',
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(`Collected ${items.length} mentions`);
console.log(items[0]);
```

## Split results by brand using matchedKeyword

```javascript
const byBrand = {};
for (const video of items) {
    const brand = video.matchedKeyword;
    byBrand[brand] ??= { count: 0, views: 0 };
    byBrand[brand].count += 1;
    byBrand[brand].views += video.playCount ?? 0;
}
console.table(byBrand); // share-of-voice per brand
```

## Daily scheduled-style run, organic only

```javascript
const run = await client.actor('logiover/tiktok-brand-mention-monitor').call({
    keywords: ['#mybrandlaunch', 'my saas product'],
    includeAds: false,
    maxAgeDays: 1,
    maxResults: 500,
});
```

## Stream items without loading everything into memory

```javascript
const dataset = client.dataset(run.defaultDatasetId);
let offset = 0;
const limit = 1000;
while (true) {
    const { items } = await dataset.listItems({ offset, limit });
    if (items.length === 0) break;
    for (const v of items) console.log(v.matchedKeyword, v.url);
    offset += items.length;
}
```

Docs: [apify-client for JavaScript](https://docs.apify.com/api/client/js/)

See also: [cli.md](./cli.md) · [api-curl.md](./api-curl.md) · [python.md](./python.md)

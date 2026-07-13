# API / curl examples — TikTok Brand Mention Monitor

Call the [TikTok Brand Monitoring & Mention Tracker](https://apify.com/logiover/tiktok-brand-mention-monitor) over the Apify REST API. Replace `YOUR_TOKEN` with your Apify API token.

## Run and get results in one request (synchronous)

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~tiktok-brand-mention-monitor/run-sync-get-dataset-items?token=YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
        "keywords": ["nike", "adidas"],
        "maxVideosPerKeyword": 100,
        "maxAgeDays": 1
      }'
```

## Get results as CSV

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~tiktok-brand-mention-monitor/run-sync-get-dataset-items?token=YOUR_TOKEN&format=csv" \
  -H "Content-Type: application/json" \
  -d '{ "keywords": ["#stanleycup"], "maxAgeDays": 7 }' \
  -o tiktok-mentions.csv
```

## Start an async run (for large jobs)

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~tiktok-brand-mention-monitor/runs?token=YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
        "keywords": ["#mybrandlaunch", "my saas product"],
        "maxVideosPerKeyword": 200,
        "includeAds": false,
        "maxResults": 500
      }'
```

The response includes a run `id` and `defaultDatasetId`.

## Poll run status

```bash
curl "https://api.apify.com/v2/actor-runs/RUN_ID?token=YOUR_TOKEN"
```

## Fetch dataset items after the run finishes

```bash
curl "https://api.apify.com/v2/datasets/DATASET_ID/items?token=YOUR_TOKEN&format=json"
```

Docs: [Apify API reference](https://docs.apify.com/api/v2)

See also: [cli.md](./cli.md) · [javascript.md](./javascript.md) · [python.md](./python.md)

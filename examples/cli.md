# CLI examples — TikTok Brand Mention Monitor

Run the [TikTok Brand Monitoring & Mention Tracker](https://apify.com/logiover/tiktok-brand-mention-monitor) from your terminal with the Apify CLI. These snippets **call the hosted actor** — no scraping code lives here.

## Install & log in

```bash
npm install -g apify-cli
apify login   # paste your Apify API token
```

## Monitor one brand plus its hashtag (fresh posts only)

```bash
apify call logiover/tiktok-brand-mention-monitor --input '{
  "keywords": ["stanley cup", "stanley tumbler", "#stanleycup"],
  "maxVideosPerKeyword": 150,
  "maxAgeDays": 7,
  "includeAds": true
}'
```

## Daily brand-vs-competitor share-of-voice

```bash
apify call logiover/tiktok-brand-mention-monitor --input '{
  "keywords": ["nike", "adidas", "new balance"],
  "maxVideosPerKeyword": 100,
  "maxAgeDays": 1,
  "sortBy": "recent"
}'
```

## Campaign hashtag tracking, organic only

```bash
apify call logiover/tiktok-brand-mention-monitor --input '{
  "keywords": ["#mybrandlaunch", "my saas product"],
  "maxVideosPerKeyword": 200,
  "includeAds": false,
  "maxResults": 500
}'
```

## Run with defaults (popular default keyword)

```bash
apify call logiover/tiktok-brand-mention-monitor
```

## Save the dataset to a file

```bash
# Get the last run's dataset as CSV
apify datasets get-items --dataset default --format csv > tiktok-mentions.csv
```

See also: [api-curl.md](./api-curl.md) · [javascript.md](./javascript.md) · [python.md](./python.md)

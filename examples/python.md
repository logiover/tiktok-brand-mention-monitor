# Python examples — TikTok Brand Mention Monitor

Call the [TikTok Brand Monitoring & Mention Tracker](https://apify.com/logiover/tiktok-brand-mention-monitor) from Python with the official `apify-client`.

## Install

```bash
pip install apify-client
```

## Run and collect all mentions

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_TOKEN")

run = client.actor("logiover/tiktok-brand-mention-monitor").call(run_input={
    "keywords": ["nike", "adidas", "new balance"],
    "maxVideosPerKeyword": 100,
    "maxAgeDays": 1,
    "sortBy": "recent",
})

items = list(client.dataset(run["defaultDatasetId"]).iterate_items())
print(f"Collected {len(items)} mentions")
print(items[0])
```

## Share-of-voice per brand with matchedKeyword

```python
from collections import defaultdict

stats = defaultdict(lambda: {"count": 0, "views": 0})
for video in items:
    brand = video.get("matchedKeyword")
    stats[brand]["count"] += 1
    stats[brand]["views"] += video.get("playCount") or 0

for brand, s in stats.items():
    print(brand, s)
```

## Export to a pandas DataFrame / CSV

```python
import pandas as pd

df = pd.DataFrame(items)
df.to_csv("tiktok-mentions.csv", index=False)
print(df[["matchedKeyword", "playCount", "likeCount", "url"]].head())
```

## Campaign tracking, organic only

```python
run = client.actor("logiover/tiktok-brand-mention-monitor").call(run_input={
    "keywords": ["#mybrandlaunch", "my saas product"],
    "includeAds": False,
    "maxAgeDays": 1,
    "maxResults": 500,
})
```

Docs: [apify-client for Python](https://docs.apify.com/api/client/python/)

See also: [cli.md](./cli.md) · [api-curl.md](./api-curl.md) · [javascript.md](./javascript.md)

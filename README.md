# TikTok Brand Monitoring & Mention Tracker

[![Apify Actor](https://img.shields.io/badge/Apify-Actor-00A67E?logo=apify&logoColor=white)](https://apify.com/logiover/tiktok-brand-mention-monitor)
[![No API key](https://img.shields.io/badge/No%20API%20key-required-2ea44f)](https://apify.com/logiover/tiktok-brand-mention-monitor)
[![Pay per result](https://img.shields.io/badge/Pricing-Pay%20per%20result-1C7ED6)](https://apify.com/logiover/tiktok-brand-mention-monitor)

### ▶️ [Run TikTok Brand Mention Monitor on Apify](https://apify.com/logiover/tiktok-brand-mention-monitor)

> **This repository is documentation only.** The actor itself runs on the Apify platform — click the button above to open it, then **Try for free**.

**TikTok brand monitoring and social-listening** made simple. Give this actor a list of brand names, products, campaigns, competitors or `#hashtags` and it turns each term into a continuously updated feed of matching TikTok videos, complete with full engagement metrics and author details — **no login, no cookies, no API key**. Every video is tagged with the exact `matchedKeyword` it was found for, so a single scheduled run can track several brands at once and measure your **share-of-voice on TikTok**.

Point it at your brand plus its top competitors, set a freshness window, schedule a daily run, and let your mention feed build up over time. Because it reads only public video data through residential proxies, there is **zero ban risk to any TikTok account**. It's the practical **TikTok mention-monitoring API alternative** for marketers who need structured data instead of endless manual scrolling.

---

## ✨ What you get

Every TikTok video that matches one of your tracked keywords is saved as one clean, flat row:

| Field | Description |
|---|---|
| `videoId` | TikTok's unique numeric video ID |
| `url` | Canonical link to the video on TikTok |
| `description` | The video caption / description text where the term appears |
| `createTime` | Post time as a Unix epoch (seconds) |
| `postedAt` | Post time as an ISO 8601 timestamp |
| `durationSec` | Video length in seconds |
| `isAd` | Whether the video is a promoted / ad post |
| `playCount` | Views (overflow-safe, accurate into the millions) |
| `likeCount` | Likes |
| `commentCount` | Comments |
| `shareCount` | Shares |
| `saveCount` | Saves / favorites |
| `hashtags` | Array of hashtag titles attached to the video |
| `music` | The sound used: `id`, `title`, `author` |
| `author` | The posting account: `username`, `nickname`, `verified`, `secUid`, `avatar` |
| `matchedKeyword` | Which tracked keyword this video was found for |
| `scrapedAt` | When the row was collected (ISO 8601) |

---

## 💡 Use cases

- **Brand monitoring & social listening** — catch organic mentions, UGC and customer reactions you would never find scrolling by hand.
- **Competitor intelligence** — track rivals' branded content, keyword by keyword, and see how much reach it pulls.
- **Campaign & hashtag measurement** — quantify the views, likes and shares a product launch or `#campaign` generates over its lifecycle.
- **Share-of-voice tracking** — compare mention counts and engagement across brands using the `matchedKeyword` tag on every row.
- **Influencer & UGC discovery** — surface creators already talking about you, with their handle and verified status ready for outreach.
- **PR & crisis alerts** — spot a spike early with a daily scheduled run, before it becomes a problem (or a missed opportunity).
- **Trend research** — mine `hashtags` and `music` on matching videos to see which sounds and tag clusters drive your category.

---

## 🚀 Quick start

You can run this TikTok brand monitor four ways. Empty input works — it monitors a popular default keyword so you can see the output shape instantly.

### 1) Apify Console (no code)

1. Open the actor: **[apify.com/logiover/tiktok-brand-mention-monitor](https://apify.com/logiover/tiktok-brand-mention-monitor)**
2. Click **Try for free**.
3. Add your `keywords` (brands, products, competitors or `#hashtags`), or leave everything empty to get thousands of default results.
4. Click **Start**, then export the dataset as CSV, JSON or Excel.

### 2) Apify CLI

```bash
npm install -g apify-cli
apify login
apify call logiover/tiktok-brand-mention-monitor \
  --input '{ "keywords": ["nike", "adidas"], "maxAgeDays": 1 }'
```

### 3) API / curl

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~tiktok-brand-mention-monitor/run-sync-get-dataset-items?token=YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
        "keywords": ["stanley cup", "#stanleycup"],
        "maxVideosPerKeyword": 100,
        "maxAgeDays": 7
      }'
```

### 4) apify-client (JavaScript)

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_TOKEN' });

const run = await client.actor('logiover/tiktok-brand-mention-monitor').call({
    keywords: ['nike', 'adidas', 'new balance'],
    maxVideosPerKeyword: 100,
    maxAgeDays: 1,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

### 5) apify-client (Python)

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_TOKEN")

run = client.actor("logiover/tiktok-brand-mention-monitor").call(run_input={
    "keywords": ["nike", "adidas", "new balance"],
    "maxVideosPerKeyword": 100,
    "maxAgeDays": 1,
})

for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

More detailed, copy-pasteable examples live in [`examples/`](./examples).

---

## 📥 Input

Every field is optional — run with empty input to monitor a popular default keyword.

| Field | Type | Description |
|---|---|---|
| `keywords` | array | Brand names, products, campaigns or any keyword / `#hashtag` to track. Each runs its own TikTok search and is tagged on the output. |
| `maxVideosPerKeyword` | integer | How many videos to capture per keyword. Default `100`. |
| `maxAgeDays` | integer | Keep only videos posted within this many days — ideal for recurring monitoring. `0` = no date filter. |
| `includeAds` | boolean | Keep promoted / ad videos in the results. Default `true`. |
| `sortBy` | select | Order videos before saving: `relevance`, `views`, `likes`, `recent`. |
| `region` | select | Proxy country so TikTok serves that region's results (e.g. `US`, `GB`, `DE`, `BR`, `JP`). Default `US`. |
| `language` | select | Preferred TikTok interface language for the search. Default auto (English). |
| `maxResults` | integer | Global cap on videos saved across all keywords. `0` = unlimited. |
| `proxyConfiguration` | object | Pre-configured to use residential proxies. Leave the default. |

---

## 📤 Output

A realistic sample row (fields trimmed for readability):

```json
{
  "videoId": "7613053792145290000",
  "url": "https://www.tiktok.com/@example_user/video/7613053792145290000",
  "description": "brand caption text with #hashtags",
  "createTime": 1740825019,
  "postedAt": "2026-03-01T12:30:19.000Z",
  "durationSec": 15,
  "isAd": false,
  "playCount": 1500000,
  "likeCount": 16400,
  "commentCount": 770,
  "shareCount": 10300,
  "saveCount": 13300,
  "hashtags": ["examplebrand", "fyp"],
  "music": { "id": "7608412345678900000", "title": "original sound", "author": "Example Artist" },
  "author": { "username": "example_user", "nickname": "Example", "verified": false },
  "matchedKeyword": "example brand",
  "scrapedAt": "2026-07-06T09:00:00.000Z"
}
```

---

## 🔌 Integrations & automation

- **Schedules** — open the **Schedules** tab in the Apify Console and point a daily run at this actor with `maxAgeDays: 1` for a rolling, hands-off mention feed.
- **Webhooks** — fire an Apify webhook when a run finishes so a mention spike triggers a Slack or email alert.
- **Export to Google Sheets / S3** — push new mentions straight into a sheet or bucket for a live dashboard.
- **Zapier / Make / n8n / Pipedream** — connect via the Apify integration to route each new mention into Airtable, a CRM, a BI tool or a chat channel.
- **API & clients** — drive everything from the [Apify API](https://docs.apify.com/api/v2) or the JavaScript / Python clients.

---

## 📦 Export formats

Download any run's dataset as **CSV**, **JSON**, **JSONL**, **Excel (XLSX)**, **XML** or **HTML** from the run page, or fetch it programmatically through the Apify API.

---

## ❓ FAQ

### How do I monitor TikTok mentions of my brand?
Add your brand names, products and `#hashtags` to `keywords`, set `maxAgeDays` to `1`, and schedule a daily run. Each run appends only the newest matching videos, with full engagement metrics, to your dataset.

### Is this a TikTok mention-monitoring API alternative?
Yes. TikTok has no public mention-monitoring API, so this actor acts as a **TikTok API alternative** — it reads public video data by keyword and returns structured rows, no API key required.

### Can I scrape TikTok without an API key or login?
Yes. It collects public TikTok video data by keyword **without any login, cookies or API key**, using residential proxies, so there is zero ban risk to any account.

### Can I track several brands or competitors at once?
Yes. Add them all to `keywords`; every result carries the `matchedKeyword` it came from, so you can measure share-of-voice by comparing mention counts, views and engagement across brands.

### How do I keep only fresh mentions?
Set `maxAgeDays` to `1` or `7` and schedule the run. Each run adds only videos posted inside that window — perfect for a daily monitoring feed.

### How is this different from a plain hashtag scraper?
It is built for ongoing monitoring: date filtering (`maxAgeDays`), an ad-vs-organic flag (`isAd`), and a `matchedKeyword` field on every row so multiple brands can be tracked in one scheduled job.

### How many results can I get?
As many as you need. Raise `maxVideosPerKeyword` for depth per term, add more keywords for breadth, and set `maxResults` as a global cap (or `0` for unlimited).

### How do I export TikTok mention data to CSV or Excel?
Every matching video is one row. Use the **Export** button on the run page to download CSV, JSON, JSONL, Excel or XML, or pull the dataset through the Apify API.

### Is it free?
The actor uses Apify's pay-per-result pricing with no monthly minimum and no TikTok API fees. Small daily monitoring runs cost only pennies; see the **Pricing** tab on the actor page for current rates.

### Is it legal to scrape TikTok mentions?
The actor collects only **publicly available** video data. You are responsible for complying with TikTok's Terms and applicable laws, including data-protection rules such as the GDPR when handling creator information.

---

## 🔗 Related actors by logiover

- **[TikTok Hashtag & Keyword Video Scraper](https://apify.com/logiover/tiktok-hashtag-video-scraper)** — deeper, higher-volume video pulls by hashtag or keyword.
- **[TikTok Creator Lead Finder](https://apify.com/logiover/tiktok-creator-lead-finder)** — turn creators talking about you into outreach leads.
- **[TikTok Sound & Music Scraper](https://apify.com/logiover/tiktok-sound-video-scraper)** — every video using a specific TikTok sound.
- **[TikTok Email & Profile Scraper](https://apify.com/logiover/tiktok-profile-email-scraper)** — bulk profile data and contact enrichment.

👉 Browse all **[logiover scrapers on Apify](https://apify.com/logiover)**.

---

📄 **Documentation only** — the Actor runs on the Apify platform. ▶️ Run it: **[apify.com/logiover/tiktok-brand-mention-monitor](https://apify.com/logiover/tiktok-brand-mention-monitor)**

Licensed under the [MIT License](./LICENSE) · © 2026 logiover

# TikTok Email Finder: Creator Emails by Niche

Searches TikTok for creators by keyword (small business tips, real estate agent), then reads each profile: followers, engagement and median views from recent videos, bio links and the email the creator published in their bio, link-in-bio page or website. Only creators with an email are kept and billed.

- Actor: [`openclawai/influencer-finder`](https://apify.com/openclawai/influencer-finder) on Apify, billed per result
- Tested: Dec 2, 2026, build 0.1.23: 5 creators in 50 s
- Task page with sample rows: [datapika.com/tasks/influencer-finder/tiktok-email-finder-by-niche](https://datapika.com/tasks/influencer-finder/tiktok-email-finder-by-niche)
- Input file: [`influencer-finder/tiktok-email-finder-by-niche.json`](../../influencer-finder/tiktok-email-finder-by-niche.json)

## Input

The exact JSON input of the "TikTok Email Finder: Creator Emails by Niche" task. Change the values to make your own version.

```json
{
  "keywords": [
    "small business tips",
    "real estate agent"
  ],
  "platforms": [
    "tiktok"
  ],
  "onlyWithEmail": true,
  "maxCreators": 25
}
```

## TikTok Email Finder: Creator Emails by Niche with curl

Runs the task and returns the rows as a JSON array in one request. `maxTotalChargeUsd=1` stops the run once it has cost $1. Needs an Apify API token in `APIFY_TOKEN`.

```bash
curl -s -X POST "https://api.apify.com/v2/acts/openclawai~influencer-finder/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  --data @- <<'JSON'
{
  "keywords": [
    "small business tips",
    "real estate agent"
  ],
  "platforms": [
    "tiktok"
  ],
  "onlyWithEmail": true,
  "maxCreators": 25
}
JSON
```

## TikTok Email Finder: Creator Emails by Niche with Python

Uses the official Apify client (`pip install apify-client`). `max_total_charge_usd` caps the cost of the run.

```python
import os
from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run_input = {
    "keywords": ["small business tips", "real estate agent"],
    "platforms": ["tiktok"],
    "onlyWithEmail": True,
    "maxCreators": 25,
}
run = client.actor("openclawai/influencer-finder").call(run_input=run_input, max_total_charge_usd=1)
dataset_id = run["defaultDatasetId"] if isinstance(run, dict) else run.default_dataset_id
for row in client.dataset(dataset_id).iterate_items():
    print(row)
```

## TikTok Email Finder: Creator Emails by Niche with JavaScript

Uses the official Apify client for Node.js (`npm install apify-client`), as an ES module. `maxTotalChargeUsd` caps the cost of the run.

```js
import { ApifyClient } from "apify-client";

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const input = {
  "keywords": [
    "small business tips",
    "real estate agent"
  ],
  "platforms": [
    "tiktok"
  ],
  "onlyWithEmail": true,
  "maxCreators": 25
};
const run = await client.actor("openclawai/influencer-finder").call(input, { maxTotalChargeUsd: 1 });
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

## Output fields

| Field | Column |
|---|---|
| `name` | Name |
| `handle` | Handle |
| `platform` | Platform |
| `followers` | Followers |
| `engagement_rate_pct` | Engagement % |
| `view_rate_pct` | View rate % |
| `email` | Email |
| `email_status` | Email status |
| `lead_score` | Score |
| `lead_grade` | Grade |
| `matched_keyword` | Keyword |
| `profile_url` | Profile |

## Questions

### Can I look up the email of one TikTok account?

Yes. Put the handle or profile link in profiles instead of keywords. You get the account with any email it published.

### How many creators have an email?

It depends on the niche. Creators who sell, coach or take brand deals publish contact details far more often than hobby accounts.

### What do I pay?

Only for creators delivered after your filters. With onlyWithEmail on, creators without an email are skipped and not billed.

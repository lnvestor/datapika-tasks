# Micro Influencers With Emails: TikTok, Instagram, YouTube

Searches TikTok, Instagram and YouTube for creators in your niche with 5,000 to 100,000 followers, then reads each profile: followers, engagement from recent posts, sponsored posts, bio links and the emails the creator published. Only creators with an email are kept and billed.

- Actor: [`openclawai/influencer-finder`](https://apify.com/openclawai/influencer-finder) on Apify, billed per result
- Tested: Dec 2, 2026, build 0.1.23: 5 creators in 45 s
- Task page with sample rows: [datapika.com/tasks/influencer-finder/micro-influencers-with-emails](https://datapika.com/tasks/influencer-finder/micro-influencers-with-emails)
- Input file: [`influencer-finder/micro-influencers-with-emails.json`](../../influencer-finder/micro-influencers-with-emails.json)

## Input

The exact JSON input of the "Micro Influencers With Emails: TikTok, Instagram, YouTube" task. Change the values to make your own version.

```json
{
  "keywords": [
    "vegan recipes",
    "home workout"
  ],
  "platforms": [
    "tiktok",
    "instagram",
    "youtube"
  ],
  "minFollowers": 5000,
  "maxFollowers": 100000,
  "onlyWithEmail": true,
  "maxCreators": 30
}
```

## Micro Influencers With Emails: TikTok, Instagram, YouTube with curl

Runs the task and returns the rows as a JSON array in one request. `maxTotalChargeUsd=1` stops the run once it has cost $1. Needs an Apify API token in `APIFY_TOKEN`.

```bash
curl -s -X POST "https://api.apify.com/v2/acts/openclawai~influencer-finder/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  --data @- <<'JSON'
{
  "keywords": [
    "vegan recipes",
    "home workout"
  ],
  "platforms": [
    "tiktok",
    "instagram",
    "youtube"
  ],
  "minFollowers": 5000,
  "maxFollowers": 100000,
  "onlyWithEmail": true,
  "maxCreators": 30
}
JSON
```

## Micro Influencers With Emails: TikTok, Instagram, YouTube with Python

Uses the official Apify client (`pip install apify-client`). `max_total_charge_usd` caps the cost of the run.

```python
import os
from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run_input = {
    "keywords": ["vegan recipes", "home workout"],
    "platforms": ["tiktok", "instagram", "youtube"],
    "minFollowers": 5000,
    "maxFollowers": 100000,
    "onlyWithEmail": True,
    "maxCreators": 30,
}
run = client.actor("openclawai/influencer-finder").call(run_input=run_input, max_total_charge_usd=1)
dataset_id = run["defaultDatasetId"] if isinstance(run, dict) else run.default_dataset_id
for row in client.dataset(dataset_id).iterate_items():
    print(row)
```

## Micro Influencers With Emails: TikTok, Instagram, YouTube with JavaScript

Uses the official Apify client for Node.js (`npm install apify-client`), as an ES module. `maxTotalChargeUsd` caps the cost of the run.

```js
import { ApifyClient } from "apify-client";

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const input = {
  "keywords": [
    "vegan recipes",
    "home workout"
  ],
  "platforms": [
    "tiktok",
    "instagram",
    "youtube"
  ],
  "minFollowers": 5000,
  "maxFollowers": 100000,
  "onlyWithEmail": true,
  "maxCreators": 30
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

### What counts as a micro influencer here?

A creator with 5,000 to 100,000 followers. Change minFollowers and maxFollowers to set your own band, for example 1,000 to 10,000 for nano influencers.

### Where do the emails come from?

Only emails the creator published: their bio, their link-in-bio page, their own website or their other social profiles. Each email shows its source and a mail-server check. Nothing is guessed.

### Can I search one platform only?

Yes. Keep one value in platforms, such as tiktok. You can also add twitch, threads, bluesky, kick, pinterest or podcast.

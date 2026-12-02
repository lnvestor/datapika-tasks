# Influencer Database by Niche: TikTok, Instagram and YouTube

Searches TikTok, Instagram and YouTube for creators in several niches at once (coffee, yoga, sustainable fashion) and returns one row per creator: platform, followers, engagement from recent posts, sponsored posts and the brands they tag, links, published emails and a 0-100 lead score. Re-run it any time for fresh numbers.

- Actor: [`openclawai/influencer-finder`](https://apify.com/openclawai/influencer-finder) on Apify, billed per result
- Tested: Dec 2, 2026, build 0.1.23: 5 creators in 48 s
- Task page with sample rows: [datapika.com/tasks/influencer-finder/influencer-database-by-niche](https://datapika.com/tasks/influencer-finder/influencer-database-by-niche)
- Input file: [`influencer-finder/influencer-database-by-niche.json`](../../influencer-finder/influencer-database-by-niche.json)

## Input

The exact JSON input of the "Influencer Database by Niche: TikTok, Instagram and YouTube" task. Change the values to make your own version.

```json
{
  "keywords": [
    "coffee",
    "yoga",
    "sustainable fashion"
  ],
  "platforms": [
    "tiktok",
    "instagram",
    "youtube"
  ],
  "maxCreators": 40
}
```

## Influencer Database by Niche: TikTok, Instagram and YouTube with curl

Runs the task and returns the rows as a JSON array in one request. `maxTotalChargeUsd=1` stops the run once it has cost $1. Needs an Apify API token in `APIFY_TOKEN`.

```bash
curl -s -X POST "https://api.apify.com/v2/acts/openclawai~influencer-finder/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  --data @- <<'JSON'
{
  "keywords": [
    "coffee",
    "yoga",
    "sustainable fashion"
  ],
  "platforms": [
    "tiktok",
    "instagram",
    "youtube"
  ],
  "maxCreators": 40
}
JSON
```

## Influencer Database by Niche: TikTok, Instagram and YouTube with Python

Uses the official Apify client (`pip install apify-client`). `max_total_charge_usd` caps the cost of the run.

```python
import os
from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run_input = {
    "keywords": ["coffee", "yoga", "sustainable fashion"],
    "platforms": ["tiktok", "instagram", "youtube"],
    "maxCreators": 40,
}
run = client.actor("openclawai/influencer-finder").call(run_input=run_input, max_total_charge_usd=1)
dataset_id = run["defaultDatasetId"] if isinstance(run, dict) else run.default_dataset_id
for row in client.dataset(dataset_id).iterate_items():
    print(row)
```

## Influencer Database by Niche: TikTok, Instagram and YouTube with JavaScript

Uses the official Apify client for Node.js (`npm install apify-client`), as an ES module. `maxTotalChargeUsd` caps the cost of the run.

```js
import { ApifyClient } from "apify-client";

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const input = {
  "keywords": [
    "coffee",
    "yoga",
    "sustainable fashion"
  ],
  "platforms": [
    "tiktok",
    "instagram",
    "youtube"
  ],
  "maxCreators": 40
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

### How is this different from a paid influencer database?

The data is collected when you run it, from public profiles, so follower counts and engagement are current. You pay per creator delivered, with no subscription.

### Which platforms are covered?

TikTok, Instagram and YouTube in this example. Add twitch, threads, bluesky, kick, pinterest or podcast to platforms to search them in the same run.

### Can I keep only creators with an email?

Yes. Turn on onlyWithEmail. Creators without a published email are then skipped and not billed.

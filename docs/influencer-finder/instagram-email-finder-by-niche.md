# Instagram Email Finder: Creator Emails by Niche

Searches Instagram for accounts in your niche (interior designer, wedding photographer), then reads each profile: followers, engagement from recent posts, business category, bio links and the email the account published in its bio, link-in-bio page or website. Only accounts with an email are kept and billed.

- Actor: [`openclawai/influencer-finder`](https://apify.com/openclawai/influencer-finder) on Apify, billed per result
- Tested: Dec 2, 2026, build 0.1.23: 5 creators in 126 s
- Task page with sample rows: [datapika.com/tasks/influencer-finder/instagram-email-finder-by-niche](https://datapika.com/tasks/influencer-finder/instagram-email-finder-by-niche)
- Input file: [`influencer-finder/instagram-email-finder-by-niche.json`](../../influencer-finder/instagram-email-finder-by-niche.json)

## Input

The exact JSON input of the "Instagram Email Finder: Creator Emails by Niche" task. Change the values to make your own version.

```json
{
  "keywords": [
    "interior designer",
    "wedding photographer"
  ],
  "platforms": [
    "instagram"
  ],
  "onlyWithEmail": true,
  "maxCreators": 25
}
```

## Instagram Email Finder: Creator Emails by Niche with curl

Runs the task and returns the rows as a JSON array in one request. `maxTotalChargeUsd=1` stops the run once it has cost $1. Needs an Apify API token in `APIFY_TOKEN`.

```bash
curl -s -X POST "https://api.apify.com/v2/acts/openclawai~influencer-finder/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  --data @- <<'JSON'
{
  "keywords": [
    "interior designer",
    "wedding photographer"
  ],
  "platforms": [
    "instagram"
  ],
  "onlyWithEmail": true,
  "maxCreators": 25
}
JSON
```

## Instagram Email Finder: Creator Emails by Niche with Python

Uses the official Apify client (`pip install apify-client`). `max_total_charge_usd` caps the cost of the run.

```python
import os
from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run_input = {
    "keywords": ["interior designer", "wedding photographer"],
    "platforms": ["instagram"],
    "onlyWithEmail": True,
    "maxCreators": 25,
}
run = client.actor("openclawai/influencer-finder").call(run_input=run_input, max_total_charge_usd=1)
dataset_id = run["defaultDatasetId"] if isinstance(run, dict) else run.default_dataset_id
for row in client.dataset(dataset_id).iterate_items():
    print(row)
```

## Instagram Email Finder: Creator Emails by Niche with JavaScript

Uses the official Apify client for Node.js (`npm install apify-client`), as an ES module. `maxTotalChargeUsd` caps the cost of the run.

```js
import { ApifyClient } from "apify-client";

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const input = {
  "keywords": [
    "interior designer",
    "wedding photographer"
  ],
  "platforms": [
    "instagram"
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
| `email` | Email |
| `email_status` | Email status |
| `lead_score` | Score |
| `lead_grade` | Grade |
| `matched_keyword` | Keyword |
| `profile_url` | Profile |

## Questions

### Do I need an Instagram login?

No. It reads public profiles and pages, with no login, cookies or session.

### Can I check specific Instagram accounts?

Yes. Put handles or profile links in profiles. Each account comes back with any email it published.

### Are the emails verified?

Each email gets a mail-server check and a deliverability grade. Set onlyVerifiedEmail to keep only deliverable ones.

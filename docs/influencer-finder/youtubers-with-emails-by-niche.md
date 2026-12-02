# YouTuber Finder: YouTube Creators With Emails by Niche

Searches YouTube for channels in your niche (personal finance, budget travel), then reads each channel: subscribers, views on recent videos, posting cadence, links and the business email the creator published on their channel, link page or website. Only channels with an email are kept and billed.

- Actor: [`openclawai/influencer-finder`](https://apify.com/openclawai/influencer-finder) on Apify, billed per result
- Tested: Dec 2, 2026, build 0.1.23: 5 creators in 35 s
- Task page with sample rows: [datapika.com/tasks/influencer-finder/youtubers-with-emails-by-niche](https://datapika.com/tasks/influencer-finder/youtubers-with-emails-by-niche)
- Input file: [`influencer-finder/youtubers-with-emails-by-niche.json`](../../influencer-finder/youtubers-with-emails-by-niche.json)

## Input

The exact JSON input of the "YouTuber Finder: YouTube Creators With Emails by Niche" task. Change the values to make your own version.

```json
{
  "keywords": [
    "personal finance",
    "budget travel"
  ],
  "platforms": [
    "youtube"
  ],
  "onlyWithEmail": true,
  "maxCreators": 25
}
```

## YouTuber Finder: YouTube Creators With Emails by Niche with curl

Runs the task and returns the rows as a JSON array in one request. `maxTotalChargeUsd=1` stops the run once it has cost $1. Needs an Apify API token in `APIFY_TOKEN`.

```bash
curl -s -X POST "https://api.apify.com/v2/acts/openclawai~influencer-finder/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  --data @- <<'JSON'
{
  "keywords": [
    "personal finance",
    "budget travel"
  ],
  "platforms": [
    "youtube"
  ],
  "onlyWithEmail": true,
  "maxCreators": 25
}
JSON
```

## YouTuber Finder: YouTube Creators With Emails by Niche with Python

Uses the official Apify client (`pip install apify-client`). `max_total_charge_usd` caps the cost of the run.

```python
import os
from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run_input = {
    "keywords": ["personal finance", "budget travel"],
    "platforms": ["youtube"],
    "onlyWithEmail": True,
    "maxCreators": 25,
}
run = client.actor("openclawai/influencer-finder").call(run_input=run_input, max_total_charge_usd=1)
dataset_id = run["defaultDatasetId"] if isinstance(run, dict) else run.default_dataset_id
for row in client.dataset(dataset_id).iterate_items():
    print(row)
```

## YouTuber Finder: YouTube Creators With Emails by Niche with JavaScript

Uses the official Apify client for Node.js (`npm install apify-client`), as an ES module. `maxTotalChargeUsd` caps the cost of the run.

```js
import { ApifyClient } from "apify-client";

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const input = {
  "keywords": [
    "personal finance",
    "budget travel"
  ],
  "platforms": [
    "youtube"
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

### Does it need a YouTube API key?

No. It reads public channel pages, so there is no API key and no daily quota.

### Which emails do I get?

The ones the YouTuber published: the channel's about section, the description of their videos, their link page or their website. Each email has its source and a deliverability check.

### Can I filter by channel size?

Yes. Set minFollowers and maxFollowers, for example 10,000 to 250,000 subscribers.

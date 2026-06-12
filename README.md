# Newsletter Scraper (Substack) — examples

Runnable examples for the **[Substack Scraper — Publication Posts | $1.50/1K](https://apify.com/bovi/substack-publication)** on Apify.

Scrape any Substack newsletter's post list via the official Substack public API. No auth, no proxy. Title, subtitle, date, free/paid audience, type, reactions, restacks, podcast_url. Podcast posts billed at premium rate ($2.50/1K). Pay per post.

## What you get per record
`audience` · `canonical_url` · `comment_count` · `cover_image` · `parse_confidence` · `podcast_url` · `post_date` · `publication_slug` · `reactions_count` · `restacks` · `slug` · `subtitle` · `title` · `type` · `warnings` · `wordcount`

## Who uses this
- **Newsletter competitive research** — what topics and formats drive engagement in a niche, post by post.
- **Sponsorship lead-gen** — map publications by niche, cadence and traction before pitching.
- **Trend monitoring** — track what top newsletters in your space publish, weekly.

## Quickstart
1. Get your Apify token: <https://console.apify.com/account/integrations>
2. Run a language example below. Both call the actor and print the results.

| Example | File |
|---|---|
| Python (`apify-client`) | [`examples/python/run.py`](examples/python/run.py) |
| JavaScript (`apify-client`) | [`examples/javascript/run.js`](examples/javascript/run.js) |
| Sample output (real records) | [`examples/sample_output.json`](examples/sample_output.json) |

## Example input
```json
{
  "publication": "on",
  "maxPosts": 100
}
```

## Links
- **Actor on Apify Store:** <https://apify.com/bovi/substack-publication>
- **Apify client docs:** [Python](https://docs.apify.com/api/client/python/) · [JavaScript](https://docs.apify.com/api/client/js/)

---
_MIT-licensed examples. The actor runs on the caller's Apify account (you pay platform compute + per-result)._

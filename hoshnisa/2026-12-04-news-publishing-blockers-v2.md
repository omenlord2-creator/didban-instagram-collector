# Hoshnisa News Automation Status — 2026-12-04 (v2)

## What is fixed
- Metricool identity verified: Instagram @hoshnisa, blogId 8177721, userId 6436093, Asia/Tehran.
- RSS archive persistence fixed and archive file exists.
- Google DeepMind feed alternate endpoint was validated by the GitHub Actions collector: that run parsed 9/9 feeds and 218 unique records.
- The validation run failed during git push, not RSS collection. Root cause: another commit moved main between fetch/rebase and push (non-fast-forward / cannot lock ref race).
- Workflow commit db505c1 added rebase before push; that run still lost a race because another commit landed after the fetch.
- A stronger retry loop (fetch + rebase + push, up to five attempts) has now been committed as 57bba37b40e7e060267ce9fc5d089b673d5c8e6f. Its next run is not yet verified.

## Publishing status
There is still no automatic Instagram Story publisher every three hours. The current workflow is RSS collector only.

## Exact blockers
1. Metricool API access requires Advanced or Custom plan per Metricool's official API guide. Need the user to confirm this entitlement.
2. Need Metricool API token created in Metricool Account Settings > API and stored as GitHub Actions repository secret METRICOOL_API_TOKEN. Do not send token in chat or commit it.
3. Add a publisher step to the GitHub workflow using API authentication header X-Mc-Auth, userId=6436093, blogId=8177721, scheduler endpoint /api/v2/scheduler/posts.
4. Implement current-news dual-source verification, a unique 1080x1920 Story graphic, duplicate detection and publish status checks.
5. Keep Story assets free of links, mentions and interactive stickers for auto-publish compatibility.

## Cadence
GitHub cron remains every three hours at minute 17 UTC. ChatGPT recurring automations cannot run every three hours; supported recurrence is daily/weekly/monthly. The GitHub workflow is the correct scheduler for this cadence.

## User action required
Confirm Metricool Advanced or Custom API access, then create and add METRICOOL_API_TOKEN in GitHub repository Settings > Secrets and variables > Actions. The token must remain in GitHub, never in chat.

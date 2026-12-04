# Hoshnisa News Publishing Blockers — 2026-12-04

## Verified improvements
1. The alternate Google DeepMind feed endpoint was tested by GitHub Actions: the collector reached 9/9 successful feeds and parsed 218 items.
2. That run failed only at git push because the remote branch advanced concurrently (non-fast-forward rejection).
3. The workflow was patched to rebase the local RSS snapshot commit on origin/main before pushing: commit db505c1ba2a60377e763338ac1e319bb1e854fe5. A post-patch run is not yet visible/verified.
4. The RSS archive file is present in the repository.
5. Metricool read-only brand settings confirm brandId/blogId 8177721, userId 6436093, timezone Asia/Tehran, Instagram handle hoshnisa.

## Current exact blockers to publish every three hours
1. **Metricool API entitlement/token:** Official Metricool guidance says API access is limited to Advanced and Custom plans. An API token must be created under Account Settings > API and stored as a GitHub Actions secret named METRICOOL_API_TOKEN. Do not paste the token into chat or commit it to the repository.
2. **Publishing workflow:** Existing GitHub workflow only collects RSS. It does not generate story images or call Metricool's scheduler. The Metricool API supports POST /api/v2/scheduler/posts with X-Mc-Auth, userId=6436093 and blogId=8177721.
3. **News verification and visual asset:** Each post needs a current story supported by an official primary source and an independent source, plus a real 1080x1920 image. RSS headlines alone are leads and are not sufficient evidence. If no qualifying fresh item exists, the workflow should not fabricate a breaking story; it should use a clearly labelled evergreen explainer or skip the slot according to editorial policy.
4. **Meta/Metricool story restrictions:** Instagram Stories with links, mentions or interactive stickers cannot be auto-published via the supported third-party API; plain image/video stories can be auto-published. Keep news Story assets free of unsupported interactive features.

## Cadence truth
- GitHub Actions supports the configured cron every three hours at minute 17 UTC (20:47, 23:47, 02:47, etc. Tehran time).
- ChatGPT task automations do not support hourly or more frequent cadences; only once/daily/weekly/monthly. Do not use ChatGPT Automations for a three-hour schedule.
- No three-hour Instagram publishing automation is active yet. Do not report the RSS collector as an Instagram publisher.

## Next required user-side action
Confirm the Metricool account has Advanced or Custom API access. If yes, create the token in Metricool Account Settings > API and add it in GitHub:
Repository > Settings > Secrets and variables > Actions > New repository secret
Name: METRICOOL_API_TOKEN
Value: paste the Metricool API token directly in GitHub's secret field (not in ChatGPT).
The userId and blogId are already verified above; they do not need to be sent in chat.

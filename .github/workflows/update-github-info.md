---
name: update-github-info
description: Keep the GitHub Info page current with practical updates from the GitHub Blog and Changelog.
intent: Keep Mona's GitHub Info page useful and current with verified, practical information for developers.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
  pull-requests: read
tools:
  edit: true
  web-fetch:
  github:
    mode: gh-proxy
    toolsets: [default]
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
engine:
  id: copilot
  copilot-sdk: true
  fallback-models:
    - copilot/gpt-5.5
  harness:
    initial-delay-ms: 10000
    backoff-multiplier: 2
    max-delay-ms: 60000
safe-outputs:
  create-pull-request:
    title-prefix: "[GitHub Info] "
    draft: false
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info

Read `notes/mona-notes.md` and `site/content/github-info.md`. Fetch these sources:

- https://github.blog/latest/
- https://github.blog/changelog/
- https://awesome-copilot.github.com/workflows/

Use the latest relevant items from these sources to identify verified updates that help developers learn GitHub faster. Follow Mona's editorial guidance: keep summaries short and practical, and include a link to the source for every update derived from these sources.

Edit only `site/content/github-info.md`. Preserve its existing structure and themes, and do not add claims that the fetched sources do not support. Check for an existing open pull request from this workflow before proposing another, so you do not create a duplicate while Mona is reviewing an earlier update.

If there is a useful, verified change and no existing reviewable pull request, create one ready for Mona to review using the configured safe output. Summarize the changes and link their sources in the pull request description. Do not write directly to the repository or main branch. If the required files or sources are unavailable, use `report_incomplete` with a brief reason. If there is no useful update or an earlier pull request is still awaiting review, call `noop` with a brief reason.

If a model-provider or source request fails and prevents completing the check, use `report_incomplete` and identify the failing dependency, observed error or HTTP status, and whether retries were exhausted when known. Do not guess missing details or report `noop` as though there were no useful updates.

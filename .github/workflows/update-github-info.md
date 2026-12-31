---
name: update-github-info
description: Refresh the GitHub Info page with practical updates from official GitHub sources.
intent: Keep Mona's GitHub Info page current with concise, practical, source-backed developer guidance.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
  pull-requests: read
tools:
  edit:
  web-fetch:
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
engine:
  id: copilot
  copilot-sdk: true
safe-outputs:
  create-pull-request:
    base-branch: main
    draft: false
    reviewers: [mona]
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info

Read `notes/mona-notes.md` and the existing `site/content/github-info.md` before making any changes. Then web-fetch:

- https://github.blog/latest/
- https://github.blog/changelog/
- https://awesome-copilot.github.com/workflows/

Use only information supported by those official sources. Select recent updates that give developers practical GitHub guidance, fit the page's existing themes and editorial angle, and are not already covered. Keep additions short and useful, preserve the existing page structure and content, and cite each update with a descriptive link to its source. Do not invent details or make unrelated changes.

Before proposing a change, check for an open pull request that already proposes the same substantive update. If there is no new, relevant information, or an equivalent update is already under review, call `noop` with a brief reason. If required files or source pages cannot be read, or evidence is insufficient to make a reliable update, report the run as incomplete instead of guessing.

When a supported update is warranted, edit only `site/content/github-info.md` and use the configured `create-pull-request` safe output for Mona to review. Never push changes or write directly to `main`.

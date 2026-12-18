---
name: update-github-info
description: Propose practical, source-backed updates to the GitHub Info page for Mona's review.
intent: Keep the GitHub Info page accurate and useful to developers with evidence-backed updates from official GitHub sources.
strict: true
on:
  schedule:
    - cron: "0 9 * * *"
  workflow_dispatch:
permissions:
  contents: read
  pull-requests: read
engine:
  id: copilot
  copilot-sdk: true
model-routing: false
network:
  allowed:
    - defaults
    - github.blog
    - github.com
    - awesome-copilot.github.com
tools:
  edit: 
  web-fetch: 
safe-outputs:
  create-pull-request:
    draft: false
    reviewers: [mona]
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info

Read `notes/mona-notes.md` and the current `site/content/github-info.md` before
making changes. Use `web-fetch` to read
https://github.blog/latest/, https://github.blog/changelog/, and
https://awesome-copilot.github.com/workflows/. Select only noteworthy, current
items that give developers practical GitHub guidance.

Update only `site/content/github-info.md`. Keep the page concise and aligned
with Mona's editorial notes. Cite the relevant source for every new claim,
preserve relevant existing content, and do not invent or extrapolate details
beyond the sources.

If the sources contain no worthwhile updates, or the page already reflects
them, call `noop` with a brief reason. Otherwise, use the configured
`create-pull-request` safe output to open a non-draft pull request for Mona to
review. Never write directly to the repository's default branch or use another
write path.

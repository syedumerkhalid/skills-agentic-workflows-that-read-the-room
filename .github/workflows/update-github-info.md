---
name: update-github-info
description: Keep the GitHub Info website current with practical, source-linked updates.
intent: Keep Mona's GitHub Info website current with concise, practical updates backed by official GitHub sources.
on:
  schedule: daily
  workflow_dispatch:
  skip-if-match: 'is:pr is:open in:title "GitHub Info Update"'
permissions:
  contents: read
  pull-requests: read
strict: true
checkout: {}
engine:
  id: copilot
  copilot-sdk: true
network:
  allowed:
    - copilot
    - github.blog
    - github.com
    - awesome-copilot.github.com
tools:
  edit: true
  web-fetch: {}
safe-outputs:
  create-pull-request:
    title-prefix: "GitHub Info Update: "
    draft: false
    max: 1
    allowed-files:
      - site/content/github-info.md
---

# Update Mona's GitHub Info website

Read `notes/mona-notes.md` before making changes.

Use these sources:
- `notes/mona-notes.md`
- GitHub Blog: https://github.blog/latest/
- GitHub Changelog: https://github.blog/changelog/
- Awesome Copilot workflows: https://awesome-copilot.github.com/workflows/

Use the `web-fetch` tool to fetch the Awesome Copilot workflows page as an additional source.

Update `site/content/github-info.md` with concise,
practical updates for readers and include source context when content comes
from the GitHub Blog or GitHub Changelog.

Open a pull request for Mona to review. 
Use a pull request title that mentions Mona or GitHub Info. 
Do not write directly to `main`;
rely on `safe-outputs` with `create-pull-request`.
# yulin0629/ci-workflows

Shared reusable GitHub Actions workflows for personal repositories.

## `reusable-agy-review.yml`

Calls the dual-engine PR review service (Antigravity OCR Delegate + Native Open Code Review) on `ubuntu-latest`:

```yaml
name: Antigravity Code Review

on:
  pull_request:
    types: [opened, synchronize, ready_for_review, reopened]

concurrency:
  group: antigravity-review-${{ github.event.pull_request.number }}
  cancel-in-progress: true

jobs:
  antigravity-review:
    if: >-
      !github.event.pull_request.draft &&
      github.event.pull_request.head.repo.full_name == github.repository &&
      contains(fromJSON('["OWNER","MEMBER","COLLABORATOR"]'),
      github.event.pull_request.author_association)
    uses: yulin0629/ci-workflows/.github/workflows/reusable-agy-review.yml@main
    secrets:
      AGY_REVIEW_TOKEN: ${{ secrets.AGY_REVIEW_TOKEN }}
```

# The Accessibility Company scan: GitHub Action

Scan a deploy preview for accessibility violations and fail the pull request when it introduces new issues.

## Setup

1. Create a **webhook token** in [The Accessibility Company](https://app.theaccessibility.company) → Settings → Connections → Webhook tokens. Scans need a plan that can run them.
2. Add it as a repository secret: **Settings → Secrets → Actions → `TAC_TOKEN`**.
3. Give the job `pull-requests: write` so the action can post its comment (it needs only `contents: read` otherwise).
4. The action runs on the job's Node, which must be 22 or later. If the runner's default is older, add `actions/setup-node` before it, as below; otherwise the scan stops with a message saying so.

## Usage

```yaml
name: Accessibility check

on:
  pull_request:

jobs:
  a11y:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pull-requests: write
    steps:
      - uses: actions/setup-node@v4
        with:
          node-version: 22           # the scan needs Node 22 or later
      - uses: theaccessibilitycompany/tac-scan-action@v1
        with:
          tac-token: ${{ secrets.TAC_TOKEN }}
          url: ${{ env.DEPLOY_URL }}  # your preview deploy URL
          fail-on-severity: serious   # fail on serious+ (default)
          max-new: 0                  # max new issues before failing (default: 0)
          comment: true               # post PR comment (default: true)
```

The job fails when the gate fails, whether or not it comments. Pull requests from forks get no repository secrets, so the scan cannot run on them.

You need a **publicly-accessible deploy preview URL** for the scanner to reach. This works out of the box with Vercel, Netlify, Cloudflare Pages, and Heroku review apps.

### Vercel example

```yaml
- uses: amondnet/vercel-action@v25
  id: vercel
  with:
    vercel-token: ${{ secrets.VERCEL_TOKEN }}
- uses: theaccessibilitycompany/tac-scan-action@v1
  with:
    tac-token: ${{ secrets.TAC_TOKEN }}
    url: ${{ steps.vercel.outputs.preview-url }}
```

### Netlify example

```yaml
- uses: jsmrcaga/action-netlify-deploy@v2
  id: netlify
  with:
    NETLIFY_AUTH_TOKEN: ${{ secrets.NETLIFY_AUTH_TOKEN }}
    NETLIFY_SITE_ID: ${{ secrets.NETLIFY_SITE_ID }}
- uses: theaccessibilitycompany/tac-scan-action@v1
  with:
    tac-token: ${{ secrets.TAC_TOKEN }}
    url: ${{ steps.netlify.outputs.deploy-url }}
```

## Inputs

| Input | Description | Default |
|---|---|---|
| `tac-token` | Webhook token (required) | |
| `url` | Deploy preview URL to scan (required) | |
| `api-base` | API base URL | `https://app.theaccessibility.company` |
| `fail-on-severity` | Minimum severity to fail the gate | `serious` |
| `max-new` | Max new findings at/above severity before failing | `0` |
| `comment` | Post a summary comment on the PR | `true` |
| `timeout` | Scan timeout in seconds | `300` |

## Gate policy

The gate **fails when new findings** (vs the site's production baseline) at or above `fail-on-severity` exceed `max-new`. On the **first CI run** (no baseline), the gate passes in report-only mode so pre-existing issues don't cause false failures.

## Outputs

| Output | Description |
|---|---|
| `exit-code` | `0` the gate passed, `1` the gate failed, `2` an error or a failed scan (nothing was checked) |
| `summary-file` | Path to the JSON summary, when the scan ran |

## PR comment

When `comment: true`, the action posts (or updates its own earlier) PR comment with:

- Pass/fail status
- Violation / incomplete / pass counts
- Delta vs baseline (new, fixed, persisting)
- Top findings with rule ID, impact, selector, and WCAG Understanding links
- Collapsible advisory virtual screen reader transcript diff vs baseline, alongside any overlapping prior human Review verdicts on that page

## Other CI systems

The underlying CLI, [`@theaccessibilitycompany/scan-ci`](https://www.npmjs.com/package/@theaccessibilitycompany/scan-ci), works in any CI: GitLab CI, Bitbucket Pipelines, Jenkins, Buildkite, or local. See the [CLI and CI gate guide](https://docs.theaccessibility.company/guides/cli/) for full documentation.

## License

MIT

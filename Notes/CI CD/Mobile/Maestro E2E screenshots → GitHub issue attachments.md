---
title: Maestro E2E screenshots → GitHub issue attachments
created: 2026-07-31
tags:
  - maestro
  - e2e
  - github-actions
  - mac-mini
  - screenshots
---

# Maestro E2E screenshots → GitHub issue attachments

## Goal

Capture screenshots during Maestro e2e runs on the **self-hosted Mac Mini** (GitHub Actions), attach them to **GitHub issue comments** for **both passed and failed** runs, then **delete local PNGs** from the Mini.

## Current pipeline (today)

- Workflow: `.github/workflows/e2e.yml`
- Runner: `[self-hosted, macOS, ARM64]` (Mac Mini)
- Results kept locally: `~/maestro-e2e-runs/<run-id>-<attempt>-{android|ios}/`
- Today: JUnit + logs only — **no screenshots / issue attachments yet**
- Dashboard: posts JSON to Maestro dashboard (`DASHBOARD_URL`)

## Desired end-to-end flow

```mermaid
flowchart TD
  A[GitHub Actions trigger<br/>PR or workflow_dispatch] --> B[Self-hosted Mac Mini]
  B --> C[Build app + start Expo]
  C --> D[Run Maestro flows]
  D --> E[Always capture screenshots]
  E --> F[Always attach to issue comment]
  F --> G{Status}
  G -->|passed| H[Comment: ✅ + images]
  G -->|failed| I[Comment: ❌ + images]
  H --> J[Delete local PNGs from Mac Mini]
  I --> J
  J --> K[Optional: post status to Maestro dashboard]
```

## Implementation notes

### 1. Capturing screenshots

- Maestro already supports a `takeScreenshot: <name>` command inside flow YAML — add this at key steps rather than relying only on failure artifacts.
- On failure, Maestro auto-saves a screenshot + `.mp4` recording to the test output dir — make sure `--output` points into `~/maestro-e2e-runs/<run-id>-<attempt>-{android|ios}/`, which the pipeline already uses.
- Standardize a naming convention (e.g. `<flow-name>__<step>__{pass|fail}.png`) so the GitHub comment can group images per flow.

### 2. Attaching images to a GitHub issue comment

GitHub's REST API has no direct "upload image to comment" endpoint, so pick one:

- **Commit to an orphan branch** (e.g. `e2e-screenshots`), push the PNGs there, then reference them in the comment body via `raw.githubusercontent.com/<org>/<repo>/e2e-screenshots/<path>.png`. Simple, but the branch grows over time — needs periodic pruning or a retention job.
- **Upload as a workflow artifact** (`actions/upload-artifact`) and link the run/artifact URL in the comment instead of inlining images. Lower effort, but viewers have to click through rather than see thumbnails inline.
- **`gh issue comment`** (GitHub CLI, already available on most runners) is the easiest way to post the comment itself once you have image URLs — build the markdown body with `![](url)` per screenshot and pipe it in via `--body-file`.

### 3. Comment content

- Post one comment per run (not per flow) to avoid spamming the issue — batch all screenshots from the run into a single markdown body.
- Prefix with ✅/❌ and the run/attempt id, plus a link back to the Actions run for logs.
- Consider collapsing large image sets in a `<details>` block so the issue stays scannable.

### 4. Cleanup on the Mac Mini

- Since it's self-hosted, local disk isn't ephemeral — add an explicit `rm -rf ~/maestro-e2e-runs/<run-id>-*` step at the end of the job (in an `always()` step) so failed runs still clean up.
- If using the orphan-branch approach above, this cleanup is independent of pruning that branch — needs its own retention policy.

### Open questions

- Do we want screenshots on *every* run posted to the issue, or only flagged/failing steps by default (with full set available as an artifact link)?
- Which trigger(s) should post to an issue vs. just the PR — `workflow_dispatch` runs may not have an associated issue at all.

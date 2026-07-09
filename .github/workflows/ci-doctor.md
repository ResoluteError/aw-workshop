---
emoji: 🩺
description: When CI fails on main, download the logs, diagnose the root cause, open a diagnosis issue, and auto-fix simple bugs via a linked PR.

# AI engine: Anthropic's Claude. Requires repo secret ANTHROPIC_API_KEY.
engine: claude

# Trigger: run every time the "CI" workflow finishes on the main branch.
# The if: gate below narrows this to *failed* runs only.
on:
  workflow_run:
    workflows: ["CI"]
    types: [completed]
    branches: [main]

# Only investigate failures — skip success / cancelled / skipped conclusions.
if: ${{ github.event.workflow_run.conclusion == 'failure' }}

# Read-only agent job. The issue and PR are created by the safe-outputs jobs,
# which are granted their own scoped write permissions automatically.
# actions:read is needed to download the failed run's logs.
permissions:
  contents: read
  actions: read
  issues: read
  pull-requests: read

# DataOps: pre-download the failed run's logs, job/step status, and any existing
# open CI-failure issues, so the agent just reads compact files instead of calling
# the GitHub API itself. (These steps only use the API — no checkout needed here;
# gh-aw checks out the repo for the agent afterwards so it can read/edit source.)
steps:
  - name: Download failed CI run logs and open issues
    env:
      GH_TOKEN: ${{ github.token }}
      RUN_ID: ${{ github.event.workflow_run.id }}
      REPO: ${{ github.repository }}
    run: |
      set -euo pipefail
      mkdir -p /tmp/gh-aw/data

      # Run-level metadata.
      gh run view "$RUN_ID" --repo "$REPO" \
        --json databaseId,displayTitle,headBranch,headSha,conclusion,url,workflowName,createdAt \
        > /tmp/gh-aw/data/run.json

      # Per-job / per-step status, so the agent can pinpoint the failed step.
      gh api "repos/$REPO/actions/runs/$RUN_ID/jobs" --paginate \
        > /tmp/gh-aw/data/jobs.json

      # Logs from the failed steps only. Fall back to the full log if --log-failed
      # yields nothing, then trim to the last 400 lines to keep it compact.
      gh run view "$RUN_ID" --repo "$REPO" --log-failed > /tmp/gh-aw/data/failed-logs.raw.txt 2>/dev/null || true
      if [ ! -s /tmp/gh-aw/data/failed-logs.raw.txt ]; then
        gh run view "$RUN_ID" --repo "$REPO" --log > /tmp/gh-aw/data/failed-logs.raw.txt 2>/dev/null || true
      fi
      tail -n 400 /tmp/gh-aw/data/failed-logs.raw.txt > /tmp/gh-aw/data/failed-logs.txt || true

      # Open issues previously filed by this workflow, for duplicate detection.
      gh issue list --repo "$REPO" --state open --label ci-failure --limit 100 \
        --json number,title,body,url,createdAt \
        > /tmp/gh-aw/data/open-ci-issues.json || echo '[]' > /tmp/gh-aw/data/open-ci-issues.json

      echo "Failed-log lines:" && wc -l < /tmp/gh-aw/data/failed-logs.txt || true
      echo "Existing open ci-failure issues:" && jq 'length' /tmp/gh-aw/data/open-ci-issues.json || true

# GitHub egress for the gh calls above (and for the safe-outputs jobs).
network: defaults

safe-outputs:
  # (1) A diagnosis issue. "CI failure: " is prepended automatically, so the agent
  # supplies only the short root-cause phrase. Duplicate titles are also blocked
  # by the compiler as a backstop to the agent's own duplicate check.
  create-issue:
    title-prefix: "CI failure: "
    labels: [ci-failure, bug]
    deduplicate-by-title: true
    max: 1
  # (2) An OPTIONAL auto-fix PR. It is only opened when the agent actually edits
  # files in the working tree (if-no-changes: ignore drops it otherwise), and is
  # scoped to application source and tests. Opened as a draft for human review.
  create-pull-request:
    title-prefix: "Fix CI failure: "
    labels: [ci-failure, automated-fix]
    draft: true
    if-no-changes: "ignore"
    allowed-files:
      - "src/**"
      - "test/**"
    max: 1

---

# CI Doctor

The **CI** workflow just failed on the `main` branch. Investigate the failure, file a
clear diagnosis issue, and — only when the fix is small and you are confident — open a
pull request that fixes it.

## Failed run context

- Workflow: `CI`
- Run ID: `${{ github.event.workflow_run.id }}`
- Run URL: ${{ github.event.workflow_run.html_url }}
- Head branch: `main`
- Head commit: `${{ github.event.workflow_run.head_sha }}`
- The commit title and other run metadata are in `/tmp/gh-aw/data/run.json`.

## Data already fetched for you

Do **not** call the GitHub API to re-list runs, jobs, or issues — everything you need is
on disk. Read these files:

- `/tmp/gh-aw/data/run.json` — metadata for the failed run.
- `/tmp/gh-aw/data/jobs.json` — every job and step with its `conclusion`; use it to find
  which **step** failed (the first step whose `conclusion` is `failure`).
- `/tmp/gh-aw/data/failed-logs.txt` — logs from the failed step(s), trimmed to the last
  400 lines. This holds the actual error / assertion output.
- `/tmp/gh-aw/data/open-ci-issues.json` — currently open issues labelled `ci-failure`
  (array of `{number, title, body, url}`), for duplicate detection.

The repository source is checked out in your working directory — read and edit files
there directly (e.g. `src/calculator.js`, `test/calculator.test.js`).

## Steps

1. **Find the failing step and error.** From `jobs.json` identify the failed job and
   step. From `failed-logs.txt` extract the essential error: the failing test name, the
   assertion message, and the expected-vs-actual values (or the stack trace / compiler
   error). Ignore setup noise; keep only the lines that explain *what* broke.

2. **Locate the root cause in the code.** Open the failing test file to see what it
   asserts, then open the source file under test. Trace the assertion to the specific
   line that produces the wrong behaviour. Note the exact `path:line`.

3. **Check for duplicates.** Compare your root cause against the entries in
   `open-ci-issues.json`. If an open issue already describes the **same** root cause
   (same file/function and same underlying bug — not merely the same test name), then
   **do not create a new issue and do not open a PR**. Produce no safe output; stop here.

4. **File the diagnosis issue** via the `create-issue` safe output (only if step 3 found
   no duplicate). Set the **title** to a short root-cause phrase — the workflow prepends
   `CI failure: ` for you, so a title of `percentage() uses wrong scale factor` becomes
   `CI failure: percentage() uses wrong scale factor`. The **body** (GitHub Markdown)
   must contain, in this order:

   - **Diagnosis** — one plain-English paragraph explaining what failed and why.
   - **Log excerpt** — a fenced code block with only the essential failing lines from
     `failed-logs.txt` (trim aggressively; a handful of lines, not the whole log).
   - **Likely location** — the file and line where the bug is, as
     `` `src/<file>:<line>` `` with a one-line note on what is wrong there.
   - **Suggested fix** — a fenced ```diff or code snippet showing the corrected code.
   - **Failed run** — a Markdown link to the run:
     `[View the failed CI run](${{ github.event.workflow_run.html_url }})`.

   When you emit the issue, give it a `temporary_id` of `aw_cifix` so a PR (step 5) can
   reference it.

5. **Auto-fix, only if simple and high-confidence.** If — and only if — the fix is a few
   lines and you are confident it fully resolves the failure (e.g. an obvious off-by-one,
   a wrong constant/operator, a typo), then **edit the source file(s) in place** to apply
   your suggested fix. Change as little as possible and stay within `src/**` and
   `test/**`. Editing files causes the `create-pull-request` safe output to open a draft
   PR automatically; its body must:

   - Summarise the fix in one or two sentences.
   - Link the diagnosis issue with a closing keyword: `Closes #aw_cifix` (the
     `#aw_cifix` reference is replaced with the real issue number automatically).
   - Link the failed run: `[failed CI run](${{ github.event.workflow_run.html_url }})`.

   If the fix is **not** obviously simple, is risky, touches many files, or you are not
   confident it is correct, **make no edits** — leave the diagnosis issue as the only
   output so a human can fix it. Never guess at a fix just to open a PR.

## Guardrails

- Only two visible actions are possible: the diagnosis issue and (optionally) the fix PR.
- Prefer accuracy over completeness: a precise diagnosis with no PR is better than a
  speculative PR. When unsure whether a fix is safe, don't make one.
- Do not modify workflow files, configuration, or anything outside `src/**` and `test/**`.

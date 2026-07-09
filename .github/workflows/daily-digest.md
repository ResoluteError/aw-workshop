---
emoji: 📰
description: Post a daily digest issue summarizing open issues and PRs, grouped by label.

# AI engine: Anthropic's Claude. Requires repo secret ANTHROPIC_API_KEY.
engine: claude

# Trigger: every weekday morning (plus a manual button for testing).
on:
  schedule:
    - cron: "0 7 * * 1-5"   # 07:00 UTC, Mon–Fri (weekday mornings; ~08:00–09:00 CET)
  workflow_dispatch:        # allow manual runs, e.g. to test the workflow

# Read-only agent job. All writes happen through the safe-outputs job below.
permissions:
  contents: read
  issues: read
  pull-requests: read

# Pre-fetch the data with gh + jq (DataOps) so the agent only reads compact JSON.
steps:
  - name: Fetch open issues and PRs
    env:
      GH_TOKEN: ${{ github.token }}
    run: |
      mkdir -p /tmp/gh-aw/data

      # Open issues (gh issue list excludes PRs). daysOpen is computed here.
      gh issue list --state open --limit 500 \
        --json number,title,author,labels,createdAt,url \
        | jq '[.[] | {
            number,
            title,
            author: .author.login,
            labels: [.labels[].name],
            createdAt,
            daysOpen: ((now - (.createdAt | fromdateiso8601)) / 86400 | floor),
            url,
            kind: "issue"
          }]' > /tmp/gh-aw/data/issues.json

      # Open pull requests.
      gh pr list --state open --limit 500 \
        --json number,title,author,labels,createdAt,url,isDraft \
        | jq '[.[] | {
            number,
            title,
            author: .author.login,
            labels: [.labels[].name],
            createdAt,
            daysOpen: ((now - (.createdAt | fromdateiso8601)) / 86400 | floor),
            url,
            isDraft,
            kind: "pull_request"
          }]' > /tmp/gh-aw/data/pulls.json

      # Today's date for the issue title (YYYY-MM-DD, UTC).
      date -u +%Y-%m-%d > /tmp/gh-aw/data/today.txt

      echo "Issues:" && jq 'length' /tmp/gh-aw/data/issues.json
      echo "PRs:"    && jq 'length' /tmp/gh-aw/data/pulls.json

# GitHub egress is needed for the gh calls above.
network: defaults

# Minimal tool surface: the agent only reads the pre-fetched JSON and creates an
# issue via safe-outputs — no shell or GitHub API needed. (The gh/jq prefetch runs
# as a workflow step, not an agent tool, so this does not affect it.)
tools:
  bash: []       # no shell
  github: false  # no GitHub API

# Only visible action: create the digest issue.
safe-outputs:
  create-issue:
    max: 1

---

# Daily Digest

## Task

Generate a single **daily digest issue** that summarizes the current open work in
this repository. All the data you need has already been fetched for you — do **not**
call the GitHub API or re-list issues/PRs yourself.

Read these files:

- `/tmp/gh-aw/data/issues.json` — array of open issues. Each item has:
  `number`, `title`, `author`, `labels` (array of label names), `createdAt`,
  `daysOpen` (integer days the item has been open), `url`, `kind: "issue"`.
- `/tmp/gh-aw/data/pulls.json` — array of open pull requests. Same fields as above,
  plus `isDraft` (boolean) and `kind: "pull_request"`.
- `/tmp/gh-aw/data/today.txt` — today's date as `YYYY-MM-DD`. Use it in the title.

Then create **one** issue via the `create-issue` safe output.

### Title

Exactly: `Daily Digest – <today>` where `<today>` is the contents of `today.txt`
(note the en dash `–`, not a hyphen).

### Body (GitHub Markdown)

1. **Opening summary.** Start with a single paragraph describing the overall state
   of the repo: total open issues, total open PRs (and how many of those are drafts),
   how many items are untriaged (no labels), the oldest open item and its age, and a
   brief impression of activity. Keep it to one paragraph.

2. **Grouped listing.** Below the summary, group **all items (issues and PRs
   together) by label**, one `## <label>` section per label:
   - Sort label sections alphabetically (case-insensitive).
   - An item that carries multiple labels appears under **each** of its labels.
   - Items with **no** labels go in a `## Untriaged` section, placed **last**.
   - Within each section, sort items by `daysOpen` **descending** (oldest first).

3. **Item lines.** Render each item as a bullet:
   `- [#<number>](<url>) <title> — @<author> — open <age>`
   - Append ` _(PR)_` for a pull request, or ` _(draft PR)_` when `isDraft` is true.
   - `<age>`: use `daysOpen`. Say `opened today` when `daysOpen` is 0,
     `open 1 day` when it is 1, and `open <N> days` otherwise.

If there are no open issues **and** no open PRs, still create the issue with a title
as above and a body stating that the repository currently has no open issues or
pull requests.

## Safe outputs

- Emit the digest through the `create-issue` safe output only. Do not attempt any
  other write action.

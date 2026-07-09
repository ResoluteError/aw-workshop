---
emoji: 🏷️
description: Triage newly opened issues — classify, label, and post a friendly comment.

# AI engine: Anthropic's Claude. Requires repo secret ANTHROPIC_API_KEY.
engine: claude

# Trigger: run once each time an issue is opened.
# reaction adds 👀 to the triggering issue immediately so the author knows it was seen.
on:
  issues:
    types: [opened]
  reaction: eyes

# Read-only agent job. The label and comment are applied by the safe-outputs job.
permissions:
  contents: read
  issues: read

network: defaults

# Minimal tool surface: the agent classifies from the sanitized issue text and
# writes only via safe-outputs — no shell or GitHub API needed.
tools:
  bash: []       # no shell
  github: false  # no GitHub API

safe-outputs:
  add-labels:
    allowed: [bug, enhancement, question, documentation]  # exactly one of these
    max: 1
  add-comment:
    max: 1

---

# Issue Triage

## Task

A new issue was just opened in this repository. Triage it.

The issue that triggered this run:

- Number: #${{ github.event.issue.number }}
- Author: @${{ github.actor }}
- Title and body (sanitized):

${{ steps.sanitized.outputs.text }}

Do the following:

1. **Classify** the issue as exactly one of: `bug`, `enhancement`, `question`,
   `documentation`.
   - `bug` — something is broken or behaving incorrectly.
   - `enhancement` — a request for a new feature or improvement.
   - `question` — the author is asking how to do something / seeking information.
   - `documentation` — about docs being missing, unclear, or wrong (incl. typos).

2. **Add the matching label** using the `add-labels` safe output (add only that one
   label).

3. **Post one friendly comment** using the `add-comment` safe output. The comment must:
   - Greet the author by their username (e.g. `Hi @${{ github.actor }}`).
   - Summarize your understanding of the issue in one or two sentences.
   - **Only if** you classified it as a `bug` **and** the report is missing any of
     reproduction steps, expected behavior, or environment details: politely ask for
     the specific missing information. Do not ask for information that is already present.
   - Stay short, warm, and helpful — a few sentences at most. Sign off lightly.

Do **not** close the issue and do **not** edit its title or body. The only actions you
take are adding the single label and posting the one comment (the 👀 reaction is added
for you automatically).

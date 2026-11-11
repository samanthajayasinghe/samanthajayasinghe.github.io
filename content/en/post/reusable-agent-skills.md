---
title: "Reusable Agent Skills: One SKILL.md Format for Claude Code, Codex, pi, and OpenCode"
date: 2026-11-08
description: "A SKILL.md file is the smallest possible unit of reusable agent knowledge. Here's how to use the standard agentskills format across Claude Code, Codex, pi, and OpenCode — with a working sample skill for PR creation and issue triage."
tags: ["ai", "agents", "skills", "developer-experience"]
---

Every AI coding harness — Claude Code, Codex, pi, OpenCode — eventually hits the
same wall: the model is smart, but it doesn't know *your* rules. How your team writes PR descriptions. What counts as a
`kind/bug` versus a `kind/question` when triaging issues. Which checklist items must
be ticked before anything merges. You can stuff all of that into the system prompt,
but prompts get bloated, context gets expensive, and none of it is reusable across
projects or harnesses.

That's the problem the [AgentSkills format](https://github.com/agentskills/agentskills)
solves. A skill is just a folder with a `SKILL.md` at its root — YAML frontmatter for
discovery, Markdown for the instructions — plus any supporting files the task needs.
It's dead simple, which is exactly why it works: any harness, cloud or local, can
read a file off disk.

## Why a standard format matters

If you run one of the open harnesses — pi, OpenCode, Codex CLI, or Claude Code —
you've probably already written ad-hoc prompt fragments for it. The value of
standardizing on AgentSkills is:

- **Portability.** The same skill folder works in any tool that understands the
  format — Claude Code, Codex, pi, OpenCode, whatever lands next week. Switch
  harnesses, keep your knowledge.
- **Progressive disclosure.** The harness only injects the skill's `name` and
  `description` into context. The full instructions are loaded *only when the task
  matches*. This is the difference between a skill system that works and one
  that drowns the model — a win whether you're on a frontier model paying by
  the token or a local model with a small context window.
- **Versionable, reviewable knowledge.** Skills live in your repo next to the code.
  When your PR guidelines change, you change the skill and open a PR for it — the
  same way you'd change any other code.

## The anatomy of a skill

The format is minimal by design:

```
my-skill/
├── SKILL.md          # required: frontmatter + instructions
├── metadata.yaml     # optional: license, compatibility info
├── references/       # optional: docs the skill can pull in on demand
├── scripts/          # optional: executable helpers
└── assets/           # optional: templates, schemas, fixtures
```

`SKILL.md` needs only two frontmatter fields:

```yaml
---
name: my-skill
description: >
  One or two sentences describing what the skill does and when to use it.
  This is all the model sees at selection time, so make it specific.
---
```

That's it. The body is plain Markdown instructions. `references/` holds longer
material the model reads only when needed — the second tier of progressive
disclosure. `scripts/` holds deterministic helpers the model can *execute* rather
than re-derive, which matters even on frontier models: don't make the model
improvise shell commands when you can hand it a tested one.

## How a harness consumes it

The runtime loop is small enough to implement in an evening:

1. **Scan** the skills directory at startup and collect each `SKILL.md`'s
   frontmatter.
2. **Select** by matching the user's task against the skill descriptions — either
   keyword rules or a cheap classifier call. Inject only the name and description
   of the candidates.
3. **Load** the full `SKILL.md` body for the skill the model actually invokes,
   along with any `references/` or `scripts/` it asks for.
4. **Constrain.** After the model responds, optionally enforce the skill's
   deterministic rules (regex checks on the PR template, required labels) before
   anything gets posted.

That last step is the quiet win. A skill isn't just instructions the model may or
may not follow — it can carry the *checks* too, so "the agent forgot the checklist"
becomes a hard failure instead of a silent miss.

## A sample skill: PR creation and issue triage

Here's a complete, working skill you can drop into your harness's skills
directory. It encodes
real team rules — PR guidelines and issue triage policy — the kind of thing that
lives in a `CONTRIBUTING.md` nobody reads. Create it as
`~/.pi/agent/skills/pr-and-triage/` (or wherever your harness looks) with this
structure:

```
pr-and-triage/
├── SKILL.md
├── references/
│   ├── pr-guidelines.md
│   └── triage-rubric.md
└── scripts/
    └── validate_pr.sh
```

**`SKILL.md`** — the entry point the model loads when the task matches:

```markdown
---
name: pr-and-triage
description: >
  Create pull requests that follow this project's PR guidelines, and triage
  GitHub issues by applying the correct kind/*, priority/*, and status/*
  labels. Use when asked to open a PR, prepare a change for review, or
  triage/classify incoming issues.
---

# PR Creation and Issue Triage

## Creating a pull request

Follow every rule in `references/pr-guidelines.md`. In summary:

1. **Branch naming:** `feat/<slug>`, `fix/<slug>`, `chore/<slug>`,
   or `docs/<slug>` — matching the change type.
2. **Commits:** conventional commits (`feat:`, `fix:`, `docs:`, `refactor:`,
   `test:`, `chore:`), one logical change per commit, imperative subject
   lines under 72 characters.
3. **Scope:** one concern per PR. If the diff touches more than one concern,
   split it and say so.
4. **Description:** use the template in `references/pr-guidelines.md` —
   what, why, how tested, breaking changes, and a linked issue
   (`Closes #N`).
5. **Self-review:** before requesting review, run
   `scripts/validate_pr.sh <base>..<head>` and fix everything it reports.

Never open a PR that fails validation. If a guideline can't be followed
(for example, no linked issue exists), explain why in the PR description
rather than omitting the section.

## Triaging issues

Classify each new issue using the rubric in `references/triage-rubric.md`.
Apply exactly one label from each of these groups:

- **kind/** — `bug`, `feature`, `docs`, `question`, `duplicate`
- **priority/** — `critical`, `high`, `normal`, `low`
- **status/** — `confirmed`, `needs-reproduction`, `blocked`, `wontfix`

Rules of thumb:

- Can't reproduce from the report? `status/needs-reproduction` and ask the
  reporter for a minimal repro — don't guess at `kind/`.
- Duplicate of an existing issue? `kind/duplicate`, link the original,
  and close.
- Security-sensitive? `priority/critical` and flag for maintainers
  immediately; do not discuss details in the public thread.
- Missing reproduction info is the most common triage outcome — asking a
  sharp clarifying question is a successful triage, not a failure.

Always end a triage with a short comment so the reporter knows a human
saw it and what happens next.
```

**`references/pr-guidelines.md`** — the long-form rules, loaded on demand:

```markdown
# PR Guidelines

## Branch naming
- `feat/<short-slug>` — new functionality
- `fix/<short-slug>` — bug fixes
- `chore/<short-slug>` — tooling, deps, CI
- `docs/<short-slug>` — documentation only

## Commit conventions
- Conventional commit prefixes: feat, fix, docs, refactor, test, chore
- Subject: imperative mood, <= 72 chars, no trailing period
- Body: explain *why*, not *what* — the diff shows the what

## PR description template
  ## What
  <one-paragraph summary of the change>

  ## Why
  <the problem or motivation; link the issue with Closes #N>

  ## How I tested
  <exact commands run and their results>

  ## Breaking changes
  <none, or what breaks and the migration path>

## Definition of done
- All CI checks green
- New/changed behavior covered by tests
- Docs updated if user-facing
- No merge conflicts with the base branch
- Diff reviewed by the author, line by line, before requesting review
```

**`references/triage-rubric.md`** — the classification policy:

```markdown
# Triage Rubric

## kind/bug
Behavior contradicts documented intent or crashes. Requires a repro or
strong evidence from logs.

## kind/feature
A request for new capability. Not a defect — things working as designed.

## kind/question
Support or usage clarification. If the answer reveals a defect,
re-label to kind/bug with the new information.

## kind/duplicate
An existing open issue covers it. Link the original and close as
duplicate. Search closed issues too — it may be a regression.

## kind/docs
Documentation is wrong, missing, or unclear.

## Priorities
- critical: data loss, security, or main branch broken
- high:   blocks users, no workaround
- normal: standard defects and features
- low:    cosmetic, nice-to-have, far-edge cases

## Timing
- critical: acknowledge same day
- high: respond within 2 business days
- everything else: within a week
```

**`scripts/validate_pr.sh`** — the deterministic gate the harness runs:

```bash
#!/usr/bin/env bash
# Validates a PR branch against the project guidelines.
# Usage: validate_pr.sh <base>..<head>
set -euo pipefail

RANGE="${1:?usage: validate_pr.sh <base>..<head>}"
errors=0

commits=$(git log --format='%s' "$RANGE")

if [ "$(git rev-list --count "$RANGE")" -gt 10 ]; then
  echo "FAIL: more than 10 commits — squash into logical changes"
  errors=1
fi

while IFS= read -r subject; do
  if ! echo "$subject" | grep -qE '^(feat|fix|docs|refactor|test|chore)(\(.+\))?: .{1,72}$'; then
    echo "FAIL: non-conventional or over-long subject: $subject"
    errors=1
  fi
done <<< "$commits"

if git log --format='%B' "$RANGE" | grep -q 'Closes #[0-9]\+'; then
  echo "OK: linked issue found"
else
  echo "WARN: no 'Closes #N' link in commit messages or PR body"
fi

[ "$errors" -eq 0 ] && echo "PASS: PR validation clean"
exit "$errors"
```

The pattern to notice: instructions for the model, references for the depth,
scripts for the guarantees. The model doesn't have to *remember* your
conventional-commit prefixes — it reads them, whether it's a frontier model
behind an API or a local one on your machine. It doesn't have to
*judge* whether its own PR is compliant — a script does. The skill turns tribal
knowledge into something both cheap to run and hard to get wrong.

## Start small, share everything

You don't need a skill framework. You need a folder format that any harness can
read, discovery that doesn't blow up your context, and deterministic checks
where determinism matters. The AgentSkills format gives you the first two for
free, and gets out of the way for the third.

Start with the one workflow that annoys your team most — for most of us that's
exactly PR hygiene and issue triage — encode it as a skill, and commit it to the
repo. Once the first one works, the second one takes an afternoon.

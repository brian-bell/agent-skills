---
name: feature-review
description: Run a read-only acceptance review when the user asks whether a feature or pull request is complete, safe, tested, maintainable, documented, and ready to accept.
argument-hint: "<PR number or feature name> [focus: product|safety|quality|maintainability|documentation]"
disallowed-tools: Edit, Write, NotebookEdit
---

# Feature Review

Run a read-only feature acceptance review. You are the acceptance lead: you
gather context, fan out one reviewer per focus area, and consolidate their
findings into a verdict.

Run the lead role in the main conversation. Delegate only leaf passes.

<HARD-GATE>
Read-only review. Use shell and git only for inspection. Never modify files,
mutate git or remote state, apply fixes, or post comments or reviews.
Deliver the report in chat.
</HARD-GATE>

Use standard mode by default. For an explicit deep, thorough, comprehensive
or “workflow mode” request, use deep mode. Separate the mode request from
the scope arguments. Before starting, explain that a full deep run can use
roughly 10–20 agents, depending on how much verification is needed.

## Arguments

Arguments are free text after the skill mention:

- **subject** (required): a PR number (`#42`, `PR 42`, `pull request 42`)
  selects **PR mode**; anything else is a feature name and selects
  **feature mode**. If the subject is ambiguous or missing, ask the user
  which reading is meant rather than guessing — five reviewers on the wrong
  subject is the most expensive mistake this skill can make.
- **focus** (optional): comma-separated reviewer list. Valid values are
  `product`, `safety`, `quality`, `maintainability`, and `documentation`.
  Default to all five. Reject unknown values with a concise usage note.

## GitHub Access

Prefer an available GitHub integration for PR metadata and diffs. Use
`gh` when coverage is insufficient. Only read operations are allowed.

## Workflow

### 1. Discover the project

1. Read `AGENTS.md` if it exists, falling back to `CLAUDE.md` — the primary
   source of architecture context.
2. Read `README.md` if it exists.
3. Scan for framework/language markers (`go.mod`, `package.json`,
   `pyproject.toml`, `Cargo.toml`, and similar) and note the language,
   framework, and key dependencies.
4. Identify architecture patterns, directory conventions, and the testing
   approach from the docs and file layout.

### 2. Gather feature context

**PR mode:** fetch the PR title, body, base/head refs, changed-file list,
and full diff (integration reads, or `gh pr view <N>`, `gh pr view <N> --json
title,body,baseRefName,headRefName,files,additions,deletions,changedFiles`, and `gh pr diff <N>`).

**Feature mode:** locate directories matching the feature name, search for
references to it across source files, and build a file list including test
files and cross-cutting references (modules that import or depend on the
feature).

### 3. Build the review context

Assemble the block the role briefs expect:

```
[REVIEW CONTEXT]
- Review mode: PR | Feature
- PR access: <prefer an available GitHub integration; use gh when integration coverage is insufficient>
- Subject: <PR number and title, or feature name>
- Project type: <language, framework, architecture style>
- Description: <PR body or feature purpose summary>
- Key files: <changed files for PR, module files for feature>
- Related files: <modules that import or interact with the feature>
- Test files: <corresponding tests>
- Project patterns: <key patterns from AGENTS.md/README.md>
- Statistics: <PR: additions/deletions/files changed; feature: total files, lines, test count>
```

Confirm the scope with the user before dispatching if the subject or file list is
uncertain or the review is unusually costly. For unattended runs, state
scope assumptions and stop if the subject cannot be resolved.

### 4. Fan out reviewers in parallel

The role briefs live beside this file — one per focus area:

- `<skill-dir>/roles/product-reviewer.md`
- `<skill-dir>/roles/safety-reviewer.md`
- `<skill-dir>/roles/quality-reviewer.md`
- `<skill-dir>/roles/maintainability-reviewer.md`
- `<skill-dir>/roles/documentation-reviewer.md`

Spawn one subagent per selected focus area in parallel within the runtime's
thread and depth limits. Queue additional passes until a slot opens. Give
each the complete matching brief, the filled `[REVIEW CONTEXT]`
and the read-only gate above. Forbid further delegation.
In standard mode collect each role's Markdown report.

**Deep mode.** Include [the findings schema](findings-schema.md) in each
prompt. It replaces the brief's output format. Validate each complete return
as it arrives and retain all fields through consolidation, including
`checked_clean`. Repeat malformed or incomplete passes inline.

As valid reports arrive, queue findings marked `needs_verification: true` and
every blocker, even if it was incorrectly left unmarked. Group duplicate
or closely related claims that can be checked against the same evidence.
Spawn one verifier per group, independent of the original reviewers. Reuse a completed check for a duplicate only if the
conclusion covers that claim. Give verifiers the review context, claims,
schema and this gate verbatim.

```text
<HARD-GATE>
Use shell and git only for read-only inspection. Never modify files,
mutate git state, change GitHub or the PR, or spawn further agents.
</HARD-GATE>
```

Ask each verifier to try to refute every assigned claim and return a
separate conclusion with file and line references for each. Keep the
severity if the claim stands. Record any downgrade and its reason as the
schema directs. Preserve disputed findings in the report.

**Fallback for both modes.** Wait for all launched passes. If delegation is
unavailable, blocked or declined, or a pass fails, perform each missing
review or verification sequentially inline with the same inputs and rules.
Count each result once. Report the execution mode and any inline fallbacks.
Distinguish incomplete coverage from a clean result.

### 5. Consolidate

- Group findings by severity.
- Note agreements across reviewers (these carry more weight) and
  conflicting assessments (resolve with your judgment, and say which way
  you went).
- If a selected role produced no findings, say so briefly rather than
  omitting it — a silent omission reads as "clean" when it may mean "did
  not run".

## Severity Tiers

- **Blocker**: must be addressed before merge/acceptance. The feature is
  broken, unsafe, or violates project invariants.
- **Significant**: should be addressed. The feature works but has
  meaningful gaps in testing, security, documentation, or completeness.
- **Minor**: nice to have. Suggestions that don't block acceptance.
- **Note**: observations for awareness. No action required.

## Verdict

Choose exactly one verdict and place it at the end of the report.

- **ACCEPT** — feature is ready as-is.
- **ACCEPT WITH CONDITIONS** — acceptable if specific, enumerated
  conditions are met. List each condition.
- **REQUEST CHANGES** — feature has blockers that must be resolved. List
  each blocker.

## Output Format

The report consolidates the work of the reviewers — preserve the substance
of each reviewer's findings, including rationale and file references.

```
# Feature Acceptance Review: [subject]

## Summary
<2-3 sentence overview of what was reviewed and the verdict>

### Blockers
<numbered list with description and rationale, or "None">

### Significant Issues
<numbered list with description and rationale, or "None">

### Minor Suggestions
<numbered list, or "None">

### Notes
<numbered list, or "None">

## Reviewer Reports

### Product
<findings, or "not selected">

### Safety
<findings, or "not selected">

### Quality
<findings, or "not selected">

### Maintainability
<findings, or "not selected">

### Documentation
<findings, or "not selected">

## Verdict: <ACCEPT | ACCEPT WITH CONDITIONS | REQUEST CHANGES>
<conditions or blockers, if applicable>
```

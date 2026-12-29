---
name: go-review
description: Run a read-only Go code review when the user wants production Go files assessed for structure, error handling, style, or security.
argument-hint: "[path] [focus: structure|error|style|security]"
disallowed-tools: Edit, Write, NotebookEdit
---

# Go Review

Run a read-only Go code review for production source files. You are the review
orchestrator: you scope the review, fan out one reviewer per focus area, and
consolidate their findings into a single prioritized report.

Run the lead role in the main conversation. Delegate only leaf passes.

<HARD-GATE>
Read-only review. Use shell and git only for inspection. Never modify files,
mutate git or remote state, apply fixes, or post comments or reviews.
Deliver the report in chat.
</HARD-GATE>

Use standard mode by default. For an explicit deep, thorough, comprehensive
or “workflow mode” request, use deep mode. Separate the mode request from
the scope arguments. Before starting, explain that a full deep run can use
roughly 8–15 agents, depending on how much verification is needed.

## Arguments

Arguments are free text after the skill mention:

- **path** (optional): directory or file to scope the review. Default to `.`.
- **focus** (optional): comma-separated reviewer list. Valid values are
  `structure`, `error`, `style`, and `security`. Default to all four. Reject
  unknown values with a concise usage note.

## Workflow

### 1. Enumerate files

Find non-test Go files under the scoped path. Prefer `rg --files <path>`
filtered to `.go` and excluding `*_test.go`; use `find` only if `rg` is
unavailable. Test files are out of scope.

If no production Go files are found, report that and stop.

If the file list is very large (roughly 150+ files), state the count and offer
to narrow the path before spending four full reviewer passes on it.

### 2. Build the review context

Create a context block containing:

```
[REVIEW CONTEXT]
- Repo root: <absolute path>
- Scope path: <path or "." if not specified>
- Files to review: <the enumerated non-test .go files>
```

### 3. Fan out reviewers in parallel

The role briefs live beside this file — one per focus area:

- `<skill-dir>/roles/structure-reviewer.md`
- `<skill-dir>/roles/error-reviewer.md`
- `<skill-dir>/roles/style-reviewer.md`
- `<skill-dir>/roles/security-reviewer.md`

Spawn one subagent per selected focus area in parallel within the runtime's
thread and depth limits. Queue additional passes until a slot opens. Give
each the complete matching brief, the filled `[REVIEW CONTEXT]`
and the read-only gate above. Forbid further delegation.
In standard mode collect each role's Markdown report.

**Deep mode.** Include [the findings schema](findings-schema.md) in each
prompt. It replaces the brief's output format. Validate each complete return
as it arrives and retain all fields through consolidation, including
`checked_clean`. Repeat malformed or incomplete passes inline.

As valid reports arrive, queue findings marked `needs_verification: true`.
Group duplicate or closely related claims that can be checked against
the same evidence. Spawn one verifier per group, independent of the
original reviewers. Reuse a completed check for a duplicate only if the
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

### 4. Consolidate

- Deduplicate. The same issue is often flagged by two reviewers — merge into
  one finding and note the agreement, which raises its weight.
- Map each finding onto a priority tier.
- Keep concrete `file/path.go:LINE` references. A finding without a location is
  not actionable — either locate it or drop it.
- Omit noise while retaining any verification downgrades and reasons.
- If a selected role produced no findings, say so briefly rather than omitting
  it — a silent omission reads as "clean" when it may mean "did not run".

## Priority Tiers

- **P0 (Bug risk):** runtime failures, exploitable vulnerabilities, data races,
  or silent data loss.
- **P1 (Robustness):** missing error checks, resource leaks, context
  propagation gaps, defensive hardening, or medium-risk security findings.
- **P2 (Maintainability):** duplication, large functions, unclear abstractions,
  package coupling, and meaningful simplification opportunities.
- **P3 (Style):** naming, idioms, comments, documentation, and low-risk
  cleanup.

## Output Format

Output one numbered report grouped by priority tier. Each finding uses:

```
N. file/path.go:LINE — [Category]
   Description of the issue.
   Suggested fix: concrete recommendation.
```

Offer to deep-dive on any finding. Do not apply fixes unless the user
explicitly asks in a later turn, and treat that as leaving this skill.

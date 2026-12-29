---
name: vertical-slices
description: Break a feature, spec, or plan into small, independently verifiable vertical slices. Use when the user wants a work breakdown, implementation sequence, or a way to identify work that can proceed in parallel.
---

# Break down work

Start with the outcome the user wants. Read the supplied context and inspect
relevant code to distinguish existing behavior from the work that remains.
State any assumptions that affect scope or sequencing.

## Define the slices

- Start with the smallest end-to-end behavior that proves the approach works.
  Include every layer needed to demonstrate and test that behavior.
- Split further by scenario, user action, or constraint. For example, for CSV
  export, first let a user download all rows with headers. Then add exporting
  only filtered rows. Keep the query, download control, and tests together
  for each behavior.
- Split a slice if it contains multiple independently useful outcomes. Merge
  fragments that cannot be verified on their own.
- Treat a dependency as required only when a slice needs a concrete result
  from another slice. Keep preferred sequencing separate from prerequisites.

## Present the breakdown

Give a numbered list with prerequisites first. For each slice, include

- **Title** naming the observable outcome.
- **Scope** describing what changes and why it matters.
- **Acceptance criteria** as a checklist of observable results.
- **Depends on** with earlier slice numbers and what each supplies, or
  “None” if work can start immediately.
- **Type** marked AFK if work can proceed independently or HITL if a person
  must make a decision or review the result. For HITL, name the specific
  decision or review needed.

Check that the slices cover the requested outcome without duplicating work.
Highlight which slices can proceed in parallel. Invite feedback on slice
size, dependencies, and human involvement, then revise as needed.

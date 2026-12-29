---
name: product-manager
description: Analyze an application and its market when the user asks for product strategy, competitive research, prioritized features, pricing, or go-to-market recommendations.
argument-hint: "[optional focus: competitors | trends | pain-points | distribution]"
disallowed-tools: Edit, NotebookEdit
---

# Product Manager

Run the six phases in the main conversation. Ground recommendations in
the current application and cited market evidence. Own both checkpoints,
synthesis, scoring and the final brief.

Use standard mode by default. For an explicit deep, thorough, comprehensive
or “workflow mode” request, use deep mode. Separate the mode request from
the scope arguments. Before starting, explain that a full deep run can use
roughly 10–20 agents, depending on how much verification is needed.

## Roles And Dispatch

| Role | Phase | How to dispatch |
|---|---|---|
| Orchestrator (you) | all | Never delegated — owns checkpoints, synthesis, ICE, GTM, brief |
| `codebase-surveyor` | 1 | Spawn one read-heavy agent (two for large repos); prompt from [roles/codebase-surveyor.md](roles/codebase-surveyor.md) |
| `researcher` | 2 | Spawn one agent per dimension in parallel (≤4); prompts from [roles/researcher.md](roles/researcher.md) |
| `brief-critic` | 6 | Spawn one agent on the draft; prompt from [roles/brief-critic.md](roles/brief-critic.md); max two rounds |

Resolve all briefs and templates relative to `<skill-dir>`. Give each worker
its complete brief and filled context. Prohibit further delegation. Spawn
within runtime thread and depth limits and wait for all selected passes.
If delegation is unavailable, blocked or declined, or a worker fails, run
each missing pass sequentially inline with the same instructions, including
verification and critique. Report which passes ran inline.

## Scope

Read the user's text after the skill invocation to set scope:

- Empty: run the full six-phase pipeline.
- One focus dimension (`competitors`, `trends`, `pain-points`, or `distribution`): run a lightweight Phase 1, only the matching research pass from Phase 2, and a focused analysis for that dimension. Skip Phases 4-5 unless the focus naturally produces them. Adapt the Phase 6 template and critique to the requested dimension.
- Unrecognized text: treat it as free-form emphasis layered on top of the full pipeline.

## Hard Constraints

<HARD-GATE>
Use shell and git only for read-only inspection. Never change the project,
git state, or external services. Only the orchestrator may render a copy
of the final brief outside the project with user approval in Phase 6.
</HARD-GATE>

## Phase 1: Understand The Application

Spawn one [codebase surveyor](roles/codebase-surveyor.md) with the repo
root and focus in `[APP CONTEXT]`. For a large repo split the survey between
two workers covering architecture and maturity, and distribution and CI.
Wait for the survey and summarize all six identification points.

Checkpoint: present a summary to the user in plain chat, then ask whether the understanding is correct and whether there is business context the code cannot capture, such as goals, existing users, or revenue model. Wait for the reply. Do not proceed until the user confirms or corrects the understanding.

## Phase 2: Research The Product Space

Spawn one researcher per selected dimension in parallel. Give each the
[researcher brief](roles/researcher.md) with the confirmed `[APP CONTEXT]`
and matching domain. Use current web sources. Prefer primary sources for
pricing, positioning, documentation and marketplaces. Use community
discussions for pain points. Flag stale or inaccessible evidence.

**Deep mode.** Include the [research schema](research-agent.md) in each
prompt in place of the standard Markdown output. Validate both the findings
and dimension fields. Repeat invalid passes inline. Group time-sensitive
claims by shared evidence or topic. Spawn one independent verifier per
group within runtime limits and queue remaining groups as needed. Give
each verifier the claims, source URLs, app context and the researcher's
read-only gate verbatim. Ask it to try to refute every assigned claim
against current primary sources and return a separate conclusion with
dated evidence and URLs for each.
Mark unverified claims `confidence: low` and explain the uncertainty. Correct
contradicted figures across the dimension fields and brief. Wait for all
research and verification before synthesizing.

Research dimensions:

- Competitor analysis: research 5-8 direct and adjacent competitors. For each, capture name, URL, positioning, pricing model, key features, weaknesses, market signals, and differentiation.
- Market trends: capture market size or growth signals when available, recent developments, technology shifts, expectation shifts, consolidation vs. fragmentation, and relevant platform or regulatory changes.
- User pain points: capture recurring complaints, unmet needs, switching friction, workarounds, and sentiment signals from community and issue sources.
- Distribution channels: capture primary discovery/install channels, package registries, marketplace presence, content patterns, communities, enterprise vs. self-serve motion, and open-source dynamics.

For every research pass, keep specific names, numbers, URLs, and concrete observations. Mark low-confidence claims rather than filling gaps with speculation.

## Phase 3: Analyze Gaps And Opportunities

With codebase understanding and market research in hand:

1. Map current features against competitor feature sets.
2. Cross-reference user pain points with the current codebase.
3. Identify unfair advantages.
4. Identify structural weaknesses.
5. Assess timing and market windows.

This analysis feeds directly into Phase 4. Do not present it as a separate deliverable.

## Phase 4: Propose Features And Capabilities

Propose 5-10 features, ranked by ICE score. For each feature include:

- Name.
- What: one-paragraph description.
- Why: market signal, pain point, or competitive gap with citations from Phase 2.
- Effort estimate: S/M/L/XL grounded in the codebase.
- Impact estimate.
- Risk.
- ICE Score: Impact x Confidence x Ease.

Checkpoint: present the ranked list to the user in plain chat, then ask which features resonate and which feel off-base. Wait for the reply. Re-rank based on the user's answer before proceeding.

## Phase 5: Recommend Distribution And Go-To-Market

Recommend:

1. Primary distribution channel.
2. Two or three secondary channels.
3. Packaging recommendation.
4. Pricing model.
5. First three concrete growth actions.

Ground each recommendation in research and codebase reality.

## Phase 6: Deliver The Product Brief

Compile findings into [product-brief-template.md](product-brief-template.md).

Before delivering, spawn one `brief-critic` agent with the draft and app context filled from [roles/brief-critic.md](roles/brief-critic.md). Wait for it. Fix every `blocker` and `fix` finding. Cap at two critic rounds. If the second round still returns blockers/fixes, resolve them yourself before delivery.

Also verify:

- Every recommendation traces back to a code observation, research finding, or competitor data point.
- No recommendation is generic enough to apply to any product.
- Effort estimates are grounded in actual codebase complexity.

Present the brief in chat. For follow-ups, continue the matching researcher
if available or run a fresh focused pass with the same context and mode.

If rendering is available, offer an optional self-contained, theme-aware
HTML copy matching the brief template. Only render after the user accepts.
Use a temporary session location outside the project and never publish it.

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Generic recommendations | Tie every recommendation to a specific finding. |
| Ignoring what the code actually is | Reread key files if recommendations drift. |
| Proposing features that contradict architecture | Ground effort estimates in observed complexity. |
| Shallow competitor research | Each competitor needs positioning, pricing, differentiators, weaknesses, and signals. |
| Recommending distribution without understanding the user | Distribution follows persona. |
| Treating all features as equal priority | Use ICE scoring. |
| Claiming delegation when running inline | Only call work "delegated" when a subagent actually ran. |
| Skipping the brief-critic gate | Always run the critic before delivery; fix blockers/fixes. |

## Red Flags

- You are about to run git commit or git push.
- Your recommendation would apply equally well to any random product.
- You cannot cite a specific research finding or code observation.
- You are listing more than 10 features.
- You are about to write a file in the project.
- You are about to deliver without a brief-critic pass.

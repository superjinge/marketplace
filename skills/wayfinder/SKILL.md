---
name: wayfinder
description: Iterative fog-clearing navigation for Tier 3B Foggy Epics where scope is large and downstream questions cannot even be formulated until upstream spikes, research, or decisions resolve. Do not use for clear Tier 2 / Tier 3A tasks.
---

# Wayfinder

Navigate **Tier 3B Foggy Epics** by systematically clearing unknowns before committing to implementation plans.

> **Core rule:** Clear fog, don't ship product code. Wayfinder produces proven facts, decisions, and a clean handoff to `design.md` + `trellis-decompose` — never production changes.

## Complexity Gate (Anti-Overkill Rule)

Invoke `wayfinder` **ONLY** when the task is **large** AND hits **at least 2 fog signals**:

1. **Chained 2nd-order unknowns:** You cannot even formulate downstream design questions until upstream research, spikes, or prototypes resolve first.
2. **Multi-system legacy black boxes:** Critical behavior spans multiple repositories, services, or undocumented legacy modules that must be probed before any plan is credible.
3. **Cannot converge in 1 planning session:** Discovery requires multiple staged iterations, stakeholder decisions, or asynchronous spikes.
4. **High-irreversibility one-way doors:** Schema lock-in, cross-system migration, public protocol commitments, or architectural boundaries that are expensive to reverse.

### Redirect Non-Foggy Work Immediately

- **Clear Tier 2 task** (single session, clear requirements, `<= 1` fog signal) → stop and use `trellis-brainstorm` directly.
- **Clear Tier 3A epic** (large scope, but requirements and architecture are already clear enough to specify and split) → skip `map.md` and go straight to `design.md` + `trellis-decompose`.

Never create `map.md` ceremony for work that can already be specified cleanly.

## Map Location & Structure

- **Inside Trellis:** Store the map at `<parent-task-dir>/map.md`. Store supporting research notes, spike reports, and standalone prototypes under `<parent-task-dir>/research/`.
- **Outside Trellis:** Fallback to `.scratch/map.md` (and `.scratch/research/`).

Keep `map.md` compact and scannable — store **concise summaries + file pointers**, never raw dumps or full transcripts.

### Required Sections of `map.md`

```markdown
# Map: <Epic Title>

## Destination
- Goal and observable success criteria
- Hard constraints (deadlines, compatibility, compliance, SLAs)

## Decisions & Proven Facts
- [Fact] <concise proven finding> → `research/<file>.md`
- [Decision] <settled choice & why> → `docs/adr/000X-<slug>.md` or `research/<file>.md`

## Fog / Not Yet Specified
- <open 2nd-order unknown that cannot be specified cleanly yet>

## Out of Scope
- <explicit non-goal to prevent scope drift>

## Frontier Queue

| ID | Type | Item | Blocked by | Status | Output |
|----|------|------|------------|--------|--------|
| F1 | [research] | Map legacy charge state machine in repo A | — | ready | `research/f1-charge-states.md` |
| F2 | [spike] | Benchmark bulk settlement query on prod-like volume | F1 | blocked | `research/f2-query-bench.md` |
| F3 | [prototype] | Validate split-billing state reducer with PM | F1 | blocked | `research/f3-split-prototype.html` |
| F4 | [decision] | Pick sync vs async reconciliation contract | F2, F3 | blocked | `docs/adr/0004-reconcile.md` |
```

### Typed Clearing Items

Every frontier item has one concrete type and an explicit `Blocked by` column:
- **`[research]`** — Read code, trace execution paths, inspect DB schemas/logs/specs, and write a cited summary.
- **`[prototype]`** — Build a throwaway logic or UI demo (delegate to `prototype`) to validate mental models or UX options.
- **`[spike]`** — Run a time-boxed technical feasibility experiment in an isolated scratch/worktree; record measurements and discard spike code.
- **`[decision]`** — Present clear options, trade-offs, and a recommendation to the decision owner; record settled high-bar trade-offs as ADRs (via `domain-modeling`).

## Navigation Loop

1. **Read or seed `map.md`:** State the Destination, known facts, visible Fog, Out of Scope boundaries, and initial Frontier Queue.
2. **Advance only unblocked frontier items:** Pick `ready` item(s) whose `Blocked by` edges are all `done`. Never speculate on blocked downstream items prematurely.
3. **Execute to produce evidence, not product edits:** Run the `[research]`, `[prototype]`, `[spike]`, or `[decision]` item and persist its artifact in `research/` (or `docs/adr/`).
4. **Update `map.md` immediately:**
   - Move each settled finding into `## Decisions & Proven Facts` as a 1–2 line summary with a file pointer.
   - Mark the frontier item `done` and unblock dependent items.
   - **Graduate newly visible fog:** When clearing an upstream item exposes concrete 2nd-order questions, convert them from `## Fog / Not Yet Specified` into explicit queued frontier items with `Blocked by` edges (or delete fog items proved irrelevant).
5. **Check exit condition:** Repeat until `## Fog / Not Yet Specified` is empty and no blocking frontier items remain.

## Exit & Handoff to Trellis Planning

Once `## Fog / Not Yet Specified` is empty:
1. Synthesize `## Destination` + `## Decisions & Proven Facts` into `<parent-task-dir>/design.md` (and `prd.md` if product scope evolved), linking back to `map.md` and `research/*` as primary evidence.
2. Verify no throwaway spike code leaked into the main working tree.
3. Hand off cleanly to `trellis-decompose` to split the now-clear epic into executable child tasks.

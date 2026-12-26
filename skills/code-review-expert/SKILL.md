---
name: code-review-expert
description: "Dual-mode expert code review with 3-layer conditional reference loading (core checklists, stack custom packs, repo .trellis/spec). Detects SOLID violations, security/concurrency risks, and stack-specific traps in standalone interactive mode or headless Trellis check mode."
---

# Code Review Expert

Perform a structured senior-engineer review using **3-layer conditional reference loading** (`references/core/` + `references/custom/` + repo `.trellis/spec/`).

## Execution Modes

| Mode | Trigger | Behavior |
|---|---|---|
| **Interactive Mode** *(default)* | Standalone `/code-review-expert` or normal user review request | Strictly read-only audit across `Workspace`, `Range`, or `Commit` scope; ends at **Step 7** with the `1..4` confirmation menu (never edits without confirmation). |
| **Headless / Trellis Mode** | Invoked from `trellis-check` / Phase 2.2 Final Pass, or explicitly passed `headless` / `mode=trellis` | Skips Step 7 confirmation pause; merges Layer 2 custom packs with Layer 3 `.trellis/spec/` (`check.jsonl` / package `Quality Check` / `REVIEW.md`); applies Trellis `P0`–`P3` graded disposition and emits split follow-up candidates. |

## Severity Levels

| Level | Name | Description | Interactive Action | Headless / Trellis Disposition |
|---|---|---|---|---|
| **P0** | Critical | Security vulnerability, data loss, uncommitted-TX async race, crash | Must block merge | **Stop & report** (`file:line` + impact) |
| **P1** | High | Logic bug, ownership/seam/interface break, perf regression, swallowed stack trace | Fix before merge | **Stop & report** (never rewrite silently) |
| **P2** | Medium | Maintainability smell, missing edge test, non-blocking duplication | Fix or follow-up | Auto-fix if local & mechanical; else report |
| **P3** | Low | Mechanical nit, unused import, dead local branch, minor naming | Optional | Auto-fix in place & re-run project checks |

## Workflow

### 1) Preflight Scope & 3-Layer Conditional Loader

Resolve deterministic review scope (enumerating **all** touched files `N`):
- **Workspace *(default)***: `git status -sb`, `git diff HEAD`, untracked files (`git ls-files --others --exclude-standard`), plus `git -C <worktree> diff HEAD` and `git -C <worktree> status -sb` if linked worktrees are touched.
- **Range**: `git diff <merge-base>..<to>` (e.g., `main...HEAD` or explicit `A..B`).
- **Commit**: `git show <sha>` (single commit diff and metadata).

**Scope edge cases:**
- **No changes**: In Interactive Mode, ask whether to review staged changes, a commit range, or a commit SHA. In Headless Mode, report `Files in diff: 0` and stop cleanly.
- **Large diff (>500 lines)**: Summarize by file first, then inspect in cohesive module/feature batches without silently dropping files.
- **Mixed concerns**: Group findings by logical feature or execution path rather than raw file order.

**Load references strictly in 3 layers (skip non-matching files):**
1. **Layer 1 — Core (Always)**: Load `references/core/solid-checklist.md`, `references/core/security-checklist.md`, and `references/core/code-quality-checklist.md`.
2. **Layer 1 — Removal (Conditional)**: Load `references/core/removal-plan.md` **ONLY** when the diff deletes files/exports, deprecates APIs, or touches feature flags.
3. **Layer 2 — Custom Stack Packs (Conditional)**: Read `references/custom/INDEX.md` and load **ONLY** `references/custom/<pack>.md` files whose `File Globs` match changed paths OR whose `Diff Token Triggers` appear in added/modified hunks.
4. **Layer 3 — Repo Rules (Conditional)**: If the target repo contains `.trellis/spec/` (or `check.jsonl` / repo-root `REVIEW.md`), read the matching package `Quality Check` section, `check.jsonl` entries, and/or `REVIEW.md`. If the target repo defines local domain/framework review skills or rules referenced by Layer 3, read and apply them.

### 2) SOLID & Architecture Smells

Using `references/core/solid-checklist.md`:
- Inspect SRP, OCP, LSP, ISP, DIP, module depth, and ownership boundaries.
- Explain *why* a proposed refactor improves cohesion/coupling; prefer minimal incremental splits over speculative rewrites.

### 3) Removal Candidates & Iteration Plan *(Conditional)*

Execute only when deletions, dead code, deprecated APIs, or feature flags appear (using `references/core/removal-plan.md`):
- Separate **safe delete now** from **defer with plan** (with preconditions, verification checkpoints, and rollback steps).

### 4) Security, Concurrency & Reliability Scan

Using `references/core/security-checklist.md` plus active Layer 2/3 packs:
- Check XSS, SQL/command/NoSQL injection, SSRF, path traversal, auth/tenancy gaps, secret leakage, unsafe deserialization, weak crypto, and resource bounds.
- Check concurrency & transactional hazards: TOCTOU, shared mutable state, lock/isolation gaps, and async-before-commit visibility traps.
- Call out both **exploitability** and **production impact** for every security/reliability finding.

### 5) Code Quality & Stack-Specific Scan

Using `references/core/code-quality-checklist.md`, active Layer 2 `references/custom/*.md` packs, and Layer 3 repo rules:
- Audit error handling (swallowed exceptions, missing stack traces, silent catch fallbacks), performance (`N+1`, unbounded memory, RPC inside TX), and boundary conditions (null/empty/numeric/pagination edges).
- Verify caller/callee contracts using `rg` or code intelligence when shared interfaces change.

### 6) Structured Output Format

Every review MUST account for 100% of files (`N = R + S`) and separate intentional contract shifts from defects:

```markdown
## Code Review Summary

- **Mode / Scope**: [Interactive | Headless/Trellis] — [Workspace | Range <base..to> | Commit <sha>]
- **Files in diff**: N | **Reviewed**: R | **Skipped**: S (explicit reason per skipped file, e.g. lockfile/binary; `N = R + S`)
- **Loaded references**: Core (`solid`, `security`, `code-quality`[, `removal-plan`]) | Custom ([matched packs or `none`]) | Repo ([`.trellis/spec/...` / `REVIEW.md` or `none`])
- **Overall assessment**: [APPROVE / REQUEST_CHANGES / COMMENT]

## Material Behavior & Contract Changes

- Distinguish intentional caller-visible API, schema, CLI, or behavior changes from defects (or state `None`).

## Findings

### P0 - Critical
(none or numbered items)

### P1 - High
1. **[file:line]** Brief title
   - **Why / Impact**: Concrete defect, exploitability, or blast radius
   - **Suggested fix**: Minimal safe change

### P2 - Medium
2. (continue numbering across sections)

### P3 - Low
...

## Removal/Iteration Plan
(omit unless diff removes files/exports, deprecates APIs, or touches feature flags)

## Follow-Up Candidates
### Spec-Update Candidates (Repo-Specific → `.trellis/spec/` or `REVIEW.md`)
- `<target-spec-path>` — one-line repo-specific convention or trap (or `None`)

### Custom-Reference Candidates (Cross-Repo Stack → `references/custom/<stack>.md`)
- `<stack-pack>` — one-line reusable framework/DB/runtime trap passing the Litmus Test (or `None`)
```

Optional inline annotation format:
```text
::code-comment{file="path/to/file.ts" line="42" severity="P1"}
Description of the issue and suggested fix.
::
```

**Clean review**: If zero findings exist, state what was verified, any unverified areas (e.g., live DB migration execution), and residual risks.

### 7) Disposition & Next Steps

- **Interactive Mode**: Present the confirmation menu below and **do NOT modify any file until the user explicitly confirms**:
  ```markdown
  ## Next Steps
  I found X issues (P0: _, P1: _, P2: _, P3: _).
  1. **Fix all** — implement all suggested fixes
  2. **Fix P0/P1 only** — address critical and high priority issues
  3. **Fix specific items** — tell me which item numbers to fix
  4. **No changes** — review complete
  ```
- **Headless / Trellis Mode**: Skip the interactive menu and apply Trellis `P0`–`P3` graded disposition directly:
  - **Auto-fix** local, mechanical `P2`/`P3` issues inside task scope, then re-run project lint/type-check/tests and report what was fixed.
  - **Stop & report** any `P0`/`P1` issue, cross-scope edit, or module/interface judgment call with exact `file:line` evidence—never edit `.trellis/spec/` or rewrite interfaces silently.

## Resources

| Path | Layer | Load Condition |
|---|---|---|
| `references/core/solid-checklist.md` | Layer 1 (Core) | Always |
| `references/core/security-checklist.md` | Layer 1 (Core) | Always |
| `references/core/code-quality-checklist.md` | Layer 1 (Core) | Always |
| `references/core/removal-plan.md` | Layer 1 (Core) | Only when deleting files/exports, deprecating APIs, or touching feature flags |
| `references/custom/INDEX.md` | Layer 2 (Custom) | Always check routing table; load only matching stack packs |
| `references/custom/{java-spring,mybatis-oceanbase,typescript-node,frontend-web}.md` | Layer 2 (Custom) | Loaded strictly when `globs` or `diff_tokens` match the diff |
| Repo `.trellis/spec/` / `check.jsonl` / `REVIEW.md` | Layer 3 (Repo) | Loaded when present in the target repository |

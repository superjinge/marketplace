# Code Review Expert

A dual-mode senior-engineer code review skill for AI agents with **3-layer conditional reference loading**: language-agnostic core checklists, on-demand stack rule packs, and repository-local `.trellis/spec/` / `REVIEW.md` rules.

## Modes

- **Interactive Mode (default)**: Standalone `/code-review-expert` read-only audit across **Workspace** (`git diff HEAD` + untracked + linked worktrees), **Range** (`<merge-base>..<to>`), or **Commit** (`git show <sha>`), ending with an interactive `1..4` confirmation menu before any edits.
- **Headless / Trellis Mode**: Invoked from `trellis-check` / Phase 2.2 Final Pass (or with `headless` / `mode=trellis`). Skips the confirmation pause, merges Layer 2 custom packs with Layer 3 `.trellis/spec/` rules, applies `P0`–`P3` graded disposition (auto-fix local mechanical `P2`/`P3` + re-run checks; stop & report `P0`/`P1` or cross-scope judgment calls), and separates `Spec-Update Candidates` from `Custom-Reference Candidates`.

## 3-Layer Reference Architecture

1. **Layer 1 — Core (`references/core/`)**: Always loads `solid-checklist.md`, `security-checklist.md`, and `code-quality-checklist.md`. Loads `removal-plan.md` **only** when the diff deletes files/exports, deprecates APIs, or touches feature flags.
2. **Layer 2 — Custom Stack Packs (`references/custom/`)**: Consults `references/custom/INDEX.md` and loads **only** the packs whose `File Globs` or `Diff Token Triggers` match the diff:
   - `java-spring.md` — `@Async`/TX `afterCommit`, SLF4J stack traces, `@Transactional` proxy/rollback gaps, RPC-in-TX, `BigDecimal` traps.
   - `mybatis-oceanbase.md` — OceanBase Oracle CLOB `send long data`, `${}` SQL injection, empty `Example`/`<where>` full-table mutation, `<foreach>` empty/`>1000` limit, pagination drift.
   - `typescript-node.md` — atomic file writes, floating Promises/`forEach(async)`, `child_process` shell injection & buffer limits, dual ESM/CJS `exports` ordering & cross-platform paths.
   - `frontend-web.md` — HTML/URL XSS sinks, double-submit & `AbortController` races, `useEffect`/watcher loops, unstable list keys & loading/empty/error states.
3. **Layer 3 — Repo Rules**: Automatically merges target repository `.trellis/spec/` (`check.jsonl` / package `Quality Check`) and/or repo-root `REVIEW.md` when present.

## Structure

```text
code-review-expert/
├── SKILL.md                              # Dual-mode workflow & conditional loader
├── README.md                             # Overview and extension guide
├── agents/
│   └── agent.yaml                        # Agent interface metadata
└── references/
    ├── core/
    │   ├── solid-checklist.md            # Language-agnostic SOLID & smells
    │   ├── security-checklist.md         # OWASP, auth, concurrency, integrity
    │   ├── code-quality-checklist.md     # Error handling, perf, boundaries
    │   └── removal-plan.md               # Conditional deletion/deprecation template
    └── custom/
        ├── INDEX.md                      # Routing table + Litmus Test guide
        ├── java-spring.md                # Java & Spring stack pack
        ├── mybatis-oceanbase.md          # MyBatis & OceanBase/Oracle stack pack
        ├── typescript-node.md            # TypeScript & Node.js stack pack
        └── frontend-web.md               # React/Vue/Svelte/HTML UI pack
```

## Extending Custom Rules

Follow the **Litmus Test** in [`references/custom/INDEX.md`](references/custom/INDEX.md):
- If a rule still holds in a **brand-new repo** using the same language/framework/DB → add it to `references/custom/<stack>.md` (zero repo/module names) and update `INDEX.md`.
- If a rule names a repository module, internal helper, or local DAL policy → put it in that repo's `.trellis/spec/<pkg>/<layer>/` or `REVIEW.md`.

## License

MIT

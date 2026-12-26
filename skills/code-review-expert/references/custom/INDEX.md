# Custom Stack Rule Packs Index (Layer 2)

Load **only** the packs whose `File Globs` match changed files OR whose `Diff Token Triggers` appear in added/modified diff lines. Skip all non-matching packs to preserve context budget.

## Routing Table

| Rule Pack | File Globs | Diff Token Triggers | Scope |
|---|---|---|---|
| [`java-spring.md`](java-spring.md) | `**/*.java`, `**/*.kt`, `**/pom.xml`, `**/build.gradle*` | `@Async`, `@Transactional`, `CompletableFuture`, `Executor`, `Executors`, `new Thread`, `log.error`, `log.warn`, `BigDecimal` | Java / Spring TX visibility, SLF4J stack traces, AOP proxies, money math |
| [`mybatis-oceanbase.md`](mybatis-oceanbase.md) | `**/*Mapper.java`, `**/*Mapper.xml`, `**/mapper/**/*.xml`, `**/*Dao.java`, `**/*.sql` | `jdbcType=CLOB`, `StringReader`, `setCharacterStream`, `${`, `<foreach`, `<where>`, `Example`, `updateByExample`, `deleteByExample`, `ORDER BY` | MyBatis SQL safety, OceanBase Oracle CLOB, batching, pagination |
| [`typescript-node.md`](typescript-node.md) | `**/*.ts`, `**/*.mts`, `**/*.cts`, `**/*.js`, `**/*.mjs`, `**/*.cjs`, `**/package.json` | `writeFileSync`, `writeFile`, `forEach(async`, `child_process`, `execSync`, `exec(`, `"exports"`, `path.` | Node/TS file atomicity, async pitfalls, shell safety, dual ESM/CJS |
| [`frontend-web.md`](frontend-web.md) | `**/*.tsx`, `**/*.jsx`, `**/*.vue`, `**/*.svelte`, `**/*.html` | `dangerouslySetInnerHTML`, `v-html`, `innerHTML`, `javascript:`, `useEffect`, `watch(`, `onSubmit`, `AbortController`, `key={` | Web XSS sinks, double-submit/fetch races, reactive loops, UI states |

---

## How to Add Custom Rules & Litmus Test

Before adding any new review rule, apply this **Litmus Test**:

> **"If I switch to a brand-new repo using the same language/framework/DB tomorrow, does this rule still hold?"**

- **YES** (general stack/framework/DB trap) → Add or edit `references/custom/<stack>.md` and add/update 1 row in the routing table above. Keep rules **strictly repo-agnostic** (zero single-repo package or module names like `his-business` or `packages/core`).
- **NO** (references a repo-specific module, internal helper, generated DAL policy, or directory path) → Do **not** place it here. Put it in that repository's `.trellis/spec/<pkg>/<layer>/` (or repo-root `REVIEW.md`), which loads automatically as **Layer 3**.

### Authoring Checklist for New Packs
1. Include YAML frontmatter (`name`, `globs`, `diff_tokens`) matching the row in this index.
2. Keep each pack concise (~45–75 lines): `[P0]`–`[P2]` severity tag, 1-line why, and minimal `Bad` / `Good` snippets.
3. Prefer concrete triggers over broad style advice that belongs in a linter.

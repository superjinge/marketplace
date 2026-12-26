---
name: typescript-node
globs:
  - "**/*.ts"
  - "**/*.mts"
  - "**/*.cts"
  - "**/*.js"
  - "**/*.mjs"
  - "**/*.cjs"
  - "**/package.json"
diff_tokens:
  - "writeFileSync"
  - "writeFile"
  - "forEach(async"
  - "child_process"
  - "execSync"
  - "exec("
  - "\"exports\""
  - "path."
---

# TypeScript & Node.js Review Rules

## [P1] Non-Atomic State / Config File Writes
`fs.writeFile` / `fs.writeFileSync` truncates the target file in place. A crash or concurrent reader between truncate and write yields empty or corrupted JSON/YAML state.
```ts
// Bad: concurrent readers observe partial/empty file
fs.writeFileSync(statePath, JSON.stringify(state, null, 2));

// Good: write sibling temp file in same directory, then atomic rename
const tmpPath = `${statePath}.${process.pid}.${Date.now()}.tmp`;
fs.writeFileSync(tmpPath, JSON.stringify(state, null, 2), { mode: 0o600 });
fs.renameSync(tmpPath, statePath);
```

## [P1] Unhandled Floating Promises & `Array.prototype.forEach(async ...)`
`Array.prototype.forEach` ignores returned Promises: the caller finishes before work completes, errors become unhandled rejections, and concurrency is uncontrolled. Likewise, calling an `async` function without `await`, `return`, or `.catch(...)` silently drops failures.
```ts
// Bad: returns immediately; rejections escape try/catch
items.forEach(async (item) => { await syncItem(item); });

// Good: sequential (for...of) or bounded/parallel (Promise.all)
for (const item of items) { await syncItem(item); }
// or: await Promise.all(items.map((item) => syncItem(item)));
```

## [P1] `child_process` Shell Injection & Unbounded `stdout` Buffers
`exec` / `execSync` spawns a shell, enabling command injection when interpolating dynamic arguments. Default `maxBuffer` (1 MB) also throws `ERR_CHILD_PROCESS_STDIO_MAXBUFFER` on large command output.
```ts
// Bad: shell injection + default buffer crash risk
execSync(`git log --grep="${query}"`);

// Good: argument array with shell: false, explicit timeout & buffer/stream limit
execFileSync("git", ["log", `--grep=${query}`], {
  shell: false,
  timeout: 15_000,
  maxBuffer: 10 * 1024 * 1024,
});
```

## [P2] Dual ESM/CJS `package.json` `exports` Ordering & Path Separator Bugs
In `package.json` conditional `exports`, `"types"` must appear **first** under each condition or TypeScript fails to resolve `.d.ts`/`.d.cts` files. Hardcoding `"/"` in path splits or joins breaks on Windows (`\\`).
```json
// Good: "types" first in every conditional export branch
"exports": {
  ".": {
    "import": { "types": "./dist/index.d.mts", "default": "./dist/index.mjs" },
    "require": { "types": "./dist/index.d.cts", "default": "./dist/index.cjs" }
  }
}
```
- **Paths**: Use `node:path` (`path.join`, `path.resolve`, `path.relative`) or `path.posix` intentionally for URLs/globs; convert `import.meta.url` with `fileURLToPath`.

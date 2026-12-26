---
name: frontend-web
globs:
  - "**/*.tsx"
  - "**/*.jsx"
  - "**/*.vue"
  - "**/*.svelte"
  - "**/*.html"
diff_tokens:
  - "dangerouslySetInnerHTML"
  - "v-html"
  - "innerHTML"
  - "javascript:"
  - "useEffect"
  - "watch("
  - "onSubmit"
  - "AbortController"
  - "key={"
---

# Frontend & Web UI Review Rules

## [P0] Unsanitized HTML / URL XSS Sinks
Injecting untrusted strings via `dangerouslySetInnerHTML`, `v-html`, or `innerHTML`, or binding unvalidated URLs to `href`/`src` (allowing `javascript:` / `data:text/html`), enables stored or reflected XSS.
```tsx
// Bad: raw HTML sink and unvalidated protocol
<div dangerouslySetInnerHTML={{ __html: userBio }} />
<a href={userUrl}>Open</a>

// Good: sanitize HTML with vetted allowlist; validate URL protocol
<div dangerouslySetInnerHTML={{ __html: DOMPurify.sanitize(userBio) }} />
<a href={isSafeHttpUrl(userUrl) ? userUrl : "#"} rel="noopener noreferrer">Open</a>
```

## [P1] Double-Submit & Stale Async Response Races
Missing submit locks let double-clicks fire duplicate mutations (duplicate orders/payments). Uncancelled async fetches let an earlier slow response overwrite a newer filter/search result.
```tsx
// Good: in-flight submit lock + AbortController for superseded reads
useEffect(() => {
  const controller = new AbortController();
  fetchItems(query, { signal: controller.signal }).then(setItems).catch(ignoreAbort);
  return () => controller.abort();
}, [query]);
```
- For mutations: guard handler with `if (isSubmitting) return;` and bind `disabled={isSubmitting}` on the submit button.

## [P1] `useEffect` / Watcher Dependency Loops & Stale Closures
Omitting referenced reactive state from dependency arrays causes stale-closure bugs; conversely, passing freshly allocated objects/arrays/functions into dependencies or unconditionally mutating a watched dependency triggers infinite render/fetch loops.
```tsx
// Bad: new object literal on every render re-triggers effect infinitely
const opts = { page, size };
useEffect(() => { load(opts); }, [opts]);

// Good: depend on primitive values or memoized references
useEffect(() => { load({ page, size }); }, [page, size]);
```

## [P2] Unstable List Keys & Missing Loading / Empty / Error UI States
Using array indices (`key={index}`) on lists that reorder, insert, or filter corrupts component state and DOM focus. Async data panels that only render the success path leave users staring at a blank screen or stale data during failures.
```tsx
// Bad: index key on mutable list
{rows.map((row, idx) => <RowItem key={idx} row={row} />)}

// Good: stable unique domain ID + explicit loading / error / empty states
{rows.map((row) => <RowItem key={row.id} row={row} />)}
```

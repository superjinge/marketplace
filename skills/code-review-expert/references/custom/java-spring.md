---
name: java-spring
globs:
  - "**/*.java"
  - "**/*.kt"
  - "**/pom.xml"
  - "**/build.gradle*"
diff_tokens:
  - "@Async"
  - "@Transactional"
  - "CompletableFuture"
  - "Executor"
  - "Executors"
  - "new Thread"
  - "log.error"
  - "log.warn"
  - "BigDecimal"
---

# Java & Spring Review Rules

## [P0] Async / Executor Reads Uncommitted Transaction Rows
When diff contains `@Async`, `CompletableFuture`, `Executor`, `Executors`, or `new Thread` inside a transactional flow, verify the worker thread does **not** query or update rows inserted/updated in the still-uncommitted transaction (invisible under `READ COMMITTED`, or lock-waiting on the caller).
- **Layer 3 repo hook**: If the target repo defines local TX-visibility skills or specs in Layer 3 (`.trellis/spec/`, `REVIEW.md`, or repo-local skills), load and follow them before reviewing.
```java
// Bad: pool thread queries id before outer TX commits
repo.insert(order);
executor.submit(() -> worker.process(order.getId()));

// Good: dispatch after TX commit (or @TransactionalEventListener(phase = AFTER_COMMIT))
TransactionSynchronizationManager.registerSynchronization(new TransactionSynchronization() {
  @Override public void afterCommit() { executor.submit(() -> worker.process(order.getId())); }
});
```

## [P1] SLF4J Swallowed Stack Trace & Silent Catch
Passing `ex.getMessage()` or binding `ex` to `{}` (`toString()` only) drops the stack trace. Flag silent `catch { return default; }` blocks. Catch-then-rethrow/wrap must log before throwing; use `error` for system/outbound/unexpected failures and `warn`/`debug` (still with stack) for expected business failures.
- **Layer 3 repo hook**: If the target repo defines local catch-logging skills or specs in Layer 3 (`.trellis/spec/`, `REVIEW.md`, or repo-local skills), load and follow them.
```java
// Bad: loses stack trace (both forms)
log.error("sync failed, err={}", ex.getMessage());
log.error("sync failed, err={}", ex);

// Good: pass Throwable as final arg with NO placeholder
log.error("sync failed, orderId={}", orderId, ex);
```

## [P1] `@Transactional` Proxy Self-Invocation & Checked-Exception Rollback Gap
Calling a `@Transactional` method via `this.method()` bypasses the Spring AOP proxy so no transaction starts. Additionally, default `@Transactional` rolls back **only** `RuntimeException` and `Error`, silently committing on checked `Exception` subclasses.
```java
// Bad: self-invocation bypasses proxy; checked IOException commits partial writes
public void handle() { this.saveAll(); }
@Transactional public void saveAll() throws IOException { ... }

// Good: call across bean boundary + explicit rollbackFor
@Transactional(rollbackFor = Exception.class)
public void saveAll() throws IOException { ... }
```

## [P1] External RPC / Slow Network I/O Inside `@Transactional`
Holding an open DB transaction across HTTP/RPC/MQ calls ties up DB connections and row locks during remote latency or retries, causing pool exhaustion under load.
- **Fix**: Fetch remote inputs before entering `@Transactional`, persist in a tight TX, and emit outbound calls/events via `afterCommit` or an outbox table.

## [P1] `BigDecimal(double)` Precision Trap & Unrounded `divide()`
`new BigDecimal(double)` encodes IEEE-754 binary noise (e.g., `0.10000000000000000555...`), and `divide(divisor)` without scale/rounding throws `ArithmeticException` on non-terminating decimals (`1 / 3`).
```java
// Bad
BigDecimal unit = new BigDecimal(0.1);
BigDecimal avg = total.divide(count);

// Good
BigDecimal unit = BigDecimal.valueOf(0.1); // or new BigDecimal("0.1")
BigDecimal avg = total.divide(count, 4, RoundingMode.HALF_UP);
```

---
name: tdd
description: On-demand vertical TDD discipline for complex stateful business rules, billing/allocation formulas, parsers, SDK public contracts, and untested legacy refactoring. Use when correctness hinges on subtle edge cases or behavioral invariants — not for trivial CRUD or UI wiring.
---

# Test-Driven Development (On-Demand)

TDD is a precision tool for **high-logic-density seams**, not a ceremony applied blindly to every edit.

## Scope Gate: When to Use vs Skip

**Use this skill for:**
- Complex stateful business rules, state machines, and workflow invariants
- Billing, pricing, quota, tax, or allocation formulas with rounding/edge cases
- Parsers, compilers, serializers, query builders, and protocol codecs
- SDK / library public contracts where caller-visible behavior is a commitment
- Refactoring untested legacy code (enter via [references/legacy-characterization.md](references/legacy-characterization.md))

**Skip this skill for:**
- Trivial CRUD passthroughs, thin DTO mappings, and static config edits
- Visual/UI layout wiring (use `frontend-design` or `prototype` instead)
- Exploratory throwaway spikes where the interface is still unknown

## Core Workflow

### 1. Lock the Public Interface & Seam First

> **The interface is the test surface.**

Before writing test #1, agree on the module's callable contract:
- Entry point signature (inputs, return type, thrown/returned error modes)
- Domain invariants and boundary conditions (empty, zero, negative, overflow, illegal transitions)
- External seams (clock, DB, HTTP, filesystem) injected as narrow adapters rather than hard-wired inside the logic

If the interface is blurry or requires inspecting private fields to assert correctness, stop and deepen the module boundary first (see `codebase-design`).

### 2. Vertical Loop: 1 Behavior → Red → Minimal Green → Local Refactor

Drive implementation strictly in **vertical slices**, one concrete behavior at a time:

1. **Red:** Write **one** failing test against the public interface covering the next single behavior (happy path first, then edge cases and failure modes one by one). Run it and confirm it fails **for the expected assertion**, not a syntax or wiring error.
2. **Minimal Green:** Write the smallest honest implementation that makes this test (and all prior tests) pass. Do not speculate about future requirements.
3. **Local Refactor:** While green, remove duplication, clarify domain names, and simplify internals without changing the public contract. Re-run the suite to confirm green before starting the next slice.

**Hard ban — No Horizontal Batching:** Never write 10–15 failing tests up front before implementing. Horizontal test dumping locks in premature assumptions, creates massive red walls, and encourages hacky pass-everything code.

### 3. Anti-Fake-Test Guardrails

Every test must be capable of catching a real bug without breaking on a harmless refactor.

#### Ban Tautological Tests
Never compute expected values by copying or mirroring the implementation formula inside the test:
```text
BAD:  expect(calcFee(100, 0.15)).toBe(roundHalfUp(100 * 0.15))
GOOD: expect(calcFee(100, 0.15)).toBe(15.00)
      expect(calcFee(33.33, 0.15)).toBe(5.00) // independently verified boundary
```
- Derive expected outputs from domain specifications, worked hand examples, or independent mathematical invariants (e.g., `sum(allocations) === total`, `decode(encode(x)) === x`).
- If deleting or inverting a key branch in production code leaves the test green, the test is fake — rewrite it.

#### Ban Implementation-Coupled Mocks
Test **observable behavior at the public interface**, never internal choreography:
- **Never mock** private methods, internal helper functions, or in-process collaborators you own.
- **Never assert** internal call counts/order (`toHaveBeenCalledTimes(2)`) unless the side effect *is* the external contract (e.g., idempotent gateway charge).
- **Mock ONLY true external boundaries:** network/HTTP clients, databases, system clock/time, filesystem, message brokers, and third-party gateways. Prefer lightweight in-memory fakes at the seam over brittle mock expectations.

| Collaborator Type | Test Double Rule |
|---|---|
| Pure domain helpers / internal calculators | **Real implementation** — never mock |
| In-process sibling modules you own | **Real implementation** — test through the seam |
| System clock / UUID / RNG | **Injected deterministic stub** (`Clock.fixed(...)`) |
| DB / HTTP / payment / RPC gateway | **In-memory fake or boundary stub** at the adapter seam |

#### Choose High-Signal Slices
Order your vertical slices to retire risk fastest:
1. Minimal happy path proving the contract shape end-to-end
2. Domain boundary & rounding edge cases (0, empty, max, precision boundaries)
3. Invalid inputs & illegal state transitions (explicit error modes, no silent corruption)
4. Concurrency / idempotency / replay invariants where stateful rules apply

### 4. Legacy Refactoring Entry

When you must change untested legacy code — monolithic services, enterprise Java/HIS God classes, or tightly coupled managers — **do not** jump straight into rewriting or writing speculative unit tests.

Follow [references/legacy-characterization.md](references/legacy-characterization.md) to:
1. Lock current production behavior (including historical quirks) at the public entry point
2. Extract a clean deep module while staying green
3. Replace obsolete shallow/characterization scaffolding once the clean contract is tested (**Replace, don't layer**)

## Quick Pre-Done Verification

Before declaring a TDD slice complete:
- [ ] Every test calls only the public interface (zero private-state hooks or white-box mocks)
- [ ] Each new behavior was observed failing (Red) before passing (Green)
- [ ] Expected values are independently verified (no copied production formulas)
- [ ] Edge cases, error paths, and invariants are covered without redundant test layering
- [ ] Full relevant test suite is green after the final local refactor

# Legacy Characterization Testing

Use this workflow when entering **untested legacy code** — such as enterprise Java/HIS God classes (`BillingServiceImpl`, `OrderChargeManager`, `PatientSettlementService`), monolithic transaction scripts, or tightly coupled managers — where business rules are buried under years of patches and undocumented quirks.

> **Core rule:** Never change behavior and restructure code in the same step. Lock reality first, then extract.

## Step 1: Locate the Narrowest Public Seam

Identify the real entry point callers rely on (e.g., a service method, controller handler, or batch job runner) and list its **true external boundaries**:
- Database / MyBatis mappers / JPA repositories
- Remote RPC / HTTP clients (insurance, payment, auth gateways)
- System clock (`LocalDateTime.now()`, `System.currentTimeMillis()`) and random/ID generators
- Filesystem, queues, or static global caches

Do **not** refactor internal private helpers yet. If a single static call or `new` blocks test execution, introduce the minimal seam (e.g., package-private constructor or protected factory method) with zero behavioral change.

## Step 2: Lock Current Real Behavior (Including Quirks)

Write **characterization tests** at the public entry point to pin down what the code *actually does today*, not what you wish it did:

1. Construct realistic inputs covering:
   - Representative production happy paths
   - High-risk boundaries (zero/negative amounts, null optional fields, rounding half-cent cases, duplicate calls)
   - Legacy status codes, fallback branches, and error paths
2. Run the test against the existing code to observe real outputs and side effects at the external seams.
3. Assert the observed results explicitly. When you discover a surprising historical quirk, **do not silently "fix" it during extraction** — pin it and label it:
   ```java
   // Characterization: legacy HIS rounds each line item before summing (quirk).
   // Keep until product confirms whether to preserve or migrate.
   assertEquals(new BigDecimal("10.02"), result.getTotalAmount());
   ```
4. Repeat until every branch you intend to touch is covered and the entire characterization suite is **green**.

## Step 3: Extract a Deep Module Behind a Clean Interface

With the characterization safety net green:
1. Design a small, cohesive interface for the core business logic (e.g., pure `SettlementCalculator` or `AllocationPolicy` with explicit inputs/outputs and zero DB/framework coupling).
2. Move logic incrementally out of the God class into the new deep module, delegating from the legacy entry point.
3. Re-run the characterization suite after **every** small extraction step. If a characterization test turns red, you accidentally changed behavior — stop and inspect before continuing.
4. Once extracted, drive any **new** requirements or approved bug fixes directly on the new deep module using the normal vertical Red → Green → Refactor loop from `SKILL.md`.

## Step 4: Replace, Don't Layer

Characterization tests are **scaffolding**, not permanent museum exhibits:
- Once the extracted deep module has clean, readable behavioral tests through its public interface and the God class delegates thinly to it, **remove redundant fragile characterization tests** that only duplicate coverage through heavy setup.
- Keep only a lean set of integration/smoke checks at the legacy entry point to verify wiring and adapter contracts.
- Never pile new unit tests on top of overlapping brittle legacy tests (**Replace, don't layer**).

## Example Refactoring Trajectory (Java / HIS God Class)

```text
1. Baseline:  PatientSettlementService.settle(orderId) — 1,800 lines, DB + Medicare RPC + clock mixed
2. Seam:      Stub OrderMapper, MedicareClient, Clock at constructor/package seam (0 logic edits)
3. Pin:       Write 6–10 characterization tests on settle() covering normal, split-pay, refund,
              half-cent rounding quirk, and null-discount inputs → all GREEN
4. Extract:   Move allocation & rounding rules into pure SettlementAllocator.allocate(request)
              with zero Spring/MyBatis imports; settle() delegates → characterization still GREEN
5. Deep TDD:  Add clean behavioral tests directly against SettlementAllocator.allocate()
              for existing rules + new requirement (vertical Red → Green → Refactor)
6. Prune:     Delete duplicated heavy characterization cases; keep 1–2 wiring smoke tests on settle()
```

## Anti-Patterns to Avoid

- **Mixing bug fixes into extraction commits:** Fix bugs only *after* behavior is locked and seams are clean, with a dedicated failing test proving the fix.
- **Mocking internal methods of the God class:** Using `Mockito.spy` to stub private/internal calls freezes the broken structure you are trying to escape.
- **Testing getters/setters or intermediate fields:** Assert only caller-visible return values and boundary side effects.
- **Keeping stale scaffolding forever:** Leaving heavy characterization tests alongside full deep-module tests doubles maintenance cost without adding bug-catching power.

## Extraction Exit Checklist

- [ ] Legacy entry point behavior (including pinned quirks) stayed green through every extraction step
- [ ] Extracted deep module has zero framework/DB/RPC imports and a small, clear public interface
- [ ] New requirements/fixes were added via vertical Red → Green → Refactor on the deep module
- [ ] Redundant heavy characterization tests were removed once replaced by clean deep-module tests

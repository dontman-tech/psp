# Verification & Guardrails

Optimization without verification is guessing. For each step, capture a before signal, make the smallest change, and capture the same signal after. Report numbers, not adjectives.

## Measurement plan

| Step | Before signal | After signal |
|---|---|---|
| N+1 | Query count for a list of N rows (should not scale) | Query count constant as N grows |
| Indexes | `EXPLAIN` plan (seq scan / high cost) | Index scan / lower cost |
| Caching | Repeat-read latency, DB hits, cache hit rate | Higher hit rate, fewer DB hits |
| Lazy images | Network requests at load, CLS, LCP | Offscreen requests deferred, CLS not worse, LCP stable |
| Optimistic UI | Time-to-visual-feedback on mutation | Immediate feedback, correct on failure |

Keep the measurement cheap: a query counter, an endpoint timing log, a Lighthouse run, or a focused test. Do not stand up a load-testing stack unless the project already has one.

## Per-step verification

### 1. N+1
- Assert query counts in a test: Django `assertNumQueries`, Rails `assert_queries`, a SQLAlchemy event counter, or a logged query count.
- Fetch lists of different sizes (10 vs. 100) and confirm the count does not scale with size.
- Confirm results, ordering, and pagination are unchanged.
- Check serializers and resolvers, not just the top-level query.

### 2. Indexes
- Run `EXPLAIN`/`EXPLAIN ANALYZE` before and after on the real query.
- Confirm the intended index is chosen; a created index that the planner ignores is not a fix.
- Confirm writes still succeed and migrations apply cleanly.
- On large tables, use `CONCURRENTLY`/online DDL and verify no long write lock.
- Check for redundant indexes and low-selectivity columns.

### 3. Caching
- Confirm the first read populates the cache and later reads hit it (logs/metrics).
- Advance or wait past the TTL and confirm a refresh.
- Perform a write and confirm the key is invalidated or updated immediately.
- Confirm keys include tenant/user/params so data cannot leak across scopes.
- Take the cache down and confirm the app falls back to the source.
- Change the cached shape and confirm the version bump prevents stale deserialization.

### 4. Lazy images
- DevTools Network: below-the-fold images are not requested until scrolled near.
- The hero/LCP image is eager and prioritized.
- Lighthouse/CLS: layout shift does not increase; LCP does not regress.
- Throttled run: placeholders hold the space, then images fill without jump.
- Lists: only a window of rows mounts; scrolling loads more.

### 5. Optimistic UI
- Inject a failure (mock/network throttle): the UI rolls back and shows feedback.
- Rapid clicks: no duplicates, no stuck pending state, final state matches the server.
- Success: the server's canonical value replaces the optimistic one.
- Refresh after the action: the server agrees with the UI.
- Out-of-order responses: the final state follows the chosen policy.

## Test strategy

- Prefer a real integration test over a mock: hit the real ORM/DB for query counts, the real cache backend (or a container) for invalidation, and the real mutation path for rollback.
- Add one regression test per fix:
  - Query-count assertion for N+1.
  - Migration + `EXPLAIN` check (or a documented manual check) for indexes.
  - Cache populate/invalidate test.
  - A UI test or manual checklist for lazy images and optimistic rollback.
- Run the project's existing tests, typecheck, and lint after each step, not only at the end.

## Ambiguity decision table

| Situation | Default | Ask/flag when |
|---|---|---|
| ORM/database unclear | Read migrations and model files | Still ambiguous after reading; do not guess SQL dialect |
| UI framework unclear | Read `package.json`/config | No manifest or mixed stack |
| Cache TTL unknown | Short TTL (e.g., 60-300s) + invalidation | Freshness is a product requirement |
| Cache consistency unclear | Cache only read-heavy, slow-changing data | Data must be strongly consistent |
| Large-table migration | Propose `CONCURRENTLY`/online DDL | Production lock risk or no migration window |
| Missing dependency (DataLoader, Redis, React Query) | Use a built-in fallback | The fallback is materially worse; ask before adding |
| Optimistic conflict policy | Server authority on settle | Last-write-wins is expected by the product |
| Action is financial/destructive | Keep pessimistic | User explicitly wants optimistic and accepts risk |
| No measurable baseline | Document expected counts/plan | A performance claim is required |

## Guardrails

- Do not change observable behavior while optimizing. If ordering, response shape, or error semantics change, call it out.
- Do not add a dependency silently. If a step needs one that is absent, stop and flag it with a fallback.
- Do not run destructive or long-locking migrations against production; stage them.
- Keep data-layer changes separate from UI changes so each can be reverted independently.
- Prefer the smallest change that removes the bottleneck; avoid speculative optimization.
- Leave the codebase runnable after every step.

## Definition of done

- [ ] Stack detected and recorded.
- [ ] Each applicable step has a before/after signal.
- [ ] Tests, typecheck, and lint pass.
- [ ] No new dependency added without flagging.
- [ ] Skipped steps have a reason.
- [ ] Summary report filled in with evidence and follow-ups.

---
name: performance-speedup-pass
description: This skill should be used when the user asks to "speed up the app", "do a performance pass", "find and fix N+1 queries", "add database indexes", "add caching", "lazy-load images", "add optimistic UI", or when an agent builds, refactors, or reviews a web, mobile, or full-stack application and must audit and apply the five performance optimizations (N+1 queries, indexes, caching, lazy images, optimistic UI) in order.
---

# Performance Speedup Pass

Apply five high-leverage performance optimizations to an application in a fixed order: fix N+1 queries, add indexes, cache rarely-changing data, lazy-load below-the-fold media, then make high-frequency mutations optimistic. Work only with the stack that is already installed; never introduce a dependency the project does not already use without flagging it and asking.

The order is deliberate. Steps 1-2 make the data layer cheaper and are low-risk to verify. Step 3 reduces repeated work. Steps 4-5 are UI-layer changes that are easy to see and easy to regress, so they come last and need explicit rollback checks.

## Trigger & Scope

Run the full five-step pass when:
- Building or extending a feature that adds data access and UI in the same change.
- Refactoring a module that contains ORM calls, list rendering, or mutations.
- Reviewing a pull request that touches queries, schema/migrations, caching, media rendering, or user mutations.
- The user asks broadly for a "performance pass", "make it faster", or "optimize this app".

Run a targeted check (only the relevant steps) when:
- The user names one symptom: "this endpoint is slow" (steps 1-3), "images jump/jank" (step 4), "the like button feels laggy" (step 5).
- The change is small and confined to one layer.
- Production access or migrations are restricted; state which steps were skipped and why.

Do not run a step when:
- The layer does not exist (no database, no UI, no media, no mutations). Record "not applicable".
- The code is a throwaway prototype or generated fixture.
- A step would require an uninstalled dependency or an unsafe production migration; flag it and propose the smallest safe alternative instead.

## Before Starting: Detect the Stack

Read the project, not assumptions. Identify and record:

| Signal | Where to look |
|---|---|
| Language/runtime | `package.json`, `pyproject.toml`/`requirements.txt`, `Gemfile`, `go.mod`, `composer.json`, `pubspec.yaml`, `*.csproj` |
| Database + ORM | `migrations/`, `schema.prisma`, `alembic/`, `db/schema.rb`, `ormconfig`, model files |
| API style | route/controller dirs, `*.graphql`, resolvers, OpenAPI specs |
| UI framework | `next.config.*`, `vite.config.*`, `angular.json`, `app.json`/`app.config.*` (Expo), Flutter `pubspec.yaml` |
| Existing helpers | cache libs (Redis, `django.core.cache`, `Rails.cache`), data libs (React Query, SWR, Apollo, RTK Query), image libs (`next/image`, `expo-image`) |

Rules:
- Prefer built-in framework features over new packages.
- If a pattern needs a library that is absent (DataLoader, Redis, React Query), say so and offer a no-dependency fallback (a per-request batching map, in-process LRU, `useState` optimistic update) before adding anything.
- Do not invent tables, columns, endpoints, or config that are not in the codebase.

## Step-by-Step Audit & Implementation Checklist

For every step: locate the problem, change the smallest surface, then prove the change. Deep, multi-framework code patterns live in the linked reference files.

### Step 1 — Find and fix every N+1 query

Goal: replace queries executed per item with a bounded number of batched queries.

Detect:
- ORM/model access inside `for`/`map`/`forEach`, list comprehensions, template loops, serializers, and GraphQL field resolvers.
- Lazy relationships touched after a parent query (`user.posts`, `post.author`), count/sum per row, and per-item lookups by id.
- Enable query logging or query-count assertions to confirm the count grows with list size.

Fix (pick the stack's idiom):
- Eager/join load: Django `select_related`/`prefetch_related`, SQLAlchemy `selectinload`/`joinedload`, Prisma `include`, Rails `includes`, TypeORM `relations`/`leftJoinAndSelect`, Sequelize `include`.
- Batch by key: one `WHERE id IN (...)` query, `IN` batching, or a `DataLoader` per request (GraphQL) keyed by id.
- Aggregate in SQL: `annotate`, subquery, `GROUP BY`, or a join instead of per-row counts.

Example (Django):
```python
# Before: 1 query for posts + N for authors
for post in Post.objects.all():
    print(post.author.name)

# After: 2 queries total
for post in Post.objects.select_related("author"):
    print(post.author.name)
```

Example (GraphQL DataLoader):
```python
# One batched load per request instead of one query per resolver
async def resolve_author(post, info):
    return await info.context.author_loader.load(post.author_id)
```

Done when: query count is constant (or near-constant) as row count grows, and the result set is unchanged. Explain the before/after count in the report.

See `references/01-n-plus-one-queries.md` for ORM-, GraphQL-, REST-, and raw-SQL patterns and query-count tooling.

### Step 2 — Add indexes to searched and sorted columns

Goal: make frequent `WHERE`, `JOIN`, `ORDER BY`, and range predicates use an index.

Detect:
- Read schemas/migrations and query code; list every column used for equality, joins, sorting, ranges, and prefix search.
- Confirm with the database: `EXPLAIN`/`EXPLAIN ANALYZE`, slow-query logs, `pg_stat_statements`, or ORM query logs.

Add (matching the query shape):
- Single-column index for a lone filter/sort.
- Composite index ordered by: equality columns first, then range/sort columns. Respect the leftmost-prefix rule.
- Partial index for filtered subsets; covering index (`INCLUDE`) only when it removes a heap fetch.
- Add via the project's migration tool (Django `AddIndex`, Rails `add_index`, Prisma `@@index`, TypeORM `@Index`, Alembic `create_index`, raw SQL migration).

Example (Prisma):
```prisma
model Order {
  id        Int      @id
  userId    Int
  status    String
  createdAt DateTime
  @@index([userId, status, createdAt]) // equality, equality, sort
}
```

Trade-offs to state: indexes slow writes and cost storage; skip low-cardinality columns unless part of a composite; avoid duplicating an existing index; use `CREATE INDEX CONCURRENTLY` / online DDL on large production tables.

Done when: `EXPLAIN` shows the intended index is chosen, the query is no slower, and migrations run cleanly.

See `references/02-indexes.md` for composite-order rules, per-stack migration syntax, and safe online creation.

### Step 3 — Cache data that rarely changes

Goal: stop recomputing or refetching read-heavy, slow-changing data.

Detect:
- Config/lookup/reference tables, feature flags, static aggregates, expensive computed responses, and repeated third-party reads.
- Confirm the data is read far more than written and tolerates bounded staleness.

Cache with explicit rules:
- Key: stable, versioned, includes every variable that affects the value (tenant/user/params).
- TTL: a ceiling even when invalidation exists.
- Invalidation: bust on write (signal/hook/event), bump a version key, or tag-based invalidation.
- Guard stampedes with single-flight/locking and allow negative caching only when safe.

Example (Django):
```python
def get_plans():
    return cache.get_or_set("plans:v1", _load_plans, timeout=300)

@receiver(post_save, sender=Plan)
def bust_plans(sender, **kwargs):
    cache.delete("plans:v1")
```

Example (React Query, client cache):
```ts
useQuery({ queryKey: ["plans"], queryFn: fetchPlans, staleTime: 5 * 60_000 });
```

Never cache per-user secrets under a shared key. Do not cache data that must be strongly consistent without a write-through invalidation path.

Done when: repeated reads hit the cache, TTL expiry refreshes, writes invalidate the key, and stale data cannot leak across users/tenants.

See `references/03-caching.md` for framework caches, Redis, Next.js/React Query, invalidation strategies, and stampede control.

### Step 4 — Lazy-load every image below the fold

Goal: load offscreen media only when it approaches the viewport, without layout shift.

Detect:
- Image/media components and templates; classify above-the-fold (hero/LCP) vs below-the-fold.
- Flag missing `width`/`height`/aspect ratio, eager loading of long lists, and large unoptimized sources.

Apply:
- Below the fold: native `loading="lazy"` + `decoding="async"`; `next/image` default lazy; `expo-image` with lazy `priority` off; virtualization for long lists.
- Above the fold: keep the hero eager/prioritized (`priority`, `fetchpriority="high"`, `loading="eager"`). Never lazy-load the LCP image.
- Reserve space: explicit dimensions, `aspect-ratio`, `srcset`/`sizes`, and a blur/skeleton placeholder.

Example (web):
```html
<!-- below the fold -->
<img src="card.jpg" width="640" height="360" loading="lazy" decoding="async" alt="">
<!-- hero / LCP -->
<img src="hero.jpg" width="1200" height="600" fetchpriority="high" alt="">
```

Example (React Native list):
```tsx
<FlatList
  data={items}
  initialNumToRender={8}
  windowSize={5}
  removeClippedSubviews
  renderItem={({ item }) => (
    <Image source={{ uri: item.thumb }} style={{ width: 120, height: 120 }} />
  )}
/>
```

Done when: offscreen images do not load until scrolled near, the hero still loads eagerly, and cumulative layout shift does not increase.

See `references/04-lazy-images.md` for Next.js/Nuxt/Svelte, plain HTML, Expo/React Native, virtualization, and CLS checks.

### Step 5 — Optimistic UI: update the screen before the server answers

Goal: make high-frequency mutations feel instant while staying correct on failure.

Detect:
- Likes/reactions, toggles, checkboxes, status changes, reordering, and small list add/edit/delete where a network round-trip is visible.

Apply the same contract everywhere:
1. Cancel/ignore in-flight reads for the affected key.
2. Snapshot the previous state.
3. Apply the optimistic update immediately.
4. Send the request.
5. On success, reconcile with the server's canonical value.
6. On failure, roll back to the snapshot and show clear feedback.

Example (React Query):
```ts
useMutation({
  mutationFn: toggleLike,
  onMutate: async (vars) => {
    await queryClient.cancelQueries({ queryKey: ["post", vars.id] });
    const prev = queryClient.getQueryData(["post", vars.id]);
    queryClient.setQueryData(["post", vars.id], (old) => ({
      ...old,
      liked: !old.liked,
    }));
    return { prev };
  },
  onError: (_e, vars, ctx) =>
    queryClient.setQueryData(["post", vars.id], ctx.prev),
  onSettled: (_d, _e, vars) =>
    queryClient.invalidateQueries({ queryKey: ["post", vars.id] }),
});
```

Example (React `useOptimistic`):
```tsx
import { startTransition, useOptimistic } from "react";

const [optimistic, addOptimistic] = useOptimistic(items, (s, next) => [...s, next]);
startTransition(() => addOptimistic(newItem));
```

Handle rapid taps (queue or disable while pending), idempotency keys for retries, and offline/error messaging. Keep irreversible or money-moving actions pessimistic.

Done when: the UI updates on interaction, success reconciles to server truth, failure rolls back with feedback, and rapid interaction leaves no stuck pending state.

See `references/05-optimistic-ui.md` for React Query/SWR/Apollo/RTK Query/Vue/Svelte and React Native patterns.

## Verification & Guardrails

Run the project's tests, typecheck, and lint after each step, not only at the end. Add or update a focused test for each behavior change.

Per-step verification:
1. N+1: assert query counts with a test or debug toolbar; confirm identical results; check pagination still works.
2. Indexes: run `EXPLAIN` before/after; confirm index use and no write regressions; keep migrations reversible where the project expects it.
3. Caching: verify hit/miss, TTL expiry, invalidation on write, per-user key isolation, and behavior when the cache is down.
4. Images: confirm below-the-fold images defer, the LCP/hero stays eager, dimensions prevent layout shift, and media still loads on slow networks.
5. Optimistic UI: inject a failing request; confirm rollback, feedback, and no stale or duplicated state under rapid clicks.

Guardrails:
- Do not change observable behavior while optimizing; if a fix alters responses or ordering, call it out.
- Do not add a dependency silently. If a step needs one that is absent, stop and flag it with a fallback option.
- Do not run destructive or long-locking migrations against production; propose `CONCURRENTLY`/online DDL or a staged rollout.
- Keep changes small and reversible; separate data-layer changes from UI changes so they can be reverted independently.
- Measure where cheap: query count, endpoint latency, cache hit rate, LCP/CLS. Report numbers, not adjectives.

Ask or flag when:
- The ORM/database or UI framework cannot be identified confidently.
- A cache TTL or consistency requirement is a product decision.
- A migration on a large table could lock writes.
- The correct optimistic behavior on conflict is unclear (last-write-wins vs. server authority).
- A library is missing or the project forbids adding dependencies.

## Summary Report Template

After applying changes, report in this shape:

```markdown
# Performance Speedup Pass — Summary

## Stack
- Language/runtime: <...>
- DB + ORM: <...>
- API: <REST/GraphQL/...>
- UI: <framework/library>

## Changes
| # | Area | Found | Changed | Result / evidence |
|---|------|-------|---------|-------------------|
| 1 | N+1 | <what and where> | <fix> | <query count before → after> |
| 2 | Indexes | <query/columns> | <index added> | <EXPLAIN before → after> |
| 3 | Caching | <data source> | <key, TTL, invalidation> | <hit rate / latency> |
| 4 | Lazy images | <components> | <policy + dimensions> | <CLS / deferred loads> |
| 5 | Optimistic UI | <mutations> | <update + rollback> | <failure test result> |

## Skipped / Not applicable
- <step>: <reason>

## Risks & Follow-ups
- <trade-offs, missing dependency, migration rollout, tests to add>

## Verification
- Tests: <pass/fail>
- Typecheck/lint: <pass/fail>
- Manual checks: <what was exercised>
```

## Additional Resources

### Reference Files
- `references/01-n-plus-one-queries.md` — N+1 detection and batching across ORMs, GraphQL, REST, and raw SQL.
- `references/02-indexes.md` — query-shape analysis, composite ordering, migrations, and safe online creation.
- `references/03-caching.md` — cache layers, keys, TTLs, invalidation, and stampede control per stack.
- `references/04-lazy-images.md` — web, Next.js, Nuxt/Svelte, React Native/Expo, virtualization, and CLS.
- `references/05-optimistic-ui.md` — optimistic mutation contracts across data libraries and frameworks.
- `references/verification.md` — deeper verification, measurement, and an ambiguity decision table.

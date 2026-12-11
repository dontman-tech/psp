# Step 3 — Cache Data That Rarely Changes

Cache only data that is read far more than it is written and tolerates bounded staleness. Every cache entry needs three explicit decisions: a key, a TTL, and an invalidation rule. If any of the three is unclear, do not cache — flag it as a product/consistency decision.

## Good candidates

- Config and feature flags.
- Lookup/reference tables (countries, categories, plan tiers, currencies).
- Static or semi-static aggregates (totals, counts, leaderboards refreshed periodically).
- Expensive computed responses or reports.
- Repeated third-party API reads.
- Rendered fragments or page sections that change rarely.

## Bad candidates

- Per-user secrets or private data under a shared key.
- Rapidly changing data (live counters, chat, prices with strict freshness).
- Data that must be strongly consistent and has no write-through invalidation path.
- Anything you cannot key correctly (missing tenant/user/params).

## Cache layers

| Layer | Use for | Example |
|---|---|---|
| In-process | Hot, small, per-instance data | `lru-cache`, Caffeine, `functools.lru_cache` |
| Shared cache | Data shared across instances | Redis, Memcached |
| HTTP/CDN | Public GET responses, static assets | `Cache-Control`, `s-maxage`, CDN rules |
| Framework data cache | Server-rendered/route data | Next.js cache, Rails `Rails.cache` |
| Client data cache | Fetched API data in the UI | React Query, SWR, Apollo |

## Keys, TTLs, and invalidation

Key rules:
- Namespace by domain: `plans:v1`, `user:{id}:profile:v1`.
- Include every variable that changes the value (tenant, user, locale, params).
- Version the key so a schema change can be rolled out without stale reads.
- Hash or truncate long keys; never embed raw secrets.

TTL rules:
- Always set a ceiling, even when you also invalidate on write.
- Add jitter to large TTLs to avoid synchronized expiry.
- Use `stale-while-revalidate` when serving slightly stale data is acceptable.

Invalidation strategies:
- Bust on write (signal/hook/event) for known mutations.
- Bump a version key (`plans:v2`) for broad rollouts.
- Tag-based invalidation when the cache supports it.
- TTL-only for data where eventual freshness is acceptable.
- Write-through when reads must see the new value immediately.

Stampede control:
- Single-flight/locking so one request recomputes while others wait or serve stale.
- Negative caching for "not found" only when it is safe.
- Warm the cache on deploy for critical keys.

## Per-stack patterns

### Django
```python
from django.core.cache import cache
from django.db.models.signals import post_save, post_delete
from django.dispatch import receiver

def get_plans():
    return cache.get_or_set("plans:v1", lambda: list(Plan.objects.all()), timeout=300)

@receiver([post_save, post_delete], sender=Plan)
def bust_plans(sender, **kwargs):
    cache.delete("plans:v1")
```
- Configure Redis/Memcached in `CACHES`.
- `cache_page(60 * 15)` for whole-view caching of public pages.
- Use `version`/key prefixes; `cache.delete_pattern` needs a backend that supports it (e.g., django-redis).

### Flask
```python
from flask_caching import Cache
cache = Cache(config={"CACHE_TYPE": "RedisCache", "CACHE_REDIS_URL": url})

@cache.cached(timeout=300, key_prefix="plans")
def get_plans():
    ...
```

### Rails
```ruby
def plans
  Rails.cache.fetch("plans/v1", expires_in: 5.minutes) { Plan.all.to_a }
end

# Fragment / Russian-doll caching; touch: true busts the parent key
Rails.cache.fetch([plan, "summary"], expires_in: 10.minutes) { plan.summary }
```
- Use `cache_key_with_version` so updates change the key automatically.
- `belongs_to ..., touch: true` to invalidate parent fragments.

### Next.js (App Router)
```ts
import { unstable_cache, revalidateTag } from "next/cache";

export const getPlans = unstable_cache(
  async () => db.plan.findMany(),
  ["plans"],
  { revalidate: 300, tags: ["plans"] },
);

// After a write:
revalidateTag("plans");
```
- Version-aware: newer Next versions use the `use cache` directive; check the installed version before choosing an API.
- `fetch(url, { next: { revalidate: 60, tags: ["x"] } })` for route-level caching where supported.
- `revalidatePath` for page-level invalidation.

### React Query (client)
```ts
useQuery({
  queryKey: ["plans"],
  queryFn: fetchPlans,
  staleTime: 5 * 60_000, // treat as fresh for 5 min
  gcTime: 30 * 60_000,   // keep unused data 30 min
});
```
- `staleTime` is the main knob; the default refetch-on-focus can hide stale data problems.
- Invalidate with `queryClient.invalidateQueries({ queryKey: ["plans"] })` after writes.

### Redis (language-agnostic cache-aside)
```python
import json, redis
r = redis.Redis()

def get_plans():
    cached = r.get("plans:v1")
    if cached is not None:
        return json.loads(cached)
    value = load_plans()
    r.set("plans:v1", json.dumps(value), ex=300)
    return value

def bust_plans():
    r.delete("plans:v1")
```

### Single-flight (stampede guard)
```python
import time
lock_key = "lock:plans:v1"
if r.set(lock_key, "1", nx=True, ex=10):
    try:
        value = load_plans()
        r.set("plans:v1", json.dumps(value), ex=300)
    finally:
        r.delete(lock_key)
else:
    time.sleep(0.05)  # or serve stale
```

### HTTP / CDN
```http
Cache-Control: public, max-age=60, s-maxage=300, stale-while-revalidate=30
ETag: "v42"
```
- Only cache public, non-personalized responses at the CDN.

### Spring
```java
@Cacheable(value = "plans", key = "'v1'")
public List<Plan> getPlans() { ... }

@CacheEvict(value = "plans", allEntries = true)
public void savePlan(Plan p) { ... }
```

## Verify

- Repeated reads hit the cache (hit rate/logs), and the first read populates it.
- TTL expiry refreshes the value.
- A write invalidates or updates the affected key immediately.
- Keys include tenant/user so data cannot leak across scopes.
- The app still works when the cache is unavailable (fallback to source).
- A schema change bumps the version so old entries are not deserialized into new shapes.

## Pitfalls

- Cache stampede/thundering herd when a hot key expires.
- Unbounded key growth from missing TTLs or per-request keys.
- Stale data lingering because invalidation was never wired.
- Shared keys leaking one user's data to another.
- Caching mutable objects by reference in-process and mutating them later.
- Serialization drift after a model change (always version keys).
- Over-caching cheap queries, adding complexity for no gain.

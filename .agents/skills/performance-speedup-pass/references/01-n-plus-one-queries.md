# Step 1 — Find and Fix N+1 Queries

An N+1 problem is one query for a list plus one extra query per item. The count grows with row count: 1 + N. The fix is always the same shape: replace the per-item query with a bounded number of batched queries, without changing the result.

## Where N+1 hides

- ORM access inside loops: `for x in xs: x.relation.field`.
- Serializers/transformers that touch relations lazily.
- GraphQL field resolvers that query per parent object.
- Template loops that read related objects.
- Per-row `COUNT`, `SUM`, or "latest child" lookups.
- Per-item `findById` in a service layer or controller.
- Per-item writes (`INSERT`/`UPDATE` in a loop).
- `Promise.all(items.map(i => fetch(...)))` — parallel, but still N requests.

## Detection

### Heuristics (grep/read)
- Loop bodies that dereference a relation: `.map(`, `.forEach(`, `for (`, list comprehensions, template `{% for %}`.
- `await`/`query`/`find`/`get`/`filter` calls inside those bodies.
- Repeated calls to the same repository method with a single id.

### Query-count tooling per stack
| Stack | Tool |
|---|---|
| Django | `django-debug-toolbar`, `nplusone`, `assertNumQueries`, `connection.queries` |
| SQLAlchemy | `echo=True`, event listeners on `before_cursor_execute`, `sqlalchemy-utils` query counter |
| Rails | `bullet` gem, `ActiveRecord::Base.connection.query_cache`, logs |
| Prisma | `new PrismaClient({ log: ['query'] })`, `$on('query')` |
| TypeORM | `logging: true`, `queryRunner` logs |
| Sequelize | `logging: console.log` |
| GraphQL | Apollo tracing / `graphql-query-complexity`, per-request query counter |
| Any HTTP client | network panel / proxy logs |

Write a quick assertion where the framework supports it: fetch a list of 10 and 100 items and assert the query count does not scale with list size.

## Fix patterns

### Django
```python
# Before: 1 + N
posts = Post.objects.all()
for post in posts:
    print(post.author.name, post.tags.count())

# After: select_related for FK/O2O (JOIN), prefetch_related for M2M/reverse (batched IN)
posts = (
    Post.objects
    .select_related("author")
    .prefetch_related("tags")
    .annotate(tag_count=Count("tags"))
)
for post in posts:
    print(post.author.name, post.tag_count)
```
- Use `Prefetch("comments", queryset=Comment.objects.filter(approved=True))` to filter prefetched sets.
- Use `only()`/`values()` to avoid selecting unused wide columns.
- Replace per-row counts with `annotate(Count(...))`.
- Replace per-row writes with `bulk_create`/`bulk_update`.
- `assertNumQueries(n)` in tests locks the fix in.

### SQLAlchemy
```python
from sqlalchemy.orm import selectinload, joinedload, raiseload
from sqlalchemy import select

# Before: lazy load per parent
parents = session.scalars(select(Parent)).all()
for p in parents:
    print(p.children)

# After: 2 queries (parent + batched children IN)
parents = session.scalars(
    select(Parent).options(selectinload(Parent.children))
).all()

# Many-to-one is usually best as a JOIN
stmt = select(Post).options(joinedload(Post.author))
```
- `selectinload` = separate `IN` query; good for collections and async.
- `joinedload` = single JOIN; good for many-to-one, but avoid on large collections (row multiplication).
- `subqueryload` for very large collections where `IN` is too big.
- `lazy="selectin"` on the relationship makes it the default.
- Use `raiseload("*")` in tests to fail loudly on accidental lazy loads.
- Batch manually with `Child.parent_id.in_(ids)` when not using relationships.

### Prisma
```ts
// Before: N+1 in a loop
const posts = await prisma.post.findMany();
for (const p of posts) await prisma.user.findUnique({ where: { id: p.authorId } });

// After: one query with a relation join/include
const posts = await prisma.post.findMany({
  include: { author: true, tags: true },
});

// Explicit batch by key
const users = await prisma.user.findMany({ where: { id: { in: authorIds } } });
```
- Prefer `select` to fetch only needed columns.
- `relationLoadStrategy: 'join'` (where supported) forces a single JOIN; default may use separate queries.
- Never `findUnique` inside a loop.
- Use `$transaction([...])` to batch independent writes.

### Rails / ActiveRecord
```ruby
# Before: N+1
Post.all.each { |p| puts p.author.name }

# After
Post.includes(:author, :tags).each { |p| puts p.author.name }

# Avoid huge joins on has_many; preload issues separate queries
Post.preload(:comments)
# Force a JOIN when you filter on the association
Post.eager_load(:author).where(authors: { active: true })
# Or joins + references
Post.joins(:author).where(authors: { active: true }).references(:author)
```
- `includes` picks `preload` or `eager_load` automatically.
- `strict_loading` raises on lazy association access.
- Use `counter_cache` or `size` with preload instead of per-row `count`.
- `find_each`/`in_batches` bound memory but do not remove N+1 inside the block.

### TypeORM
```ts
// Before: relations not loaded, then per-item query
// After
const posts = await repo.find({
  relations: { author: true, tags: true },
  select: { id: true, title: true, author: { id: true, name: true } },
});

// Query builder alternative
await repo.createQueryBuilder("post")
  .leftJoinAndSelect("post.author", "author")
  .leftJoinAndSelect("post.tags", "tag")
  .getMany();
```
- Use `loadRelationCountAndMap` for counts instead of per-row `count()`.
- Batch `In(...)` lookups when relationships are not declared.

### Sequelize
```ts
// hasMany: use separate: true to avoid a cartesian product
const posts = await Post.findAll({
  include: [
    { model: User, as: "author" },
    { model: Tag, as: "tags", separate: true },
  ],
});
```
- `separate: true` issues a second batched query.
- Set `subQuery: false` only when you understand the join/limit interaction.

### GraphQL (DataLoader)
```ts
// Create ONE loader per request, in context
const authorLoader = new DataLoader(async (ids: readonly number[]) => {
  const users = await db.user.findMany({ where: { id: { in: [...ids] } } });
  const byId = new Map(users.map((u) => [u.id, u]));
  return ids.map((id) => byId.get(id) ?? null);
});

// Resolver
author: (post, _args, ctx) => ctx.authorLoader.load(post.authorId),
```
- The loader must be per request, never module-global (it would cache across users).
- The batch function must return results in the same order as the keys.
- Prime the cache when the parent query already fetched the rows.
- Without DataLoader, group ids in the resolver layer and issue one `IN` query.

### REST
- Add a batch/expand parameter (`?include=author,tags`) or a `POST /batch` endpoint.
- Resolve ids server-side with one `IN`/JOIN query.
- In the client, replace per-item fetches with one list call or a batch call.

### Raw SQL
```sql
-- Before: SELECT * FROM posts; then per row: SELECT * FROM users WHERE id = ?
-- After: one join
SELECT p.id, p.title, u.id AS author_id, u.name AS author_name
FROM posts p
JOIN users u ON u.id = p.author_id
WHERE p.id IN (:ids);
```

## Report the before/after count

State the observed or expected count, not a vague claim:
- Before: `1 + N` (e.g., 1 list query + 100 author queries = 101).
- After: `2` (list + batched children) or `1` (JOIN).
- Tie the number to a test (`assertNumQueries(2)`) or a logged count.

## Pitfalls

- Multiple `include`/`prefetch` on collections can multiply rows (cartesian). Prefer `separate`/`selectin` for multiple has-many.
- `LIMIT` with joined collections may limit the join rows, not parents. Use separate queries or a subquery.
- Eager-loading everything is not free: it can over-fetch. Load only what the response needs.
- Serializers may trigger relations the query did not load; fix at the query, not by adding more includes blindly.
- Per-row writes are also N+1: batch inserts/updates.
- Parallel `Promise.all` reduces latency but keeps N queries; it does not fix the count.

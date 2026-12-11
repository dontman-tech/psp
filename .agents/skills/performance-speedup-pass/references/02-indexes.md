# Step 2 — Add Indexes to Searched and Sorted Columns

An index makes `WHERE`, `JOIN`, `ORDER BY`, and range predicates cheap by avoiding full scans. Add indexes to match the real query shapes, then confirm the planner uses them. Every index costs write throughput and storage, so justify each one.

## What to index

Walk the code and schema, then map predicates to columns:
- Equality filters: `WHERE status = ?`, `WHERE tenant_id = ?`.
- Join keys: foreign keys and polymorphic keys.
- Sort keys: `ORDER BY created_at DESC`.
- Range predicates: `WHERE created_at >= ?`, `BETWEEN`.
- Prefix search: `LIKE 'foo%'` (leading wildcard `%foo` cannot use a normal B-tree).
- Uniqueness: enforce with a unique index.
- Frequent `COUNT`/aggregate filters.

## Composite index order (the rule that matters)

Order composite columns to match the query:
1. Equality columns first (any order among themselves; put the most selective first when in doubt).
2. Then the range/sort column.
3. Respect the leftmost-prefix rule: `(a, b, c)` helps `a`, `(a, b)`, and `(a, b, c)`, not `b` alone.

```sql
-- Query: WHERE tenant_id = ? AND status = ? ORDER BY created_at DESC
CREATE INDEX idx_orders_tenant_status_created
  ON orders (tenant_id, status, created_at DESC);
```

Guidelines:
- One well-chosen composite often replaces several single-column indexes.
- Avoid redundant indexes whose columns are a prefix of another index.
- Low-cardinality columns (booleans, status with few values) rarely help alone; they help as part of a composite or with a partial index.
- Partial index for a hot subset: `CREATE INDEX ... ON orders (created_at) WHERE status = 'pending'`.
- Covering index (`INCLUDE` in Postgres) only when it removes the heap fetch and the benefit is measured.
- Expression index for function filters: `CREATE INDEX ... ON users (lower(email))`.

## Detection

- Read migrations and model/schema definitions to list existing indexes first.
- Read query code for `WHERE`, `JOIN`, `ORDER BY`, `GROUP BY`, and search endpoints.
- Confirm with the database:
  - Postgres: `EXPLAIN (ANALYZE, BUFFERS)`, `pg_stat_statements`, slow-query log.
  - MySQL/MariaDB: `EXPLAIN`, slow-query log, `performance_schema`.
  - SQLite: `EXPLAIN QUERY PLAN`.
  - ORMs: log generated SQL, then run `EXPLAIN` on it.

## Migration syntax per stack

### Raw SQL (Postgres)
```sql
-- Safe on large production tables: does not block writes
CREATE INDEX CONCURRENTLY idx_orders_tenant_status_created
  ON orders (tenant_id, status, created_at DESC);
```

### Django
```python
from django.db import migrations, models

class Migration(migrations.Migration):
    dependencies = [("shop", "0001_initial")]
    operations = [
        migrations.AddIndex(
            model_name="order",
            index=models.Index(
                fields=["tenant", "status", "-created_at"],
                name="idx_order_tenant_status_created",
            ),
        ),
    ]
```
- Use `AddIndexConcurrently` (django.contrib.postgres) for large tables.

### Rails
```ruby
add_index :orders, [:tenant_id, :status, :created_at],
          name: "idx_orders_tenant_status_created"
# Large table / Postgres:
add_index :orders, [:tenant_id, :status, :created_at], algorithm: :concurrently
```
- Set `disable_ddl_transaction!` for concurrent indexes.

### Prisma
```prisma
model Order {
  id        Int      @id
  tenantId  Int
  status    String
  createdAt DateTime

  @@index([tenantId, status, createdAt(sort: Desc)])
  // @@unique([tenantId, externalId])
}
```

### TypeORM
```ts
@Entity()
@Index("idx_orders_tenant_status_created", ["tenantId", "status", "createdAt"])
export class Order {}
```

### Sequelize
```ts
queryInterface.addIndex("orders", ["tenantId", "status", "createdAt"], {
  name: "idx_orders_tenant_status_created",
});
```

### Alembic (SQLAlchemy)
```python
op.create_index(
    "idx_orders_tenant_status_created",
    "orders",
    ["tenant_id", "status", "created_at"],
)
# Postgres concurrent: op.create_index(..., postgresql_concurrently=True)
```

### Flyway / Liquibase / Knex
- Flyway: plain `V__add_index.sql` with `CREATE INDEX`.
- Liquibase: `<createIndex tableName="orders" indexName="...">` with `<column name="..."/>`.
- Knex: `table.index(["tenantId", "status", "createdAt"], "idx_orders_tenant_status_created")`.

## Trade-offs to state in the report

- Writes: every `INSERT`/`UPDATE`/`DELETE` maintains each index.
- Storage: indexes consume disk and cache.
- Locking: plain `CREATE INDEX` can block writes on large tables; use `CONCURRENTLY`/online DDL.
- Bloat: indexes need maintenance (`REINDEX`, autovacuum).
- Unused indexes: verify usage (`pg_stat_user_indexes`, MySQL `sys.schema_unused_indexes`) and drop dead ones.
- Over-indexing: many single-column indexes are usually worse than a few composites.

## Verify

- Run `EXPLAIN`/`EXPLAIN ANALYZE` before and after; confirm the planner uses the index and the cost/rows improve.
- Check that the query returns identical results and ordering.
- Confirm migrations apply and roll back cleanly where the project expects reversibility.
- Watch write latency on a representative load if the table is write-heavy.

## Pitfalls

- Adding an index that the planner ignores (wrong column order, low selectivity, function on the column).
- `LIKE '%term%'` cannot use a B-tree; consider a trigram (`pg_trgm`) or full-text index.
- `OR` across different columns may not use a composite; consider `UNION` or separate indexes.
- Type mismatches or implicit casts disable index use.
- Duplicating an index already covered by a composite's prefix.
- Forgetting that `ORDER BY` needs the sort direction to match the index.

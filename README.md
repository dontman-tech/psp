# Performance Speedup Pass

A reusable [OpenHands](https://docs.openhands.dev/) skill that makes AI coding agents audit and apply five high-leverage performance optimizations to web, mobile, or full-stack applications — in a fixed, verifiable order.

The skill is stack-aware: it adapts to the project's actual language, framework, database, ORM, and UI library, and it does not add a dependency the project does not already use without flagging it first.

## What it does

| # | Optimization | What the agent does |
|---|---|---|
| 1 | **Fix N+1 queries** | Scans ORM calls, data loaders, loops, serializers, and nested resolvers; batches or eager-loads them and reports the before/after query count. |
| 2 | **Add indexes** | Inspects schemas, migrations, and query predicates; adds single-column or composite indexes (equality + range/sort order) and notes write/storage trade-offs. |
| 3 | **Cache rarely-changing data** | Caches configs, lookup tables, reference data, and expensive aggregates with explicit keys, TTLs, and invalidation rules. |
| 4 | **Lazy-load below-the-fold images** | Defers offscreen media (native lazy loading, `next/image`, `expo-image`, list virtualization) while keeping hero/LCP images eager and reserving space to prevent layout shift. |
| 5 | **Optimistic UI** | Updates local state immediately for high-frequency mutations, reconciles with the server, and rolls back with feedback on failure. |

The order is deliberate: data-layer fixes are low-risk and compound, while UI changes come last and get explicit rollback checks.

## What's inside

```
.agents/skills/performance-speedup-pass/
├── SKILL.md                        # always-loaded workflow: triggers, checklist, guardrails, report template
└── references/
    ├── 01-n-plus-one-queries.md    # detection + batching across ORMs, GraphQL, REST, raw SQL
    ├── 02-indexes.md               # query-shape analysis, composite order, migrations, online DDL
    ├── 03-caching.md               # cache layers, keys, TTLs, invalidation, stampede control
    ├── 04-lazy-images.md           # web, Next.js, Nuxt/Svelte, Expo/React Native, virtualization, CLS
    ├── 05-optimistic-ui.md         # React Query, SWR, Apollo, RTK Query, useOptimistic, Vue/Svelte
    └── verification.md             # measurement, per-step checks, ambiguity decision table
```

`SKILL.md` stays lean and is loaded whenever the skill triggers. The `references/` files are loaded only as needed, so detailed multi-framework patterns do not consume context up front.

## Install

OpenHands discovers workspace-local skills at `<project>/.agents/skills/<skill-name>/SKILL.md`. Install the skill into the project where you want it to run.

### Option 1 — Clone and use this repository directly

This repository already contains the skill, so any agent working in this checkout can use it immediately:

```bash
git clone https://github.com/dontman-tech/psp.git
cd psp
# OpenHands will discover .agents/skills/performance-speedup-pass/
```

### Option 2 — Copy the skill into an existing project (recommended)

```bash
git clone https://github.com/dontman-tech/psp.git /tmp/psp
mkdir -p /path/to/your-project/.agents/skills
cp -R /tmp/psp/.agents/skills/performance-speedup-pass /path/to/your-project/.agents/skills/
```

Or copy from a local checkout:

```bash
mkdir -p /path/to/your-project/.agents/skills
cp -R /path/to/psp/.agents/skills/performance-speedup-pass /path/to/your-project/.agents/skills/
```

### Option 3 — Symlink for development

Use a symlink if you want edits in this repository to apply immediately to another project:

```bash
mkdir -p /path/to/your-project/.agents/skills
ln -s "$(pwd)/.agents/skills/performance-speedup-pass" \
  /path/to/your-project/.agents/skills/performance-speedup-pass
```

### Verify the install

```bash
test -f /path/to/your-project/.agents/skills/performance-speedup-pass/SKILL.md \
  && echo "performance-speedup-pass installed"
```

The directory name must stay `performance-speedup-pass` and the file must stay `SKILL.md`; OpenHands reads the skill's `name` and `description` from its YAML frontmatter.

### Update

If you installed by copy, re-copy the folder after pulling changes. If you installed by symlink or are working in this checkout, `git pull` is enough.

## Use it

Ask the agent in natural language. The skill triggers on phrases such as:

- "Do a performance pass on this app."
- "Find and fix the N+1 queries in this endpoint."
- "Add indexes for the columns we filter and sort by."
- "Cache the data that rarely changes."
- "Lazy-load images below the fold."
- "Make the like button optimistic."

The agent runs the full five-step pass for broad requests, or only the relevant steps when you name a specific symptom. You can also name the skill explicitly:

> Use the `performance-speedup-pass` skill to review this PR.

After applying changes, the agent reports what it found, changed, skipped, and verified using the template in `SKILL.md`.

## Guardrails

- Does not change observable behavior while optimizing; any change to responses or ordering is called out.
- Does not silently add dependencies; missing libraries are flagged with a no-dependency fallback.
- Proposes `CREATE INDEX CONCURRENTLY` / online DDL for large tables instead of locking production writes.
- Keeps data-layer and UI changes separate so each can be reverted independently.
- Flags ambiguity — unknown stack, product-level cache TTL, migration lock risk, conflict policy — instead of guessing.

## Requirements

- An OpenHands agent that discovers `.agents/skills/` (or any agent runtime that reads `SKILL.md` files).
- No runtime dependencies. The skill only uses libraries already present in the target project.

## Contributing

Edit `SKILL.md` or the relevant file under `references/`. Keep `SKILL.md` lean and move detailed, framework-specific patterns into `references/`. Validate the skill with the `skill-creator` validator before committing:

```bash
python /path/to/skill-creator/scripts/quick_validate.py .agents/skills/performance-speedup-pass
```

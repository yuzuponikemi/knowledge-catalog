---
name: okf
description: >-
  Author or validate Open Knowledge Format (OKF) Markdown — standalone knowledge
  documents (notes, data-catalog/metadata pages, concept or reference write-ups)
  as Markdown with YAML frontmatter (required `type`), bundle-relative
  cross-links, optional index.md/log.md, and citations. Use when writing,
  converting, or checking a knowledge document against OKF style. Do NOT use for
  READMEs, PR descriptions, code comments, or agent-config files.
---

# Writing Open Knowledge Format (OKF) Markdown

OKF is a minimal, vendor-neutral format for knowledge: a directory of UTF-8
Markdown files, each with YAML frontmatter. One file = one **concept**. This
skill is self-contained; the full normative text is `okf/SPEC.md` in the
knowledge-catalog repo.

## When to use / not use

- **Use** for a standalone knowledge document: a table/dataset page, a metric or
  glossary term, a playbook/runbook, a reference page, a research note.
- **Do not use** for READMEs, PR/issue text, commit messages, code comments, or
  `CLAUDE.md`/config — these are not OKF concepts and must not get frontmatter.

## Frontmatter

```yaml
---
type: <Type name>                 # REQUIRED — short, self-explanatory string
title: <Display name>             # recommended
description: <One-line summary>   # recommended
resource: <Canonical URI>         # recommended when the concept maps to a real asset
tags: [tag, tag]                  # optional
timestamp: <ISO 8601 datetime>    # optional, last meaningful change
# any extra producer-defined keys are allowed
---
```

- `type` is the only required key. It is **not** centrally registered — pick a
  descriptive value (`BigQuery Table`, `Dataset`, `Metric`, `API Endpoint`,
  `Playbook`, `Reference`). Consumers tolerate unknown types.
- Recommended keys, in priority order: `title` → `description` → `resource` →
  `tags` → `timestamp`. Omit `resource` for abstract concepts (a metric, a
  process) that don't map to a physical asset.
- Extra keys are fine and should be preserved on round-trip.

## Body

Standard Markdown. Favor **structure** (headings, lists, tables, fenced code)
over freeform prose — it helps both human reading and agent retrieval. No
section is required. Conventional headings, used when applicable:

| Heading       | Purpose                                             |
|---------------|-----------------------------------------------------|
| `# Schema`    | Columns/fields of an asset (usually a table).       |
| `# Examples`  | Concrete usage, often fenced code blocks.           |
| `# Citations` | External sources backing claims (see below).        |

Other freeform headings (`# Joins`, `# Trigger`, `# Steps`, …) are fine.

## Cross-linking

- Prefer **bundle-relative absolute** links, beginning with `/`, relative to the
  bundle root: `[customers](/tables/customers.md)`. Stable across moves.
- Plain relative links (`./other.md`) are also valid.
- Links are **untyped**: a link from A to B asserts a relationship; the kind
  (joins-with, depends-on, references) is conveyed by the prose, not the link.
- Broken links are tolerated — they may point at not-yet-written knowledge.

## Reserved files (never a concept)

**`index.md`** — a directory listing for progressive disclosure. **No
frontmatter** (the bundle-root `index.md` MAY carry only `okf_version: "0.1"`).
Body is one or more heading-grouped lists:

```markdown
# Tables

* [Orders](/tables/orders.md) - one row per completed customer order
* [Customers](/tables/customers.md) - one row per customer
```

**`log.md`** — optional update history at any level. ISO `YYYY-MM-DD` headings,
newest first; the leading bold word is a convention:

```markdown
# Update Log

## 2026-06-16
* **Update**: Expanded the [orders](/tables/orders.md) schema with `channel`.

## 2026-06-10
* **Creation**: Added [customers](/tables/customers.md).
```

## Citations

List external sources under a trailing `# Citations` heading, numbered. Links
may be URLs, bundle-relative paths, or paths into a `references/` subdirectory:

```markdown
# Citations

[1] [GA4 BigQuery Export schema](https://support.google.com/analytics/answer/7029846)
[2] [Internal data-quality runbook](/references/data-quality.md)
```

## Conformance

A document is conformant if its frontmatter **parses** and `type` is **non-empty**.
Be permissive when consuming: never reject for missing optional fields, unknown
`type`, unknown extra keys, broken links, or a missing `index.md`.

## Templates

### Resource-bound concept (e.g. a table)

```markdown
---
type: BigQuery Table
title: Orders
description: One row per completed customer order across all channels.
resource: https://console.cloud.google.com/bigquery?p=acme&d=sales&t=orders
tags: [sales, orders, revenue]
timestamp: 2026-06-16T00:00:00Z
---

# Schema

| Column        | Type      | Description                                   |
|---------------|-----------|-----------------------------------------------|
| `order_id`    | STRING    | Globally unique order identifier.             |
| `customer_id` | STRING    | FK to [customers](/tables/customers.md).      |
| `total_usd`   | NUMERIC   | Order total in US dollars.                    |
| `placed_at`   | TIMESTAMP | When the customer submitted the order.        |

# Joins

Joined with [customers](/tables/customers.md) on `customer_id`.

# Citations

[1] [Table schema](https://console.cloud.google.com/bigquery?p=acme&d=sales&t=orders)
```

### Abstract concept (no resource — e.g. a playbook)

```markdown
---
type: Playbook
title: Incident response — data freshness alert
description: Steps to triage a freshness alert on the orders pipeline.
tags: [oncall, incident]
timestamp: 2026-06-16T00:00:00Z
---

# Trigger

A freshness alert fires when [orders](/tables/orders.md) lags more than 30
minutes behind its SLA.

# Steps

1. Check the ingestion-job dashboard.
2. …
```

## Validation checklist

- [ ] Frontmatter is a parseable `---`…`---` YAML block.
- [ ] `type` is present and non-empty.
- [ ] Recommended keys present where they apply (`title`, `description`,
      `resource` for real assets).
- [ ] Body uses structural Markdown; conventional headings where relevant.
- [ ] Cross-links are bundle-relative (`/…md`); relationships explained in prose.
- [ ] `index.md` has no frontmatter (except optional root `okf_version`); `log.md`
      uses ISO date headings, newest first.
- [ ] External claims cited under `# Citations`.
- [ ] No OKF frontmatter leaked onto a README/PR/comment/config file.

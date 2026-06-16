<!--
  Append the block below to your GLOBAL user memory at ~/.claude/CLAUDE.md
  (this wrapper file is NOT auto-loaded; it's named CLAUDE_SNIPPET.md on purpose
  so Claude Code does not treat it as project memory).
-->

## Markdown authoring — default to OKF for knowledge docs

When writing a **standalone knowledge document** — a note, a catalog/metadata
page, a concept or reference write-up — default to **Open Knowledge Format
(OKF)** style. Do **not** apply this to README files, PR descriptions, commit
messages, code comments, issue text, or `CLAUDE.md`/agent-config files.

- Begin the file with a YAML frontmatter block (`---` … `---`). `type:` is
  **required** (a short, self-explanatory string, e.g. `BigQuery Table`,
  `Metric`, `Playbook`, `Reference`). Add `title`, `description`, `resource`,
  `tags`, `timestamp` when they apply, in that priority order.
- Body is structural Markdown (headings, lists, tables, fenced code) over prose.
  Conventional headings when applicable: `# Schema`, `# Examples`, `# Citations`.
- Link to other docs with **bundle-relative** Markdown links,
  e.g. `[customers](/tables/customers.md)`. Links are untyped — the relationship
  is carried by the surrounding prose.
- One concept per file. `index.md` (a directory listing) and `log.md` (an update
  history) are reserved filenames — never use them for a concept.
- Put external sources under a trailing `# Citations` heading, numbered.

For full rules, templates, and a validation checklist, use the `okf` skill
(`/okf`) — don't paste the whole spec into context. Canonical spec:
`okf/SPEC.md` in the knowledge-catalog repo.

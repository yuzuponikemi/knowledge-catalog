# OKF authoring config (portable, for your global `~/.claude`)

A drop-in pair of files that makes Claude Code **default to Open Knowledge
Format (OKF) style when it writes standalone knowledge documents** — notes,
catalog/metadata pages, concept write-ups — while leaving READMEs, PR
descriptions, code comments, and `CLAUDE.md` itself untouched.

Two layers, by design:

| File | Goes to | Role |
|------|---------|------|
| [`CLAUDE_SNIPPET.md`](CLAUDE_SNIPPET.md) | append into `~/.claude/CLAUDE.md` | **always-on**, lightweight default ("knowledge docs → OKF"). Small, so it costs almost no context every session. |
| [`skills/okf/SKILL.md`](skills/okf/SKILL.md) | copy to `~/.claude/skills/okf/SKILL.md` | **on-demand**, self-contained. Full rules + templates + a validation checklist. Loads only when you actually write OKF (progressive disclosure), so the spec isn't re-read every turn. |

The skill is **self-contained** — it embeds the OKF v0.1 rules and templates, so
it works in any project without this repo present. The full normative spec lives
at `okf/SPEC.md` in the knowledge-catalog repo if you need the long tail.

## Install (one-time, on your local machine)

```bash
# 1) Always-on default: append the snippet to your user memory.
mkdir -p ~/.claude
cat /path/to/knowledge-catalog/okf/authoring/CLAUDE_SNIPPET.md >> ~/.claude/CLAUDE.md

# 2) On-demand skill: copy the self-contained skill into your user skills dir.
mkdir -p ~/.claude/skills/okf
cp /path/to/knowledge-catalog/okf/authoring/skills/okf/SKILL.md ~/.claude/skills/okf/SKILL.md
```

Restart Claude Code (or start a new session) to pick up both.

## How it behaves

- **Default nudge** — because the snippet is in user memory, any session where
  you ask Claude to write a knowledge doc will lean toward OKF without you doing
  anything.
- **Explicit invoke** — type `/okf` to pull in the full ruleset, templates, and
  checklist on demand (e.g. when authoring a real bundle or converting existing
  notes).
- **Auto-invoke** — Claude may load the skill on its own when your request
  matches its `description` (authoring/validating OKF knowledge docs).

## Scope (intentional)

OKF frontmatter (`type:` etc.) belongs on **knowledge concepts**, not on every
`.md`. The snippet explicitly excludes README/PR/comment/`CLAUDE.md` so you don't
end up with frontmatter on a GitHub README. Widen it only if you really want
that.

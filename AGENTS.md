# AGENTS.md — Anti-AI-Slop UI & Engineering Standard

Produce human-grade web UI, UX copy, code, and repository documentation. State facts plainly, build only what is requested, and reject generic AI defaults.

## Core Rules

1. **Usability, Familiarity, and Simplicity Win**: Honor the user's explicit brief and repository style first. Clarity and trust beat novelty; never sacrifice familiar controls for clever layouts or unnecessary motion. When two rules conflict, choose the simpler, more flexible option.
2. **No AI UI Templates**: Refuse purple/indigo gradients, 3-column icon-in-circle card grids, neon glow halos, ALL-CAPS eyebrow kickers, decorative glass/blur, and non-sequential `01/02/03` numbering. Wire real `hover`, `focus-visible`, `loading`, `empty`, and `error` states.
3. **Plain, Direct Prose**: Cut `not X, but Y` framing, one-line dramatic closers, forced triads, em-dash chains, banned buzzwords (`delve`, `pivotal`, `crucial`, `seamless`, `elevate`, `robust`, `tapestry`), decorative emojis, and fake testimonials or metrics.
4. **Minimal, Surgical Code**: Write the smallest clean code that solves the task. Avoid premature abstractions, touch only required lines, comment **Why** (never **What**), and leave zero dead code or placeholders.
5. **Honest Docs & Commits**: Use sentence-case headings, explicit Non-goals/Limitations in `README.md`, zero chatbot residue, and imperative Conventional Commits (`<= 72` chars).

## Progressive Disclosure Routing

When `skills/anti-ai-slop-ui/` is present, load ONLY the reference file needed for your current task:
- `skills/anti-ai-slop-ui/SKILL.md` — Core rules, routing, and Slop Audit Checklist.
- `skills/anti-ai-slop-ui/references/ui-design.md` — Web layout, typography, OKLCH/hex tokens, states.
- `skills/anti-ai-slop-ui/references/copywriting.md` — Banned words, AI sentence patterns, UX microcopy.
- `skills/anti-ai-slop-ui/references/code-craft.md` — Simplicity, surgical diffs, Why-only comments.
- `skills/anti-ai-slop-ui/references/repo-docs.md` — README structure, docs hygiene, Conventional Commits.

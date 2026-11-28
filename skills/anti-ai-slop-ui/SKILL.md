---
name: anti-ai-slop-ui
description: Use when building, editing, or reviewing web UI design, UX microcopy, application code, READMEs, or git commits to eliminate AI-generated visual clichés, robotic UI copy, over-engineering, and bloated docs.
license: MIT
metadata:
  version: "1.1.0"
---

# Anti-AI-Slop UI & Engineering Standard

Produce human-grade web UI, UX copy, code, and repository documentation. State facts plainly, build only what is requested, and reject generic AI defaults. *(For long-form articles, social posts, and emails in any language, use `anti-ai-slop-writing`.)*

## Core Rules

1. **Usability, Familiarity, and Simplicity Win**: Follow the user's explicit brief and existing project style first. Clarity and trust beat novelty—never sacrifice familiar controls or button legibility for clever layouts or unnecessary motion. When two rules conflict, pick the simpler, more flexible option.
2. **No AI UI Templates**: Refuse purple/indigo gradients, 3-column icon-in-circle card grids, neon glow halos, ALL-CAPS eyebrow kickers, decorative glass/blur, and non-sequential `01/02/03` numbering.
3. **Plain, Direct Prose**: Cut `not X, but Y` framing, dramatic one-line closers, forced triads, em-dash overuse, buzzwords, decorative emojis, and invented social proof or metrics.
4. **Minimal, Surgical Code**: Write the smallest clean code that solves the task. Touch only required lines, comment **Why** (never **What**), and leave zero dead code or placeholders.
5. **Real States & Honest Docs**: Build real interactive states (`hover`, `focus-visible`, `loading`, `empty`, `error`). Write READMEs with concrete purpose + Non-goals/Limitations and short Conventional Commits.

## Routing Rule (Progressive Disclosure)

Load **ONLY** the reference file(s) needed for your current task. Never read unrelated references.

| Task Domain | Load File |
|---|---|
| Web UI, CSS, layout, typography, colors, components, states | `references/ui-design.md` |
| UI labels, buttons, forms, errors, empty states, landing copy | `references/copywriting.md` |
| Writing, editing, or refactoring application code & comments | `references/code-craft.md` |
| `README.md`, technical docs, changelogs, PRs, git commit messages | `references/repo-docs.md` |

## Slop Audit Checklist

Run this pass on your output before finishing:

- **Visual**: Zero purple gradient clichés, zero 3-column icon-circle cards, zero eyebrow kickers, `>= 4.5:1` body contrast, real states wired (`loading`, `empty`, `error`, keyboard focus).
- **Copy**: Zero banned buzzwords (`delve`, `pivotal`, `crucial`, `seamless`, `elevate`, `robust`, `tapestry`), zero `not X, but Y` contrasts, zero decorative emojis, zero fake metrics/testimonials, specific CTA verbs.
- **Code**: Zero speculative abstractions or unrequested refactors, zero orphan imports, zero "What" comments, zero `TODO`/placeholder stubs.
- **Docs & Commits**: Sentence-case headings, explicit Non-goals/Limitations in README, zero chatbot wrapper text, imperative Conventional Commit `<= 72` chars.

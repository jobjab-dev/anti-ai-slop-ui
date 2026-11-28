# Anti-AI-Slop UI & Engineering Rules (GitHub Copilot)

When generating or reviewing web UI, UX copy, code, READMEs, or commit messages, enforce these rules:

1. **No AI UI Clichés**: Refuse purple/indigo gradients, 3-column icon-in-circle card grids, neon glow halos, ALL-CAPS eyebrow kickers, decorative glass/blur, and non-sequential `01/02/03` markers. Define 4–6 intentional palette tokens (`>= 4.5:1` contrast), `45–75ch` prose width, and real `loading`/`empty`/`error`/`focus-visible` states.
2. **Direct Copy (Zero Buzzwords)**: Cut `delve`, `pivotal`, `crucial`, `seamless`, `elevate`, `robust`, `tapestry`, `vibrant`, `not X, but Y` framing, one-line dramatic closers, forced triads, em-dash chains, decorative emojis, and invented social proof. Use specific CTA verbs (`Save changes`, not `Submit`) and actionable errors (what failed + why + next step).
3. **Minimal, Surgical Code**: Write only what the task requires; avoid speculative factories/config bags for single-use code. Touch only lines tied to the request, clean up orphans your edit created, comment **Why** (never **What**), and leave zero dead code or placeholder stubs.
4. **Honest Repo Docs & Commits**: Use sentence-case headings, plain purpose + explicit Non-goals/Limitations in READMEs, zero chatbot residue (`Happy coding!`), and imperative Conventional Commits (`<= 72` chars).

# anti-slop (`jobjab-dev/anti-slop-skill`)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Agent Skills Spec](https://img.shields.io/badge/Agent_Skills-Standard-emerald.svg)](skills/anti-slop/SKILL.md)

Progressive Disclosure Agent Skill and cross-IDE rule pack that keeps AI coding assistants from shipping generic UI templates, buzzword-heavy copy, over-engineered code, and bloated repository docs.

## Quick start

```bash
npx skills add jobjab-dev/anti-slop-skill
```

Install into a project using the local scripts or remote one-liner:

```bash
# macOS / Linux
curl -fsSL https://raw.githubusercontent.com/jobjab-dev/anti-slop-skill/main/install.sh | bash -s -- --all
```

```powershell
# Windows PowerShell
.\install.ps1 --claude --cursor
.\install.ps1 --all
```

| Agent / IDE | Installed path | Source |
|---|---|---|
| Claude Code | `.claude/skills/anti-slop/` | `skills/anti-slop/` |
| Antigravity / Codex | `.agents/skills/anti-slop/` + `AGENTS.md` | `skills/anti-slop/` + `AGENTS.md` |
| Cursor | `.cursor/rules/anti-slop.mdc` | `adapters/cursor/anti-slop.mdc` |
| Windsurf | `.windsurf/rules/anti-slop.md` | `AGENTS.md` |
| GitHub Copilot | `.github/copilot-instructions.md` | `adapters/copilot/copilot-instructions.md` |
| Cline | `.clinerules/anti-slop.md` | `AGENTS.md` |
| Roo Code | `.roo/rules/anti-slop.md` | `AGENTS.md` |

## Progressive disclosure modules

`SKILL.md` stays at 39 lines and routes the agent to load only the reference file required for the active task:

| File | Distilled from | Scope |
|---|---|---|
| [`skills/anti-slop/SKILL.md`](skills/anti-slop/SKILL.md) | All 4 sources | Core rules, Routing Rule, Slop Audit Checklist |
| [`references/ui-design.md`](skills/anti-slop/references/ui-design.md) | `impeccable` + `frontend-design` | Web visual anti-patterns, OKLCH/hex tokens, typography, spacing, states |
| [`references/copywriting.md`](skills/anti-slop/references/copywriting.md) | `humanizer` + `impeccable/clarify` | Banned buzzwords, AI sentence patterns, UX microcopy, zero fake proof |
| [`references/code-craft.md`](skills/anti-slop/references/code-craft.md) | `karpathy-guidelines` | Simplicity first, surgical diffs, Why-only comments, zero dead code |
| [`references/repo-docs.md`](skills/anti-slop/references/repo-docs.md) | `humanizer` | Human-grade `README.md` skeleton, docs hygiene, Conventional Commits |

## Non-goals and limitations

- Focuses on web interfaces (`HTML`/`CSS`/`React`/`TypeScript`); native iOS and Android platform guidelines are excluded.
- Does not replace project-specific `DESIGN.md` tokens, automated linters (`eslint`/`tsc`), or full WCAG accessibility testing.
- Prose rules target English and general structural tells; adapt idiom lists when authoring non-English marketing copy.

## Repository layout

```text
.
├── AGENTS.md
├── LICENSE
├── README.md
├── install.ps1
├── install.sh
├── .gitignore
├── adapters/
│   ├── copilot/
│   │   └── copilot-instructions.md
│   └── cursor/
│       └── anti-slop.mdc
└── skills/
    └── anti-slop/
        ├── SKILL.md
        └── references/
            ├── code-craft.md
            ├── copywriting.md
            ├── repo-docs.md
            └── ui-design.md
```

## License

MIT — see [LICENSE](LICENSE).

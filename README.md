# anti-ai-slop-ui (`jobjab-dev/anti-ai-slop-ui`)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Agent Skills Spec](https://img.shields.io/badge/Agent_Skills-Standard-emerald.svg)](skills/anti-ai-slop-ui/SKILL.md)

Progressive Disclosure Agent Skill and cross-IDE rule pack that keeps AI coding assistants from shipping generic web UI templates, buzzword UX copy, over-engineered code, and bloated repository docs.

For long-form articles, social posts, and emails in English or Thai, see the companion skill [`jobjab-dev/anti-ai-slop-writing`](https://github.com/jobjab-dev/anti-ai-slop-writing).

## Quick start

```bash
npx skills add jobjab-dev/anti-ai-slop-ui
```

Install into a project using the local scripts or remote one-liner:

```bash
# macOS / Linux
curl -fsSL https://raw.githubusercontent.com/jobjab-dev/anti-ai-slop-ui/main/install.sh | bash -s -- --all
```

```powershell
# Windows PowerShell
.\install.ps1 --claude --cursor
.\install.ps1 --all
```

| Agent / IDE | Installed path | Source |
|---|---|---|
| Claude Code | `.claude/skills/anti-ai-slop-ui/` | `skills/anti-ai-slop-ui/` |
| Antigravity / Codex | `.agents/skills/anti-ai-slop-ui/` + `AGENTS.md` | `skills/anti-ai-slop-ui/` + `AGENTS.md` |
| Cursor | `.cursor/rules/anti-ai-slop-ui.mdc` | `adapters/cursor/anti-ai-slop-ui.mdc` |
| Windsurf | `.windsurf/rules/anti-ai-slop-ui.md` | `AGENTS.md` |
| GitHub Copilot | `.github/copilot-instructions.md` | `adapters/copilot/copilot-instructions.md` |
| Cline | `.clinerules/anti-ai-slop-ui.md` | `AGENTS.md` |
| Roo Code | `.roo/rules/anti-ai-slop-ui.md` | `AGENTS.md` |

## Progressive disclosure modules

`SKILL.md` stays concise (40 lines) and routes the agent to load only the reference file required for the active task:

| File | Distilled from | Scope |
|---|---|---|
| [`skills/anti-ai-slop-ui/SKILL.md`](skills/anti-ai-slop-ui/SKILL.md) | All 4 sources | Core rules, Routing Rule, Slop Audit Checklist |
| [`references/ui-design.md`](skills/anti-ai-slop-ui/references/ui-design.md) | `impeccable` + `frontend-design` | Web visual anti-patterns, OKLCH/hex tokens, typography, spacing, states |
| [`references/copywriting.md`](skills/anti-ai-slop-ui/references/copywriting.md) | `humanizer` + `impeccable/clarify` | Banned buzzwords, AI sentence patterns, UX microcopy, zero fake proof |
| [`references/code-craft.md`](skills/anti-ai-slop-ui/references/code-craft.md) | `karpathy-guidelines` | Simplicity first, surgical diffs, Why-only comments, zero dead code |
| [`references/repo-docs.md`](skills/anti-ai-slop-ui/references/repo-docs.md) | `humanizer` | Human-grade `README.md` skeleton, docs hygiene, Conventional Commits |

## Non-goals and limitations

- Focuses on web interfaces (`HTML`/`CSS`/`React`/`TypeScript`) and developer engineering artifacts; native iOS/Android guides are excluded.
- Long-form essays, social media threads, and newsletter prose belong in [`anti-ai-slop-writing`](https://github.com/jobjab-dev/anti-ai-slop-writing).
- Does not replace project-specific `DESIGN.md` tokens, automated linters (`eslint`/`tsc`), or full WCAG accessibility testing.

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
│       └── anti-ai-slop-ui.mdc
└── skills/
    └── anti-ai-slop-ui/
        ├── SKILL.md
        └── references/
            ├── code-craft.md
            ├── copywriting.md
            ├── repo-docs.md
            └── ui-design.md
```

## License

MIT — see [LICENSE](LICENSE).

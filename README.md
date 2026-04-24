# Skills

Personal collection of Claude Code agent skills, installed globally.

## Install all skills globally on a new machine

```bash
npx skills@latest add -g thobiasknudsen/skills --all
```

## Install a specific skill

```bash
npx skills@latest add -g thobiasknudsen/skills -s tdd
```

## Included skills

| Skill | Purpose |
|-------|---------|
| **tdd** | Red-green-refactor TDD loop with deep-module philosophy |
| **to-issues** | Break plans into vertical-slice GitHub issues |
| **grill-me** | Design stress-testing interview |
| **design-an-interface** | Generate 3+ interface designs with parallel sub-agents |
| **triage-issue** | Bug investigation → root cause → TDD fix plan |
| **caveman** | Token-saving compressed communication mode |
| **zoom-out** | Quick architectural orientation map |
| **request-refactor-plan** | 8-step refactor planning interview |
| **to-prd** | Synthesize conversation into a PRD |
| **qa** | Conversational bug reporting → structured GitHub issues |

Skills sourced from [mattpocock/skills](https://github.com/mattpocock/skills).

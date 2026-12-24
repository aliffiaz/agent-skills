# agent-skills

Skills loaded by [agent-factory](https://github.com/aliffiaz/agent-factory) runs, and usable by any harness that reads `SKILL.md` skills.

| Skill | Used for |
|---|---|
| `tdd` | Test-first implementation, red → green, tests at public seams |
| `code-review` | Two-axis review: Standards and Spec |
| `diagnosing-bugs` | Build a red-capable feedback loop before fixing a bug |
| `frontend-engineering` | React/TypeScript component, state and data-handling practice |
| `frontend-accessibility` | WCAG 2.2 AA checks for UI changes |
| `frontend-performance` | Loading, rendering and bundle performance |
| `responsive-design` | Layouts across mobile, tablet and desktop |
| `codebase-design` | Deep-module vocabulary: module, interface, seam, adapter |
| `security-audit` | Defensive review of auth, APIs, secrets, frontend storage |
| `ui-generation` | Building new interfaces in the project's own stack |

## Use with agent-factory

In a project's `.github/workflows/factory.yml`, set `skills_repo: aliffiaz/agent-skills` on the jobs that should load these skills. The run copies `skills/*` into `.claude/skills/`. A skill the project already has under that name wins.

## Use locally

Copy or symlink a folder from `skills/` into `~/.claude/skills/` (Claude Code) or your harness's skills folder.

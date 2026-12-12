# Agent Skills

Reusable [Agent Skills](https://agentskills.io/specification) for Dot, Codex, and other compatible agents. This repository is separate from the Story Atlas plugin.

| Skill | Intended audience | What it does |
| --- | --- | --- |
| [Side-Tab Review](.agents/skills/side-tab-review/SKILL.md) | Dot | Start a reviewable task beside the Dot conversation and keep follow-ups in that same task. Requires Dot's side-tab support. |
| [Task to Skill](.agents/skills/task-to-skill/SKILL.md) | Dot (also usable in Codex) | Turn a completed workflow or procedure into a reusable skill when explicitly asked. |
| [Assistant Registry](.agents/skills/assistant-registry/SKILL.md) | Dot and any compatible agent | Create or maintain a project registry with verified ownership, model and effort, and completion status. No Dot-specific tools required. |

## Use the skills

- **Dot:** Ask for the skill by name, for example “Use Assistant Registry to create a registry for this project.” For locally installed skills, use the connected computer that has the skills installed. [Dot and connected computers](https://learn.chatgpt.com/docs/dots/computers-and-apps).
- **ChatGPT desktop and Codex:** Open this checkout for repository-scoped discovery, or install the desired folder in your personal skills directory for use across projects. On Windows, this setup uses the Codex personal skills directory `$HOME/.codex/skills`; use the path supported by your installation. In ChatGPT desktop, look for the skill in the Skills panel or type `@` to select it. In Codex, type `$` or use `/skills`. If a new skill is not listed, restart the app. [Build skills](https://learn.chatgpt.com/docs/build-skills).
- **Other agents:** Copy the complete skill directory from `.agents/skills/` into the location supported by your agent. Assistant Registry is portable; Side-Tab Review still requires Dot. A GitHub push does not install or sync skills to other clients or workspaces.

If you cloned the repository before the rename, update the local remote:

```sh
git remote set-url origin https://github.com/az4mary/Agent_Skills.git
```

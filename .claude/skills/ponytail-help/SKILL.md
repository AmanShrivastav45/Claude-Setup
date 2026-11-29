---
name: ponytail-help
description: >
  Quick reference for the standalone Ponytail Markdown skills and conversation-level modes.
  Use for /ponytail-help, "ponytail help", or "how do I use ponytail".
---

# Ponytail Help

Display this reference when invoked. One-shot: do not change mode or write settings.

## Commands

| Command | Purpose |
| --- | --- |
| `/ponytail` or `/ponytail full` | Apply the smallest complete solution approach. |
| `/ponytail lite` | Build what was asked and name a smaller option. |
| `/ponytail ultra` | Also question parts of the request that the need does not justify. |
| `/ponytail off` | Stop applying Ponytail's coding-style rules in this conversation. |
| `/ponytail-review` | Review a change for bugs, security, load, tests, speed, and unnecessary code. |
| `/ponytail-audit` | Audit a repository with the same checks, ranked by importance. |
| `/ponytail-debt` | List deferred shortcuts from code comments. |
| `/ponytail-gain` | Display the author's published benchmark figures, not savings measured in this project. |
| `/ponytail-help` | Show this reference. |

## Standalone installation

Each skill is one directory containing `SKILL.md`. Use either:

- `<project>/.claude/skills/<skill-name>/SKILL.md` for one project.
- `~/.claude/skills/<skill-name>/SKILL.md` for all projects under your user account.

For example: `.claude/skills/ponytail-review/SKILL.md` exposes `/ponytail-review`.
The directory is `.claude`, and the filename is uppercase `SKILL.md`.

Your company can distribute these files through its permitted internal GitLab host.
Copy the skill directories into the chosen location. No marketplace, Node.js runtime,
package installation, or public Git clone is needed by these skill files.

## Modes and limits

The main skill's levels are conversation instructions. They do not write settings or
persist across fresh conversations. Say "stop ponytail" or "normal mode" to stop
applying its coding-style rules. The report skills are one-shot and do not change
that level.

Claude may also load skills when their descriptions match a task. To make a skill
manual-only, add `disable-model-invocation: true` to its YAML frontmatter.

This edition provides the Markdown workflows. It has no dashboard, status-line
integration, session-start hooks, persistent mode tracker, or automatic propagation
to subagents. Update by replacing the skill files from a reviewed copy in your
internal repository.

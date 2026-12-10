# Engineering harness

A minimal, reusable starting point based solely on [Using skills to accelerate OSS maintenance](https://developers.openai.com/blog/skills-agents-sdk) and its two linked SDK implementations. Choose an approach, implement, run existing checks, use the result, and improve instructions from experience.

## Components

| File | Purpose |
| --- | --- |
| [AGENTS.md](AGENTS.md) | Short rules telling the agent when to read each skill. |
| [implementation-strategy](.agents/skills/implementation-strategy/SKILL.md) | Decide behavior, compatibility needs, and the smallest approach before editing. |
| [code-change-verification](.agents/skills/code-change-verification/SKILL.md) | Run required project checks and report actual results before handoff. |
| [README.md](README.md) | Explain components, adoption, and reference choices. |
| [LICENSE](LICENSE) | Complete Apache 2.0 license for these original instructions. |

Each skill is a Markdown file with `name` and `description` frontmatter. Its instructions are read when the skill applies.

## Adopt and use

1. Copy the two directories under `.agents/skills/` into your project's `.agents/skills/`. Inspect and merge any existing skills with the same names.
2. Merge the relevant rules from this [AGENTS.md](AGENTS.md) into your project's existing instructions; preserve its conventions and commands. The supplied relative skill links assume a project-root `AGENTS.md`.
3. Check that your project documents its required verification commands and working directory in its instructions, README, scripts, or CI. The verification skill uses those commands directly. If they are absent, identify the gap instead of inventing a successful check.
4. Keep the [license](LICENSE) with copied harness material, alongside any existing project license.

Start a task with, for example:

> Fix the empty-search behavior in this project. Use implementation-strategy to explain the smallest approach, add an appropriate regression test, and use code-change-verification before handing it back.

Expect a brief approach, the implementation, and a report of check commands and results. A blocked check remains an explicit limitation. Documentation-only tasks use documentation checks rather than automatically running the code stack.

This harness itself contains only instructions: it has no application build, test runner, or runtime dependencies. Check its Markdown changes with `git diff --check`, verify local links, and validate skill frontmatter with an already available YAML parser. These document checks do not verify application behavior.

## Reference practices and our adaptations

| Practice from the reference | Adaptation here |
| --- | --- |
| Repository-local skills under `.agents/skills/`, selected by concise `AGENTS.md` triggers. | Keep only the two requested skills, with their reference names. |
| Strategy before runtime/API changes, including compatibility decisions. | Use a short explanation in the task conversation; retain only general decisions useful across projects. |
| Required verification after code or build/test changes; documentation-only work stays lightweight. | Run the target project's existing required commands instead of copying SDK-specific stacks. |
| Skills capture recurring repository work. | Revise instructions after a real task reveals a useful improvement. |

The Python implementation uses a `make` verification stack; the JavaScript implementation uses `pnpm` and package checks. Their current versions include wrappers, supporting references, and policies beyond this starting point. None are prerequisites for these two self-contained skills. No additional articles inform this harness.

Inspected sources (2026-12-10; upstream `main` can change):

- [Article](https://developers.openai.com/blog/skills-agents-sdk).
- Python: [AGENTS.md](https://github.com/openai/openai-agents-python/blob/main/AGENTS.md), [implementation-strategy](https://github.com/openai/openai-agents-python/blob/main/.agents/skills/implementation-strategy/SKILL.md), [code-change-verification](https://github.com/openai/openai-agents-python/blob/main/.agents/skills/code-change-verification/SKILL.md).
- JavaScript: [AGENTS.md](https://github.com/openai/openai-agents-js/blob/main/AGENTS.md), [implementation-strategy](https://github.com/openai/openai-agents-js/blob/main/.agents/skills/implementation-strategy/SKILL.md), [code-change-verification](https://github.com/openai/openai-agents-js/blob/main/.agents/skills/code-change-verification/SKILL.md).

## Improve from real work

Use the adopted harness on your next genuine task. At handoff, note unclear instructions, a missed check, or unnecessary effort. Make the smallest useful revision based on that observation, inspect the diff, and merge it manually into adopted copies. A walkthrough is a usability check, not evidence of measured development benefits.

This two-skill version replaces the previous three-skill roadmap. Further work is driven by observed needs during development.

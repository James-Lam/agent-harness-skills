# Agent Harness Skills

Two standalone [Agent Skills](https://agentskills.io/specification) for maintaining the guidance and checks used by coding agents. Each skill works on its own and defaults to a read-only review. Ask explicitly to apply a recommendation when you want the agent to edit the target repository.

| Skill | Use it when you want to |
| --- | --- |
| [`compound-feedback`](skills/compound-feedback/SKILL.md) | Capture a correction, prevent a recurring problem, or preserve a verified solution or workflow |
| [`harness-hygiene`](skills/harness-hygiene/SKILL.md) | Audit existing instructions, documentation, skills, and checks for drift, duplication, and gaps |

## Install the skills

Both skills use the standard `SKILL.md` format. The Skills CLI can install them for Codex, Claude Code, Cursor, GitHub Copilot, Gemini CLI, OpenCode, and other supported agents. [Supported agents and skill locations](https://github.com/vercel-labs/skills/blob/main/docs/agents.md)

### Install with the Skills CLI

The Skills CLI requires Node.js 22.20 or later. Run this from your project root to install both skills from the `v0.1.1` release. Select your agents and project scope if prompted. [Skills CLI documentation](https://github.com/vercel-labs/skills#install-a-skill)

```sh
npx skills add James-Lam/agent-harness-skills@v0.1.1 \
  --skill compound-feedback --skill harness-hygiene
```

Use `--agent '*'` to target all agents the Skills CLI supports.

```sh
npx skills add James-Lam/agent-harness-skills@v0.1.1 \
  --agent '*' \
  --skill compound-feedback --skill harness-hygiene
```

The wildcard uses the shared `.agents/skills/` directory and can link to agent-specific project folders that already exist. To create a missing agent-specific folder, target that agent explicitly, for example `--agent windsurf`.

Keep one `--skill` option to install one skill. Add `--global` to install across projects for clients with a user-level skill directory. Before reinstalling, review any local edits because the installer can replace a skill with the same name. [Skills CLI options](https://github.com/vercel-labs/skills/blob/main/docs/commands.md#skills-add)

For project installs, the CLI records the GitHub source and installed commit in `skills-lock.json`. To restore that version on another machine, run `npx skills install --agent` with your agent's ID, such as `npx skills install --agent cursor`. [Restore project skills](https://github.com/vercel-labs/skills#restore-project-skills)

### Install manually

From a local checkout, copy the entire `skills/compound-feedback` or `skills/harness-hygiene` folder into the project or user skill directory documented by your agent. For example, an agent that scans `.agents/skills/` should find `.agents/skills/harness-hygiene/SKILL.md`. If the destination already contains that skill, compare the folders before replacing it. [Skill locations by agent](https://github.com/vercel-labs/skills/blob/main/docs/agents.md)

### Verify and try a skill

Open your agent in the target project and look for the skill in its skill picker or list. Select it there or ask for it by name, for example, “Use `harness-hygiene` to audit the root `AGENTS.md` for outdated commands.” If the agent lacks native skill loading, [give it the Markdown directly](#use-the-markdown-directly).

## Use the Markdown directly

Give your agent the relevant `SKILL.md` by file path, attachment, or pasted text. Ask it to follow the instructions and include the task evidence or repository excerpts. A chat-only agent can review the supplied material and describe how to apply or verify its recommendations.

| Skill | English | 中文 |
| --- | --- | --- |
| `compound-feedback` | Use compound-feedback to capture why we keep bypassing the shared HTTP client. | 用 compound-feedback 沉淀这次纠偏：我们已经两次绕过统一 HTTP 客户端。 |
| `harness-hygiene` | Use harness-hygiene to audit the instructions under `packages/ledger`. | 用 harness-hygiene 审查 `packages/ledger` 下是否有过时或重复的规范。 |

To apply a specific recommendation, name it and its scope, for example, “Apply the outdated command fix in the root `AGENTS.md` and verify the replacement.”

See the [acceptance checks](tests/acceptance.md#initial-verification) for the recorded Codex runtime results and instructions to reproduce them. Claude Code has been checked for installation. Its native execution remains unverified.

## License

This repository is licensed under the [MIT License](LICENSE). Each skill directory includes a copy for standalone distribution.

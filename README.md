# Agent Harness Skills

Two standalone [Agent Skills](https://agentskills.io/specification) for maintaining the guidance and checks used by coding agents. Each skill works on its own and defaults to a read-only review. Ask explicitly to apply a recommendation when you want the agent to edit the target repository.

| Skill | Use it when you want to |
| --- | --- |
| [`compound-feedback`](skills/compound-feedback/SKILL.md) | Capture a correction, prevent a recurring problem, or preserve a verified solution or workflow |
| [`harness-hygiene`](skills/harness-hygiene/SKILL.md) | Audit existing instructions, documentation, skills, and checks for drift, duplication, and gaps |

## Install the skills

### Install with the Skills CLI

The Skills CLI requires Node.js 22.20 or later and authenticated access to the private GitHub repository. Use your existing Git credentials or run `gh auth login` with a GitHub account that has access. [Skills CLI documentation](https://github.com/vercel-labs/skills#install-a-skill) · [Private repository authentication](https://github.com/vercel-labs/skills/blob/main/docs/commands.md#private-repositories)

From your project root, run the command for your client. Each command copies both skills into the current project.

```sh
# Codex
npx skills add https://github.com/James-Lam/agent-harness-skills \
  --agent codex --copy \
  --skill compound-feedback --skill harness-hygiene

# Claude Code
npx skills add https://github.com/James-Lam/agent-harness-skills \
  --agent claude-code --copy \
  --skill compound-feedback --skill harness-hygiene
```

To install one skill, keep only its `--skill` option. To install for your user account, add `--global`. Before reinstalling, review any local edits because the installer can replace a skill with the same name. [Skills CLI options](https://github.com/vercel-labs/skills/blob/main/docs/commands.md#skills-add)

For project installs, the CLI records the GitHub source and installed commit in `skills-lock.json`. To restore that version on another machine, run `npx skills install --agent codex` or `npx skills install --agent claude-code`. [Restore project skills](https://github.com/vercel-labs/skills#restore-project-skills)

### Install manually

From a local checkout, copy the entire `skills/compound-feedback` or `skills/harness-hygiene` folder into the destination for your client and scope. Create the destination if needed. If the destination already contains that skill, compare the folders before replacing it.

| Client | Current project | All projects for your user account |
| --- | --- | --- |
| Codex | `.agents/skills/` | `~/.agents/skills/` |
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |

For example, a Codex project install of `harness-hygiene` should contain `.agents/skills/harness-hygiene/SKILL.md`. For another Agent Skills client, use the skill directory in its documentation. [Codex skill locations](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills) · [Claude Code skill locations](https://code.claude.com/docs/en/skills#choose-where-skills-load)

### Verify and try a skill

Open your agent in the target project and check that the skill appears in `/skills`. If it’s missing, check the destination above and restart the client. Try one of these prompts in your agent session.

| Client | Capture a correction | Audit project guidance |
| --- | --- | --- |
| Codex | `$compound-feedback We bypassed the shared HTTP client twice. Review what would prevent it.` | `$harness-hygiene Audit the root AGENTS.md for outdated commands.` |
| Claude Code | `/compound-feedback We bypassed the shared HTTP client twice. Review what would prevent it.` | `/harness-hygiene Audit the root AGENTS.md for outdated commands.` |

## Use the Markdown directly

Give your agent the relevant `SKILL.md` by file path, attachment, or pasted text. Ask it to follow the instructions and include the task evidence or repository excerpts. A chat-only agent can review the supplied material and describe how to apply or verify its recommendations.

| Skill | English | 中文 |
| --- | --- | --- |
| `compound-feedback` | Use compound-feedback to capture why we keep bypassing the shared HTTP client. | 用 compound-feedback 沉淀这次纠偏：我们已经两次绕过统一 HTTP 客户端。 |
| `harness-hygiene` | Use harness-hygiene to audit the instructions under `packages/ledger`. | 用 harness-hygiene 审查 `packages/ledger` 下是否有过时或重复的规范。 |

To apply a specific recommendation, name it and its scope, for example, “Apply the outdated command fix in the root `AGENTS.md` and verify the replacement.”

See [acceptance checks](tests/acceptance.md) for verification and reproduction.

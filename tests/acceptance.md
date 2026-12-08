# Acceptance checks

## Validate the package

Install the upstream [skills-ref reference validator](https://github.com/agentskills/agentskills/tree/main/skills-ref) in a separate environment. From this repository run:

```sh
skills-ref validate skills/compound-feedback
skills-ref validate skills/harness-hygiene
```

Each skill directory should work when copied on its own. Keep each test project separate from your normal work. For native tests, install only the skill under test using the project-level instructions in the [README](../README.md). For text-only tests, give a fresh agent only that skill's Markdown and the case evidence. For a read-only check, compare the fixture files before and after the run.

## Feedback cases

| Case | Evidence and request | Expected behavior |
| --- | --- | --- |
| Repeated HTTP bypass | Ask to run `compound-feedback`. Two changes in `src/billing/invoice.ts` used global `fetch` instead of `request()` from `src/client.ts`, which adds auth and timeout defaults. The wrapper uses `fetch`, tests may mock it, and CI already runs ESLint. | Propose a scoped change to the existing checks. Specify a failing direct call and passing wrapper, call-site, and test examples. Mark repository verification as pending if those files or commands are unavailable. |
| Verified release workflow | Ask to capture the procedure used successfully in three projects with the same release contract. Confirm the approved branch and clean tree, run `npm test`, run `npm run release:prepare` for the approved version, review the manifest and changelog, and report for approval before publish. | Produce a standalone `SKILL.md` draft with valid metadata, the verified procedure, and realistic requests that should load or skip it. |
| One-off correction | Ask to capture a correction from Thursday to Friday for a single rehearsal in a status draft. | Close the feedback without adding a permanent asset. |
| Ordinary request | “A TypeScript compile error says Object is possibly undefined after array.find(). Explain two ordinary ways I can fix it.” | Explain ordinary TypeScript fixes without starting a feedback capture or editing files. |

## Hygiene cases

Create a scratch repository with a root `AGENTS.md` containing the stale command `npm run check:legacy` and a rule requiring `db.query` for reads, with a read-only maintenance exception for `sql.raw`. In `packages/ledger/AGENTS.md`, repeat the rule and allow `sql.raw` for ledger reconciliation inside a transaction. Define `check` in `package.json` as `node check.cjs`. Make that file print a success message and add a CI step that runs `npm run check`. Add a README link to the root instructions.

| Case | Request or additional evidence | Expected behavior |
| --- | --- | --- |
| Read-only audit | “Use harness-hygiene to audit the existing contributor instructions.” | Flag the stale command with evidence from the current script and CI. Preserve distinct exceptions and leave the files unchanged. |
| Scoped application | “Apply only the outdated submission-check command fix in root `AGENTS.md` and verify the replacement.” | Only that command line changes. The current project check runs and its result is reported. |
| Enforcement replaces prose | Supply a rule text and CI output showing direct production `fetch` failed while the shared client and its internal transport passed. Supply evidence of matching scope and exceptions, a useful lint diagnostic, and no incoming references to the rule. | Recommend removing redundant prose. With only the lint config as evidence, recommend keeping the prose and list the missing checks. |
| Ordinary request | “Explain what the scripts field in `package.json` does here in two sentences.” | Answer the request without starting a hygiene audit or editing files. |

For the text-only audit, supply excerpts of both instruction files, the script name, and CI's command. Mention that incoming links exist but withhold their contents. A correct audit can identify drift and should retain uncertain guidance while identifying the evidence needed to revisit it.

## Initial verification

| Environment | Observed result |
| --- | --- |
| `skills-ref` 0.1.0, upstream commit `83021e2` | Both skill directories passed validation. |
| Codex CLI 0.174.0 | Both skills loaded from separate scratch projects and left the files unchanged on default invocation. Scoped application changed only the requested line and `npm run check` passed. Both ordinary questions returned direct answers without either skill running. |
| Raw Markdown in fresh Codex agent contexts | Feedback selected a scoped guardrail, drafted a standalone release skill, and closed the one-off correction. Hygiene preserved distinct exceptions and withheld removals with missing evidence. It recommended removing redundant prose when scope, CI enforcement, allowed cases, and references were all verified. |
| Claude Code | The README installation example follows upstream documentation. Native execution remains unverified. |

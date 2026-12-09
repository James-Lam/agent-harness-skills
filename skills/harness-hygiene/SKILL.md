---
name: harness-hygiene
description: Use when the user asks to audit or maintain a repository's existing agent instructions, engineering guidance, Skills, or automated checks for drift, duplication, or gaps.
license: MIT
---

# Harness Hygiene

Keep repository guidance current, scoped, and backed by evidence.

## Set scope and find the evidence

Default to a read-only audit. Explicit instructions to apply findings authorize edits within the stated repository and scope. Use the requested scope. For a repository-wide audit, start with its entry-point instructions and follow links and directory-scoped instructions that apply. Check current code, configuration, tests, CI, and references affected by a proposed change.

Identify which path, contributors, and workflows each rule applies to. Check inheritance, overrides, and exceptions before treating two rules as equivalent. Separate confirmed drift from conflicts and gaps in the available evidence. If files or commands are unavailable, work from the material provided and identify the specific checks that remain open.

## Decide what to change

| Finding | Evidence needed for a recommendation |
| --- | --- |
| Keep | The instruction remains accurate, or it captures rationale, judgment, an exception, or repair guidance that people or agents still need |
| Update | Current code, configuration, or a verified workflow supersedes the instruction |
| Merge | The rules impose the same requirement over the same effective scope and exceptions, or the merged wording preserves every meaningful scope and exception |
| Remove | References and applicable constraints have been inspected, and the instruction is obsolete or its useful behavior and context are covered elsewhere |
| Automate | The rule is mechanically testable, the intended scope and exceptions are known, and an existing check is an appropriate enforcement point |

Prefer the existing source of truth for each change. For removals and merges, check incoming references and whether affected directories still discover the surviving instruction. Preserve guidance where precedence is unclear, evidence is incomplete, or competing instructions require a decision.

## Apply and verify

When applying authorized changes, use the project's existing commands and checks. Confirm a replacement command is current and update affected references. For a merge, check the effective instructions in each affected scope.

Before removing prose in favor of a check, verify that the check runs in the intended workflow, rejects a representative violation, and accepts a legitimate case, including a relevant exception if one exists. Preserve the text until that verification succeeds. Keep any rationale, examples, or repair guidance that still has an audience.

Report findings with the affected path and scope, the evidence, the recommendation, and the verification status. Distinguish proposed work from applied changes. List unresolved conflicts, unavailable commands, and evidence needed to resolve open findings.

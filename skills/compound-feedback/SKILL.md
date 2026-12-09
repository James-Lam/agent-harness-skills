---
name: compound-feedback
description: Use when the user wants to capture a coding-agent correction, prevent a repeat mistake, or preserve a verified solution or successful workflow for future work.
license: MIT
---

# Compound Feedback

Turn a concrete experience into the smallest durable improvement that addresses its cause.

## Establish the evidence

Start with the correction, solved problem, or successful workflow the user identified. Use the supplied conversation, examples, and relevant repository files. Record what happened, the intended behavior, and which evidence supports the suspected cause. Distinguish confirmed facts from plausible explanations.

Default to a read-only recommendation. Explicit instructions to apply a recommendation authorize edits within the stated repository and scope. With excerpts or limited tools, work from the provided material and name the evidence or capability needed to go further.

## Decide what to preserve

Look for recurrence, consequential impact, or a verified workflow with clear reuse. Close out an isolated, low-impact correction when a permanent change would add upkeep without enough benefit. A consequential failure can justify a guardrail on first occurrence. If the cause or outcome is uncertain, state what would confirm it before proposing a permanent rule.

Check for an existing owner of the relevant decision or constraint. Extend it where possible and keep enforcement scoped to the behavior the evidence supports.

| What needs to survive | Where it belongs |
| --- | --- |
| An implementation path repeatedly bypasses a necessary invariant | Strengthen the existing API or architecture, or enforce the boundary with types, lint, or an architecture check |
| An observable behavior must keep working | Add a regression case to an existing test suite |
| A verified procedure can be reused | Add or update a standalone Skill |
| A project fact, design rationale, or solved problem is useful later | Update the project's existing spec, ADR, solution note, or relevant documentation |

If different assets serve distinct needs, name what each one owns. For example, a regression test checks behavior while a spec records the underlying requirement.

## Draft a Skill when the procedure warrants one

Use a folder matching a lowercase, hyphenated name. Put the entry point in `SKILL.md` with this structure:

```markdown
---
name: example-procedure
description: Use when a specific request or situation calls for this procedure.
---

# Example Procedure

Describe the required inputs, repeatable steps, decisions, and observable result.
```

Derive the steps and checks from the verified workflow. Include a realistic request that should load the Skill and an adjacent request that should skip it. For example, a release workflow should apply to preparing an actual release. A request to explain the versioning policy can be answered from the policy itself.

## Verify and report

For a recommendation, describe the verification to run. When applying a change, use relevant checks already available in the project. For a guardrail, show that the original failure is caught and a legitimate case still works. For a procedure or document, check the instructions and references against their current sources. Report the command or evidence, the observed result, and any checks you could not perform.

Report the observation, supporting evidence, decision, and verification status. State clearly when the result is a proposal, an applied change, or a decision to close the feedback without a durable change.

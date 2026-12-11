---
name: skillify
description: Capture proven, reusable, class-level procedural lessons from completed work into your agent skills before final review or handoff. Use when finishing a non-trivial task, after resolving a recurring workflow trap or user correction, or when asked to run Skillify.
---

# Skillify

Turn proven, reusable procedural lessons from completed work into stronger agent skills. Run this as an in-session close-out step after verifying the requested work and before final review or handoff — no separate scheduled sweep or background daemon is needed.

## Workflow

1. Complete and verify the requested task first without declaring success yet.
2. Evaluate whether a **proven, reusable, class-level procedural lesson** emerged from actual tool or verification evidence (such as recurring traps, brittle CLI flags, non-obvious invariants, or user corrections that reshape future tasks). If none emerged, make no skill changes, skip steps 3–6, and proceed to final review (if used) and handoff (step 7).
3. Choose the target skill location using the project or user skills directory configured for your environment (for example, `.agents/skills/` or a client's user skill directory):
   - Put project- or repo-specific procedures in the project skills directory and cross-project procedures in the user skills directory. If the target directory is outside the task's authorized scope or does not yet exist in the repository, confirm with the user before writing or creating it.
   - Prefer patching the governing skill (or a focused `references/` file inside it) over creating a new skill.
   - Create a new `<skill-directory>/<skill-name>/SKILL.md` only when an active, recurring domain has no governing skill. If your setup mirrors or links skills across multiple agent clients, register or link the new skill there too.
4. Keep every edit minimal, principle-shaped, and actionable: state the trigger, decision boundary, exact procedure, and verification step.
5. Verify the skill diff: valid YAML frontmatter (`name` matches the skill directory name), working relative links, clean Markdown rendering, zero secrets, zero stale or broken paths, and the smallest runnable check if any helper script changed.
6. If your workflow uses an independent ship-readiness review (such as Vivek Review), include all Skillify edits in the review packet so the reviewer evaluates the exact final state. Any skill edit made after final approval invalidates that approval and requires a fresh review.
7. End every non-trivial handoff with a `## Skillify changes` section (`None.` if no skill change was warranted).

## Boundaries

- Save **reusable procedures**, not task logs, status reports, domain facts, or raw records (keep project facts in documentation, wikis, or notes).
- Never store secrets, tokens, credentials, or private personal data in skills or Git.
- Never expand task scope, alter runtime configuration, or bypass user approval under the guise of Skillify.
- Skip mutations for one-off transient glitches, already-documented rules, or ordinary no-change work.
- Do not run Skillify inside a read-only independent reviewer session or during routine automated content or maintenance runs.

## Output format

When no skill change is warranted:

```markdown
## Skillify changes
None.
```

When one or more skills are changed:

```markdown
## Skillify changes
- **Changed:** `<skill-directory>/<skill-name>/SKILL.md` (or `references/<file>.md`)
  - **Why:** The evidence-backed reusable lesson.
  - **Action:** Patched existing skill / updated reference file / created new skill.
  - **Verification:** Exact checks performed and results.
```

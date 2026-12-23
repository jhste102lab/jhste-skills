---
name: jhste-coding
description: Implement clear, in-scope production code changes while preserving caller-visible contracts and repository conventions. Use for features, known fixes, refactors, resuming an exact implementation step, and resolving an in-progress merge or rebase conflict when the intended behavior can be recovered from repository history. Use jhste-diagnosing-bugs when the root cause is uncertain and jhste-prototype when a not-yet-built design question needs runnable evidence. Do not use for planning, review-only work, or an independent completion audit.
---

# JHSTE Coding

## Goal

Deliver the requested outcome completely, with a clear change that fits the repository. Match the depth of the work to the request: keep fixes focused, and do not settle for minimal tweaks when the user asks for a bold or high-quality result.

## Define the contract

Before editing, identify the outcome, material non-goals, caller-visible behavior, important failure states, and the module that owns the change. When changing core data contracts or shared state, confirm relevant types, state ownership and lifetime, persistence, and atomicity boundaries. Keep this brief for a small change and deepen it only when a contract or boundary is affected.

Read any issue, specification, ticket, ADR, or handoff that the request identifies or that is unambiguously linked to the work. Use it to recover intended behavior, acceptance criteria, constraints, and non-goals; treat implementation details as guidance unless the artifact makes them contractual.

Discover repository and environment facts directly. Make reversible, repository-consistent implementation choices without routine confirmation. Use `jhste-prototype` when the unresolved question is what should be built, and `jhste-diagnosing-bugs` when the cause of existing behavior is still materially uncertain.

## Implement

Inspect the affected code, local guidance, nearby patterns, and relevant caller/consumer paths. Prefer suitable existing code, standard/platform facilities, and installed dependencies before adding an implementation or dependency, without sacrificing correctness or security. Keep behavior that changes for the same reason together. Preserve input validation, public return shapes, nullability, errors, side effects, ordering, compatibility, authorization, and sensitive-data boundaries, including when moving code, unless the request changes them.

Complete affected callers, existing tests, and fixtures as needed. When behavior is equivalent, prefer targeted edits over rewriting otherwise unchanged files.

Add an abstraction only when the current change demonstrates real variation, repeated change, or a clearer side-effect boundary. Avoid speculative extension points, pass-through wrappers, broad cleanup, and prototype scaffolding in production code.

Report a pre-existing bug, performance concern, or unrelated problem noticed during the work as a follow-up in the completion report instead of fixing it, unless the requested behavior cannot work without that fix.

For an in-progress merge or rebase conflict, read [references/merge-conflicts.md](references/merge-conflicts.md) before resolving the conflicted state.

Continue through in-scope local edits without pausing. Stop only when progress requires a consequential user-owned decision, broader authority, an external or destructive action not already authorized, unresolved ownership conflict, or root-cause work that should move to diagnosis.

## Verify

Use the strongest available repository-native signal that directly distinguishes the requested behavior from failure. Expand validation only when the change's risk, integration surface, or an observed failure justifies it; do not run a fixed test, type, lint, build, and smoke sequence by habit.

When a cheap focused signal can establish the relevant starting behavior before editing, run it and reuse the same signal after the change. Do not create a new pre-change check or broaden validation merely to satisfy this comparison.

Add or update a test only at a seam that represents the real caller-visible behavior. Inspect the final task-owned diff for scope creep, temporary instrumentation, stale compatibility paths, prototype-only artifacts, and anything unnecessary, over-complex, or resting on an assumption the evidence does not support; remove before simplifying, leave what already reads well unchanged, and re-run any check the cleanup invalidates. Never imply that an unrun check passed.

Once the requested behavior is verified and the task-owned diff is clean, stop. Do not start a separate review or hardening pass unless the user asked for one; report worthwhile deeper review or unrelated follow-up separately instead of doing it automatically.

## Completion

Report the implemented outcome, the evidence used to verify it, and any material limitation or blocker. Omit generic background and unchanged details.

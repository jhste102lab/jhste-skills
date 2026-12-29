---
name: jhste-to-tickets
description: Turn defined work into the smallest useful GitHub issue or issue graph, including tracking issues that someone checks on a later date. Use when the user asks to draft, split, organize, or publish established work as issues, or to leave a dated follow-up. Do not use for unresolved product behavior, root-cause investigation, immediate transfer to another executor, or ordinary planning.
---

# JHSTE To Tickets

Create issues that each represent one outcome someone can own and verify.

Read the referenced issues, specifications, guidance, and enough code to know the current contracts and checks. Ask only about a user-owned decision that changes scope, boundaries, or real dependencies, and show it alongside the draft. Do not turn unsettled behavior or an unknown cause into implementation issues.

## Boundaries

Create one issue for one independently reviewable outcome. Split only when each part delivers something useful on its own, not by layer, worker count, or size. Keep related documentation, tests, and cleanup with the outcome that needs them.

Use a parent only when one exists or when several issues share material goals, decisions, or constraints. Add a dependency only when work cannot start without it; at least one issue must be startable unless an external blocker stops everything.

For a broad mechanical migration that cannot land as ordinary slices, read [references/wide-migrations.md](references/wide-migrations.md).

## Content

Write in the repository's issue language, including headings. Include only sections that matter: outcome, observable acceptance criteria with how to verify them, context, and coordination (parent, blockers, shared integration). Link sources instead of copying them.

## Tracking issues

When work only waits for a later check, write it so a new executor can finish the check from the issue alone:

- the next check date, in the repository's title format, or `[MM/DD]` first when it has none;
- what to check that day and the exact way to check it;
- what to do for each result;
- when tracking ends; and
- what must not be touched, and which decisions stay with the user.

After a check, update the date and the body rather than leaving the current state only in comments. Track only what a later date can decide; finish now what can be finished now.

## Labels and publishing

Follow the repository's label policy or labels the user names; do not invent labels. When you create an issue you will not work on, mark it unowned if the policy has a way to do so.

Draft by default. Publish when the user asks to create, post, or leave issues; that authorizes those issue writes only. Use native parent and blocked-by relationships when available, otherwise reference them in the body and say so.

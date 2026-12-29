---
name: jhste-handoff
description: Write or update a compact handoff so another session, agent, or person can continue the work. Use when work moves to another executor or the user asks for a handoff or resumable state. Do not use merely to read a handoff, continue implementation, or leave work that only waits for a later date.
---

# JHSTE Handoff

Write the shortest document that lets the next executor continue without rediscovering decisions or trusting stale state. Cover what applies:

1. **Time:** when it was written, and a note to recheck branches, PRs, issues, and jobs before acting on them.
2. **Goal and first action:** the outcome, its completion condition, and one exact next step.
3. **State:** what was verified, with the exact command or evidence, kept apart from what is assumed or untested.
4. **Decisions and limits:** settled choices and why, rejected or failed approaches and the conditions that applied, and user approvals and prohibitions with their scope. A handoff grants no new authority.
5. **Sources:** links to issues, PRs, commits, and documents instead of copies. Copy only what the next executor cannot retrieve, such as requirements stated only in conversation.
6. **Still live:** running jobs, scheduled checks, uncommitted work, and changes owned by others.

Check only state whose staleness could mislead; do not reread the repository.

## Where it goes

Use the path the user names or the repository's convention, otherwise `~/handoffs/YYYY-MM-DD-<topic>.md`. If the next executor works on another machine, use a place they can open.

Keep one document per work item and rewrite it when the state changes; never stack an update on top of old state. Name where secrets are stored, never their values.

Writing the document does not authorize commits, pushes, or issue changes. Work that only waits for a date belongs in a tracking issue (`jhste-to-tickets`). When nobody is taking the work over, follow the repository's rule for unowned issues.

Report the path and the first action.

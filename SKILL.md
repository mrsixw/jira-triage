---
name: jira-triage
description: Triage Jira issues through evidence-based categories and readiness states, with explicit approval before changing Jira. Use when the user asks to triage, groom or assess a Jira issue and recommend its next state.
---

# Jira triage

Produce an evidence-backed recommendation before changing an issue. Similarity
to earlier work is a lead to investigate, not a reason to close or reclassify.

For every Jira read and write in this workflow, use `jira-access` to select
and authenticate the transport where it is installed; otherwise use the
configured native Jira transport, with a configured CLI adapter as the
fallback.

## Establish the issue state

Load the target project's profile under [the version 1 contract]. Take the profile
the user names; otherwise load the one an installed skill that declares itself
the target project's profile provider supplies, or the local Jira adapter's.
Only when none exists, ask the user for one. Read the full issue,
comments, history, labels, links, parent or children, and related repository
context. Check for duplicate implementation, prior decisions, missing
information, ownership, and blocked dependencies.

For a reported bug or code change, use the safest available read-only check to
verify the claimed behaviour. Separate confirmed facts, inferences, and unknowns.
If evidence conflicts, surface the conflict rather than choosing the convenient
source.

## Recommend before mutating

Recommend the category, readiness or state, priority, owner if known, reasoning,
evidence, and next question or action. Show the exact proposed field, label,
status, comment, assignment, or link changes. Wait for explicit approval.

Apply only approved changes. Comments follow the user's standing attribution rules. Read the
issue back and report the resulting state, URL, and any mismatch or partial
failure. Never invent missing facts, infer assignment authority, or close an
issue solely because it resembles existing work.

---

[the version 1 contract]: references/jira-profile-v1.md

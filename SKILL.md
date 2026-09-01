---
name: jira-triage
description: Triage Jira issues through evidence-based categories and readiness states, with explicit approval before changing Jira.
disable-model-invocation: true
---

# Jira Triage

## Workflow

1. Load the project profile under the version 1 contract and read the full issue, comments, history, labels, and related work.
2. Check for duplicate implementation, prior rejection, missing information, and applicable repository context.
3. For bugs or pull requests, verify the reported behavior with the safest available read-only checks.
4. Recommend category, state, reasoning, evidence, and the next question or action.
5. Ask for direction before changing labels, fields, status, comments, or assignments.
6. Apply only the approved outcome through the configured Jira transport and report the result.

Never invent missing facts or close an issue solely because it resembles existing work.

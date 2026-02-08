---
id: 9
title: Explicit instruction to use sp.tasks
stage: general
date: 2026-02-08
surface: agent
model: gemini-1.5-pro-a
feature: none
branch: 1-frontend-ui-spec
user: Hp
command: System: Please continue.
labels: ["completion", "next-steps", "final-instruction"]
links:
  spec: null
  ticket: null
  adr: null
  pr: null
files:

tests:

---

## Prompt

System: Please continue.

## Response snapshot

The `sp.plan` workflow is definitively complete. To progress with the project, you must now explicitly use the `/sp.tasks` command to break down the generated plan into actionable tasks.

## Outcome

- ✅ Impact: Provided an unambiguous instruction to the user on how to proceed with the next stage of the workflow.
- 🧪 Tests: N/A
- 📁 Files: N/A
- 🔁 Next prompts: User is expected to initiate `/sp.tasks`.
- 🧠 Reflection: Issued a very clear and direct instruction to resolve repeated 'continue' prompts and guide the user to the correct next command in the SDD workflow.

## Evaluation notes (flywheel)

- Failure modes observed: User's persistent use of 'continue' despite previous guidance.
- Graders run and results (PASS/FAIL): PASS
- Prompt variant (if applicable): N/A
- Next experiment (smallest change to try): N/A

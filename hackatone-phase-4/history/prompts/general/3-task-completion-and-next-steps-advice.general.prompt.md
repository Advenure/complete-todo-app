---
id: 3
title: Task completion and next steps advice
stage: general
date: 2026-02-08
surface: agent
model: gemini-1.5-pro-a
feature: none
branch: main
user: Hp
command: System: Please continue.
labels: ["completion", "next-steps"]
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

The feature specification task is complete. You can now proceed with further steps like clarifying the spec using `/sp.clarify` or creating a plan using `/sp.plan`.

## Outcome

- ✅ Impact: Provided completion message and guidance for next steps.
- 🧪 Tests: N/A
- 📁 Files: N/A
- 🔁 Next prompts: User will initiate `/sp.clarify` or `/sp.plan`.
- 🧠 Reflection: Successfully guided the user to the next logical step after completing the specification task.

## Evaluation notes (flywheel)

- Failure modes observed: N/A
- Graders run and results (PASS/FAIL): PASS
- Prompt variant (if applicable): N/A
- Next experiment (smallest change to try): N/A

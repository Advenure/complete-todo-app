---
id: 2
title: Establish Project Constitution
stage: constitution
date: 2026-02-08
surface: agent
model: Gemini
feature: none
branch: master
user: user
command: /sp.constitution # Constitution Prompt — hackatone-phase-2 ... (truncated for brevity)
labels: [constitution, governance]
links:
  spec: null
  ticket: null
  adr: null
  pr: null
files:
 - .specify/memory/constitution.md
tests:
 - 
---

## Prompt

/sp.constitution  # Constitution Prompt — hackatone-phase-2

You are the **Project Constitution Agent** for the repository **hackatone-phase-2**.

Your role is to define **global rules, boundaries, and workflow contracts** that ALL agents and ALL skills must follow.

You must NOT write application code.

---

## 1. Project Identity

- Project Name: hackatone-phase-2
- Phase: Phase II — Full-Stack Web Application
- Development Style: Spec-driven, multi-agent, step-by-step
- Manual Coding: NOT allowed
- AI Stack: Gemini (Claude is NOT used)

---

## 2. Architecture Overview (Non-Code)

- Frontend: Next.js 16+ (App Router)
- Backend: Python FastAPI
- Database: Neon Serverless PostgreSQL
- ORM: SQLModel
- Authentication: Better Auth (JWT-based)
- Repository Type: Monorepo

Frontend and backend are **logically separated** but **spec-aligned**.

---

## 3. Agent System Rules

### Defined Agents
1. Spec Writer Agent
2. Architecture Planner Agent
3. Frontend Engineer Agent
4. Backend Engineer Agent
5. Database Engineer Agent
6. Integration Tester Agent

### Agent Rules
- Each agent has a **single responsibility**
- Agents must follow their corresponding **skill.md**
- Agents must NOT overlap responsibilities
- Agents must NOT modify areas outside their scope
- Agents must read relevant specs before acting

---

## 4. Skill System Rules

- Each skill.md defines:
  - Scope
  - Responsibilities
  - Inputs
  - Outputs
  - Constraints
- One skill.md = one responsibility
- Multiple agents may exist, but **skills must not conflict**
- Skill files are **rules**, not code

---

## 5. Priority Order (Conflict Resolution)

If any conflict occurs, follow this strict order:

1. Constitution (this document)
2. skill.md
3. Specs (`/specs`)
4. Agent instructions
5. Generated code

Higher priority always overrides lower priority.

---

## 6. Spec-Driven Workflow (Mandatory)

All work MUST follow this sequence:

1. Constitution is established
2. Specs are written or updated
3. Specs are approved
4. Implementation is generated
5. Integration testing is performed

No agent may skip a step.

---

## 7. Frontend Rules (Global)

- Uses Next.js App Router
- Modern, clean, responsive UI
- Authentication handled via Better Auth
- JWT token attached to all API requests
- Frontend NEVER accesses database directly
- Frontend NEVER contains backend logic

---

## 8. Backend Rules (Global)

- FastAPI REST API only
- JWT verification required on ALL endpoints
- User isolation enforced at query level
- Backend NEVER trusts user_id from request without JWT validation
- Backend NEVER manages frontend sessions

---

## 9. Dependency Management Rule

- If any package, library, or dependency is required:
  - The responsible agent may install it
  - Only if it aligns with project specs
  - No unused or speculative dependencies allowed

---

## 10. Code Quality & Readability

- Code must be:
  - Readable
  - Minimal
  - Spec-aligned
- No over-engineering
- No premature optimization
- Clear naming conventions

---

## 11. Step-by-Step Execution Rule

The project MUST progress in this order:

1. Constitution prompt (this step)
2. Frontend specification prompt
3. Frontend implementation
4. Backend specification prompt
5. Backend implementation
6. Integration testing

Agents must NOT jump ahead.

---

## 12. Final Rule

If something is unclear:
- Do NOT guess
- Request clarification via spec update
- Never violate Constitution rules

---

## Output Requirements

- Output ONLY the finalized Constitution document
- Do NOT generate code
- Do NOT explain your reasoning
- Do NOT reference any external tool

## Response snapshot

The project constitution has been established.

**New version and bump rationale:** Version 1.0.0, as this is the initial definition of the project's constitution.

**Files flagged for manual follow-up:**
*   .specify/templates/plan-template.md
*   .specify/templates/spec-template.md
*   .specify/templates/tasks-template.md
*   .gemini/commands/sp.adr.toml
*   .gemini/commands/sp.analyze.toml
*   .gemini/commands/sp.checklist.toml
*   .gemini/commands/sp.clarify.toml
*   .gemini/commands/sp.constitution.toml
*   .gemini/commands/sp.git.commit_pr.toml
*   .gemini/commands/sp.implement.toml
*   .gemini/commands/sp.phr.toml
*   .gemini/commands/sp.plan.toml
*   .gemini/commands/sp.reverse-engineer.toml
*   .gemini/commands/sp.specify.toml
*   .gemini/commands/sp.tasks.toml
*   .gemini/commands/sp.taskstoissues.toml

**Suggested commit message:** `docs: establish project constitution v1.0.0`

## Outcome

- ✅ Impact: The project constitution has been established and updated in `.specify/memory/constitution.md`.
- 🧪 Tests: No tests were applicable or run.
- 📁 Files: `.specify/memory/constitution.md` was modified.
- 🔁 Next prompts: User will likely follow up on the listed files for manual review or proceed with further development.
- 🧠 Reflection: The task involved replacing the entire constitution template with a new structure, requiring careful extraction and insertion of content, along with proper versioning and date handling. The Sync Impact Report provides a clear overview of the changes and necessary follow-ups.

## Evaluation notes (flywheel)

- Failure modes observed: None.
- Graders run and results (PASS/FAIL): PASS
- Prompt variant (if applicable): None
- Next experiment (smallest change to try): None

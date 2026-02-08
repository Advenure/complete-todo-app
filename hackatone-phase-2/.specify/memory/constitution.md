<!--
Sync Impact Report:
Version Change: N/A (new) -> 1.0.0
Modified Principles: All new principles (refer to "Core Principles" section for details)
Added Sections: Project Identity, Architecture Overview (Non-Code), Agent System Rules, Skill System Rules, Priority Order (Conflict Resolution), Spec-Driven Workflow (Mandatory), Frontend Rules (Global), Backend Rules (Global), Dependency Management Rule, Code Quality & Readability, Step-by-Step Execution Rule, Final Rule
Removed Sections: All sections from previous template.
Templates requiring updates:
  - .specify/templates/plan-template.md (⚠ pending)
  - .specify/templates/spec-template.md (⚠ pending)
  - .specify/templates/tasks-template.md (⚠ pending)
  - .gemini/commands/sp.adr.toml (⚠ pending)
  - .gemini/commands/sp.analyze.toml (⚠ pending)
  - .gemini/commands/sp.checklist.toml (⚠ pending)
  - .gemini/commands/sp.clarify.toml (⚠ pending)
  - .gemini/commands/sp.constitution.toml (⚠ pending)
  - .gemini/commands/sp.git.commit_pr.toml (⚠ pending)
  - .gemini/commands/sp.implement.toml (⚠ pending)
  - .gemini/commands/sp.phr.toml (⚠ pending)
  - .gemini/commands/sp.plan.toml (⚠ pending)
  - .gemini/commands/sp.reverse-engineer.toml (⚠ pending)
  - .gemini/commands/sp.specify.toml (⚠ pending)
  - .gemini/commands/sp.tasks.toml (⚠ pending)
  - .gemini/commands/sp.taskstoissues.toml (⚠ pending)
Follow-up TODOs: None
-->
# hackatone-phase-2 Constitution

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

## Governance
All PRs/reviews must verify compliance; Complexity must be justified; Use this Constitution for runtime development guidance.

**Version**: 1.0.0 | **Ratified**: 2026-02-08 | **Last Amended**: 2026-02-08
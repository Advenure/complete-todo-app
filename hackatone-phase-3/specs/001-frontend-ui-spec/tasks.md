---

description: "Task list for Frontend UI Specification for Todo App"
---

# Tasks: Frontend UI Specification for Todo App

**Input**: Design documents from `specs/001-frontend-ui-spec/`
**Prerequisites**: plan.md (required), spec.md (required for user stories), research.md, data-model.md, contracts/

**Tests**: Tests are OPTIONAL - only include them if explicitly requested in the feature specification. (No tests were explicitly requested in the spec, so only integration tasks will be created.)

**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2, US3)
- Include exact file paths in descriptions

## Path Conventions

- **Web app**: `frontend/my-app/src/`

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project initialization and basic structure

- [ ] T001 Create `frontend/my-app/.env` with `BETTER_AUTH_SECRET=` and `NEXT_PUBLIC_API_BASE_URL=`
- [ ] T002 Install Tailwind CSS in `frontend/my-app/`
- [ ] T003 Install Lucide React icons in `frontend/my-app/`
- [ ] T004 Configure `tailwind.config.ts` and `globals.css` in `frontend/my-app/styles/`
- [ ] T005 Implement base `layout.tsx` in `frontend/my-app/src/app/`
- [ ] T006 [P] Create `api.ts` utility for API calls in `frontend/my-app/src/lib/api.ts`

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core infrastructure that MUST be complete before ANY user story can be implemented

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

- [ ] T007 Implement JWT token attachment to all API requests in `frontend/my-app/src/lib/api.ts`
- [ ] T008 Configure global error handling for API calls in `frontend/my-app/src/lib/api.ts`

**Checkpoint**: Foundation ready - user story implementation can now begin in parallel

---

## Phase 3: User Story 1 - User Authentication (Login & Signup) (Priority: P1) 🎯 MVP

**Goal**: Enable users to register, log in, and log out of the application securely.

**Independent Test**: A new user can successfully sign up, log in, view the dashboard, and log out.

### Implementation for User Story 1

- [ ] T009 [P] [US1] Create shared `Input` component in `frontend/my-app/src/components/Input.tsx`
- [ ] T010 [P] [US1] Create shared `Button` component in `frontend/my-app/src/components/Button.tsx`
- [ ] T011 [P] [US1] Create `LoginPage` component (with form) in `frontend/my-app/src/app/login/page.tsx`
- [ ] T012 [P] [US1] Implement form validation for Login page (Email, Password) in `frontend/my-app/src/app/login/page.tsx`
- [ ] T013 [P] [US1] Create `SignupPage` component (with form) in `frontend/my-app/src/app/signup/page.tsx`
- [ ] T014 [P] [US1] Implement form validation for Signup page (Name, Email, Password min 8 chars) in `frontend/my-app/src/app/signup/page.tsx`
- [ ] T015 [US1] Integrate Login form with Auth API (`/auth/login`) in `frontend/my-app/src/app/login/page.tsx`
- [ ] T016 [US1] Integrate Signup form with Auth API (`/auth/signup`) in `frontend/my-app/src/app/signup/page.tsx`
- [ ] T017 [US1] Handle JWT token storage upon successful login/signup
- [ ] T018 [US1] Implement redirection to Dashboard upon successful authentication
- [ ] T019 [US1] Implement redirection to Login page if unauthenticated access to Dashboard is attempted

**Checkpoint**: At this point, User Story 1 should be fully functional and testable independently

---

## Phase 4: User Story 2 - Manage Todo Tasks (Dashboard) (Priority: P1)

**Goal**: Allow authenticated users to view, add, edit, and delete their todo tasks.

**Independent Test**: A logged-in user can perform CRUD operations on tasks from the dashboard.

### Implementation for User Story 2

- [ ] T020 [P] [US2] Create `Header` component with navigation in `frontend/my-app/src/components/Header.tsx`
- [ ] T021 [P] [US2] Create `Footer` component in `frontend/my-app/src/components/Footer.tsx`
- [ ] T022 [P] [US2] Create `TaskCard` component (Title, Status, Toggle, Edit, Delete) in `frontend/my-app/src/components/TaskCard.tsx`
- [ ] T023 [P] [US2] Create `TaskModal` component (for Add/Edit task) in `frontend/my-app/src/components/TaskModal.tsx`
- [ ] T024 [P] [US2] Create `Filters` component (All/Pending/Completed) in `frontend/my-app/src/components/Filters.tsx`
- [ ] T025 [P] [US2] Create `DashboardPage` component in `frontend/my-app/src/app/page.tsx`
- [ ] T026 [US2] Integrate `Header` and `Footer` into `DashboardPage` in `frontend/my-app/src/app/page.tsx`
- [ ] T027 [US2] Fetch and display tasks using Task Management API (`GET /tasks`) in `frontend/my-app/src/app/page.tsx`
- [ ] T028 [US2] Implement task filtering logic in `frontend/my-app/src/app/page.tsx`
- [ ] T029 [US2] Implement "Add Task" functionality using `TaskModal` and Task Management API (`POST /tasks`)
- [ ] T030 [US2] Implement "Edit Task" functionality using `TaskModal` and Task Management API (`PUT /tasks/{taskId}`)
- [ ] T031 [US2] Implement "Delete Task" functionality using Task Management API (`DELETE /tasks/{taskId}`)
- [ ] T032 [US2] Implement "Toggle Completion" functionality using Task Management API (`PUT /tasks/{taskId}` with status update)

**Checkpoint**: At this point, User Stories 1 AND 2 should both work independently

---

## Final Phase: Polish & Cross-Cutting Concerns

**Purpose**: Improvements that affect multiple user stories

- [ ] T033 Ensure full responsiveness across all pages (Login, Signup, Dashboard)
- [ ] T034 Implement consistent styling, spacing, padding, margins using Tailwind CSS
- [ ] T035 Implement smooth animations for hover, focus states on all interactive elements
- [ ] T036 Ensure keyboard navigation support across all UI elements
- [ ] T037 Verify semantic HTML usage for accessibility
- [ ] T038 Add screen-reader friendly labels where necessary
- [ ] T039 Implement visible form validation messages for all forms
- [ ] T040 Review and optimize performance (e.g., image loading, component rendering)
- [ ] T041 Run `quickstart.md` validation and ensure all setup/run steps are accurate and work.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies - can start immediately
- **Foundational (Phase 2)**: Depends on Setup completion - BLOCKS all user stories
- **User Stories (Phase 3+)**: All depend on Foundational phase completion
  - User stories can then proceed in parallel (if staffed)
  - Or sequentially in priority order (P1 → P2)
- **Polish (Final Phase)**: Depends on all desired user stories being complete

### User Story Dependencies

- **User Story 1 (P1)**: Can start after Foundational (Phase 2) - No dependencies on other stories
- **User Story 2 (P1)**: Can start after Foundational (Phase 2) - Can integrate with US1 but should be independently testable

### Within Each User Story

- Frontend components/pages before API integration logic.
- Core implementation before integration.
- Story complete before moving to next priority.

### Parallel Opportunities

- All Setup tasks (T001-T006) marked [P] can run in parallel (T006 is P, others implicit)
- Within User Story 1 (T009-T014) can run in parallel (T009, T010, T011, T012, T013, T014 are P)
- Within User Story 2 (T020-T025) can run in parallel (T020, T021, T022, T023, T024, T025 are P)
- Once Foundational phase completes, User Story 1 and User Story 2 can be worked on in parallel by different team members.

---

## Parallel Example: User Story 1

```bash
# Launch shared components and pages for User Story 1 together:
Task: "T009 [P] [US1] Create shared `Input` component in `frontend/my-app/src/components/Input.tsx`"
Task: "T010 [P] [US1] Create shared `Button` component in `frontend/my-app/src/components/Button.tsx`"
Task: "T011 [P] [US1] Create `LoginPage` component (with form) in `frontend/my-app/src/app/login/page.tsx`"
Task: "T013 [P] [US1] Create `SignupPage` component (with form) in `frontend/my-app/src/app/signup/page.tsx`"
```

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1: Setup
2. Complete Phase 2: Foundational (CRITICAL - blocks all stories)
3. Complete Phase 3: User Story 1
4. **STOP and VALIDATE**: Test User Story 1 independently
5. Deploy/demo if ready

### Incremental Delivery

1. Complete Setup + Foundational → Foundation ready
2. Add User Story 1 → Test independently → Deploy/Demo (MVP!)
3. Add User Story 2 → Test independently → Deploy/Demo
4. Each story adds value without breaking previous stories

### Parallel Team Strategy

With multiple developers:

1. Team completes Setup + Foundational together
2. Once Foundational is done:
   - Developer A: User Story 1
   - Developer B: User Story 2
3. Stories complete and integrate independently

---

## Notes

- [P] tasks = different files, no dependencies
- [Story] label maps task to specific user story for traceability
- Each user story should be independently completable and testable
- Verify tests fail before implementing
- Commit after each task or logical group
- Stop at any checkpoint to validate story independently
- Avoid: vague tasks, same file conflicts, cross-story dependencies that break independence

# Tasks: Frontend UI for Full-Stack Todo Web Application

**Input**: Design documents from `/specs/002-define-frontend-ui/`
**Prerequisites**: plan.md (required), spec.md (required for user stories), research.md, data-model.md, contracts/

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2, US3)
- Include exact file paths in descriptions

## Path Conventions

- **Web app**: `frontend/`

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Ensure frontend project is ready for UI development.

- [x] T001 Verify `frontend/` directory structure is complete per `plan.md`.
- [x] T002 Verify `npm` project is initialized and core dependencies installed in `frontend/package.json`.
- [x] T003 Verify styling dependencies (`tailwindcss`, `postcss`, `autoprefixer`, `lucide-react`, `shadcn/ui` related packages) are installed.
- [x] T004 Verify `tailwind.config.cjs` and `postcss.config.cjs` are correctly configured for Next.js and shadcn/ui.
- [x] T005 Verify `.env.local` exists in `frontend/` with `NEXT_PUBLIC_API_BASE_URL` and `BETTER_AUTH_SECRET`.

---

## Phase 2: Foundational (Blocking Prerequisites for UI)

**Purpose**: Core UI and integration components that MUST be complete before specific user story UI can be fully implemented.

- [x] T006 Verify `frontend/src/lib/api.ts` exists and handles centralized API calls with JWT injection.
- [x] T007 Verify global styles, theme, and fonts are set up in `frontend/src/styles/globals.css`.
- [ ] T008 Refine `frontend/src/components/Header.tsx` to include dynamic navigation for authenticated/unauthenticated states (e.g., Login/Signup vs. Dashboard/Logout).
- [x] T009 Verify `frontend/src/components/Footer.tsx` exists.
- [x] T010 Refine root layout in `frontend/src/app/layout.tsx` to apply global styles and integrate Header/Footer.
- [ ] T011 Create `frontend/src/app/(auth)/layout.tsx` for authentication pages group.
- [ ] T012 Implement `shadcn/ui` setup within the `frontend/` directory (e.g., components.json, `lib/utils.ts` if not already done, theme variables in `globals.css`).

---

## Phase 3: User Story 1 - User Login (Priority: P1)

**Goal**: A user can log in to the application using their credentials.
**Independent Test**: Navigate to the login page, submit valid credentials, and be redirected to the dashboard. Invalid credentials should display an error without redirecting.

### Implementation for User Story 1 (UI)

- [x] T013 [US1] Create or refine Login page at `frontend/src/app/(auth)/login/page.tsx`.
- [x] T014 [US1] Implement Login form using `shadcn/ui` **Form**, **Input**, and **Button** components in `frontend/src/app/(auth)/login/page.tsx`.
- [x] T015 [US1] Implement client-side validation for email and password fields, disabling submit button until valid.
- [x] T016 [US1] Integrate login form submission with `api.ts` to call `/auth/login` endpoint.
- [x] T017 [US1] Handle successful login by storing JWT and redirecting to `/dashboard`.
- [x] T018 [US1] Implement error display for invalid login credentials.

---

## Phase 4: User Story 2 - User Signup (Priority: P1)

**Goal**: A new user can create an account.
**Independent Test**: Provide required information on the signup page, successfully create an account, and be prompted to log in.

### Implementation for User Story 2 (UI)

- [x] T019 [US2] Create or refine Signup page at `frontend/src/app/(auth)/signup/page.tsx`.
- [x] T020 [US2] Implement Signup form using `shadcn/ui` **Form**, **Input**, and **Button** components in `frontend/src/app/(auth)/signup/page.tsx`.
- [x] T021 [US2] Implement client-side validation for name, email, and password (min 8 chars), disabling submit button until valid.
- [x] T022 [US2] Integrate signup form submission with `api.ts` to call `/auth/signup` endpoint.
- [x] T023 [US2] Handle successful signup by redirecting to `/login` or displaying a success message.
- [x] T024 [US2] Implement error display for existing email or other signup failures.

---

## Phase 5: User Story 3 - View and Manage Tasks (Priority: P1) 🎯 MVP

**Goal**: An authenticated user can view and manage their tasks on the dashboard.
**Independent Test**: An authenticated user can perform all CRUD operations on tasks from the dashboard, observe UI updates, and filter tasks.

### Implementation for User Story 3 (UI)

- [x] T025 [US3] Create or refine `TaskCard` component (`frontend/src/components/TaskCard.tsx`) using `shadcn/ui` and Lucide React icons for completion toggle, edit, and delete buttons.
- [x] T026 [US3] Create or refine `TaskList` component (`frontend/src/components/TaskList.tsx`) to display a list of `TaskCard` components.
- [x] T027 [US3] Create or refine `AddTaskModal` component (`frontend/src/components/AddTaskModal.tsx`) using `shadcn/ui` Dialog/Modal and Form components.
- [x] T028 [US3] Implement `Filters` component (`frontend/src/components/Filters.tsx`) using `shadcn/ui` Select/RadioGroup for task status filtering.
- [x] T029 [US3] Create or refine Dashboard page at `frontend/src/app/dashboard/page.tsx` integrating `TaskList`, "Add Task" button (triggering `AddTaskModal`), and `Filters`.
- [x] T030 [US3] Implement fetching tasks on Dashboard page load via `api.ts` (`GET /api/tasks`).
- [x] T031 [US3] Implement adding new tasks via `AddTaskModal` using `api.ts` (`POST /api/tasks`).
- [x] T032 [US3] Implement task completion toggle via `TaskCard` using `api.ts` (`PATCH /api/tasks/{task_id}/complete`).
- [x] T033 [US3] Implement task deletion via `TaskCard` using `api.ts` (`DELETE /api/tasks/{task_id}`).
- [x] T034 [US3] Implement task editing via an inline editor or modal (e.g., using `shadcn/ui` components) using `api.ts` (`PUT /api/tasks/{task_id}`).
- [x] T035 [US3] Implement dynamic task filtering logic on the Dashboard page based on `Filters` component selection.

---

## Phase N: Polish & Cross-Cutting Concerns (UI Refinement)

**Purpose**: Global UI/UX improvements and non-functional requirements.

- [x] T036 Implement full responsive design for all pages and components per UI spec (SC-002).
- [x] T037 [P] Add smooth hover and transition effects to all interactive UI elements (FR-013).
- [x] T038 Ensure keyboard navigation is fully supported and semantic HTML is used across the application (FR-016).
- [x] T039 [P] Add screen-reader friendly labels and ARIA attributes where needed (FR-017).
- [x] T040 Implement consistent color scheme and specific styling to highlight completed/pending tasks (FR-018).
- [x] T041 Review and apply best practices for UI performance optimization (e.g., lazy loading, image optimization).
- [x] T042 Validate UI against `quickstart.md` to ensure correct setup and display.

---

## Dependencies & Execution Order

### Phase Dependencies

-   **Setup (Phase 1)**: No dependencies - can start immediately. Verifies existing setup.
-   **Foundational (Phase 2)**: Depends on Setup completion. Prepares core UI infrastructure.
-   **User Stories (Phase 3-5)**: All depend on Foundational phase completion.
    -   US1 (Login) and US2 (Signup) can be developed in parallel after Foundational.
    -   US3 (Todo Management) depends on successful implementation of US1 and US2 for authentication.
-   **Polish (Phase N)**: Depends on all desired user stories being complete.

### User Story Dependencies

-   **User Story 1 (Login)**: Can start after Foundational. No dependencies on other stories.
-   **User Story 2 (Signup)**: Can start after Foundational. No dependencies on other stories.
-   **User Story 3 (Todo Management)**: Requires a functional login/signup for authentication; thus, depends on US1 and US2 being functional.

### Within Each User Story

-   UI component creation/refinement tasks should precede integration tasks.
-   Client-side validation before form submission integration.

### Parallel Opportunities

-   All Setup tasks can be verified in parallel.
-   All Foundational tasks marked [P] can run in parallel.
-   US1 (Login) and US2 (Signup) can be worked on in parallel by different team members once Foundational is complete.
-   Within each user story, tasks marked [P] (e.g., creating independent components) can run in parallel.

---

## Parallel Example: User Story 3 (UI Components)

```bash
# Work on independent UI components for Task Management in parallel:
- [ ] T025 [P] [US3] Create or refine `TaskCard` component to display a single task in `frontend/src/components/TaskCard.tsx`.
- [ ] T026 [P] [US3] Create or refine `TaskList` component to display a list of `TaskCard` components in `frontend/src/components/TaskList.tsx`.
- [ ] T027 [P] [US3] Create or refine `AddTaskModal` component using `shadcn/ui` modal in `frontend/src/components/AddTaskModal.tsx`.
- [ ] T028 [P] [US3] Implement `Filters` component using `shadcn/ui` Select/RadioGroup for task status filtering in `frontend/src/components/Filters.tsx`.
```

---

## Implementation Strategy

### MVP First (Login, Signup, Basic Task Management UI)

1.  Complete Phase 1: Setup (Verify existing setup).
2.  Complete Phase 2: Foundational (Verify core UI infrastructure).
3.  Complete Phase 3: User Story 1 (Login UI).
4.  Complete Phase 4: User Story 2 (Signup UI).
5.  Complete initial tasks for Phase 5: User Story 3 (Dashboard UI, TaskList, TaskCard, AddTaskModal).
6.  **STOP and VALIDATE**: Test authentication flow and basic task display/add functionality.
7.  Deploy/demo if ready.

### Incremental Delivery

1.  Verify Setup + Foundational → Core UI foundation ready.
2.  Implement Login UI → Test independently → Deploy/Demo.
3.  Implement Signup UI → Test independently → Deploy/Demo.
4.  Implement Task Management UI (View, Add) → Test independently → Deploy/Demo.
5.  Implement Task Management UI (Edit, Delete, Complete, Filter) → Test independently → Deploy/Demo.
6.  Each increment adds value and expands functionality.

### Parallel Team Strategy

With multiple developers:

1.  Team verifies Setup + Foundational together.
2.  Once Foundational is ready:
    -   Developer A: User Story 1 (Login UI)
    -   Developer B: User Story 2 (Signup UI)
    -   Developer C: User Story 3 (Dashboard UI components)
3.  Stories complete and integrate for a full UI experience.

---

## Notes

-   [P] tasks = different files, minimal dependencies.
-   [Story] label maps task to specific user story for traceability.
-   Each user story should be independently completable and testable at the UI level.
-   Focus on integrating `shadcn/ui` and ensuring responsive design.
-   Verify UI functionality against API contracts.

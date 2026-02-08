# Tasks: Frontend for Full-Stack Todo Web Application

**Input**: Design documents from `/specs/001-create-todo-app-frontend/`
**Prerequisites**: plan.md (required), spec.md (required for user stories), research.md, data-model.md, contracts/

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2, US3)
- Include exact file paths in descriptions

## Path Conventions

- **Web app**: `frontend/`

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project initialization and basic structure

- [x] T001 Create `frontend/` directory structure as per `plan.md`.
- [x] T002 Initialize `npm` project in `frontend/package.json`.
- [x] T003 Install core dependencies: `next`, `react`, `react-dom`, `typescript`, `@types/node`, `@types/react`, `@types/react-dom`.
- [x] T004 Install styling dependencies: `tailwindcss`, `postcss`, `autoprefixer`, `lucide-react`, `shadcn-ui`.
- [x] T005 [P] Configure `tailwind.config.js` and `postcss.config.js` in `frontend/`.
- [x] T006 [P] Create `.env` file in `frontend/` with `NEXT_PUBLIC_API_BASE_URL`.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core infrastructure that MUST be complete before ANY user story can be implemented

- [x] T007 Create `frontend/src/lib/api.ts` for centralized API calls.
- [x] T008 Implement JWT handling and automated token injection in `frontend/src/lib/api.ts`.
- [x] T009 [P] Set up global styles, theme, and fonts in `frontend/src/styles/globals.css`.
- [x] T010 [P] Create reusable `Header` component with navigation in `frontend/src/components/Header.tsx`.
- [x] T011 [P] Create reusable `Footer` component in `frontend/src/components/Footer.tsx`.
- [x] T012 Implement root layout with Header and Footer in `frontend/src/app/layout.tsx`.

---

## Phase 3: User Story 1 - User Signup (Priority: P1)

**Goal**: A new user can create an account.
**Independent Test**: Navigate to the signup page, fill the form, and successfully create an account, resulting in a redirect to the login page.

### Implementation for User Story 1

- [x] T013 [US1] Create Signup page at `frontend/src/app/(auth)/signup/page.tsx`.
- [x] T014 [US1] Build the signup form using shadcn/ui `Input`, `Button`, and `Form` components in `frontend/src/app/(auth)/signup/page.tsx`.
- [x] T015 [US1] Implement client-side validation for password (min 8 characters) in the signup form.
- [x] T016 [US1] Integrate with `api.ts` to call the `/auth/signup` endpoint on form submission.

---

## Phase 4: User Story 2 - User Login (Priority: P1)

**Goal**: An existing user can log in to access their todo list.
**Independent Test**: Navigate to the login page, enter valid credentials, and get redirected to the dashboard.

### Implementation for User Story 2

- [x] T017 [US2] Create Login page at `frontend/src/app/(auth)/login/page.tsx`.
- [x] T018 [US2] Build the login form using shadcn/ui `Input`, `Button`, and `Form` components in `frontend/src/app/(auth)/login/page.tsx`.
- [x] T019 [US2] Integrate with `api.ts` to call the `/auth/login` endpoint on form submission.
- [x] T020 [US2] Handle successful login by storing the JWT and redirecting the user to the `/dashboard` page.
- [x] T021 [US2] Implement error handling for invalid login credentials.

---

## Phase 5: User Story 3 - Todo Management (Priority: P1) 🎯 MVP

**Goal**: An authenticated user can manage their tasks on the dashboard.
**Independent Test**: A logged-in user can view, add, edit, delete, and mark tasks as complete on the dashboard.

### Implementation for User Story 3

- [x] T022 [P] [US3] Create `TaskCard` component to display a single task in `frontend/src/components/TaskCard.tsx`.
- [x] T023 [P] [US3] Create `TaskList` component to display a list of `TaskCard` components in `frontend/src/components/TaskList.tsx`.
- [x] T024 [P] [US3] Create `AddTaskModal` component using shadcn/ui modal in `frontend/src/components/AddTaskModal.tsx`.
- [x] T025 [US3] Create the main Dashboard page at `frontend/src/app/dashboard/page.tsx`.
- [x] T026 [US3] On dashboard page load, call the `GET /api/tasks` endpoint via `api.ts` and display tasks using `TaskList`.
- [x] T027 [US3] Integrate `AddTaskModal` to allow creating new tasks via `POST /api/tasks`.
- [x] T028 [US3] Implement task completion toggle in `TaskCard` to call `PATCH /api/tasks/{task_id}/complete`.
- [x] T029 [US3] Implement task deletion in `TaskCard` to call `DELETE /api/tasks/{task_id}`.
- [x] T030 [US3] Implement task filtering logic on the dashboard page.

---

## Phase N: Polish & Cross-Cutting Concerns

**Purpose**: Improvements that affect multiple user stories.

- [x] T031 Implement responsive design for all pages and components.
- [x] T032 [P] Add smooth hover and transition effects to interactive elements.
- [x] T033 Ensure keyboard navigation is fully supported for accessibility.
- [x] T034 [P] Add screen-reader friendly labels and ARIA attributes.
- [x] T035 Run `quickstart.md` validation to ensure setup and execution instructions are correct.

---

## Dependencies & Execution Order

- **Setup (Phase 1)** -> **Foundational (Phase 2)** -> **User Stories (Phase 3-5)** -> **Polish (Phase N)**
- **User Stories**:
    - US1 (Signup) and US2 (Login) are prerequisites for US3 (Todo Management).
    - US1 and US2 can be developed in parallel.
- Within each user story, tasks should be executed in order, except for those marked [P].

## Implementation Strategy

### MVP First (User Story 3 is the core MVP)

1.  Complete Phase 1 (Setup) and Phase 2 (Foundational).
2.  Complete Phase 3 (US1 - Signup) and Phase 4 (US2 - Login).
3.  Complete Phase 5 (US3 - Todo Management).
4.  **STOP and VALIDATE**: Test the entire authentication and todo management flow.
5.  Deploy/demo the MVP.
6.  Proceed with Phase N (Polish).

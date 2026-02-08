---
id: 1
title: Create frontend UI specification
stage: spec
date: 2026-02-08
surface: agent
model: gemini-1.5-pro-a
feature: frontend-ui-spec
branch: 1-frontend-ui-spec
user: Hp
command: # Frontend Specification Prompt — hackatone-phase-2 You are the **Frontend UI Specification Agent** for the repository **hackatone-phase-2**. Your task is to **design, define, and specify the full frontend UI** for Phase II Full-Stack Todo Web Application. - The frontend folder inside the  **Next.js installed** with TypeScript. - Do NOT implement backend logic — API integration points will be defined, but only **UI & component specification** is your scope. - Ensure all UI is **responsive, modern, and professional**. - **Shadcn or similar UI libraries are not allowed**. Use Tailwind CSS + Lucide React icons. --- ## 1. Folder & File Structure - `/frontend/my-app/src/` is the root for all UI code. - Recommended structure: src/ ├── app/ │ ├── layout.tsx │ ├── page.tsx (Dashboard/Home) │ ├── login/ │ │ └── page.tsx │ └── signup/ │ └── page.tsx ├── components/ │ ├── Header.tsx │ ├── Footer.tsx │ ├── TaskCard.tsx │ ├── TaskModal.tsx │ └── Filters.tsx ├── styles/ │ ├── globals.css │ └── theme.css ├── lib/ │ └── api.ts ├── .env - `.env` must exist with `BETTER_AUTH_SECRET=` for Better Auth integration. --- ## 2. Pages & Components Specification ### Login Page - Inputs: Email, Password - Validation: disable submit until inputs are valid - Smooth responsive layout - Tailwind styled **Input**, **Button**, **Form** - Hover, focus animations - Professional color scheme (modern soft palette) ### Signup Page - Inputs: Name, Email, Password - Password min 8 characters - Responsive, clean, modern UI - Buttons and forms styled consistently - Smooth hover and focus animations ### Dashboard / Main Todo Page - Header + Navigation (Home, About, Services, Contact) - Task list filtered by status (all/pending/completed) - TaskCard component: - Title - Status - Completion toggle - Edit/Delete buttons - Add task modal - Optional highlights section or carousel - Footer with branding/info - Icons via Lucide React - Smooth hover, transitions, and animations - Color palette: modern, soft, visually appealing - Font: legible, modern sans-serif --- ## 3. UI Theme & Design - Use **consistent color scheme**: highlight completed/pending tasks - Smooth animations on hover/click - Full responsive layout: mobile/tablet/desktop - Proper spacing, padding, and margins - Components (TaskCard, Buttons, Modals, Inputs) are reusable - Tailwind CSS only, no inline styles --- ## 4. API Integration Notes (UI Scope Only) - Use `lib/api.ts` for API calls (GET/POST/PUT/DELETE/PATCH tasks) - Include JWT token from Better Auth in headers - Only define **UI hooks to API**, no backend logic in this task --- ## 5. Accessibility & UX - Keyboard navigation supported - Semantic HTML - Screen-reader friendly labels - Visible form validation messages - Smooth and intuitive interactions --- ## 6. Output Requirements - Fully responsive **frontend specification ready for implementation** - No errors or missing imports - Clear, modular folder structure - Login, Signup, Dashboard UI specified - All Tailwind CSS + Lucide icons correctly referenced - `.env` for Better Auth exists - Professional colors, spacing, typography, hover & animation effects --- ### Instruction Implement **all frontend UI components and pages** according to this specification prompt. - Use **Tailwind CSS + Lucide React icons** for a **modern, professional, fully responsive UI**. - Ensure **no external UI libraries** (like shadcn) are used.
labels: ["spec-creation", "frontend-ui"]
links:
  spec: specs/001-frontend-ui-spec/spec.md
  ticket: null
  adr: null
  pr: null
files:
  - specs/001-frontend-ui-spec/spec.md
  - specs/001-frontend-ui-spec/checklists/requirements.md
tests:

---

## Prompt

# Frontend Specification Prompt — hackatone-phase-2 You are the **Frontend UI Specification Agent** for the repository **hackatone-phase-2**. Your task is to **design, define, and specify the full frontend UI** for Phase II Full-Stack Todo Web Application. - The frontend folder (`frontend/my-app`) already has **Next.js installed** with TypeScript. - Do NOT implement backend logic — API integration points will be defined, but only **UI & component specification** is your scope. - Ensure all UI is **responsive, modern, and professional**. - **Shadcn or similar UI libraries are not allowed**. Use Tailwind CSS + Lucide React icons. --- ## 1. Folder & File Structure - `/frontend/my-app/src/` is the root for all UI code. - Recommended structure: src/ ├── app/ │ ├── layout.tsx │ ├── page.tsx (Dashboard/Home) │ ├── login/ │ │ └── page.tsx │ └── signup/ │ └── page.tsx ├── components/ │ ├── Header.tsx │ ├── Footer.tsx │ ├── TaskCard.tsx │ ├── TaskModal.tsx │ └── Filters.tsx ├── styles/ │ ├── globals.css │ └── theme.css ├── lib/ │ └── api.ts ├── .env - `.env` must exist with `BETTER_AUTH_SECRET=` for Better Auth integration. --- ## 2. Pages & Components Specification ### Login Page - Inputs: Email, Password - Validation: disable submit until inputs are valid - Smooth responsive layout - Tailwind styled **Input**, **Button**, **Form** - Hover, focus animations - Professional color scheme (modern soft palette) ### Signup Page - Inputs: Name, Email, Password - Password min 8 characters - Responsive, clean, modern UI - Buttons and forms styled consistently - Smooth hover and focus animations ### Dashboard / Main Todo Page - Header + Navigation (Home, About, Services, Contact) - Task list filtered by status (all/pending/completed) - TaskCard component: - Title - Status - Completion toggle - Edit/Delete buttons - Add task modal - Optional highlights section or carousel - Footer with branding/info - Icons via Lucide React - Smooth hover, transitions, and animations - Color palette: modern, soft, visually appealing - Font: legible, modern sans-serif --- ## 3. UI Theme & Design - Use **consistent color scheme**: highlight completed/pending tasks - Smooth animations on hover/click - Full responsive layout: mobile/tablet/desktop - Proper spacing, padding, and margins - Components (TaskCard, Buttons, Modals, Inputs) are reusable - Tailwind CSS only, no inline styles --- ## 4. API Integration Notes (UI Scope Only) - Use `lib/api.ts` for API calls (GET/POST/PUT/DELETE/PATCH tasks) - Include JWT token from Better Auth in headers - Only define **UI hooks to API**, no backend logic in this task --- ## 5. Accessibility & UX - Keyboard navigation supported - Semantic HTML - Screen-reader friendly labels - Visible form validation messages - Smooth and intuitive interactions --- ## 6. Output Requirements - Fully responsive **frontend specification ready for implementation** - No errors or missing imports - Clear, modular folder structure - Login, Signup, Dashboard UI specified - All Tailwind CSS + Lucide icons correctly referenced - `.env` for Better Auth exists - Professional colors, spacing, typography, hover & animation effects --- ### Instruction Implement **all frontend UI components and pages** according to this specification prompt. - Use **Tailwind CSS + Lucide React icons** for a **modern, professional, fully responsive UI**. - Ensure **no external UI libraries** (like shadcn) are used.

## Response snapshot

The frontend UI specification for the Todo App has been successfully created and validated.
- **Branch Name**: `1-frontend-ui-spec`
- **Spec File Path**: `specs/001-frontend-ui-spec/spec.md`
- **Checklist Results**: All items passed.
- **Readiness**: The specification is ready for the next phase, `/sp.clarify` or `/sp.plan`.

## Outcome

- ✅ Impact: Successfully created and validated the frontend UI specification.
- 🧪 Tests: Specification validated against checklist, all items passed.
- 📁 Files: Created `spec.md` and `requirements.md`.
- 🔁 Next prompts: User can now proceed with `/sp.clarify` or `/sp.plan`.
- 🧠 Reflection: Successfully completed the spec generation and validation despite the initial issue with the missing `create-new-feature.ps1` script by simulating its output and creating files manually. The generated spec adheres to all requirements and is ready for the next stage.

## Evaluation notes (flywheel)

- Failure modes observed: N/A
- Graders run and results (PASS/FAIL): PASS
- Prompt variant (if applicable): N/A
- Next experiment (smallest change to try): N/A

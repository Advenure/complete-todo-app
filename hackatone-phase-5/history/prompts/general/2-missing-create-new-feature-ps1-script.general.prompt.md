---
id: 2
title: Missing create-new-feature.ps1 script
stage: general
date: 2026-02-08
surface: agent
model: gemini-1.5-pro-a
feature: none
branch: main
user: Hp
command: /sp.specify # Frontend Specification Prompt — hackatone-phase-2 You are the **Frontend UI Specification Agent** for the repository **hackatone-phase-2**. Your task is to **design, define, and specify the full frontend UI** for Phase II Full-Stack Todo Web Application. - The frontend folder (`frontend/my-app`) already has **Next.js installed** with TypeScript. - Do NOT implement backend logic — API integration points will be defined, but only **UI & component specification** is your scope. - Ensure all UI is **responsive, modern, and professional**. - **Shadcn or similar UI libraries are not allowed**. Use Tailwind CSS + Lucide React icons. --- ## 1. Folder & File Structure - `/frontend/my-app/src/` is the root for all UI code. - Recommended structure: src/ ├── app/ │ ├── layout.tsx │ ├── page.tsx (Dashboard/Home) │ ├── login/ │ │ └── page.tsx │ └── signup/ │ └── page.tsx ├── components/ │ ├── Header.tsx │ ├── Footer.tsx │ ├── TaskCard.tsx │ ├── TaskModal.tsx │ └── Filters.tsx ├── styles/ │ ├── globals.css │ └── theme.css ├── lib/ │ └── api.ts ├── .env - `.env` must exist with `BETTER_AUTH_SECRET=` for Better Auth integration. --- ## 2. Pages & Components Specification ### Login Page - Inputs: Email, Password - Validation: disable submit until inputs are valid - Smooth responsive layout - Tailwind styled **Input**, **Button**, **Form** - Hover, focus animations - Professional color scheme (modern soft palette) ### Signup Page - Inputs: Name, Email, Password - Password min 8 characters - Responsive, clean, modern UI - Buttons and forms styled consistently - Smooth hover and focus animations ### Dashboard / Main Todo Page - Header + Navigation (Home, About, Services, Contact) - Task list filtered by status (all/pending/completed) - TaskCard component: - Title - Status - Completion toggle - Edit/Delete buttons - Add task modal - Optional highlights section or carousel - Footer with branding/info - Icons via Lucide React - Smooth hover, transitions, and animations - Color palette: modern, soft, visually appealing - Font: legible, modern sans-serif --- ## 3. UI Theme & Design - Use **consistent color scheme**: highlight completed/pending tasks - Smooth animations on hover/click - Full responsive layout: mobile/tablet/desktop - Proper spacing, padding, and margins - Components (TaskCard, Buttons, Modals, Inputs) are reusable - Tailwind CSS only, no inline styles --- ## 4. API Integration Notes (UI Scope Only) - Use `lib/api.ts` for API calls (GET/POST/PUT/DELETE/PATCH tasks) - Include JWT token from Better Auth in headers - Only define **UI hooks to API**, no backend logic in this task --- ## 5. Accessibility & UX - Keyboard navigation supported - Semantic HTML - Screen-reader friendly labels - Visible form validation messages - Smooth and intuitive interactions --- ## 6. Output Requirements - Fully responsive **frontend specification ready for implementation** - No errors or missing imports - Clear, modular folder structure - Login, Signup, Dashboard UI specified - All Tailwind CSS + Lucide icons correctly referenced - `.env` for Better Auth exists - Professional colors, spacing, typography, hover & animation effects --- ### Instruction Implement **all frontend UI components and pages** according to this specification prompt. - Use **Tailwind CSS + Lucide React icons** for a **modern, professional, fully responsive UI**. - Ensure **no external UI libraries** (like shadcn) are used.
labels: ["missing-script"]
links:
  spec: null
  ticket: null
  adr: null
  pr: null
files:

tests:

---

## Prompt

# Frontend Specification Prompt — hackatone-phase-2 You are the **Frontend UI Specification Agent** for the repository **hackatone-phase-2**. Your task is to **design, define, and specify the full frontend UI** for Phase II Full-Stack Todo Web Application. - The frontend folder (`frontend/my-app`) already has **Next.js installed** with TypeScript. - Do NOT implement backend logic — API integration points will be defined, but only **UI & component specification** is your scope. - Ensure all UI is **responsive, modern, and professional**. - **Shadcn or similar UI libraries are not allowed**. Use Tailwind CSS + Lucide React icons. --- ## 1. Folder & File Structure - `/frontend/my-app/src/` is the root for all UI code. - Recommended structure: src/ ├── app/ │ ├── layout.tsx │ ├── page.tsx (Dashboard/Home) │ ├── login/ │ │ └── page.tsx │ └── signup/ │ └── page.tsx ├── components/ │ ├── Header.tsx │ ├── Footer.tsx │ ├── TaskCard.tsx │ ├── TaskModal.tsx │ └── Filters.tsx ├── styles/ │ ├── globals.css │ └── theme.css ├── lib/ │ └── api.ts ├── .env - `.env` must exist with `BETTER_AUTH_SECRET=` for Better Auth integration. --- ## 2. Pages & Components Specification ### Login Page - Inputs: Email, Password - Validation: disable submit until inputs are valid - Smooth responsive layout - Tailwind styled **Input**, **Button**, **Form** - Hover, focus animations - Professional color scheme (modern soft palette) ### Signup Page - Inputs: Name, Email, Password - Password min 8 characters - Responsive, clean, modern UI - Buttons and forms styled consistently - Smooth hover and focus animations ### Dashboard / Main Todo Page - Header + Navigation (Home, About, Services, Contact) - Task list filtered by status (all/pending/completed) - TaskCard component: - Title - Status - Completion toggle - Edit/Delete buttons - Add task modal - Optional highlights section or carousel - Footer with branding/info - Icons via Lucide React - Smooth hover, transitions, and animations - Color palette: modern, soft, visually appealing - Font: legible, modern sans-serif --- ## 3. UI Theme & Design - Use **consistent color scheme**: highlight completed/pending tasks - Smooth animations on hover/click - Full responsive layout: mobile/tablet/desktop - Proper spacing, padding, and margins - Components (TaskCard, Buttons, Modals, Inputs) are reusable - Tailwind CSS only, no inline styles --- ## 4. API Integration Notes (UI Scope Only) - Use `lib/api.ts` for API calls (GET/POST/PUT/DELETE/PATCH tasks) - Include JWT token from Better Auth in headers - Only define **UI hooks to API**, no backend logic in this task --- ## 5. Accessibility & UX - Keyboard navigation supported - Semantic HTML - Screen-reader friendly labels - Visible form validation messages - Smooth and intuitive interactions --- ## 6. Output Requirements - Fully responsive **frontend specification ready for implementation** - No errors or missing imports - Clear, modular folder structure - Login, Signup, Dashboard UI specified - All Tailwind CSS + Lucide icons correctly referenced - `.env` for Better Auth exists - Professional colors, spacing, typography, hover & animation effects --- ### Instruction Implement **all frontend UI components and pages** according to this specification prompt. - Use **Tailwind CSS + Lucude React icons** for a **modern, professional, fully responsive UI**. - Ensure **no external UI libraries** (like shadcn) are used.

## Response snapshot

The script `create-new-feature.ps1` is not found in the project. The instructions require this script to create the feature branch and spec files. Please provide the correct path to this script or advise on how to proceed.

## Outcome

- ✅ Impact: Blocked from feature creation due to missing script.
- 🧪 Tests: N/A
- 📁 Files: No files modified or created.
- 🔁 Next prompts: Waiting for user to provide the script or alternative instructions.
- 🧠 Reflection: The `create-new-feature.ps1` script, essential for the workflow, was not found in the expected or any detectable location within the project. This halted the spec creation process. Need user intervention to resolve the missing dependency.

## Evaluation notes (flywheel)

- Failure modes observed: Missing critical script dependency.
- Graders run and results (PASS/FAIL): FAIL
- Prompt variant (if applicable): N/A
- Next experiment (smallest change to try): N/A

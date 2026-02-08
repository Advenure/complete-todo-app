# Research Findings: Frontend UI for Todo Application

**Date**: 2026-02-08

## Resolved Clarifications

### 1. Frontend UI Testing Strategy

-   **Decision**: For UI components, **React Testing Library** will be used for component-level testing, focusing on user interactions and accessibility. **Jest** will serve as the test runner and for any utility or helper function unit tests.
-   **Rationale**: React Testing Library encourages testing components from a user's perspective, ensuring that the UI is functional and accessible. Jest provides a comprehensive and widely adopted testing framework for JavaScript/TypeScript projects.
-   **Alternatives Considered**: Cypress/Playwright for E2E testing (deferred to a later phase), Vitest (considered, but Jest's ecosystem is more mature for React component testing at this time).

## Best Practices

### Next.js 16+ App Router UI Development
-   **Decision**: All page components (`page.tsx`) and layouts (`layout.tsx`) will strictly follow Next.js App Router conventions, including the use of Server Components where possible for performance and Client Components for interactivity.
-   **Rationale**: To leverage the full power of Next.js for server-side rendering, data fetching, and route handling, optimizing performance and developer experience.
-   **Alternatives Considered**: Pages Router (rejected as App Router is the current recommended approach for Next.js 16+).

### Tailwind CSS & shadcn/ui Component Integration
-   **Decision**: All UI will be styled exclusively with Tailwind CSS. `shadcn/ui` components will be added using the CLI (or manually if CLI continues to fail) and integrated by importing directly into components, utilizing their theming and utility-first nature.
-   **Rationale**: To ensure a modern, consistent, and highly customizable UI with rapid development capabilities. `shadcn/ui` provides accessible, composable building blocks that integrate seamlessly with Tailwind.
-   **Alternatives Considered**: Custom styling with CSS modules or traditional CSS (rejected for inefficiency and lack of design system consistency).

### Better Auth (JWT-based) UI Flows
-   **Decision**: UI for login and signup will securely handle user credentials and leverage `lib/api.ts` for authentication requests. JWT tokens received from the backend will be stored securely (e.g., HttpOnly cookies managed by the backend, or local storage/session storage with appropriate security considerations on the frontend for browser-based JWT storage). The frontend will ensure the JWT is attached to authenticated API requests.
-   **Rationale**: To maintain a secure authentication mechanism compliant with the project's Better Auth specification and backend API requirements.
-   **Alternatives Considered**: Direct session management (rejected as project explicitly uses JWT).

## Integration Patterns

### FastAPI Backend API Interaction
-   **Decision**: Frontend components and pages will interact with the backend exclusively via functions exposed by `frontend/src/lib/api.ts`. This module will abstract away the HTTP details and handle JWT injection.
-   **Rationale**: Centralizes API communication logic, promotes reusability, ensures consistent error handling, and simplifies token management across the application.
-   **Alternatives Considered**: Direct `fetch` calls from components (rejected for creating scattered, less maintainable API logic).

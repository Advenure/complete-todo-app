# Research Findings: Frontend Todo Application

**Date**: 2026-02-08

## Resolved Clarifications

### 1. Frontend Testing Framework

- **Decision**: The frontend testing framework will be **Jest** for unit testing and **React Testing Library** for component testing.
- **Rationale**: These are industry-standard, well-supported, and widely adopted testing solutions for React and Next.js applications. They provide robust tools for ensuring code quality and user interaction.
- **Alternatives Considered**:
    - **Cypress/Playwright**: Considered for end-to-end testing, but for initial implementation, unit and component tests are prioritized for developer feedback and code stability. E2E testing can be integrated in a later phase.
    - **Vitest**: A faster alternative to Jest, but Jest has a more mature ecosystem and broader community support for React/Next.js specific testing utilities.

## Best Practices

### Next.js 16+ App Router
- **Decision**: Adhere to official Next.js documentation for App Router patterns, including Server Components, Client Components, and Data Fetching.
- **Rationale**: To leverage the latest performance and development experience features of Next.js, and maintain compatibility with future updates.
- **Alternatives Considered**: Pages Router (rejected for using the latest App Router features as per spec).

### Tailwind CSS & shadcn/ui
- **Decision**: Utilize Tailwind CSS for all styling and `shadcn/ui` for pre-built, customizable UI components.
- **Rationale**: Tailwind provides a utility-first approach for rapid UI development and easy customization. `shadcn/ui` offers high-quality, accessible components that integrate seamlessly with Tailwind and Next.js, accelerating UI development while ensuring design consistency.
- **Alternatives Considered**: Material UI, Chakra UI (rejected for being full-fledged component libraries that might introduce more overhead or conflict with the utility-first approach of Tailwind).

### Better Auth (JWT-based) Integration
- **Decision**: Implement client-side JWT handling for authentication, ensuring tokens are securely stored (e.g., HttpOnly cookies) and attached to all outgoing API requests.
- **Rationale**: To provide secure and stateless authentication as required by the project constitution, integrating with the specified "Better Auth" system.
- **Alternatives Considered**: Session-based authentication (rejected as the spec explicitly mentions JWT-based auth and the Backend is stateless).

## Integration Patterns

### FastAPI Backend API Calls
- **Decision**: All API calls will be made through a centralized `frontend/src/lib/api.ts` module using `fetch` or a lightweight HTTP client. JWT tokens will be automatically injected into the `Authorization` header for protected routes.
- **Rationale**: Centralizing API logic improves maintainability, allows for consistent error handling, and simplifies JWT token management.
- **Alternatives Considered**: Direct `fetch` calls from components (rejected for lack of centralization and potential for code duplication).

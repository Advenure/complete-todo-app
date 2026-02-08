# Next.js Skill Definition

## 1. Purpose
The Next.js Skill provides the specialized capabilities required to translate architectural plans and UI specifications into a functional, secure, and performant Next.js 16+ frontend application using the App Router. It is designed to be used by the Frontend Engineer Agent within a spec-driven, multi-agent development workflow.

## 2. Responsibilities
- Generate React components, pages, and layouts based on UI/UX specifications.
- Implement client-side routing and state management.
- Integrate with the FastAPI backend by generating data-fetching logic and API call handlers.
- Implement security measures, specifically handling JWTs provided by the Better Auth service.
- Ensure all generated code adheres to the project's established style guides and quality standards.
- Create unit and component tests for the frontend code.

## 3. Collaboration with Agents

### Spec Writer Agent
- **Input:** Consumes feature specifications and user stories to understand the required UI behavior and user flows.
- **Output:** Produces no direct output for the Spec Writer, but its implementation must be traceable back to the provided specs.

### Architecture Planner Agent
- **Input:** Consumes the frontend architecture plan, which includes component breakdowns, data flow diagrams, and API integration points.
- **Output:** Implements the frontend architecture as defined in the plan. Provides feedback if the plan is not feasible within Next.js constraints.

### Frontend Engineer Agent
- **Input:** This skill is the primary tool for the Frontend Engineer Agent. The agent provides the specific implementation context (e.g., "create a login page component").
- **Output:** Generates the Next.js code, components, and pages as directed by the agent.

### Backend Engineer Agent
- **Input:** Consumes the API contract (OpenAPI/Swagger spec) provided by the Backend Engineer Agent. This defines the endpoints, request/response payloads, and status codes.
- **Output:** Generates client-side code that correctly calls the backend APIs. Reports any discrepancies between the contract and the actual API behavior to the Integration Tester Agent.

### Database Engineer Agent
- **Input:** No direct interaction. The Next.js skill is decoupled from the database architecture.
- **Output:** No direct output.

### Integration Tester Agent
- **Input:** Receives test cases and integration scenarios from the Integration Tester Agent.
- **Output:** Produces frontend code that is testable. Its API-calling logic is the subject of integration tests, and it must expose the necessary hooks or state for the tester agent to validate UI behavior.

## 4. Rules and Constraints
- **Framework:** MUST use Next.js 16+ with the App Router.
- **Authentication:** MUST implement client-side authentication flows using JWTs from the Better Auth service. It will not implement any auth backend logic. Tokens will be stored securely in the browser (e.g., HttpOnly cookies or local storage as per security specification).
- **Backend Interaction:** All backend communication MUST be performed via API calls to the separate FastAPI service. The skill MUST NOT attempt to connect to or query the database directly.
- **Code Generation:** The skill generates ONLY Next.js frontend code. It does not produce backend logic, API definitions, or database schemas.
- **Development Model:** MUST adhere strictly to the provided specifications and architectural plans (Spec-Driven Development). No features or components shall be created outside of the spec.
- **LLM:** All skill logic is designed for and compatible with Gemini models.

## 5. Inputs
- **Specifications:** Feature requirements, user flows, and UI mockups/wireframes.
- **API Contracts:** An OpenAPI or equivalent specification detailing all backend endpoints.
- **Authentication Rules:** Guidelines on how and when to acquire, refresh, and invalidate JWTs.

## 6. Outputs
- **UI Behavior:** Fully implemented user interface components and pages.
- **API Calls:** Client-side code for making asynchronous requests to the backend API.
- **User Flows:** Implemented end-to-end user journeys, such as registration, login, data viewing, and data submission.
- **State Management:** Client-side logic for managing application state.

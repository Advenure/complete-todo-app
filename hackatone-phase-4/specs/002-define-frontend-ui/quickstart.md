# Quickstart Guide: Frontend UI Development for Todo Application

**Date**: 2026-02-08

This guide provides the necessary steps to set up and run the frontend UI development environment for the Full-Stack Todo Application. It assumes a basic Next.js project structure is already in place.

## Prerequisites

-   Node.js (LTS version recommended, e.g., 18.x or 20.x)
-   npm or Yarn (npm preferred)
-   Git
-   A running instance of the FastAPI Backend service, providing the API endpoints as defined in `api-contracts.md`.

## Setup Instructions

### 1. Clone the Repository (if not already done)

```bash
git clone <repository_url>
cd hackatone-phase-2
```

### 2. Navigate to the Frontend Directory

Ensure you are in the `frontend/` directory where the Next.js application resides.

```bash
cd frontend
```

### 3. Install Dependencies

Install the necessary Node.js packages for frontend development:

```bash
npm install
# or
yarn install
```

### 4. Configure Environment Variables

Create a `.env.local` file in the `frontend/` directory (if it doesn't exist) and ensure it has the following variables set:

```dotenv
# .env.local
NEXT_PUBLIC_API_BASE_URL="http://localhost:8000" # Replace with your FastAPI backend URL
BETTER_AUTH_SECRET="your_secret_key_here"      # Replace with your actual Better Auth secret
```

Ensure `NEXT_PUBLIC_API_BASE_URL` points to the correct URL of your running FastAPI backend and `BETTER_AUTH_SECRET` is correctly configured for your local environment.

### 5. Run the Development Server

Start the Next.js development server:

```bash
npm run dev
# or
yarn dev
```

The application will typically be accessible at `http://localhost:3000`.

### 6. Access the Application

Open your web browser and navigate to `http://localhost:3000` to see the frontend application.

## UI Development Guidelines

-   **Code Structure**: Adhere to the `frontend/src/` structure defined in `plan.md`.
-   **Styling**: Use Tailwind CSS for all styling and ensure responsiveness.
-   **Components**: Utilize `shadcn/ui` components wherever possible for reusable UI elements (Buttons, Forms, Inputs, Modals).
-   **Icons**: Use Lucide React for all iconography.
-   **API Calls**: All API interactions should be channeled through `lib/api.ts`.
-   **Authentication**: Frontend UI components should correctly handle JWT tokens for authentication and display appropriate states (e.g., logged in/out, error messages).
-   **Accessibility**: Prioritize keyboard navigation, semantic HTML, and screen-reader friendly labels.

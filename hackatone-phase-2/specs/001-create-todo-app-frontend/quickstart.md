# Quickstart Guide: Frontend Todo Application

**Date**: 2026-02-08

This guide provides the necessary steps to set up and run the frontend development environment for the Full-Stack Todo Application.

## Prerequisites

-   Node.js (LTS version recommended)
-   npm or Yarn (npm preferred)
-   Git
-   A running instance of the FastAPI Backend service, providing the API endpoints as defined in `api-contracts.md`.

## Setup Instructions

### 1. Clone the Repository

If you haven't already, clone the project repository:

```bash
git clone <repository_url>
cd hackatone-phase-2
```

### 2. Navigate to the Frontend Directory

All frontend code resides in the `frontend/` directory.

```bash
cd frontend
```

### 3. Install Dependencies

Install the necessary Node.js packages:

```bash
npm install
# or
yarn install
```

### 4. Configure Environment Variables

Create a `.env.local` file in the `frontend/` directory based on the example (`.env.example` if available, otherwise manually create).

```dotenv
# .env.local
NEXT_PUBLIC_API_BASE_URL="http://localhost:8000" # Replace with your FastAPI backend URL
```

Ensure `NEXT_PUBLIC_API_BASE_URL` points to the correct URL of your running FastAPI backend.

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

## Development Guidelines

-   **Code Structure**: Follow the project structure defined in `plan.md`.
-   **Styling**: Use Tailwind CSS for all styling.
-   **Components**: Utilize `shadcn/ui` components wherever possible.
-   **API Calls**: All API interactions should go through `lib/api.ts`.
-   **Authentication**: Frontend handles JWT tokens for authentication. Ensure tokens are correctly stored and sent with requests.

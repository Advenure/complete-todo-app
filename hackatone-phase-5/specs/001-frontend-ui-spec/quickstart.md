# Quickstart Guide: Frontend UI for Todo App

This guide provides instructions to quickly set up and run the Frontend UI for the Todo Application.

## Prerequisites

- Node.js (v18 or higher)
- npm or Yarn
- Git
- Backend API running and accessible (refer to backend documentation for setup)
- A `.env` file in `frontend/my-app/` with `BETTER_AUTH_SECRET=` defined.

## Setup

1.  **Clone the repository**:
    ```bash
    git clone <repository-url>
    cd hackatone-phase-2
    ```
    (Assuming this monorepo structure)

2.  **Navigate to the frontend directory**:
    ```bash
    cd frontend/my-app
    ```

3.  **Install dependencies**:
    ```bash
    npm install # or yarn install
    ```

4.  **Configure environment variables**:
    Create a `.env` file in the `frontend/my-app` directory if it doesn't exist, and add the `BETTER_AUTH_SECRET` (obtained from Better Auth setup or backend configuration).
    ```
    BETTER_AUTH_SECRET=<your_auth_secret_here>
    NEXT_PUBLIC_API_BASE_URL=<your_backend_api_url_here>
    ```
    *Note: Replace `<your_auth_secret_here>` and `<your_backend_api_url_here>` with actual values.*

## Running the Application

To start the development server:

```bash
npm run dev # or yarn dev
```

The application should now be running at `http://localhost:3000` (or another port if configured).

## Running Tests

To run the unit and component tests (using Jest and React Testing Library):

```bash
npm test # or yarn test
```

## Folder Structure

The core UI code resides in `frontend/my-app/src/` with the following structure:

```
frontend/my-app/src/
├── app/
│   ├── layout.tsx
│   ├── page.tsx (Dashboard/Home)
│   ├── login/
│   │   └── page.tsx
│   └── signup/
│       └── page.tsx
├── components/
│   ├── Header.tsx
│   ├── Footer.tsx
│   ├── TaskCard.tsx
│   ├── TaskModal.tsx
│   └── Filters.tsx
├── styles/
│   ├── globals.css
│   └── theme.css
├── lib/
│   └── api.ts
└── .env
```

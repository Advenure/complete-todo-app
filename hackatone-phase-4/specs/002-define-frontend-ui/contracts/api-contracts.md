# API Contracts (UI Perspective): Frontend Todo Application

**Date**: 2026-02-08

This document outlines the expected API contracts for the Frontend UI to interact with the FastAPI backend. All requests to authenticated endpoints will require a JWT token in the `Authorization: Bearer <token>` header, managed by the frontend's authentication flow.

## Authentication Endpoints (Better Auth Integration)

The UI will primarily interact with these endpoints to manage user sessions.

### 1. User Signup (UI Triggered)

-   **Endpoint**: `POST /auth/signup`
-   **Request Body (UI provided)**:
    ```json
    {
        "name": "string",
        "email": "string (email format)",
        "password": "string (min 8 chars)"
    }
    ```
-   **Response (UI Expected - Success)**:
    -   `Status`: `201 Created`
    -   `Body`: Frontend expects confirmation and potentially user details for redirection.
        ```json
        {
            "message": "User registered successfully",
            "user_id": "string (UUID)"
        }
        ```
-   **Response (UI Expected - Error)**:
    -   `Status`: `400 Bad Request` (e.g., validation failed)
    -   `Status`: `409 Conflict` (e.g., email already registered)
    -   `Body`: Frontend expects an error message to display to the user.
        ```json
        {
            "detail": "string (error message)"
        }
        ```

### 2. User Login (UI Triggered)

-   **Endpoint**: `POST /auth/login`
-   **Request Body (UI provided)**:
    ```json
    {
        "email": "string (email format)",
        "password": "string"
    }
    ```
-   **Response (UI Expected - Success)**:
    -   `Status`: `200 OK`
    -   `Body`: Frontend expects the JWT token and user identification to establish a session.
        ```json
        {
            "access_token": "string (JWT)",
            "token_type": "bearer",
            "user_id": "string (UUID)",
            "user_name": "string",
            "user_email": "string"
        }
        ```
-   **Response (UI Expected - Error)**:
    -   `Status`: `401 Unauthorized` (e.g., invalid credentials)
    -   `Status`: `400 Bad Request` (e.g., validation failed)
    -   `Body`: Frontend expects an error message to display.
        ```json
        {
            "detail": "string (error message)"
        }
        ```

## Todo Management Endpoints (UI Interaction)

All UI interactions for tasks will use these API endpoints, with `user_id` implicitly handled by the backend from the JWT.

### 1. Get All Tasks for User (UI Triggered)

-   **Endpoint**: `GET /api/tasks`
-   **Request Headers**: `Authorization: Bearer <token>`
-   **Response (UI Expected - Success)**:
    -   `Status`: `200 OK`
    -   `Body`: Array of task objects to display in the UI.
        ```json
        [
            {
                "id": "string (UUID)",
                "title": "string",
                "status": "string (e.g., 'pending', 'completed')"
            },
            ...
        ]
        ```
-   **Response (UI Expected - Error)**:
    -   `Status`: `401 Unauthorized` (UI should redirect to login)
    -   `Status`: `500 Internal Server Error` (UI should display a generic error)

### 2. Create a New Task (UI Triggered)

-   **Endpoint**: `POST /api/tasks`
-   **Request Headers**: `Authorization: Bearer <token>`
-   **Request Body (UI provided)**:
    ```json
    {
        "title": "string"
    }
    ```
-   **Response (UI Expected - Success)**:
    -   `Status`: `201 Created`
    -   `Body`: The newly created task object, to be added to the UI list.
        ```json
        {
            "id": "string (UUID)",
            "title": "string",
            "status": "string (e.g., 'pending')"
        }
        ```
-   **Response (UI Expected - Error)**:
    -   `Status`: `400 Bad Request` (UI should display validation message)
    -   `Status`: `401 Unauthorized` (UI should redirect to login)

### 3. Update a Task Title (UI Triggered)

-   **Endpoint**: `PUT /api/tasks/{task_id}`
-   **Request Headers**: `Authorization: Bearer <token>`
-   **Path Parameters**: `task_id` (from UI selected task)
-   **Request Body (UI provided)**:
    ```json
    {
        "title": "string"
    }
    ```
-   **Response (UI Expected - Success)**:
    -   `Status`: `200 OK`
    -   `Body`: The updated task object, to refresh the UI.
        ```json
        {
            "id": "string (UUID)",
            "title": "string",
            "status": "string (e.g., 'pending', 'completed')"
        }
        ```
-   **Response (UI Expected - Error)**:
    -   `Status`: `400 Bad Request`
    -   `Status`: `401 Unauthorized`
    -   `Status`: `404 Not Found`

### 4. Delete a Task (UI Triggered)

-   **Endpoint**: `DELETE /api/tasks/{task_id}`
-   **Request Headers**: `Authorization: Bearer <token>`
-   **Path Parameters**: `task_id` (from UI selected task)
-   **Response (UI Expected - Success)**:
    -   `Status`: `204 No Content`
    -   `Body`: (empty) UI should remove the task from its list.
-   **Response (UI Expected - Error)**:
    -   `Status`: `401 Unauthorized`
    -   `Status`: `404 Not Found`

### 5. Mark Task as Complete/Incomplete (UI Triggered)

-   **Endpoint**: `PATCH /api/tasks/{task_id}/complete`
-   **Request Headers**: `Authorization: Bearer <token>`
-   **Path Parameters**: `task_id` (from UI selected task)
-   **Request Body (UI provided)**:
    ```json
    {
        "completed": "boolean"
    }
    ```
-   **Response (UI Expected - Success)**:
    -   `Status`: `200 OK`
    -   `Body`: The updated task object, to reflect new status in UI.
        ```json
        {
            "id": "string (UUID)",
            "title": "string",
            "status": "string (e.g., 'completed')"
        }
        ```
-   **Response (UI Expected - Error)**:
    -   `Status`: `400 Bad Request`
    -   `Status`: `401 Unauthorized`
    -   `Status`: `404 Not Found`

# API Contracts: Frontend Todo Application

**Date**: 2026-02-08

This document outlines the expected API contracts for the frontend to interact with the FastAPI backend. All requests will require a JWT token in the `Authorization: Bearer <token>` header for authenticated endpoints.

## Authentication Endpoints (Better Auth Integration)

These are conceptual endpoints for authentication, assuming the "Better Auth" service manages the actual user creation and token issuance. The frontend will interact with a proxy endpoint on the FastAPI backend or directly with Better Auth if its API is exposed.

### 1. User Signup

-   **Endpoint**: `POST /auth/signup` (assuming a backend proxy)
-   **Request Body**:
    ```json
    {
        "name": "string",
        "email": "string (email format)",
        "password": "string (min 8 chars)"
    }
    ```
-   **Response (Success)**:
    -   `Status`: `201 Created`
    -   `Body`: (Backend might return user details or a success message. Frontend expects a successful registration confirmation.)
        ```json
        {
            "message": "User registered successfully",
            "user_id": "string (UUID)"
        }
        ```
-   **Response (Error)**:
    -   `Status`: `400 Bad Request` (e.g., validation failed)
    -   `Status`: `409 Conflict` (e.g., email already registered)
    -   `Body`:
        ```json
        {
            "detail": "string (error message)"
        }
        ```

### 2. User Login

-   **Endpoint**: `POST /auth/login` (assuming a backend proxy)
-   **Request Body**:
    ```json
    {
        "email": "string (email format)",
        "password": "string"
    }
    ```
-   **Response (Success)**:
    -   `Status`: `200 OK`
    -   `Body`: Contains the JWT token and potentially user info.
        ```json
        {
            "access_token": "string (JWT)",
            "token_type": "bearer",
            "user_id": "string (UUID)",
            "user_name": "string",
            "user_email": "string"
        }
        ```
-   **Response (Error)**:
    -   `Status`: `401 Unauthorized` (e.g., invalid credentials)
    -   `Status`: `400 Bad Request` (e.g., validation failed)
    -   `Body`:
        ```json
        {
            "detail": "string (error message)"
        }
        ```

## Todo Management Endpoints

All endpoints assume the user ID is implicitly derived from the JWT in the backend. The `{user_id}` in the spec indicates user isolation, not necessarily a path parameter passed by the frontend.

### 1. Get All Tasks for User

-   **Endpoint**: `GET /api/tasks` (User ID derived from JWT)
-   **Request Headers**: `Authorization: Bearer <token>`
-   **Response (Success)**:
    -   `Status`: `200 OK`
    -   `Body`: Array of task objects.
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
-   **Response (Error)**:
    -   `Status`: `401 Unauthorized`
    -   `Status`: `500 Internal Server Error`

### 2. Create a New Task

-   **Endpoint**: `POST /api/tasks`
-   **Request Headers**: `Authorization: Bearer <token>`
-   **Request Body**:
    ```json
    {
        "title": "string"
    }
    ```
-   **Response (Success)**:
    -   `Status`: `201 Created`
    -   `Body`: The newly created task object with its ID.
        ```json
        {
            "id": "string (UUID)",
            "title": "string",
            "status": "string (e.g., 'pending')"
        }
        ```
-   **Response (Error)**:
    -   `Status`: `400 Bad Request` (e.g., validation failed)
    -   `Status`: `401 Unauthorized`

### 3. Update a Task (Title)

-   **Endpoint**: `PUT /api/tasks/{task_id}`
-   **Request Headers**: `Authorization: Bearer <token>`
-   **Path Parameters**:
    -   `task_id`: string (UUID of the task to update)
-   **Request Body**:
    ```json
    {
        "title": "string"
    }
    ```
-   **Response (Success)**:
    -   `Status`: `200 OK`
    -   `Body`: The updated task object.
        ```json
        {
            "id": "string (UUID)",
            "title": "string",
            "status": "string (e.g., 'pending', 'completed')"
        }
        ```
-   **Response (Error)**:
    -   `Status`: `400 Bad Request` (e.g., validation failed)
    -   `Status`: `401 Unauthorized`
    -   `Status`: `404 Not Found` (if `task_id` does not exist or not owned by user)

### 4. Delete a Task

-   **Endpoint**: `DELETE /api/tasks/{task_id}`
-   **Request Headers**: `Authorization: Bearer <token>`
-   **Path Parameters**:
    -   `task_id`: string (UUID of the task to delete)
-   **Response (Success)**:
    -   `Status`: `204 No Content`
    -   `Body`: (empty)
-   **Response (Error)**:
    -   `Status`: `401 Unauthorized`
    -   `Status`: `404 Not Found` (if `task_id` does not exist or not owned by user)

### 5. Mark Task as Complete/Incomplete

-   **Endpoint**: `PATCH /api/tasks/{task_id}/complete`
-   **Request Headers**: `Authorization: Bearer <token>`
-   **Path Parameters**:
    -   `task_id`: string (UUID of the task to update)
-   **Request Body**:
    ```json
    {
        "completed": "boolean"
    }
    ```
-   **Response (Success)**:
    -   `Status`: `200 OK`
    -   `Body`: The updated task object.
        ```json
        {
            "id": "string (UUID)",
            "title": "string",
            "status": "string (e.g., 'completed')"
        }
        ```
-   **Response (Error)**:
    -   `Status`: `400 Bad Request` (e.g., validation failed)
    -   `Status`: `401 Unauthorized`
    -   `Status`: `404 Not Found` (if `task_id` does not exist or not owned by user)

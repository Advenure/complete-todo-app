# Data Model: Frontend Todo Application

**Date**: 2026-02-08

## Entities

### User

Represents an authenticated user of the Todo application.

-   **Attributes**:
    -   `id`: String (Unique identifier, provided by backend after authentication)
    -   `name`: String (User's display name, provided during signup)
    -   `email`: String (Unique email address, used for login and signup)
    -   `password`: String (For signup/login forms, never stored in frontend state)
-   **Relationships**:
    -   One-to-many with `Task` (a user can have multiple tasks)
-   **Validation Rules (Client-side)**:
    -   `name`: Required, string.
    -   `email`: Required, valid email format.
    -   `password`: Required, minimum 8 characters.

### Task

Represents a single todo item belonging to a user.

-   **Attributes**:
    -   `id`: String (Unique identifier, provided by backend)
    -   `title`: String (Description of the task)
    -   `status`: String (Current status, e.g., "pending", "completed")
-   **Relationships**:
    -   Many-to-one with `User` (a task belongs to one user)
-   **Validation Rules (Client-side)**:
    -   `title`: Required, string, non-empty.
    -   `status`: Must be one of "pending" or "completed".

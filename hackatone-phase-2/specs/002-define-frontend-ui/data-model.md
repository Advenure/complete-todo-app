# Data Model (UI Perspective): Frontend Todo Application

**Date**: 2026-02-08

This document describes the data entities as they are presented and manipulated within the Frontend UI. These entities directly map to or are derived from the backend data model but focus on the UI's interaction with them.

## Entities

### User (UI Representation)

Represents the authenticated user for display purposes and form interactions.

-   **Attributes**:
    -   `name`: String (User's display name, used in forms like signup).
    -   `email`: String (User's email, used in login/signup forms).
    -   `password`: String (Temporary input for login/signup forms, never persisted in UI state).
-   **Interactions**:
    -   Input via Login and Signup forms.
    -   Display of user-related information (e.g., in a welcome message).
-   **Validation Rules (Client-side)**:
    -   `name`: Required.
    -   `email`: Required, valid email format.
    -   `password`: Required, minimum 8 characters.

### Task (UI Representation)

Represents a single todo item displayed and managed within the UI.

-   **Attributes**:
    -   `id`: String (Unique identifier, typically a UUID, received from backend).
    -   `title`: String (The description of the task).
    -   `status`: 'pending' | 'completed' (Current state of the task).
-   **Interactions**:
    -   Display in `TaskCard` components.
    -   Toggled for completion.
    -   Edited via modal/inline.
    -   Deleted via button.
    -   Filtered by status.
-   **Validation Rules (Client-side)**:
    -   `title`: Required, non-empty string.
    -   `status`: Must be one of the defined statuses ('pending', 'completed').

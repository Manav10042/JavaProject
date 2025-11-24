# System Design Document

## 1. Introduction
The Task Manager application is a standalone Java console application designed to manage users and tasks. This document outlines the architectural decisions, component design, and data flow of the system.

## 2. Architectural Pattern
The application follows a **Layered Architecture**, separating concerns into distinct layers:

1.  **Presentation Layer (`Main.java`)**:
    -   Handles user interaction via the console.
    -   Accepts input and displays output.
    -   Delegates business operations to the Service Layer.

2.  **Service Layer (`service/`)**:
    -   Contains the business logic.
    -   **UserService**: Manages user creation and retrieval.
    -   **TaskService**: Manages task lifecycle (creation, listing, updates).
    -   **ReportService**: Aggregates data to generate insights.
    -   Acts as a bridge between the Presentation Layer and the Data Access mechanism.

3.  **Data Access / Utility Layer (`util/`)**:
    -   **FileStorage**: Handles low-level file I/O operations (reading and writing lines).
    -   **InputValidator**: Provides static methods to validate user input.

4.  **Model Layer (`model/`)**:
    -   Represents the core entities of the domain (`User`, `Task`, `TaskStatus`).
    -   These are POJOs (Plain Old Java Objects) that carry data across layers.

## 3. Component Design

### 3.1 Entities
-   **User**: Represents a system user.
    -   Attributes: `id` (String), `username` (String), `email` (String).
-   **Task**: Represents a unit of work.
    -   Attributes: `id` (String), `title` (String), `description` (String), `assignedUserId` (String), `status` (TaskStatus).
-   **TaskStatus**: Enum defining the lifecycle states: `PENDING`, `IN_PROGRESS`, `COMPLETED`.

### 3.2 Services
-   **UserService**:
    -   `addUser()`: Generates ID, creates User object, persists to file.
    -   `getAllUsers()`: Reads all lines from file, parses them into User objects.
-   **TaskService**:
    -   `addTask()`: Generates ID, creates Task object with default PENDING status, persists.
    -   `updateTaskStatus()`: Locates task by ID, updates status, rewrites the entire file to reflect changes.
-   **ReportService**:
    -   Uses `TaskService` to fetch all tasks.
    -   Calculates counts grouped by `TaskStatus`.

### 3.3 Persistence Strategy
The system uses a flat-file database approach for simplicity and portability.
-   **Format**: Comma-Separated Values (custom delimiter handling if needed, currently simple CSV).
-   **Location**: `data/` directory relative to the application root.
-   **Concurrency**: The application is single-threaded; file locking is not implemented.

## 4. Data Flow

### Scenario: Adding a Task
1.  **User** selects "Add Task" in the Console UI (`Main`).
2.  **Main** prompts for Title, Description, and User ID.
3.  **Main** calls `InputValidator` to ensure fields are not empty.
4.  **Main** calls `taskService.addTask(title, desc, userId)`.
5.  **TaskService** reads existing tasks to determine the new ID (auto-increment logic).
6.  **TaskService** creates a `Task` object.
7.  **TaskService** converts the object to a String (CSV format).
8.  **TaskService** calls `FileStorage.appendLine()`.
9.  **FileStorage** opens `data/tasks.txt` and appends the line.
10. Control returns to **Main**, which displays a success message.

## 5. Error Handling
-   **TaskManagerException**: A custom checked exception wrapper. All low-level IO exceptions are caught and re-thrown as `TaskManagerException` with user-friendly messages.
-   The UI layer (`Main`) catches these exceptions and displays the error message to the user without crashing the application.

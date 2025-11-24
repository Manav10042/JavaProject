# UML Diagrams

## Class Diagram

The following diagram illustrates the relationships between the classes in the Task Manager application.

```mermaid
classDiagram
    class Main {
        -UserService userService
        -TaskService taskService
        -ReportService reportService
        -Scanner scanner
        +main(args: String[])
        -addUser()
        -listUsers()
        -addTask()
        -listTasks()
        -updateTaskStatus()
        -generateReport()
    }

    class User {
        -String id
        -String username
        -String email
        +getId()
        +getUsername()
        +getEmail()
        +toString()
        +fromString(line)
    }

    class Task {
        -String id
        -String title
        -String description
        -String assignedUserId
        -TaskStatus status
        +getId()
        +getTitle()
        +getDescription()
        +getAssignedUserId()
        +getStatus()
        +setStatus(status)
        +toString()
        +fromString(line)
    }

    class TaskStatus {
        <<enumeration>>
        PENDING
        IN_PROGRESS
        COMPLETED
    }

    class UserService {
        -String FILE_PATH
        +addUser(username, email)
        +getAllUsers() List~User~
        +getUserById(id) Optional~User~
    }

    class TaskService {
        -String FILE_PATH
        +addTask(title, description, userId)
        +getAllTasks() List~Task~
        +updateTaskStatus(taskId, status)
        +getTasksByUserId(userId) List~Task~
    }

    class ReportService {
        -TaskService taskService
        +generateTaskStatusReport() String
    }

    class FileStorage {
        +readLines(filePath) List~String~
        +writeLines(filePath, lines)
        +appendLine(filePath, line)
    }

    class InputValidator {
        +isValidString(input) boolean
        +isValidEmail(email) boolean
    }

    Main --> UserService
    Main --> TaskService
    Main --> ReportService
    ReportService --> TaskService
    UserService ..> User : Creates/Retrieves
    TaskService ..> Task : Creates/Retrieves
    TaskService ..> FileStorage : Uses
    UserService ..> FileStorage : Uses
    Task *-- TaskStatus
```

## Sequence Diagram: Add Task

This diagram shows the flow of execution when a user adds a new task.

```mermaid
sequenceDiagram
    actor User
    participant Main
    participant InputValidator
    participant TaskService
    participant FileStorage

    User->>Main: Select "Add Task"
    Main->>User: Prompt for Title, Description, UserID
    User->>Main: Enters Data
    Main->>InputValidator: isValidString(title)
    InputValidator-->>Main: true
    Main->>TaskService: addTask(title, desc, userId)
    activate TaskService
    TaskService->>TaskService: getAllTasks()
    TaskService->>FileStorage: readLines(tasks.txt)
    FileStorage-->>TaskService: List<String>
    TaskService->>TaskService: Generate New ID
    TaskService->>TaskService: Create Task Object
    TaskService->>FileStorage: appendLine(tasks.txt, taskString)
    FileStorage-->>TaskService: Success
    TaskService-->>Main: Success
    deactivate TaskService
    Main->>User: "Task added successfully"
```

## Sequence Diagram: Update Task Status

This diagram shows the flow for updating a task's status.

```mermaid
sequenceDiagram
    actor User
    participant Main
    participant TaskService
    participant FileStorage

    User->>Main: Select "Update Task Status"
    Main->>User: Prompt for Task ID
    User->>Main: Enters Task ID
    Main->>User: Prompt for New Status
    User->>Main: Selects Status (e.g., COMPLETED)
    Main->>TaskService: updateTaskStatus(taskId, COMPLETED)
    activate TaskService
    TaskService->>FileStorage: readLines(tasks.txt)
    FileStorage-->>TaskService: List<String>
    loop For each line
        TaskService->>TaskService: Parse Task
        alt ID matches
            TaskService->>TaskService: Update Status
        end
    end
    TaskService->>FileStorage: writeLines(tasks.txt, updatedLines)
    FileStorage-->>TaskService: Success
    TaskService-->>Main: Success
    deactivate TaskService
    Main->>User: "Task status updated"
```

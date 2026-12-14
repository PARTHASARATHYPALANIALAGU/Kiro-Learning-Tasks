# Requirements Document

## Introduction

This document specifies the requirements for migrating TasKiro from a client-side prototype to a full-stack application with multi-user authentication, persistent data storage, and modern build tooling. The migration must preserve all existing features and visual design while adding user authentication, data isolation, and transitioning from CDN-based vanilla JavaScript to a Bun-powered React application with server-side API.

## Glossary

- **TasKiro_System**: The complete task management application including client, server, and database components
- **Authentication_System**: The subsystem responsible for user registration, login, and session management
- **Task_Manager**: The subsystem responsible for creating, reading, updating, and deleting tasks
- **Project_Manager**: The subsystem responsible for organizing tasks into projects with kanban boards
- **Calendar_View**: The subsystem that displays tasks organized by due date in calendar format
- **Client_Application**: The React-based frontend running in the user's browser
- **API_Server**: The ElysiaJS-based backend that processes requests and manages data persistence
- **Database**: The SQLite database storing user accounts, tasks, projects, and subtasks
- **User**: An authenticated individual with a registered account
- **Task**: A work item with title, description, priority, due date, completion status, and optional subtasks
- **Subtask**: A child work item belonging to a parent task with title and completion status
- **Project**: A collection of related tasks with a name and color identifier
- **JWT_Token**: JSON Web Token used for maintaining authenticated sessions
- **Session**: An authenticated user session maintained via JWT stored in localStorage

## Requirements

### Requirement 1: User Registration

**User Story:** As a new user, I want to register with email/username and password, so that I can create a personal account and access the application.

#### Acceptance Criteria

1. THE Authentication_System SHALL provide a public registration endpoint accepting email, username, and password
2. WHEN a user submits registration with valid credentials, THE Authentication_System SHALL create a new user account in the Database
3. WHEN a user submits registration with an already-registered email, THE Authentication_System SHALL reject the request and return an error message indicating the email is already in use
4. WHEN a user submits registration with an already-registered username, THE Authentication_System SHALL reject the request and return an error message indicating the username is already in use
5. THE Authentication_System SHALL validate that the password contains at least 8 characters
6. THE Authentication_System SHALL hash passwords before storing them in the Database
7. WHEN registration succeeds, THE Authentication_System SHALL return a JWT_Token valid for session authentication

### Requirement 2: User Authentication

**User Story:** As a registered user, I want to log in with my credentials, so that I can access my tasks and projects.

#### Acceptance Criteria

1. THE Authentication_System SHALL provide a login endpoint accepting username or email and password
2. WHEN a user submits valid credentials, THE Authentication_System SHALL return a JWT_Token containing the user identifier
3. WHEN a user submits invalid credentials, THE Authentication_System SHALL reject the request and return an error message indicating authentication failure
4. THE JWT_Token SHALL expire after 7 days from issuance
5. THE Client_Application SHALL store the JWT_Token in localStorage upon successful login
6. WHEN a JWT_Token expires, THE Client_Application SHALL redirect the user to the login page

### Requirement 3: Session Management

**User Story:** As an authenticated user, I want my session to persist across page refreshes, so that I do not need to log in repeatedly.

#### Acceptance Criteria

1. THE Client_Application SHALL include the JWT_Token in the Authorization header for all authenticated API requests
2. WHEN the Client_Application loads, THE Client_Application SHALL verify the JWT_Token is present in localStorage
3. IF no valid JWT_Token is present in localStorage, THEN THE Client_Application SHALL redirect the user to the login page
4. THE API_Server SHALL validate the JWT_Token signature and expiration for all protected endpoints
5. IF the JWT_Token is invalid or expired, THEN THE API_Server SHALL return a 401 Unauthorized response
6. THE Client_Application SHALL provide a logout action that removes the JWT_Token from localStorage

### Requirement 4: Data Isolation

**User Story:** As a user, I want my tasks and projects to be private, so that other users cannot view or modify my data.

#### Acceptance Criteria

1. THE Database SHALL associate each task with a user identifier
2. THE Database SHALL associate each project with a user identifier
3. WHEN a user requests tasks, THE API_Server SHALL return only tasks belonging to that user
4. WHEN a user requests projects, THE API_Server SHALL return only projects belonging to that user
5. WHEN a user attempts to access a task not owned by them, THE API_Server SHALL reject the request and return a 403 Forbidden response
6. WHEN a user attempts to access a project not owned by them, THE API_Server SHALL reject the request and return a 403 Forbidden response

### Requirement 5: Task Creation

**User Story:** As a user, I want to create tasks with title, description, priority, and due date, so that I can organize my work.

#### Acceptance Criteria

1. THE Task_Manager SHALL provide an endpoint for creating tasks
2. WHEN a user creates a task, THE Task_Manager SHALL require a title with at least 1 character
3. THE Task_Manager SHALL accept optional description, priority, due date, and project assignment fields
4. THE Task_Manager SHALL default priority to medium when not specified
5. THE Task_Manager SHALL store the new task in the Database with the user identifier
6. WHEN task creation succeeds, THE Task_Manager SHALL return the created task with a unique identifier
7. THE Client_Application SHALL display a success toast notification after creating a task

### Requirement 6: Task Retrieval

**User Story:** As a user, I want to view all my tasks, so that I can see what work I need to complete.

#### Acceptance Criteria

1. THE Task_Manager SHALL provide an endpoint for retrieving all tasks belonging to the authenticated user
2. THE Task_Manager SHALL return tasks with all fields including identifier, title, description, priority, due date, project assignment, completion status, and subtasks
3. THE Task_Manager SHALL support filtering by completion status (all, pending, done, overdue)
4. THE Task_Manager SHALL support filtering by priority (high, medium, low)
5. THE Task_Manager SHALL support filtering by project identifier
6. WHEN a task has a due date before the current date and is not completed, THE Task_Manager SHALL classify it as overdue

### Requirement 7: Task Updates

**User Story:** As a user, I want to edit task details, so that I can update information as work progresses.

#### Acceptance Criteria

1. THE Task_Manager SHALL provide an endpoint for updating tasks
2. THE Task_Manager SHALL allow updating title, description, priority, due date, project assignment, and completion status
3. WHEN a user updates a task, THE Task_Manager SHALL validate the user owns the task
4. WHEN task update succeeds, THE Task_Manager SHALL return the updated task data
5. THE Client_Application SHALL display a success toast notification after updating a task

### Requirement 8: Task Deletion

**User Story:** As a user, I want to delete tasks I no longer need, so that I can keep my task list clean.

#### Acceptance Criteria

1. THE Task_Manager SHALL provide an endpoint for deleting tasks
2. WHEN a user deletes a task, THE Task_Manager SHALL validate the user owns the task
3. WHEN a task is deleted, THE Task_Manager SHALL also delete all associated subtasks from the Database
4. THE Client_Application SHALL display a confirmation modal before deleting a task
5. THE Client_Application SHALL display a success toast notification after deleting a task

### Requirement 9: Task Completion Toggle

**User Story:** As a user, I want to mark tasks as complete or incomplete, so that I can track my progress.

#### Acceptance Criteria

1. THE Task_Manager SHALL provide an endpoint for toggling task completion status
2. WHEN a user toggles a task, THE Task_Manager SHALL invert the current completion status
3. WHEN task toggle succeeds, THE Task_Manager SHALL return the updated completion status
4. THE Client_Application SHALL update the task display immediately without page reload

### Requirement 10: Subtask Management

**User Story:** As a user, I want to add subtasks to break down complex tasks, so that I can track granular progress.

#### Acceptance Criteria

1. THE Task_Manager SHALL provide endpoints for creating, updating, and deleting subtasks
2. THE Database SHALL associate each subtask with a parent task identifier
3. WHEN a user creates a subtask, THE Task_Manager SHALL require a title with at least 1 character
4. THE Task_Manager SHALL store subtasks with a unique identifier, title, and completion status
5. WHEN a user requests task details, THE Task_Manager SHALL include all associated subtasks
6. WHEN a user deletes a subtask, THE Task_Manager SHALL validate the user owns the parent task
7. THE Client_Application SHALL display subtask progress as completed count over total count

### Requirement 11: Project Creation

**User Story:** As a user, I want to create projects with names and colors, so that I can organize related tasks.

#### Acceptance Criteria

1. THE Project_Manager SHALL provide an endpoint for creating projects
2. WHEN a user creates a project, THE Project_Manager SHALL require a name with at least 1 character
3. THE Project_Manager SHALL accept a color identifier from the set: indigo, violet, rose, amber, emerald, sky, pink
4. THE Project_Manager SHALL default color to indigo when not specified
5. THE Project_Manager SHALL store the new project in the Database with the user identifier
6. WHEN project creation succeeds, THE Project_Manager SHALL return the created project with a unique identifier

### Requirement 12: Project Retrieval

**User Story:** As a user, I want to view all my projects, so that I can see how tasks are organized.

#### Acceptance Criteria

1. THE Project_Manager SHALL provide an endpoint for retrieving all projects belonging to the authenticated user
2. THE Project_Manager SHALL return projects with identifier, name, and color fields
3. WHEN a user requests a specific project, THE Project_Manager SHALL include all associated tasks in the response

### Requirement 13: Project Deletion

**User Story:** As a user, I want to delete projects I no longer need, so that I can keep my workspace organized.

#### Acceptance Criteria

1. THE Project_Manager SHALL provide an endpoint for deleting projects
2. WHEN a user deletes a project, THE Project_Manager SHALL validate the user owns the project
3. WHEN a project is deleted, THE Project_Manager SHALL unassign all tasks from that project by setting their project field to null
4. THE Project_Manager SHALL NOT delete tasks when their project is deleted
5. THE Client_Application SHALL display a confirmation dialog before deleting a project

### Requirement 14: Dashboard Statistics

**User Story:** As a user, I want to see summary statistics on my dashboard, so that I can quickly assess my workload.

#### Acceptance Criteria

1. THE Client_Application SHALL display total task count
2. THE Client_Application SHALL display count of tasks with completion status false
3. THE Client_Application SHALL display count of tasks with completion status true
4. THE Client_Application SHALL display count of overdue tasks (due date before current date and completion status false)
5. THE Client_Application SHALL display count of tasks by priority (high, medium, low)
6. THE Client_Application SHALL display completion percentage calculated as completed tasks divided by total tasks times 100
7. THE Client_Application SHALL update statistics immediately when task data changes

### Requirement 15: Recent Tasks Display

**User Story:** As a user, I want to see recent tasks on my dashboard, so that I can quickly access current work.

#### Acceptance Criteria

1. THE Client_Application SHALL display the 6 most recently created tasks on the dashboard
2. THE Client_Application SHALL sort tasks by identifier in descending order to show newest first
3. THE Client_Application SHALL display task title, priority, due date, project assignment, and completion status for each task

### Requirement 16: Task Search

**User Story:** As a user, I want to search my tasks by title or description, so that I can quickly find specific tasks.

#### Acceptance Criteria

1. THE Client_Application SHALL provide a global search input field in the top navigation
2. WHEN a user types in the search field, THE Client_Application SHALL filter tasks by case-insensitive substring match on title or description
3. THE Client_Application SHALL display search results in a dedicated results section
4. THE Client_Application SHALL update search results as the user types
5. WHEN the search field is empty, THE Client_Application SHALL hide the search results section

### Requirement 17: Calendar View

**User Story:** As a user, I want to view tasks in a calendar format, so that I can see what is due on specific dates.

#### Acceptance Criteria

1. THE Calendar_View SHALL display a month grid with 7 columns for days of the week
2. THE Calendar_View SHALL highlight the current date
3. THE Calendar_View SHALL display a visual indicator on dates that have tasks with matching due dates
4. WHEN a user clicks a date, THE Calendar_View SHALL display all tasks with due date matching that date
5. THE Calendar_View SHALL provide navigation controls to move between months
6. THE Calendar_View SHALL display month and year in the header

### Requirement 18: Kanban Board Display

**User Story:** As a user, I want to view projects as kanban boards, so that I can visualize task organization.

#### Acceptance Criteria

1. THE Client_Application SHALL display each project as a vertical column in the projects view
2. THE Client_Application SHALL display project name, color indicator, and task count in the column header
3. THE Client_Application SHALL display all tasks assigned to the project within the column
4. THE Client_Application SHALL calculate and display project completion percentage
5. THE Client_Application SHALL render a progress bar showing the ratio of completed tasks to total tasks
6. THE Client_Application SHALL display a message when a project has zero tasks

### Requirement 19: Settings Management

**User Story:** As a user, I want to update my display name and email, so that I can keep my profile current.

#### Acceptance Criteria

1. THE API_Server SHALL provide an endpoint for updating user profile information
2. THE API_Server SHALL allow updating display name and email fields
3. WHEN a user updates their email, THE API_Server SHALL validate the new email is not already registered by another user
4. THE Client_Application SHALL display current user information in the settings modal
5. THE Client_Application SHALL display a success toast notification after saving settings

### Requirement 20: Technology Stack Migration

**User Story:** As a developer, I want to migrate from CDN-based libraries to a modern build system, so that the application has improved performance and maintainability.

#### Acceptance Criteria

1. THE TasKiro_System SHALL use Bun as the runtime and build tool
2. THE Client_Application SHALL use React 18 or later for UI components
3. THE Client_Application SHALL use shadcn/ui component library for consistent UI patterns
4. THE Client_Application SHALL use Tailwind CSS v4 for styling
5. THE Client_Application SHALL use lucide-react for icon rendering
6. THE API_Server SHALL use ElysiaJS framework for request handling
7. THE Database SHALL use SQLite for data persistence
8. THE TasKiro_System SHALL organize code in src directory with client, server, and shared subdirectories

### Requirement 21: Multi-Page Routing

**User Story:** As a user, I want distinct pages for different views, so that I can bookmark and share specific sections of the application.

#### Acceptance Criteria

1. THE API_Server SHALL serve separate HTML files for each route
2. THE TasKiro_System SHALL provide routes for dashboard, tasks, projects, calendar, and authentication pages
3. THE Client_Application SHALL preserve the visual appearance and functionality of the prototype for all views
4. WHEN a user navigates between routes, THE Client_Application SHALL update the browser URL
5. THE Client_Application SHALL display the appropriate page title and subtitle for each route

### Requirement 22: Visual Design Preservation

**User Story:** As a user, I want the application to look and function exactly like the prototype, so that I have a familiar experience.

#### Acceptance Criteria

1. THE Client_Application SHALL preserve all colors, spacing, border radius, and shadow values from the prototype
2. THE Client_Application SHALL preserve all icon placements and sizes from the prototype
3. THE Client_Application SHALL preserve modal layouts and animations from the prototype
4. THE Client_Application SHALL preserve toast notification styling and positioning from the prototype
5. THE Client_Application SHALL preserve task row layouts including priority indicators, badges, and action buttons from the prototype
6. THE Client_Application SHALL preserve the sidebar layout, logo placement, and navigation structure from the prototype
7. THE Client_Application SHALL preserve hover states and transitions from the prototype

### Requirement 23: API Error Handling

**User Story:** As a user, I want clear feedback when operations fail, so that I understand what went wrong.

#### Acceptance Criteria

1. WHEN the API_Server encounters an error, THE API_Server SHALL return an appropriate HTTP status code
2. WHEN the API_Server encounters an error, THE API_Server SHALL return a JSON response containing an error message
3. THE Client_Application SHALL display error messages in toast notifications
4. WHEN a network request fails, THE Client_Application SHALL display a generic error message indicating connection failure
5. WHEN authentication fails, THE Client_Application SHALL redirect to the login page and display an error message

### Requirement 24: Data Persistence

**User Story:** As a user, I want my tasks and projects to be saved permanently, so that I do not lose my work.

#### Acceptance Criteria

1. THE Database SHALL persist all tasks, subtasks, projects, and user accounts to disk
2. THE Database SHALL use foreign key constraints to maintain referential integrity between tasks and projects
3. THE Database SHALL use foreign key constraints to maintain referential integrity between subtasks and tasks
4. THE Database SHALL use foreign key constraints to maintain referential integrity between tasks/projects and users
5. WHEN the API_Server starts, THE API_Server SHALL initialize the Database schema if it does not exist

### Requirement 25: Quick Add Feature

**User Story:** As a user, I want a quick add form on the dashboard, so that I can create tasks without opening the full modal.

#### Acceptance Criteria

1. THE Client_Application SHALL display a quick add form on the dashboard view
2. THE Client_Application SHALL accept task title and priority in the quick add form
3. WHEN a user submits the quick add form, THE Client_Application SHALL create a task with the provided title and priority
4. THE Client_Application SHALL default description, due date, and project assignment to empty values for quick-added tasks
5. THE Client_Application SHALL clear the quick add form after successful submission


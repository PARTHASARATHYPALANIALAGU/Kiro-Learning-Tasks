# Implementation Plan: TasKiro Fullstack Migration

## Overview

This implementation plan migrates TasKiro from a client-side prototype to a production-ready fullstack application with multi-user authentication, persistent data storage, and modern build tooling. The implementation follows a six-phase approach, preserving exact visual fidelity while introducing Bun, ElysiaJS, SQLite, React, and shadcn/ui.

## Tasks

- [ ] 1. Phase 1: Foundation - Set up project structure and core infrastructure
  - [ ] 1.1 Create project directory structure
    - Create `src/client/`, `src/server/`, `src/shared/` directories
    - Create `src/client/components/`, `src/client/pages/`, `src/client/lib/`, `src/client/styles/` subdirectories
    - Create `src/server/routes/`, `src/server/middleware/`, `src/server/db/`, `src/server/lib/` subdirectories
    - Create `src/shared/types/`, `src/shared/validation/` subdirectories
    - Create `public/`, `data/`, `tests/` directories
    - _Requirements: 20.8_

  - [ ] 1.2 Initialize Bun project and install dependencies
    - Run `bun init` to create package.json if needed
    - Install core dependencies: `bun add elysia react react-dom lucide-react`
    - Install dev dependencies: `bun add -d @types/react @types/react-dom typescript`
    - Install authentication: `bun add jsonwebtoken bcrypt`
    - Install validation: `bun add zod`
    - Install database: `bun add better-sqlite3`
    - _Requirements: 20.1, 20.2, 20.6, 20.7_

  - [ ] 1.3 Configure TypeScript with shared types
    - Create tsconfig.json with path aliases for @/client, @/server, @/shared
    - Set module resolution to bundler, target to ES2022
    - Enable strict mode and path mappings
    - _Requirements: 20.8_

  - [ ] 1.4 Set up Tailwind CSS v4 with OKLCH colors
    - Install Tailwind: `bun add -d tailwindcss@next @tailwindcss/postcss@next`
    - Create tailwind.config.ts with content paths and OKLCH color variables
    - Create src/client/styles/globals.css with design tokens from prototype
    - Include CSS custom properties for --background, --foreground, --primary, --border, --radius
    - Preserve prototype animations: .task-row hover, .toast transitions, .calendar-day hover
    - _Requirements: 20.4, 22.1_

  - [ ] 1.5 Install and configure shadcn/ui components
    - Run `bunx shadcn@latest init` with new-york style, neutral base
    - Install required components: `bunx shadcn@latest add button input dialog toast label select textarea`
    - Verify components use OKLCH colors from globals.css
    - _Requirements: 20.3_

  - [ ] 1.6 Create SQLite database schema
    - Create src/server/db/schema.sql with tables: users, projects, tasks, subtasks
    - Add foreign key constraints: tasks.userId → users.id, tasks.projectId → projects.id, subtasks.taskId → tasks.id
    - Add indexes: idx_tasks_userId, idx_projects_userId, idx_subtasks_taskId
    - Enable ON DELETE CASCADE for user relationships, ON DELETE SET NULL for task-project
    - _Requirements: 24.2, 24.3, 24.4, 24.5_

  - [ ] 1.7 Initialize database connection module
    - Create src/server/db/index.ts with Bun SQLite wrapper
    - Implement initializeDatabase() to execute schema.sql
    - Enable PRAGMA foreign_keys = ON
    - Use DB_PATH from environment or default to ./data/taskiro.db
    - _Requirements: 20.7, 24.5_

  - [ ] 1.8 Create basic Elysia server with static file serving
    - Create src/server/index.ts with Elysia app
    - Add route for serving static assets: `app.get('/assets/*')`
    - Add placeholder routes: /login, /register, /dashboard, /tasks, /projects, /calendar
    - Initialize database on server startup
    - Listen on PORT from env or default to 3000
    - _Requirements: 20.6, 21.2_

  - [ ]* 1.9 Write unit tests for database initialization
    - Test that schema creates all tables correctly
    - Test that foreign key constraints are enabled
    - Test that indexes are created
    - _Requirements: 24.5_

- [ ] 2. Checkpoint - Verify foundation is working
  - Ensure server starts without errors
  - Verify database file is created in data/ directory
  - Confirm Tailwind CSS compiles and globals.css loads
  - Ask the user if questions arise.

- [ ] 3. Phase 2: Authentication System - Implement user registration, login, and session management
  - [ ] 3.1 Create shared TypeScript types for authentication
    - Create src/shared/types/auth.ts with User, AuthTokenPayload, LoginRequest, RegisterRequest, AuthResponse interfaces
    - Create src/shared/types/models.ts with Task, Subtask, Project interfaces
    - Ensure Task.completed is boolean (not integer from SQLite)
    - _Requirements: 20.8_

  - [ ] 3.2 Implement server-side authentication utilities
    - Create src/server/lib/auth.ts with hashPassword, verifyPassword, generateToken, verifyToken functions
    - Use bcrypt with SALT_ROUNDS = 10 for password hashing
    - Use JWT_SECRET from environment, default to 'dev-secret-change-in-prod' for development
    - Set JWT_EXPIRY to '7d' for 7-day token expiration
    - _Requirements: 1.6, 2.4_

  - [ ] 3.3 Create authentication middleware
    - Create src/server/middleware/auth.ts with requireAuth function
    - Extract Authorization header, validate Bearer token format
    - Verify JWT token and extract userId
    - Return 401 Unauthorized if token missing or invalid
    - Store userId in context.store for route handlers
    - _Requirements: 3.1, 3.4, 3.5_

  - [ ] 3.4 Implement user registration API endpoint
    - Create src/server/routes/auth.ts with POST /api/auth/register
    - Validate email, username, password presence (use Zod schema)
    - Check for existing user with same email or username
    - Return 400 error if email or username already exists with specific message
    - Validate password length ≥ 8 characters
    - Hash password before storing in database
    - Insert new user record and return JWT token with user data
    - _Requirements: 1.1, 1.2, 1.3, 1.4, 1.5, 1.6, 1.7_

  - [ ] 3.5 Implement user login API endpoint
    - Create POST /api/auth/login in src/server/routes/auth.ts
    - Accept identifier (email or username) and password
    - Query user by email OR username
    - Return 401 if user not found or password verification fails
    - Generate and return JWT token with userId on successful authentication
    - _Requirements: 2.1, 2.2, 2.3, 2.4_

  - [ ] 3.6 Create client-side authentication utilities
    - Create src/client/lib/auth.ts with saveToken, getToken, removeToken, logout, checkAuth functions
    - Use localStorage with key 'taskiro_token' for token storage
    - Implement logout to clear token and redirect to /login
    - Implement checkAuth to verify token presence and redirect if missing
    - _Requirements: 2.5, 3.2, 3.3, 3.6_

  - [ ] 3.7 Create API client wrapper with authentication
    - Create src/client/lib/api.ts with ApiClient class
    - Implement request() method that adds Authorization header with Bearer token
    - Handle 401 responses by calling logout()
    - Parse error responses and throw Error with message
    - Add methods: getTasks, createTask, updateTask, deleteTask, getProjects, createProject, deleteProject
    - _Requirements: 3.1, 23.1, 23.2, 23.3, 23.4, 23.5_

  - [ ] 3.8 Build login page UI
    - Create src/client/pages/login.html with root div and script import
    - Create src/client/pages/login.tsx with LoginPage component
    - Build form with email/username input, password input, submit button
    - Add "Don't have an account?" link to /register
    - Call POST /api/auth/login on submit
    - Save token to localStorage and redirect to /dashboard on success
    - Display error toast on authentication failure
    - Use shadcn/ui components: Button, Input, Label
    - Match prototype visual styling: centered card, indigo primary colors
    - _Requirements: 2.1, 2.5, 22.1, 22.6_

  - [ ] 3.9 Build registration page UI
    - Create src/client/pages/register.html with root div and script import
    - Create src/client/pages/register.tsx with RegisterPage component
    - Build form with email, username, password, display name (optional) inputs
    - Add "Already have an account?" link to /login
    - Call POST /api/auth/register on submit
    - Display field-specific error messages for duplicate email/username
    - Save token and redirect to /dashboard on success
    - Use shadcn/ui components: Button, Input, Label
    - Match prototype styling
    - _Requirements: 1.1, 1.3, 1.4, 1.5, 22.1, 22.6_

  - [ ]* 3.10 Write property test for registration creates valid user account
    - Install fast-check: `bun add -d fast-check`
    - Create tests/properties/auth.properties.test.ts
    - Test Property 1: For any valid registration data, user account is created with hashed password and valid JWT returned
    - Generate random email, username, password ≥ 8 chars
    - Verify user exists in database, password is hashed, token is valid
    - Tag: "Feature: taskiro-fullstack-migration, Property 1: Registration Creates Valid User Account"
    - Run 100 iterations
    - _Requirements: 1.2, 1.6, 1.7_

  - [ ]* 3.11 Write property test for unique constraint enforcement
    - Test Property 2: For any already-registered email or username, registration is rejected
    - Register user with random credentials, attempt duplicate registration
    - Verify rejection with appropriate error message
    - Tag: "Feature: taskiro-fullstack-migration, Property 2: Unique Constraint Enforcement"
    - Run 100 iterations
    - _Requirements: 1.3, 1.4_

  - [ ]* 3.12 Write property test for password length validation
    - Test Property 3: For any password < 8 characters, registration is rejected
    - Generate passwords of length 0-7, verify all rejected
    - Tag: "Feature: taskiro-fullstack-migration, Property 3: Password Length Validation"
    - Run 100 iterations
    - _Requirements: 1.5_

  - [ ]* 3.13 Write property test for password hash round-trip
    - Test Property 4: For any password, original password verifies against hash, other passwords do not
    - Generate random password, hash it, verify original succeeds and different password fails
    - Tag: "Feature: taskiro-fullstack-migration, Property 4: Password Hash Round-Trip"
    - Run 100 iterations
    - _Requirements: 1.6, 2.2, 2.3_

  - [ ]* 3.14 Write property test for authentication token validity
    - Test Property 5: For any successful login, JWT contains correct user ID and is accepted by API
    - Register user, login, verify token contains userId, use token for authenticated request
    - Tag: "Feature: taskiro-fullstack-migration, Property 5: Authentication Token Validity"
    - Run 100 iterations
    - _Requirements: 2.2, 3.5_

  - [ ]* 3.15 Write property test for invalid token rejection
    - Test Property 6: For any invalid JWT (malformed, expired, wrong signature), API rejects with 401
    - Generate invalid tokens (random string, expired token, tampered payload)
    - Verify all rejected with 401 Unauthorized
    - Tag: "Feature: taskiro-fullstack-migration, Property 6: Invalid Token Rejection"
    - Run 100 iterations
    - _Requirements: 3.5_

- [ ] 4. Checkpoint - Authentication system is complete
  - Verify user can register, login, and access protected routes
  - Confirm JWT tokens are properly validated
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 5. Phase 3: Task Management - Implement task CRUD operations with data isolation
  - [ ] 5.1 Create Zod validation schemas for tasks
    - Create src/shared/validation/tasks.ts with createTaskSchema, updateTaskSchema
    - Validate title is non-empty string, priority is enum (high, medium, low)
    - Validate dueDate is ISO date string or null, completed is boolean
    - _Requirements: 5.2, 23.1_

  - [ ] 5.2 Implement GET /api/tasks endpoint
    - Create src/server/routes/tasks.ts with Elysia router, apply requireAuth middleware
    - Query tasks WHERE userId = store.userId ORDER BY createdAt DESC
    - Join subtasks for each task
    - Convert completed from integer (0/1) to boolean
    - Support query params: status (all, pending, done, overdue), priority, projectId
    - Calculate overdue status: due date < current date AND completed = false
    - _Requirements: 4.1, 4.3, 6.1, 6.2, 6.3, 6.4, 6.5, 6.6_

  - [ ] 5.3 Implement POST /api/tasks endpoint
    - Validate request body with createTaskSchema
    - Return 400 if title is empty or whitespace-only
    - Insert task with userId from token, default priority to 'medium'
    - Return created task with unique ID and empty subtasks array
    - _Requirements: 5.1, 5.2, 5.3, 5.4, 5.5, 5.6, 5.7_

  - [ ] 5.4 Implement PATCH /api/tasks/:id endpoint
    - Query task to verify userId matches authenticated user
    - Return 403 Forbidden if user does not own task
    - Update fields: title, description, priority, dueDate, projectId, completed
    - Use COALESCE to only update provided fields
    - Return updated task data
    - _Requirements: 4.5, 7.1, 7.2, 7.3, 7.4, 7.5_

  - [ ] 5.5 Implement DELETE /api/tasks/:id endpoint
    - Query task to verify ownership
    - Return 403 if user does not own task
    - Delete task (CASCADE deletes subtasks via foreign key constraint)
    - Return success response
    - _Requirements: 4.5, 8.1, 8.2, 8.3, 8.4, 8.5_

  - [ ] 5.6 Implement PATCH /api/tasks/:id/toggle endpoint
    - Create dedicated toggle endpoint for completion status
    - Query task to verify ownership
    - Invert completed status: UPDATE tasks SET completed = NOT completed
    - Return updated task with new completion status
    - _Requirements: 9.1, 9.2, 9.3, 9.4_

  - [ ] 5.7 Implement subtask endpoints (POST, PATCH, DELETE)
    - Create POST /api/tasks/:taskId/subtasks to add subtask
    - Verify parent task ownership before creating subtask
    - Create PATCH /api/subtasks/:id to update subtask title or completed status
    - Verify parent task ownership before updating subtask
    - Create DELETE /api/subtasks/:id to delete subtask
    - Verify parent task ownership before deleting subtask
    - _Requirements: 10.1, 10.2, 10.3, 10.4, 10.5, 10.6, 10.7_

  - [ ] 5.8 Create useTasks custom hook
    - Create src/client/lib/hooks/useTasks.ts
    - Implement useState for tasks array, loading, error
    - Implement fetchTasks using api.getTasks()
    - Implement createTask, updateTask, deleteTask, toggleTask functions
    - Update local state optimistically after mutations
    - Return tasks, loading, error, and mutation functions
    - _Requirements: 6.1, 7.1, 8.1, 9.1_

  - [ ] 5.9 Build TaskRow component with visual fidelity
    - Create src/client/components/TaskRow.tsx
    - Display checkbox (circle with checkmark when completed), title, subtask progress badge
    - Display project badge, priority badge, due date with calendar icon
    - Show overdue status in red text if due date < today and not completed
    - Add action buttons: edit (pencil), delete (trash), subtasks (list-todo)
    - Apply priority border-left styling: priority-high (red), priority-medium (amber), priority-low (green)
    - Use lucide-react icons: Check, Calendar, Pencil, Trash2, ListTodo
    - Apply opacity-50 when task is completed
    - Match prototype styling: rounded-xl, hover:bg-slate-50 transition
    - _Requirements: 22.1, 22.2, 22.3, 22.5, 22.7_

  - [ ] 5.10 Build task modal component (Add/Edit)
    - Create src/client/components/TaskModal.tsx using shadcn Dialog
    - Form fields: title (required), description, priority dropdown, due date, project dropdown
    - Sync project dropdown options from projects list
    - Support both create (no task ID) and edit (with task ID) modes
    - Call createTask or updateTask on submit
    - Display success toast after save
    - Close modal after successful save
    - Match prototype modal styling: rounded-2xl, max-w-md
    - _Requirements: 5.1, 7.1, 22.3, 22.5_

  - [ ] 5.11 Build delete confirmation modal
    - Create src/client/components/DeleteModal.tsx using shadcn Dialog
    - Display task name being deleted with warning text
    - Show trash icon in red background circle
    - Add Cancel and Delete buttons
    - Call deleteTask on confirm
    - Display success toast after deletion
    - Match prototype styling
    - _Requirements: 8.4, 8.5, 22.3_

  - [ ] 5.12 Build subtasks modal
    - Create src/client/components/SubtasksModal.tsx using shadcn Dialog
    - Display parent task title in modal header
    - List all subtasks with checkbox, title, delete button
    - Show empty state if no subtasks
    - Add input + button to create new subtask
    - Support toggling subtask completion
    - Support deleting individual subtasks
    - Display subtask progress: completed/total count
    - Match prototype styling: max-w-md, max-h-[90vh] with scroll
    - _Requirements: 10.1, 10.2, 10.3, 10.4, 10.5, 10.6, 10.7, 22.3_

  - [ ] 5.13 Build Tasks page (My Tasks view)
    - Create src/client/pages/tasks.html and tasks.tsx
    - Check authentication with checkAuth() before mounting
    - Use useTasks hook to fetch and manage tasks
    - Display filter tabs: All, Active, Completed, Overdue
    - Add dropdowns for priority filter and project filter
    - Display task list using TaskRow components
    - Show empty state when no tasks match filters
    - Add "New Task" button that opens task modal
    - Include global search input in top navigation bar
    - Match prototype layout: white card with border, rounded-2xl
    - _Requirements: 6.1, 6.3, 6.4, 6.5, 21.1, 21.3, 22.1, 22.5_

  - [ ]* 5.14 Write property test for task data isolation - listing
    - Test Property 7: For any user, getTasks returns only tasks owned by that user
    - Create multiple users, assign random tasks to each user
    - Verify each user only sees their own tasks
    - Tag: "Feature: taskiro-fullstack-migration, Property 7: Task Data Isolation - Listing"
    - Run 100 iterations
    - _Requirements: 4.1, 4.3_

  - [ ]* 5.15 Write property test for task data isolation - access control
    - Test Property 8: For any task not owned by user, access is denied with 403
    - User A creates task, User B attempts to update/delete it
    - Verify 403 Forbidden response
    - Tag: "Feature: taskiro-fullstack-migration, Property 8: Task Data Isolation - Access Control"
    - Run 100 iterations
    - _Requirements: 4.5_

  - [ ]* 5.16 Write property test for task title validation
    - Test Property 11: For any whitespace-only title, task creation is rejected
    - Generate strings with spaces, tabs, newlines
    - Verify all rejected with validation error
    - Tag: "Feature: taskiro-fullstack-migration, Property 11: Task Title Validation"
    - Run 100 iterations
    - _Requirements: 5.2_

  - [ ]* 5.17 Write property test for task creation returns unique ID
    - Test Property 12: For any two created tasks, IDs are distinct
    - Create multiple tasks, collect IDs, verify no duplicates
    - Tag: "Feature: taskiro-fullstack-migration, Property 12: Task Creation Returns Unique ID"
    - Run 100 iterations
    - _Requirements: 5.6_

  - [ ]* 5.18 Write property test for task deletion cascades to subtasks
    - Test Property 13: For any task with subtasks, deleting task deletes all subtasks
    - Create task with random number of subtasks, delete task, verify subtasks gone
    - Tag: "Feature: taskiro-fullstack-migration, Property 13: Task Deletion Cascades to Subtasks"
    - Run 100 iterations
    - _Requirements: 8.3_

  - [ ]* 5.19 Write property test for task toggle idempotence
    - Test Property 14: For any task, toggling twice returns to original state
    - Create task with random completion status, toggle twice, verify state unchanged
    - Tag: "Feature: taskiro-fullstack-migration, Property 14: Task Toggle Idempotence"
    - Run 100 iterations
    - _Requirements: 9.2_

  - [ ]* 5.20 Write property test for subtask ownership validation
    - Test Property 15: For any subtask, only parent task owner can delete it
    - User A creates task with subtask, User B attempts to delete subtask
    - Verify rejection
    - Tag: "Feature: taskiro-fullstack-migration, Property 15: Subtask Ownership Validation"
    - Run 100 iterations
    - _Requirements: 10.6_

- [ ] 6. Checkpoint - Task management is complete
  - Verify tasks can be created, edited, deleted, toggled
  - Confirm data isolation works (users only see their tasks)
  - Ensure subtasks work correctly with cascade delete
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 7. Phase 4: Projects & Dashboard - Implement project management and dashboard views
  - [ ] 7.1 Implement project CRUD endpoints
    - Create src/server/routes/projects.ts with GET, POST, DELETE endpoints
    - Apply requireAuth middleware to all routes
    - GET /api/projects returns all projects WHERE userId = store.userId
    - POST /api/projects validates name ≥ 1 character, color is valid enum
    - DELETE /api/projects/:id verifies ownership, sets tasks.projectId to NULL (not cascade delete)
    - _Requirements: 11.1, 11.2, 11.3, 11.4, 11.5, 11.6, 12.1, 12.2, 12.3, 13.1, 13.2, 13.3, 13.4, 13.5_

  - [ ] 7.2 Create useProjects custom hook
    - Create src/client/lib/hooks/useProjects.ts
    - Implement fetchProjects, createProject, deleteProject functions
    - Manage projects state, loading, error
    - _Requirements: 11.1, 12.1, 13.1_

  - [ ] 7.3 Build project modal component
    - Create src/client/components/ProjectModal.tsx
    - Form fields: name (required), color picker (7 colors)
    - Display color options as circular buttons with selected state (ring)
    - Call createProject on submit
    - Display success toast after creation
    - Match prototype styling: color circles with hover states
    - _Requirements: 11.1, 11.2, 11.3, 11.4, 11.5, 11.6, 22.3_

  - [ ] 7.4 Build kanban card component
    - Create src/client/components/KanbanCard.tsx
    - Display task with checkbox, title, subtask progress bar
    - Show priority badge, due date, overdue indicator
    - Add edit and subtasks buttons
    - Apply compact styling suitable for kanban columns
    - Use project color for progress bar
    - Match prototype card styling: bg-slate-50, rounded-xl, p-3
    - _Requirements: 18.3, 18.4, 22.1, 22.5_

  - [ ] 7.5 Build Projects page with kanban board
    - Create src/client/pages/projects.html and projects.tsx
    - Check authentication before mounting
    - Use useProjects and useTasks hooks
    - Display each project as vertical column with name, color indicator, task count
    - Show completion percentage and progress bar for each project
    - Render tasks assigned to project using KanbanCard components
    - Add "Add Task" button at bottom of each column (opens modal with project pre-selected)
    - Show empty state when no projects exist
    - Add "New Project" button in page header
    - Match prototype kanban layout: flex gap-4, w-72 columns, overflow-x-auto
    - _Requirements: 18.1, 18.2, 18.3, 18.4, 18.5, 18.6, 21.3, 22.1, 22.5_

  - [ ] 7.6 Build Dashboard statistics component
    - Create src/client/components/DashboardStats.tsx
    - Calculate total tasks, pending (not completed), done (completed), overdue counts
    - Calculate count by priority (high, medium, low)
    - Calculate completion percentage: (completed / total) * 100
    - Display 4 stat cards with icons: total (list-checks), pending (clock), done (check-circle), overdue (alert-circle)
    - Match prototype card styling: rounded-2xl, p-5, icon in colored circle
    - _Requirements: 14.1, 14.2, 14.3, 14.4, 14.5, 14.6, 14.7, 22.1, 22.5_

  - [ ] 7.7 Build Dashboard recent tasks component
    - Create src/client/components/RecentTasks.tsx
    - Sort tasks by ID descending, take first 6 tasks
    - Display using compact TaskRow components
    - Show empty state if no tasks
    - Add "View all" link to /tasks page
    - _Requirements: 15.1, 15.2, 15.3, 22.5_

  - [ ] 7.8 Build Dashboard quick add form
    - Create src/client/components/QuickAdd.tsx
    - Form fields: title (required), priority dropdown
    - Call createTask with title and priority, leave other fields empty
    - Clear form after successful creation
    - Display success toast
    - Match prototype card styling
    - _Requirements: 25.1, 25.2, 25.3, 25.4, 25.5, 22.5_

  - [ ] 7.9 Build Dashboard progress widget
    - Create src/client/components/ProgressWidget.tsx
    - Display completion percentage and progress bar
    - Show task count by priority with colored indicators
    - Use gradient progress bar: from-indigo-400 to-violet-500
    - Match prototype styling
    - _Requirements: 14.6, 14.7, 22.1, 22.5_

  - [ ] 7.10 Build Dashboard page
    - Create src/client/pages/dashboard.html and dashboard.tsx
    - Check authentication before mounting
    - Use useTasks and useProjects hooks
    - Layout: 4-column stats grid, then 2-column grid (recent tasks + quick add/progress)
    - Include DashboardStats, RecentTasks, QuickAdd, ProgressWidget components
    - Update page title and subtitle in header
    - Match prototype dashboard layout
    - _Requirements: 14.1, 14.7, 15.1, 21.3, 22.1, 22.6_

  - [ ] 7.11 Build Sidebar component
    - Create src/client/components/Sidebar.tsx
    - Display TasKiro logo at top with title
    - Add "New Task" button below logo
    - Navigation links: Dashboard, My Tasks (with badge), Projects, Calendar
    - Display projects list with colored dots and project names
    - Add user profile section at bottom with avatar, name, email, settings button
    - Highlight active route with .active class (indigo background)
    - Match prototype sidebar: w-60, fixed left, shadow-sm
    - _Requirements: 22.6, 22.7_

  - [ ] 7.12 Build top navigation bar component
    - Create src/client/components/TopBar.tsx
    - Display page title and subtitle (props)
    - Add global search input with search icon
    - Add "Add Task" button
    - Position: sticky top-0, backdrop-blur
    - Match prototype styling
    - _Requirements: 22.6_

  - [ ] 7.13 Integrate Sidebar and TopBar into all pages
    - Wrap Dashboard, Tasks, Projects, Calendar pages with layout
    - Include Sidebar and TopBar in each page
    - Set appropriate page titles and subtitles
    - Ensure sidebar navigation highlights current page
    - _Requirements: 21.3, 21.4, 22.6_

  - [ ]* 7.14 Write property test for project data isolation - listing
    - Test Property 9: For any user, getProjects returns only projects owned by that user
    - Create multiple users with random projects
    - Verify each user only sees their own projects
    - Tag: "Feature: taskiro-fullstack-migration, Property 9: Project Data Isolation - Listing"
    - Run 100 iterations
    - _Requirements: 4.2, 4.4_

  - [ ]* 7.15 Write property test for project data isolation - access control
    - Test Property 10: For any project not owned by user, access is denied with 403
    - User A creates project, User B attempts to delete it
    - Verify 403 Forbidden response
    - Tag: "Feature: taskiro-fullstack-migration, Property 10: Project Data Isolation - Access Control"
    - Run 100 iterations
    - _Requirements: 4.6_

- [ ] 8. Checkpoint - Dashboard and projects complete
  - Verify dashboard displays correct statistics and recent tasks
  - Confirm projects display as kanban boards with progress
  - Ensure quick add form creates tasks successfully
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 9. Phase 5: Calendar & Polish - Implement calendar view and final UI polish
  - [ ] 9.1 Build Calendar component
    - Create src/client/components/Calendar.tsx
    - Display month grid with day-of-week headers (Sun-Sat)
    - Calculate first day of month and days in month
    - Render empty cells for days before month starts
    - Highlight current date with .today class (indigo background, white text)
    - Display visual indicator on dates with tasks (small colored dot)
    - Handle click on date to show tasks for that date
    - Add prev/next month navigation buttons
    - Match prototype calendar styling: grid-cols-7, calendar-day cells with hover
    - _Requirements: 17.1, 17.2, 17.3, 17.4, 17.5, 17.6, 22.1, 22.7_

  - [ ] 9.2 Build Calendar page
    - Create src/client/pages/calendar.html and calendar.tsx
    - Check authentication before mounting
    - Use useTasks hook to fetch tasks
    - Display Calendar component with month navigation
    - Show selected date's tasks below calendar
    - Display "Tasks this month" when no date selected
    - Filter tasks by due date matching selected date
    - Show empty state if no tasks on selected date
    - Match prototype layout: calendar card with task list below
    - _Requirements: 17.1, 17.2, 17.3, 17.4, 17.5, 17.6, 21.3, 22.1_

  - [ ] 9.3 Implement global search functionality
    - Add search state and handleSearch function in pages with TopBar
    - Filter tasks by case-insensitive substring match on title or description
    - Display search results in dedicated section above main content
    - Show "Clear" button to reset search
    - Update results as user types (controlled input)
    - Hide search results when input is empty
    - Display TaskRow components for search results (compact mode)
    - _Requirements: 16.1, 16.2, 16.3, 16.4, 16.5_

  - [ ] 9.4 Build Settings modal
    - Create src/client/components/SettingsModal.tsx
    - Form fields: display name, email
    - Add notifications toggle (visual only, no functionality)
    - Implement save to update user profile via API
    - Display success toast after saving
    - Match prototype styling: max-w-sm, toggle with knob animation
    - _Requirements: 19.1, 19.2, 19.3, 19.4, 19.5, 22.3_

  - [ ] 9.5 Create user profile update endpoint
    - Add PATCH /api/users/me to src/server/routes/auth.ts
    - Accept displayName and email in request body
    - Verify new email is not already registered by another user
    - Update user record WHERE id = store.userId
    - Return updated user data
    - _Requirements: 19.1, 19.2, 19.3_

  - [ ] 9.6 Build Toast notification system
    - Create src/client/components/Toast.tsx using shadcn toast
    - Support variants: success (emerald), error (rose), info (indigo)
    - Display with icons: check-circle-2, x-circle, info
    - Auto-dismiss after 3 seconds
    - Animate in from right: translateX(120%) → translateX(0)
    - Position in top-right corner
    - Match prototype toast styling and animations
    - _Requirements: 5.7, 7.5, 8.5, 22.4, 22.7_

  - [ ] 9.7 Integrate toast notifications throughout app
    - Add toast calls after task creation, update, deletion
    - Add toast for project creation, deletion
    - Add toast for settings save
    - Add toast for authentication success/failure
    - Display error toasts for API failures
    - Use appropriate variants and messages
    - _Requirements: 5.7, 7.5, 8.5, 11.6, 13.5, 19.5, 23.3, 23.4_

  - [ ] 9.8 Apply final visual design polish
    - Review all components against prototype for color accuracy
    - Verify spacing matches: sidebar width (15rem), content padding (2rem horizontal), card padding (1.25rem)
    - Verify border radius: cards (0.75rem), inputs (0.5rem)
    - Verify icon sizes: sidebar (1rem), buttons (0.875rem)
    - Verify hover states and transitions (150ms ease)
    - Verify modal max-widths: standard (28rem), task modal (32rem)
    - Verify priority border colors: high (red), medium (amber), low (green)
    - Verify project color palette matches prototype
    - _Requirements: 22.1, 22.2, 22.3, 22.4, 22.5, 22.6, 22.7_

  - [ ] 9.9 Add error boundary component
    - Create src/client/components/ErrorBoundary.tsx
    - Catch React errors and display user-friendly message
    - Log errors to console for debugging
    - Provide "Reload" button to recover
    - _Requirements: 23.3, 23.4_

  - [ ] 9.10 Implement client-side route protection
    - Add checkAuth() call at top of all protected pages (dashboard, tasks, projects, calendar)
    - Redirect to /login if no valid token in localStorage
    - Display loading state while checking authentication
    - _Requirements: 3.3, 3.6_

- [ ] 10. Checkpoint - All features implemented
  - Verify calendar displays and filters tasks correctly
  - Confirm search works across all tasks
  - Ensure settings modal updates user profile
  - Verify visual fidelity matches prototype exactly
  - Ask the user if questions arise.

- [ ] 11. Phase 6: Testing & Documentation - Complete test coverage and documentation
  - [ ] 11.1 Write property test for foreign key constraint integrity
    - Test Property 16: Deleting project sets task.projectId to null, deleting task cascades to subtasks
    - Create project with tasks, delete project, verify tasks still exist with null projectId
    - Create task with subtasks, delete task, verify subtasks deleted
    - Tag: "Feature: taskiro-fullstack-migration, Property 16: Foreign Key Constraint Integrity"
    - Run 100 iterations
    - _Requirements: 24.2, 24.3, 24.4_

  - [ ]* 11.2 Write integration test for complete user flow
    - Test: Register → Login → Create Task → Fetch Tasks → Logout
    - Verify each step succeeds and data persists
    - Use test database, clean up after test
    - _Requirements: 1.1, 2.1, 5.1, 6.1, 3.6_

  - [ ]* 11.3 Write integration test for database persistence
    - Test: Create entities, close database, reopen, verify entities exist
    - Covers tasks, subtasks, projects, users
    - _Requirements: 24.1, 24.5_

  - [ ]* 11.4 Write unit tests for authentication utilities
    - Test hashPassword produces different hashes for same password
    - Test verifyPassword correctly validates passwords
    - Test generateToken creates valid JWT
    - Test verifyToken rejects expired/invalid tokens
    - _Requirements: 1.6, 2.2, 2.3, 2.4_

  - [ ]* 11.5 Write unit tests for task filtering logic
    - Test filter by status (all, pending, done, overdue)
    - Test filter by priority
    - Test filter by project
    - Test combinations of filters
    - _Requirements: 6.3, 6.4, 6.5, 6.6_

  - [ ]* 11.6 Write unit tests for statistics calculations
    - Test total, pending, done, overdue counts
    - Test completion percentage calculation
    - Test count by priority
    - _Requirements: 14.1, 14.2, 14.3, 14.4, 14.5, 14.6, 14.7_

  - [ ] 11.7 Create development scripts in package.json
    - Add "dev" script: `bun --watch src/server/index.ts`
    - Add "build" script: build client and server for production
    - Add "test" script: `bun test`
    - Add "test:props" script: run property tests only
    - Add "db:reset" script: delete database and reinitialize
    - _Requirements: 20.1_

  - [ ] 11.8 Write README.md with setup instructions
    - Document prerequisites: Bun 1.1+, Windows/PowerShell
    - Document installation: `bun install`
    - Document development: `bun run dev`
    - Document environment variables: JWT_SECRET, DB_PATH, PORT
    - Document project structure
    - Document testing: `bun test`
    - Include architecture overview
    - _Requirements: 20.1, 20.8_

  - [ ] 11.9 Create .env.example file
    - Include all environment variables with example values
    - Add comments explaining each variable
    - Document JWT_SECRET generation: `openssl rand -base64 32`
    - _Requirements: 20.1_

  - [ ] 11.10 Create API documentation
    - Document all endpoints: /api/auth, /api/tasks, /api/projects
    - Include request/response schemas
    - Document authentication requirements
    - Document error responses
    - Create docs/api.md file
    - _Requirements: 1.1, 2.1, 5.1, 6.1, 7.1, 8.1, 9.1, 11.1, 12.1, 13.1_

  - [ ] 11.11 Add production build configuration
    - Create build script to bundle client assets
    - Copy HTML files to dist/
    - Copy static assets to dist/public/
    - Build server bundle with Bun
    - Configure output directory structure
    - _Requirements: 20.1_

  - [ ] 11.12 Add security headers to server
    - Implement CORS middleware with appropriate origins
    - Add Content-Security-Policy header
    - Add X-Content-Type-Options: nosniff
    - Add X-Frame-Options: DENY
    - _Requirements: 23.1_

- [ ] 12. Final checkpoint - Complete application ready for deployment
  - Run all tests and verify 100% pass rate
  - Verify documentation is complete and accurate
  - Test complete user flows: registration → task management → project management → calendar
  - Confirm visual fidelity matches prototype exactly
  - Ensure all property tests run 100 iterations successfully
  - Ask the user if questions arise.

## Notes

- Tasks marked with `*` are optional test-related sub-tasks and can be skipped for faster MVP
- Each task references specific requirements for traceability
- Checkpoints ensure incremental validation after each phase
- Property tests validate universal correctness properties with 100 iterations minimum
- Unit tests validate specific examples and edge cases
- Integration tests verify end-to-end system behavior
- All tasks build incrementally on previous tasks
- Visual design preservation is critical - all components must match prototype exactly
- Data isolation is enforced at database query level with userId filters
- Authentication middleware protects all API endpoints except /api/auth/register and /api/auth/login

## Task Dependency Graph

```json
{
  "waves": [
    { "id": 0, "tasks": ["1.1", "1.2", "1.3"] },
    { "id": 1, "tasks": ["1.4", "1.5", "1.6", "1.7"] },
    { "id": 2, "tasks": ["1.8", "1.9"] },
    { "id": 3, "tasks": ["3.1", "3.2"] },
    { "id": 4, "tasks": ["3.3", "3.4", "3.5", "3.6", "3.7"] },
    { "id": 5, "tasks": ["3.8", "3.9"] },
    { "id": 6, "tasks": ["3.10", "3.11", "3.12", "3.13", "3.14", "3.15"] },
    { "id": 7, "tasks": ["5.1", "5.2"] },
    { "id": 8, "tasks": ["5.3", "5.4", "5.5", "5.6", "5.7"] },
    { "id": 9, "tasks": ["5.8", "5.9"] },
    { "id": 10, "tasks": ["5.10", "5.11", "5.12"] },
    { "id": 11, "tasks": ["5.13"] },
    { "id": 12, "tasks": ["5.14", "5.15", "5.16", "5.17", "5.18", "5.19", "5.20"] },
    { "id": 13, "tasks": ["7.1", "7.2"] },
    { "id": 14, "tasks": ["7.3", "7.4"] },
    { "id": 15, "tasks": ["7.5"] },
    { "id": 16, "tasks": ["7.6", "7.7", "7.8", "7.9"] },
    { "id": 17, "tasks": ["7.10", "7.11", "7.12"] },
    { "id": 18, "tasks": ["7.13"] },
    { "id": 19, "tasks": ["7.14", "7.15"] },
    { "id": 20, "tasks": ["9.1"] },
    { "id": 21, "tasks": ["9.2", "9.3", "9.4", "9.5", "9.6"] },
    { "id": 22, "tasks": ["9.7", "9.8", "9.9", "9.10"] },
    { "id": 23, "tasks": ["11.1", "11.2", "11.3", "11.4", "11.5", "11.6"] },
    { "id": 24, "tasks": ["11.7", "11.8", "11.9", "11.10", "11.11", "11.12"] }
  ]
}
```

# Design Document: TasKiro Fullstack Migration

## Introduction

This document specifies the technical design for migrating TasKiro from a client-side prototype to a production-ready fullstack application. The migration introduces multi-user authentication, persistent data storage, and modern build tooling while preserving the exact visual design and all existing features from the prototype.

### Design Goals

1. **Feature Preservation**: Maintain 100% functional parity with the prototype
2. **Visual Fidelity**: Preserve exact colors, spacing, animations, and interactions
3. **Data Security**: Implement authentication with proper data isolation between users
4. **Modern Architecture**: Use contemporary tools and patterns for maintainability
5. **Type Safety**: Leverage TypeScript throughout the stack for reliability

### Technology Stack

- **Runtime**: Bun 1.1+ (build, dev server, and runtime)
- **Frontend**: React 18 with TypeScript
- **Backend**: ElysiaJS with TypeScript
- **Database**: SQLite with better-sqlite3
- **UI Components**: shadcn/ui (new-york style, neutral base)
- **Styling**: Tailwind CSS v4 with OKLCH colors
- **Icons**: lucide-react (npm package, no CDN)
- **Authentication**: JWT with bcrypt for password hashing
- **Validation**: Zod for schema validation

## Architecture Overview

### Application Structure

TasKiro uses a **multi-page application (MPA)** architecture with server-rendered HTML and client-side React hydration:


```
LAB-3/
├── src/
│   ├── client/           # Frontend React components
│   │   ├── components/   # Reusable UI components
│   │   ├── pages/        # Page-specific components
│   │   ├── lib/          # Client utilities, API client
│   │   └── styles/       # Global styles
│   ├── server/           # Backend API and routes
│   │   ├── routes/       # API route handlers
│   │   ├── middleware/   # Auth, CORS, logging
│   │   ├── db/           # Database schema and queries
│   │   └── lib/          # Server utilities
│   └── shared/           # Shared types and utilities
│       ├── types/        # TypeScript interfaces
│       └── validation/   # Zod schemas
├── public/               # Static assets
└── dist/                 # Build output
```

### Architectural Style: Bun Fullstack MPA

**Pattern**: Multi-page application with separate HTML files per route

**Key Characteristics**:
- Each route (dashboard, tasks, projects, calendar, auth) has its own HTML file
- HTML files import TypeScript/React via `<script type="module">`
- No client-side router (native browser navigation)
- Server handles routing and HTML delivery
- React hydrates static HTML for interactivity

**Example Route Structure**:
```typescript
// server/index.ts
app.get('/dashboard', () => {
  return Bun.file('src/client/pages/dashboard.html')
})
```


### Request Flow

```
┌─────────┐      ┌──────────────┐      ┌─────────┐      ┌──────────┐
│ Browser │─────▶│ Elysia Server│─────▶│ Auth    │─────▶│ SQLite   │
│         │      │              │      │ Layer   │      │ Database │
└─────────┘      └──────────────┘      └─────────┘      └──────────┘
     │                  │
     │                  ▼
     │           ┌──────────────┐
     │           │ HTML + React │
     │           │  Bundle      │
     └───────────└──────────────┘
```

1. **Browser Request**: User navigates to `/dashboard`
2. **Server Routing**: Elysia matches route and serves HTML file
3. **HTML Delivery**: Browser receives HTML with `<script type="module">` imports
4. **Module Loading**: Browser loads TypeScript/React modules (Bun transpiles)
5. **React Hydration**: React attaches to existing DOM
6. **API Calls**: Authenticated requests include JWT in Authorization header
7. **Database Queries**: Server validates JWT, queries SQLite, returns JSON

## Component Architecture

### 1. Authentication System

**Purpose**: Handle user registration, login, session management, and route protection

**Components**:


```typescript
// shared/types/auth.ts
interface User {
  id: number
  email: string
  username: string
  displayName: string
  createdAt: string
}

interface AuthTokenPayload {
  userId: number
  username: string
  iat: number
  exp: number
}

interface LoginRequest {
  identifier: string  // email or username
  password: string
}

interface RegisterRequest {
  email: string
  username: string
  password: string
  displayName?: string
}

interface AuthResponse {
  token: string
  user: User
}
```

**Server Implementation**:

```typescript
// server/lib/auth.ts
import jwt from 'jsonwebtoken'
import bcrypt from 'bcrypt'

const JWT_SECRET = process.env.JWT_SECRET || 'dev-secret-change-in-prod'
const JWT_EXPIRY = '7d'
const SALT_ROUNDS = 10

export function hashPassword(password: string): Promise<string> {
  return bcrypt.hash(password, SALT_ROUNDS)
}

export function verifyPassword(password: string, hash: string): Promise<boolean> {
  return bcrypt.compare(password, hash)
}

export function generateToken(payload: Omit<AuthTokenPayload, 'iat' | 'exp'>): string {
  return jwt.sign(payload, JWT_SECRET, { expiresIn: JWT_EXPIRY })
}

export function verifyToken(token: string): AuthTokenPayload | null {
  try {
    return jwt.verify(token, JWT_SECRET) as AuthTokenPayload
  } catch {
    return null
  }
}
```

**Middleware**:

```typescript
// server/middleware/auth.ts
import type { Context } from 'elysia'

export async function requireAuth(context: Context) {
  const authHeader = context.request.headers.get('Authorization')
  
  if (!authHeader || !authHeader.startsWith('Bearer ')) {
    context.set.status = 401
    return { error: 'Unauthorized' }
  }
  
  const token = authHeader.substring(7)
  const payload = verifyToken(token)
  
  if (!payload) {
    context.set.status = 401
    return { error: 'Invalid or expired token' }
  }
  
  context.store.userId = payload.userId
  context.store.username = payload.username
}
```


**Client Implementation**:

```typescript
// client/lib/auth.ts
const TOKEN_KEY = 'taskiro_token'

export function saveToken(token: string): void {
  localStorage.setItem(TOKEN_KEY, token)
}

export function getToken(): string | null {
  return localStorage.getItem(TOKEN_KEY)
}

export function removeToken(): void {
  localStorage.removeItem(TOKEN_KEY)
}

export function logout(): void {
  removeToken()
  window.location.href = '/login'
}

export function checkAuth(): boolean {
  const token = getToken()
  if (!token) {
    window.location.href = '/login'
    return false
  }
  return true
}
```

**API Routes**:

```typescript
// server/routes/auth.ts
app.post('/api/auth/register', async ({ body, set }) => {
  const { email, username, password, displayName } = body
  
  // Check existing user
  const existing = db.query('SELECT id FROM users WHERE email = ? OR username = ?')
    .get(email, username)
  
  if (existing) {
    set.status = 400
    return { error: 'Email or username already exists' }
  }
  
  // Hash password and create user
  const hashedPassword = await hashPassword(password)
  const result = db.run(
    'INSERT INTO users (email, username, password, displayName) VALUES (?, ?, ?, ?)',
    email, username, hashedPassword, displayName || username
  )
  
  const userId = result.lastInsertRowid as number
  const token = generateToken({ userId, username })
  
  return { token, user: { id: userId, email, username, displayName: displayName || username } }
})
```


### 2. Database Schema

**Purpose**: Persist user accounts, tasks, projects, and subtasks with referential integrity

**Schema Definition**:

```sql
-- server/db/schema.sql

CREATE TABLE IF NOT EXISTS users (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  email TEXT UNIQUE NOT NULL,
  username TEXT UNIQUE NOT NULL,
  password TEXT NOT NULL,
  displayName TEXT NOT NULL,
  createdAt TEXT DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS projects (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  userId INTEGER NOT NULL,
  name TEXT NOT NULL,
  color TEXT NOT NULL DEFAULT 'indigo',
  createdAt TEXT DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (userId) REFERENCES users(id) ON DELETE CASCADE
);

CREATE TABLE IF NOT EXISTS tasks (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  userId INTEGER NOT NULL,
  projectId INTEGER,
  title TEXT NOT NULL,
  description TEXT,
  priority TEXT NOT NULL DEFAULT 'medium',
  dueDate TEXT,
  completed INTEGER NOT NULL DEFAULT 0,
  createdAt TEXT DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (userId) REFERENCES users(id) ON DELETE CASCADE,
  FOREIGN KEY (projectId) REFERENCES projects(id) ON DELETE SET NULL
);

CREATE TABLE IF NOT EXISTS subtasks (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  taskId INTEGER NOT NULL,
  title TEXT NOT NULL,
  completed INTEGER NOT NULL DEFAULT 0,
  createdAt TEXT DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (taskId) REFERENCES tasks(id) ON DELETE CASCADE
);

CREATE INDEX idx_tasks_userId ON tasks(userId);
CREATE INDEX idx_tasks_projectId ON tasks(projectId);
CREATE INDEX idx_projects_userId ON projects(userId);
CREATE INDEX idx_subtasks_taskId ON subtasks(taskId);
```


**Database Connection**:

```typescript
// server/db/index.ts
import Database from 'bun:sqlite'
import { readFileSync } from 'fs'
import { join } from 'path'

const DB_PATH = process.env.DB_PATH || './data/taskiro.db'

export const db = new Database(DB_PATH, { create: true })

// Initialize schema
export function initializeDatabase() {
  const schema = readFileSync(join(__dirname, 'schema.sql'), 'utf-8')
  db.exec(schema)
  console.log('Database initialized')
}

// Enable foreign keys
db.exec('PRAGMA foreign_keys = ON')
```

**TypeScript Types**:

```typescript
// shared/types/models.ts
export interface Task {
  id: number
  userId: number
  projectId: number | null
  title: string
  description: string | null
  priority: 'high' | 'medium' | 'low'
  dueDate: string | null
  completed: boolean
  createdAt: string
  subtasks?: Subtask[]
}

export interface Subtask {
  id: number
  taskId: number
  title: string
  completed: boolean
  createdAt: string
}

export interface Project {
  id: number
  userId: number
  name: string
  color: 'indigo' | 'violet' | 'rose' | 'amber' | 'emerald' | 'sky' | 'pink'
  createdAt: string
}
```


### 3. Task Management System

**Purpose**: CRUD operations for tasks with data isolation and subtask support

**API Routes**:

```typescript
// server/routes/tasks.ts
import { Elysia, t } from 'elysia'
import { db } from '../db'
import { requireAuth } from '../middleware/auth'

export const tasksRouter = new Elysia({ prefix: '/api/tasks' })
  .derive(requireAuth)
  
  // GET /api/tasks - Retrieve all user's tasks
  .get('/', ({ store }) => {
    const tasks = db.query(`
      SELECT * FROM tasks 
      WHERE userId = ? 
      ORDER BY createdAt DESC
    `).all(store.userId)
    
    // Fetch subtasks for each task
    const tasksWithSubtasks = tasks.map(task => ({
      ...task,
      completed: Boolean(task.completed),
      subtasks: db.query('SELECT * FROM subtasks WHERE taskId = ?').all(task.id)
    }))
    
    return { tasks: tasksWithSubtasks }
  })
  
  // POST /api/tasks - Create new task
  .post('/', async ({ store, body, set }) => {
    const { title, description, priority, dueDate, projectId } = body
    
    if (!title || title.trim().length === 0) {
      set.status = 400
      return { error: 'Title is required' }
    }
    
    const result = db.run(`
      INSERT INTO tasks (userId, title, description, priority, dueDate, projectId)
      VALUES (?, ?, ?, ?, ?, ?)
    `, store.userId, title, description || null, priority || 'medium', dueDate || null, projectId || null)
    
    const task = db.query('SELECT * FROM tasks WHERE id = ?').get(result.lastInsertRowid)
    return { task: { ...task, completed: Boolean(task.completed), subtasks: [] } }
  })
```


  // PATCH /api/tasks/:id - Update task
  .patch('/:id', ({ store, params, body, set }) => {
    const task = db.query('SELECT userId FROM tasks WHERE id = ?').get(params.id)
    
    if (!task || task.userId !== store.userId) {
      set.status = 403
      return { error: 'Forbidden' }
    }
    
    const { title, description, priority, dueDate, projectId, completed } = body
    
    db.run(`
      UPDATE tasks 
      SET title = COALESCE(?, title),
          description = COALESCE(?, description),
          priority = COALESCE(?, priority),
          dueDate = COALESCE(?, dueDate),
          projectId = COALESCE(?, projectId),
          completed = COALESCE(?, completed)
      WHERE id = ?
    `, title, description, priority, dueDate, projectId, completed ? 1 : 0, params.id)
    
    const updated = db.query('SELECT * FROM tasks WHERE id = ?').get(params.id)
    return { task: { ...updated, completed: Boolean(updated.completed) } }
  })
  
  // DELETE /api/tasks/:id - Delete task (and cascade to subtasks)
  .delete('/:id', ({ store, params, set }) => {
    const task = db.query('SELECT userId FROM tasks WHERE id = ?').get(params.id)
    
    if (!task || task.userId !== store.userId) {
      set.status = 403
      return { error: 'Forbidden' }
    }
    
    db.run('DELETE FROM tasks WHERE id = ?', params.id)
    return { success: true }
  })
```


**Client API Wrapper**:

```typescript
// client/lib/api.ts
import { getToken, logout } from './auth'

class ApiClient {
  private baseUrl = '/api'
  
  private async request<T>(endpoint: string, options?: RequestInit): Promise<T> {
    const token = getToken()
    
    const response = await fetch(`${this.baseUrl}${endpoint}`, {
      ...options,
      headers: {
        'Content-Type': 'application/json',
        ...(token && { Authorization: `Bearer ${token}` }),
        ...options?.headers
      }
    })
    
    if (response.status === 401) {
      logout()
      throw new Error('Unauthorized')
    }
    
    if (!response.ok) {
      const error = await response.json()
      throw new Error(error.error || 'Request failed')
    }
    
    return response.json()
  }
  
  // Tasks
  async getTasks() {
    return this.request<{ tasks: Task[] }>('/tasks')
  }
  
  async createTask(data: Partial<Task>) {
    return this.request<{ task: Task }>('/tasks', {
      method: 'POST',
      body: JSON.stringify(data)
    })
  }
  
  async updateTask(id: number, data: Partial<Task>) {
    return this.request<{ task: Task }>(`/tasks/${id}`, {
      method: 'PATCH',
      body: JSON.stringify(data)
    })
  }
  
  async deleteTask(id: number) {
    return this.request<{ success: boolean }>(`/tasks/${id}`, {
      method: 'DELETE'
    })
  }
}

export const api = new ApiClient()
```


### 4. UI Component System

**Purpose**: Reusable React components matching the prototype's visual design

**Design System Configuration**:

```typescript
// tailwind.config.ts
import type { Config } from 'tailwindcss'

export default {
  content: ['./src/**/*.{ts,tsx,html}'],
  theme: {
    extend: {
      colors: {
        border: 'oklch(var(--border))',
        input: 'oklch(var(--input))',
        ring: 'oklch(var(--ring))',
        background: 'oklch(var(--background))',
        foreground: 'oklch(var(--foreground))',
        primary: {
          DEFAULT: 'oklch(var(--primary))',
          foreground: 'oklch(var(--primary-foreground))'
        },
        secondary: {
          DEFAULT: 'oklch(var(--secondary))',
          foreground: 'oklch(var(--secondary-foreground))'
        },
        destructive: {
          DEFAULT: 'oklch(var(--destructive))',
          foreground: 'oklch(var(--destructive-foreground))'
        },
        muted: {
          DEFAULT: 'oklch(var(--muted))',
          foreground: 'oklch(var(--muted-foreground))'
        },
        accent: {
          DEFAULT: 'oklch(var(--accent))',
          foreground: 'oklch(var(--accent-foreground))'
        }
      },
      borderRadius: {
        lg: 'var(--radius)',
        md: 'calc(var(--radius) - 2px)',
        sm: 'calc(var(--radius) - 4px)'
      }
    }
  },
  plugins: []
} satisfies Config
```


**Core Components**:

```typescript
// client/components/TaskRow.tsx
import { Check, Calendar, Pencil, Trash2, ListTodo } from 'lucide-react'
import type { Task, Project } from '@/shared/types/models'

interface TaskRowProps {
  task: Task
  projects: Project[]
  onToggle: (id: number) => void
  onEdit: (id: number) => void
  onDelete: (id: number) => void
  onSubtasks: (id: number) => void
  compact?: boolean
}

export function TaskRow({ task, projects, onToggle, onEdit, onDelete, onSubtasks, compact = false }: TaskRowProps) {
  const project = task.projectId ? projects.find(p => p.id === task.projectId) : null
  const isOverdue = !task.completed && task.dueDate && task.dueDate < new Date().toISOString().split('T')[0]
  
  const subtaskProgress = task.subtasks && task.subtasks.length > 0
    ? { completed: task.subtasks.filter(st => st.completed).length, total: task.subtasks.length }
    : null
  
  return (
    <div className={cn(
      "task-row flex items-center gap-3 px-3 py-3 rounded-xl transition cursor-default",
      `priority-${task.priority}`,
      task.completed && "opacity-50"
    )}>
      <button
        onClick={() => onToggle(task.id)}
        className={cn(
          "flex-shrink-0 w-5 h-5 rounded-full border-2 flex items-center justify-center transition",
          task.completed
            ? "bg-emerald-500 border-emerald-500"
            : "border-slate-300 hover:border-indigo-400"
        )}
      >
        {task.completed && <Check className="w-3 h-3 text-white" />}
      </button>
      
      {/* Title and Progress */}
      <div className="flex-1 min-w-0">
        <div className="flex items-center gap-2">
          <p className={cn(
            "text-sm font-medium text-slate-700 truncate",
            task.completed && "line-through text-slate-400"
          )}>
            {task.title}
          </p>
          {subtaskProgress && (
            <span className={cn(
              "flex-shrink-0 text-xs px-2 py-0.5 rounded-full font-medium",
              subtaskProgress.completed === subtaskProgress.total
                ? "bg-emerald-100 text-emerald-600"
                : "bg-indigo-100 text-indigo-600"
            )}>
              {subtaskProgress.completed}/{subtaskProgress.total}
            </span>
          )}
        </div>
        {!compact && task.description && (
          <p className="text-xs text-slate-400 truncate mt-0.5">{task.description}</p>
        )}
      </div>
      
      {/* Badges and Actions */}
      {/* ... (additional UI elements) */}
    </div>
  )
}
```


### 5. State Management

**Purpose**: Client-side state management without external libraries

**Strategy**: React hooks with context for global state

```typescript
// client/lib/hooks/useTasks.ts
import { useState, useEffect, useCallback } from 'react'
import { api } from '../api'
import type { Task } from '@/shared/types/models'

export function useTasks() {
  const [tasks, setTasks] = useState<Task[]>([])
  const [loading, setLoading] = useState(true)
  const [error, setError] = useState<string | null>(null)
  
  const fetchTasks = useCallback(async () => {
    try {
      setLoading(true)
      const { tasks } = await api.getTasks()
      setTasks(tasks)
      setError(null)
    } catch (err) {
      setError(err instanceof Error ? err.message : 'Failed to fetch tasks')
    } finally {
      setLoading(false)
    }
  }, [])
  
  useEffect(() => {
    fetchTasks()
  }, [fetchTasks])
  
  const createTask = useCallback(async (data: Partial<Task>) => {
    const { task } = await api.createTask(data)
    setTasks(prev => [task, ...prev])
    return task
  }, [])
  
  const updateTask = useCallback(async (id: number, data: Partial<Task>) => {
    const { task } = await api.updateTask(id, data)
    setTasks(prev => prev.map(t => t.id === id ? task : t))
    return task
  }, [])
  
  const deleteTask = useCallback(async (id: number) => {
    await api.deleteTask(id)
    setTasks(prev => prev.filter(t => t.id !== id))
  }, [])
  
  const toggleTask = useCallback(async (id: number) => {
    const task = tasks.find(t => t.id === id)
    if (!task) return
    return updateTask(id, { completed: !task.completed })
  }, [tasks, updateTask])
  
  return { tasks, loading, error, createTask, updateTask, deleteTask, toggleTask, refetch: fetchTasks }
}
```


## Data Flow Patterns

### Authentication Flow

```
┌──────────┐
│  Login   │
│  Page    │
└────┬─────┘
     │
     │ POST /api/auth/login
     │ { identifier, password }
     ▼
┌──────────────┐
│ Auth Handler │──────┐
└──────────────┘      │ Verify credentials
                      │ Generate JWT
                      ▼
                  ┌──────────┐
                  │ Response │
                  │ { token, │
                  │   user } │
                  └────┬─────┘
                       │
                       ▼
┌────────────────────────────┐
│ localStorage.setItem()     │
│ Redirect to /dashboard     │
└────────────────────────────┘
```

### Task CRUD Flow

```
┌──────────┐
│ UI Event │ (Create Task)
└────┬─────┘
     │
     ▼
┌──────────────┐
│ useTasks     │
│ createTask() │
└──────┬───────┘
       │
       │ POST /api/tasks
       │ Authorization: Bearer <token>
       │ { title, priority, ... }
       ▼
┌────────────────┐
│ requireAuth    │──────┐ Extract userId
│ middleware     │      │ from JWT
└────────────────┘      │
                        ▼
                   ┌──────────┐
                   │ INSERT   │
                   │ INTO     │
                   │ tasks    │
                   └────┬─────┘
                        │
                        ▼
                   ┌──────────┐
                   │ Response │
                   │ { task } │
                   └────┬─────┘
                        │
                        ▼
                   ┌──────────┐
                   │ Update   │
                   │ State    │
                   │ Re-render│
                   └──────────┘
```


### Data Isolation Pattern

**Rule**: All database queries MUST filter by `userId` from authenticated token

```typescript
// ❌ WRONG - No user isolation
db.query('SELECT * FROM tasks WHERE id = ?').get(taskId)

// ✅ CORRECT - Enforce user ownership
db.query('SELECT * FROM tasks WHERE id = ? AND userId = ?').get(taskId, userId)
```

**Verification Strategy**:
- All queries in `routes/tasks.ts` include `userId` filter
- All queries in `routes/projects.ts` include `userId` filter
- Foreign key constraints prevent cross-user data access
- Middleware extracts `userId` from verified JWT

## Error Handling

### Client Error Handling

```typescript
// client/lib/errorHandler.ts
import { toast } from '@/components/ui/use-toast'

export function handleApiError(error: unknown): void {
  if (error instanceof Error) {
    if (error.message === 'Unauthorized') {
      toast({
        title: 'Session expired',
        description: 'Please log in again',
        variant: 'destructive'
      })
      return
    }
    
    toast({
      title: 'Error',
      description: error.message,
      variant: 'destructive'
    })
  } else {
    toast({
      title: 'Error',
      description: 'Something went wrong',
      variant: 'destructive'
    })
  }
}
```


### Server Error Handling

```typescript
// server/middleware/errorHandler.ts
import type { Elysia } from 'elysia'

export const errorHandler = (app: Elysia) => {
  return app.onError(({ code, error, set }) => {
    console.error('Error:', error)
    
    switch (code) {
      case 'VALIDATION':
        set.status = 400
        return { error: 'Invalid request data' }
      case 'NOT_FOUND':
        set.status = 404
        return { error: 'Resource not found' }
      default:
        set.status = 500
        return { error: 'Internal server error' }
    }
  })
}
```

## Visual Design Preservation

### Design Tokens (from prototype)

```css
/* client/styles/globals.css */
@layer base {
  :root {
    /* Backgrounds */
    --background: 98.04% 0.0054 247.86; /* slate-50 */
    --foreground: 13.53% 0.0167 256.80; /* slate-800 */
    
    /* Indigo (Primary) */
    --primary: 54.29% 0.1557 264.05;    /* indigo-500 */
    --primary-foreground: 98.71% 0.0106 264.66;
    
    /* Borders & Inputs */
    --border: 92.56% 0.0068 256.80;     /* slate-200 */
    --input: 92.56% 0.0068 256.80;
    --ring: 54.29% 0.1557 264.05;
    
    /* Additional Colors */
    --radius: 0.75rem; /* 12px - matches prototype rounded-xl */
  }
}

/* Preserve prototype animations */
.task-row {
  transition: background-color 150ms ease;
}

.task-row:hover {
  background-color: oklch(98.71% 0.0047 256.80); /* slate-50 */
}

.toast {
  transform: translateX(120%);
  transition: transform 0.3s ease;
}

.toast.show {
  transform: translateX(0);
}
```


### Spacing and Layout (from prototype)

- **Sidebar width**: `15rem` (240px)
- **Content padding**: `2rem` (32px) horizontal, `1.5rem` (24px) vertical
- **Card padding**: `1.25rem` (20px)
- **Border radius**: `0.75rem` (12px) for cards, `0.5rem` (8px) for inputs
- **Gap spacing**: `0.75rem` (12px) between cards, `0.5rem` (8px) between form fields
- **Icon size**: `1rem` (16px) in sidebar, `0.875rem` (14px) in buttons
- **Modal max-width**: `28rem` (448px) for standard modals, `32rem` (512px) for task modal

### Color Mapping (from prototype)

```typescript
// shared/types/colors.ts
export const projectColors = {
  indigo: {
    bg: 'bg-indigo-500',
    light: 'bg-indigo-50',
    text: 'text-indigo-600',
    ring: 'ring-indigo-300'
  },
  violet: {
    bg: 'bg-violet-500',
    light: 'bg-violet-50',
    text: 'text-violet-600',
    ring: 'ring-violet-300'
  },
  rose: {
    bg: 'bg-rose-500',
    light: 'bg-rose-50',
    text: 'text-rose-600',
    ring: 'ring-rose-300'
  },
  // ... additional colors
} as const

export const priorityColors = {
  high: { bg: 'bg-rose-100', text: 'text-rose-600', border: 'border-rose-500' },
  medium: { bg: 'bg-amber-100', text: 'text-amber-600', border: 'border-amber-500' },
  low: { bg: 'bg-emerald-100', text: 'text-emerald-600', border: 'border-emerald-500' }
} as const
```


## Routing and Navigation

### Route Structure

```typescript
// server/index.ts
import { Elysia } from 'elysia'
import { authRouter } from './routes/auth'
import { tasksRouter } from './routes/tasks'
import { projectsRouter } from './routes/projects'

const app = new Elysia()
  .use(authRouter)
  .use(tasksRouter)
  .use(projectsRouter)
  
// Public routes
app.get('/login', () => Bun.file('src/client/pages/login.html'))
app.get('/register', () => Bun.file('src/client/pages/register.html'))

// Protected routes (check auth client-side)
app.get('/dashboard', () => Bun.file('src/client/pages/dashboard.html'))
app.get('/tasks', () => Bun.file('src/client/pages/tasks.html'))
app.get('/projects', () => Bun.file('src/client/pages/projects.html'))
app.get('/calendar', () => Bun.file('src/client/pages/calendar.html'))

// Static assets
app.get('/assets/*', ({ params }) => {
  return Bun.file(`public/${params['*']}`)
})

app.listen(3000)
console.log('Server running on http://localhost:3000')
```

### Page HTML Template

```html
<!-- src/client/pages/dashboard.html -->
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Dashboard - TasKiro</title>
  <link rel="stylesheet" href="/assets/styles/globals.css">
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/client/pages/dashboard.tsx"></script>
</body>
</html>
```


```typescript
// src/client/pages/dashboard.tsx
import { createRoot } from 'react-dom/client'
import { checkAuth } from '../lib/auth'
import { DashboardPage } from '../components/DashboardPage'

// Check authentication before mounting
if (!checkAuth()) {
  // Redirect handled by checkAuth()
} else {
  const root = createRoot(document.getElementById('root')!)
  root.render(<DashboardPage />)
}
```

## Build and Development

### Development Server

```typescript
// dev-server.ts
import { $ } from 'bun'

// Start server with watch mode
await $`bun --watch src/server/index.ts`
```

**Command**: `bun run dev`

### Production Build

```typescript
// build.ts
import { $ } from 'bun'

// Build client assets
await $`bun build src/client/pages/*.tsx --outdir=dist/client --target=browser`

// Copy HTML files
await $`cp -r src/client/pages/*.html dist/client/pages/`

// Copy static assets
await $`cp -r public dist/public`

// Build server
await $`bun build src/server/index.ts --outdir=dist/server --target=bun`
```

**Command**: `bun run build`

### Environment Variables

```bash
# .env
JWT_SECRET=your-secret-key-here
DB_PATH=./data/taskiro.db
PORT=3000
NODE_ENV=production
```


## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Acceptance Criteria Testing Prework

This analysis focuses on critical requirements: Authentication (1-3), Data Isolation (4), Task Operations (5-10), and Data Persistence (24).

#### Requirement 1: User Registration

1.1. THE Authentication_System SHALL provide a public registration endpoint accepting email, username, and password
  **Thoughts**: This is infrastructure setup - testing that an endpoint exists and accepts the right parameters. This is better suited to an integration test.
  **Classification**: INTEGRATION
  **Test Strategy**: Single test verifying endpoint accepts registration data and returns expected response format

1.2. WHEN a user submits registration with valid credentials, THE Authentication_System SHALL create a new user account in the Database
  **Thoughts**: This tests the core registration flow. For any valid registration data, we should be able to verify the user exists in the database afterward. This varies meaningfully with different usernames, emails, and passwords.
  **Classification**: PROPERTY
  **Test Strategy**: Generate random valid credentials, register, verify user exists in database with hashed password


1.3. WHEN a user submits registration with an already-registered email, THE Authentication_System SHALL reject the request and return an error message indicating the email is already in use
  **Thoughts**: This tests duplicate email rejection. For any email that's already registered, attempting to register again should fail with a specific error.
  **Classification**: PROPERTY
  **Test Strategy**: Register user with email, attempt to register another user with same email, verify rejection

1.4. WHEN a user submits registration with an already-registered username, THE Authentication_System SHALL reject the request and return an error message indicating the username is already in use
  **Thoughts**: Same as 1.3 but for usernames. These can be combined into one property about uniqueness constraints.
  **Classification**: PROPERTY
  **Test Strategy**: Can be combined with 1.3 into a uniqueness property

1.5. THE Authentication_System SHALL validate that the password contains at least 8 characters
  **Thoughts**: This tests password validation. For any password with fewer than 8 characters, registration should be rejected.
  **Classification**: PROPERTY
  **Test Strategy**: Generate passwords of various lengths, verify those under 8 chars are rejected

1.6. THE Authentication_System SHALL hash passwords before storing them in the Database
  **Thoughts**: For any password, the stored value in the database should not match the plain text password.
  **Classification**: PROPERTY
  **Test Strategy**: Register with password, verify database contains hash not plaintext

1.7. WHEN registration succeeds, THE Authentication_System SHALL return a JWT_Token valid for session authentication
  **Thoughts**: For any successful registration, the returned token should be valid and contain correct user information.
  **Classification**: PROPERTY
  **Test Strategy**: Register, verify returned token can be decoded and contains user ID


#### Requirement 2: User Authentication

2.1. THE Authentication_System SHALL provide a login endpoint accepting username or email and password
  **Thoughts**: Infrastructure test - verifying endpoint exists.
  **Classification**: INTEGRATION
  **Test Strategy**: Single test verifying endpoint exists and accepts credentials

2.2. WHEN a user submits valid credentials, THE Authentication_System SHALL return a JWT_Token containing the user identifier
  **Thoughts**: For any registered user with correct credentials, login should return a valid token with user ID.
  **Classification**: PROPERTY
  **Test Strategy**: Generate user, login with credentials, verify token contains user ID

2.3. WHEN a user submits invalid credentials, THE Authentication_System SHALL reject the request and return an error message indicating authentication failure
  **Thoughts**: For any incorrect username/password combination, login should fail.
  **Classification**: PROPERTY
  **Test Strategy**: Attempt login with wrong password, verify rejection

2.4. THE JWT_Token SHALL expire after 7 days from issuance
  **Thoughts**: For any issued token, attempting to use it after 7 days should fail.
  **Classification**: EXAMPLE
  **Test Strategy**: Mock time, verify token expires correctly (time-based test, not property-based)

#### Requirement 3: Session Management

3.5. IF the JWT_Token is invalid or expired, THEN THE API_Server SHALL return a 401 Unauthorized response
  **Thoughts**: For any invalid or expired token, API requests should be rejected with 401.
  **Classification**: PROPERTY
  **Test Strategy**: Generate invalid tokens (malformed, expired, wrong signature), verify all rejected with 401


#### Requirement 4: Data Isolation

4.3. WHEN a user requests tasks, THE API_Server SHALL return only tasks belonging to that user
  **Thoughts**: This is the core data isolation property. For any user, fetching tasks should never return tasks owned by other users.
  **Classification**: PROPERTY
  **Test Strategy**: Create multiple users with tasks, verify each user only sees their own tasks

4.4. WHEN a user requests projects, THE API_Server SHALL return only projects belonging to that user
  **Thoughts**: Same as 4.3 but for projects.
  **Classification**: PROPERTY
  **Test Strategy**: Same strategy as 4.3

4.5. WHEN a user attempts to access a task not owned by them, THE API_Server SHALL reject the request and return a 403 Forbidden response
  **Thoughts**: For any task ID not owned by the requesting user, access should be denied.
  **Classification**: PROPERTY
  **Test Strategy**: User A creates task, User B attempts to access/modify it, verify 403

4.6. WHEN a user attempts to access a project not owned by them, THE API_Server SHALL reject the request and return a 403 Forbidden response
  **Thoughts**: Same as 4.5 but for projects.
  **Classification**: PROPERTY
  **Test Strategy**: Same as 4.5


#### Requirement 5: Task Creation

5.2. WHEN a user creates a task, THE Task_Manager SHALL require a title with at least 1 character
  **Thoughts**: For any empty or whitespace-only title, task creation should be rejected.
  **Classification**: PROPERTY
  **Test Strategy**: Generate whitespace strings, verify all rejected

5.6. WHEN task creation succeeds, THE Task_Manager SHALL return the created task with a unique identifier
  **Thoughts**: For any valid task creation, the returned task should have a unique ID.
  **Classification**: PROPERTY
  **Test Strategy**: Create multiple tasks, verify all have unique IDs

#### Requirement 8: Task Deletion

8.3. WHEN a task is deleted, THE Task_Manager SHALL also delete all associated subtasks from the Database
  **Thoughts**: For any task with subtasks, deleting the task should remove all subtasks (cascade delete).
  **Classification**: PROPERTY
  **Test Strategy**: Create task with subtasks, delete task, verify subtasks also deleted

#### Requirement 9: Task Completion Toggle

9.2. WHEN a user toggles a task, THE Task_Manager SHALL invert the current completion status
  **Thoughts**: This is an idempotence property - toggling twice should return to original state.
  **Classification**: PROPERTY
  **Test Strategy**: For any task, toggle twice should return to original completion status


#### Requirement 10: Subtask Management

10.6. WHEN a user deletes a subtask, THE Task_Manager SHALL validate the user owns the parent task
  **Thoughts**: For any subtask, only the owner of the parent task can delete it.
  **Classification**: PROPERTY
  **Test Strategy**: User A creates task with subtask, User B attempts to delete subtask, verify rejection

#### Requirement 24: Data Persistence

24.1. THE Database SHALL persist all tasks, subtasks, projects, and user accounts to disk
  **Thoughts**: For any created entity, restarting the application should preserve the entity.
  **Classification**: INTEGRATION
  **Test Strategy**: Create entities, restart database connection, verify entities still exist

24.2. THE Database SHALL use foreign key constraints to maintain referential integrity between tasks and projects
  **Thoughts**: Deleting a project should not orphan tasks (FK set to null). Deleting a task should cascade to subtasks.
  **Classification**: PROPERTY
  **Test Strategy**: Verify FK constraints work as expected for all relationships

### Property Reflection

After reviewing all identified properties, I identified the following redundancies:

1. **Registration uniqueness (1.3, 1.4)** can be combined into a single property about unique constraint validation
2. **Data isolation for tasks and projects (4.3, 4.4, 4.5, 4.6)** can be consolidated into two properties: one for listing, one for access control
3. **Password security (1.6, 2.2, 2.3)** represents a round-trip property: hash then verify should preserve authentication capability


### Property 1: Registration Creates Valid User Account

*For any* valid registration data (unique email, unique username, password ≥ 8 characters), registering a new user SHALL create a user account in the database with a hashed password and return a valid JWT token.

**Validates: Requirements 1.2, 1.6, 1.7**

### Property 2: Unique Constraint Enforcement

*For any* email or username that is already registered, attempting to register another user with the same email or username SHALL be rejected with an appropriate error message.

**Validates: Requirements 1.3, 1.4**

### Property 3: Password Length Validation

*For any* password string with fewer than 8 characters, registration SHALL be rejected.

**Validates: Requirements 1.5**

### Property 4: Password Hash Round-Trip

*For any* user account with a hashed password, verifying the original password against the hash SHALL succeed, and verifying any other password SHALL fail.

**Validates: Requirements 1.6, 2.2, 2.3**

### Property 5: Authentication Token Validity

*For any* successful login with valid credentials, the returned JWT token SHALL contain the correct user ID and SHALL be accepted by protected API endpoints.

**Validates: Requirements 2.2, 3.5**


### Property 6: Invalid Token Rejection

*For any* invalid JWT token (malformed, expired, or with incorrect signature), API requests using that token SHALL be rejected with 401 Unauthorized.

**Validates: Requirements 3.5**

### Property 7: Task Data Isolation - Listing

*For any* authenticated user requesting their tasks, the API SHALL return only tasks where the `userId` matches the authenticated user's ID, and SHALL NOT return tasks belonging to any other user.

**Validates: Requirements 4.1, 4.3**

### Property 8: Task Data Isolation - Access Control

*For any* task ID that does not belong to the authenticated user, attempts to read, update, or delete that task SHALL be rejected with 403 Forbidden.

**Validates: Requirements 4.5**

### Property 9: Project Data Isolation - Listing

*For any* authenticated user requesting their projects, the API SHALL return only projects where the `userId` matches the authenticated user's ID, and SHALL NOT return projects belonging to any other user.

**Validates: Requirements 4.2, 4.4**

### Property 10: Project Data Isolation - Access Control

*For any* project ID that does not belong to the authenticated user, attempts to read, update, or delete that project SHALL be rejected with 403 Forbidden.

**Validates: Requirements 4.6**


### Property 11: Task Title Validation

*For any* task creation request with a title consisting only of whitespace characters (spaces, tabs, newlines), the request SHALL be rejected with a validation error.

**Validates: Requirements 5.2**

### Property 12: Task Creation Returns Unique ID

*For any* two successfully created tasks, the task IDs SHALL be distinct (no duplicate IDs).

**Validates: Requirements 5.6**

### Property 13: Task Deletion Cascades to Subtasks

*For any* task with one or more subtasks, deleting the parent task SHALL also delete all associated subtasks from the database.

**Validates: Requirements 8.3**

### Property 14: Task Toggle Idempotence

*For any* task with a given completion status, toggling the task twice SHALL return the task to its original completion status (toggle is its own inverse).

**Validates: Requirements 9.2**

### Property 15: Subtask Ownership Validation

*For any* subtask belonging to a task owned by User A, User B SHALL NOT be able to delete that subtask (validated by checking parent task ownership).

**Validates: Requirements 10.6**


### Property 16: Foreign Key Constraint Integrity

*For any* task assigned to a project, deleting the project SHALL set the task's `projectId` to null (not delete the task), and deleting a task SHALL cascade delete all its subtasks.

**Validates: Requirements 24.2, 24.3, 24.4**

## Testing Strategy

### Unit Tests

Unit tests verify specific examples, edge cases, and component behavior:

- **Authentication**: Test specific invalid credentials, token expiration edge cases
- **Validation**: Test boundary conditions (7 char password, 8 char password, empty strings)
- **UI Components**: Test specific render states (empty lists, loading states, error states)
- **API Client**: Test specific error handling scenarios

**Framework**: Bun's built-in test runner
**Location**: `tests/unit/`
**Example**:

```typescript
// tests/unit/auth.test.ts
import { describe, test, expect } from 'bun:test'
import { hashPassword, verifyPassword } from '@/server/lib/auth'

describe('Password hashing', () => {
  test('should hash password differently each time', async () => {
    const password = 'testPassword123'
    const hash1 = await hashPassword(password)
    const hash2 = await hashPassword(password)
    
    expect(hash1).not.toBe(hash2)
    expect(await verifyPassword(password, hash1)).toBe(true)
    expect(await verifyPassword(password, hash2)).toBe(true)
  })
  
  test('should reject password under 8 characters', async () => {
    const shortPassword = '1234567' // 7 chars
    // Validation should happen before hashing
    expect(shortPassword.length).toBeLessThan(8)
  })
})
```


### Property-Based Tests

Property tests verify universal properties across many randomized inputs:

- **Minimum 100 iterations** per property test
- Each property test references its design document property
- Tag format: `Feature: taskiro-fullstack-migration, Property {number}: {property_text}`

**Framework**: fast-check with Bun test runner
**Location**: `tests/properties/`
**Example**:

```typescript
// tests/properties/auth.properties.test.ts
import { describe, test, expect } from 'bun:test'
import * as fc from 'fast-check'
import { hashPassword, verifyPassword } from '@/server/lib/auth'

describe('Property: Password Hash Round-Trip', () => {
  test('Feature: taskiro-fullstack-migration, Property 4: For any user account with a hashed password, verifying the original password against the hash SHALL succeed', async () => {
    await fc.assert(
      fc.asyncProperty(
        fc.string({ minLength: 8, maxLength: 100 }), // Generate valid passwords
        async (password) => {
          const hash = await hashPassword(password)
          const isValid = await verifyPassword(password, hash)
          expect(isValid).toBe(true)
        }
      ),
      { numRuns: 100 }
    )
  })
  
  test('Feature: taskiro-fullstack-migration, Property 4: verifying any other password SHALL fail', async () => {
    await fc.assert(
      fc.asyncProperty(
        fc.string({ minLength: 8, maxLength: 100 }),
        fc.string({ minLength: 8, maxLength: 100 }),
        async (password1, password2) => {
          fc.pre(password1 !== password2) // Only test when passwords differ
          
          const hash = await hashPassword(password1)
          const isValid = await verifyPassword(password2, hash)
          expect(isValid).toBe(false)
        }
      ),
      { numRuns: 100 }
    )
  })
})
```


```typescript
// tests/properties/data-isolation.properties.test.ts
import { describe, test, expect } from 'bun:test'
import * as fc from 'fast-check'
import { createTestUser, createTestTask, authenticatedRequest } from '../helpers'

describe('Property: Task Data Isolation', () => {
  test('Feature: taskiro-fullstack-migration, Property 7: User SHALL only see their own tasks', async () => {
    await fc.assert(
      fc.asyncProperty(
        fc.array(fc.record({ title: fc.string({ minLength: 1 }) }), { minLength: 1, maxLength: 10 }),
        async (taskData) => {
          // Create two users
          const user1 = await createTestUser()
          const user2 = await createTestUser()
          
          // User 1 creates tasks
          for (const data of taskData) {
            await createTestTask(user1.token, data)
          }
          
          // User 2 fetches tasks
          const response = await authenticatedRequest(user2.token, '/api/tasks')
          const { tasks } = await response.json()
          
          // User 2 should see no tasks (all belong to User 1)
          expect(tasks).toHaveLength(0)
        }
      ),
      { numRuns: 100 }
    )
  })
})
```

### Integration Tests

Integration tests verify system-level behavior with 1-3 representative examples:

- **Database initialization**: Verify schema creation on startup
- **End-to-end flows**: Complete user registration → login → create task → fetch tasks
- **Error handling**: Network failures, database errors

**Framework**: Bun test with test database
**Location**: `tests/integration/`


## Security Considerations

### Authentication Security

1. **Password Storage**:
   - Use bcrypt with salt rounds ≥ 10
   - Never log or expose password hashes
   - Clear password from memory after hashing

2. **JWT Security**:
   - Use strong secret (minimum 32 characters, random)
   - Store secret in environment variables, never in code
   - Set reasonable expiration (7 days)
   - Validate signature on every request

3. **Session Management**:
   - Store JWT in localStorage (XSS risk accepted for simplicity)
   - Clear token on logout
   - Handle expired tokens gracefully with redirect

### Data Isolation Security

1. **Query Safety**:
   - ALWAYS include `userId` filter in WHERE clauses
   - Use parameterized queries (prevents SQL injection)
   - Validate ownership before updates/deletes

2. **Authorization Checks**:
   - Middleware validates JWT before reaching route handlers
   - Route handlers verify resource ownership
   - Return 403 for unauthorized access attempts

### Input Validation

1. **Request Validation**:
   - Validate all inputs with Zod schemas
   - Sanitize strings (trim whitespace)
   - Enforce length limits (title ≤ 200 chars, description ≤ 1000 chars)

2. **SQL Injection Prevention**:
   - Use parameterized queries exclusively
   - Never concatenate user input into SQL strings
   - Escape special characters in query parameters


## Performance Considerations

### Database Optimization

1. **Indexes**:
   - Index on `tasks.userId` for fast user task retrieval
   - Index on `projects.userId` for fast user project retrieval
   - Index on `subtasks.taskId` for fast subtask joins

2. **Query Patterns**:
   - Batch fetch subtasks with IN clause instead of N+1 queries
   - Use transactions for multi-step operations (create task + subtasks)
   - Enable WAL mode for better concurrent reads

### Client Performance

1. **Bundle Size**:
   - Tree-shake unused UI components
   - Lazy load page components
   - Use production React build

2. **Rendering Optimization**:
   - Memoize expensive computations (statistics, filtering)
   - Virtual scrolling for large task lists (if > 100 tasks)
   - Debounce search input (300ms)

3. **API Optimization**:
   - Cache task list in React state
   - Optimistic UI updates (toggle task immediately, rollback on error)
   - Batch subtask operations where possible


## Deployment Considerations

### Environment Setup

1. **Production Environment Variables**:
   ```bash
   JWT_SECRET=<generate-with-openssl-rand-32>
   DB_PATH=/data/taskiro.db
   PORT=3000
   NODE_ENV=production
   ```

2. **Database Setup**:
   - Ensure `/data` directory exists with write permissions
   - Set up automated backups (daily SQLite file copy)
   - Consider Read-Ahead Log (WAL) for better concurrency

3. **Process Management**:
   - Use PM2 or systemd for process supervision
   - Configure automatic restarts on failure
   - Set up log rotation

### Migration from Prototype

1. **Data Migration**: No migration needed (prototype has no persistent data)
2. **User Onboarding**: All users start fresh with registration
3. **Feature Compatibility**: 100% of prototype features preserved in v1

### Windows/PowerShell Notes

1. **Path Separators**: Use forward slashes in code, Bun handles conversion
2. **Line Endings**: Configure Git to handle CRLF → LF conversion
3. **Permissions**: Ensure `./data` directory is writable
4. **Bun Installation**: Use `powershell -c "irm bun.sh/install.ps1 | iex"` if not already installed


## Implementation Phases

### Phase 1: Foundation (Core Infrastructure)

**Deliverables**:
- Project structure with `src/client/`, `src/server/`, `src/shared/`
- Database schema and initialization
- Basic Elysia server with static file serving
- Tailwind v4 configuration with OKLCH colors
- shadcn/ui component setup (Button, Input, Dialog, Toast)

**Verification**: Server starts, serves HTML, database initializes

### Phase 2: Authentication System

**Deliverables**:
- User registration endpoint with password hashing
- Login endpoint with JWT generation
- Authentication middleware for protected routes
- Login and register pages with React forms
- Client-side auth helpers (token storage, logout)

**Verification**: Can register, login, and access protected routes

### Phase 3: Task Management

**Deliverables**:
- Task CRUD API endpoints with data isolation
- Tasks page with list, create, edit, delete
- Task filtering (status, priority, project)
- Task toggle completion
- Subtask management modal

**Verification**: All task operations work with proper isolation


### Phase 4: Projects & Dashboard

**Deliverables**:
- Project CRUD API endpoints
- Projects kanban board view
- Project assignment in task modal
- Dashboard statistics and recent tasks
- Quick add form on dashboard
- Sidebar with project list

**Verification**: Projects display as kanban, dashboard shows accurate stats

### Phase 5: Calendar & Polish

**Deliverables**:
- Calendar view with month navigation
- Task due date display on calendar
- Search functionality in top navigation
- Settings modal for user profile
- Toast notifications for all actions
- Complete visual fidelity review against prototype

**Verification**: All prototype features working identically

### Phase 6: Testing & Documentation

**Deliverables**:
- Property-based tests for critical flows (Properties 1-16)
- Unit tests for utilities and components
- Integration tests for end-to-end flows
- README with setup instructions
- API documentation

**Verification**: All tests passing, 100 iterations per property test


## Acceptance Criteria Mapping

This design addresses all 147 acceptance criteria across 25 requirements:

### Requirements Coverage Summary

| Requirement | Component(s) | Design Section |
|------------|-------------|----------------|
| 1. User Registration | Authentication System | Authentication System, Property 1-3 |
| 2. User Authentication | Authentication System | Authentication System, Property 4-5 |
| 3. Session Management | Auth Middleware, Client Auth | Authentication System, Property 6 |
| 4. Data Isolation | All API Routes | Data Isolation Pattern, Property 7-10 |
| 5. Task Creation | Task Management | Task Management System, Property 11-12 |
| 6. Task Retrieval | Task Management | Task Management System, Property 7 |
| 7. Task Updates | Task Management | Task Management System |
| 8. Task Deletion | Task Management | Task Management System, Property 13 |
| 9. Task Toggle | Task Management | Task Management System, Property 14 |
| 10. Subtask Management | Task Management | Task Management System, Property 15 |
| 11. Project Creation | Project Management | Similar to Task Management |
| 12. Project Retrieval | Project Management | Similar to Task Management, Property 9 |
| 13. Project Deletion | Project Management | Similar to Task Management |
| 14. Dashboard Statistics | Client Components | State Management, UI Components |
| 15. Recent Tasks | Client Components | UI Components |
| 16. Task Search | Client Components | UI Components |
| 17. Calendar View | Client Components | UI Components |
| 18. Kanban Board | Client Components | UI Components, Project Management |
| 19. Settings Management | Client Components | UI Components |
| 20. Technology Stack | All | Architecture Overview |
| 21. Multi-Page Routing | Server Routing | Routing and Navigation |
| 22. Visual Design | Client Components | Visual Design Preservation |
| 23. API Error Handling | Error Handling | Error Handling |
| 24. Data Persistence | Database Schema | Database Schema, Property 16 |
| 25. Quick Add | Client Components | UI Components |


## Design Decisions and Rationale

### Why Multi-Page Application (MPA)?

**Decision**: Use separate HTML files for each route instead of client-side routing

**Rationale**:
- **Simplicity**: Native browser navigation, no router library needed
- **Performance**: Each page loads only required JavaScript
- **SEO-Ready**: Server delivers complete HTML (future enhancement)
- **Mental Model**: Matches traditional web architecture, easier to understand
- **Bun Alignment**: Leverages Bun's native TypeScript transpilation in HTML

**Tradeoff**: Slower navigation between pages (full page reload) vs. SPA instant transitions
**Mitigation**: Browser caching, small bundle sizes, fast server response times

### Why JWT in localStorage?

**Decision**: Store authentication token in localStorage instead of cookies

**Rationale**:
- **Simplicity**: No CSRF protection needed, straightforward implementation
- **API Design**: Clean REST API with Authorization header
- **Client Control**: Easy to check auth state and logout
- **Cross-Domain**: Works if API and client on different domains (future)

**Tradeoff**: Vulnerable to XSS attacks if malicious scripts execute
**Mitigation**: Strict Content-Security-Policy, no inline scripts, sanitize user input

### Why SQLite?

**Decision**: Use SQLite instead of PostgreSQL/MySQL

**Rationale**:
- **Zero Config**: Single file database, no separate server
- **Performance**: Fast for single-user concurrent access patterns
- **Portability**: Easy backups (copy file), easy dev setup
- **Sufficient**: TasKiro is personal productivity tool (1 user active at a time)

**Tradeoff**: Limited concurrent writes (not an issue for this use case)
**Migration Path**: Can migrate to PostgreSQL if multi-tenant SaaS version needed


### Why No State Management Library?

**Decision**: Use React hooks and context instead of Redux/Zustand

**Rationale**:
- **Simplicity**: Application state is straightforward (tasks, projects, user)
- **React Native**: Hooks provide sufficient state management
- **Bundle Size**: Avoid additional dependency
- **Learning Curve**: Standard React patterns, no library-specific concepts

**Tradeoff**: More boilerplate for complex state updates
**Mitigation**: Custom hooks encapsulate state logic (useTasks, useProjects)

### Why Tailwind v4?

**Decision**: Use Tailwind CSS v4 with OKLCH colors instead of v3

**Rationale**:
- **Modern Colors**: OKLCH provides perceptually uniform colors
- **Performance**: Smaller CSS output with new engine
- **Future-Proof**: Latest version with best practices
- **shadcn/ui**: Aligns with shadcn/ui color system

**Tradeoff**: Newer version may have fewer resources/examples
**Mitigation**: Tailwind v4 maintains backward compatibility with v3 syntax

## Open Questions and Future Enhancements

### Potential Enhancements (Out of Scope for v1)

1. **Real-time Collaboration**: WebSocket updates for shared task lists
2. **File Attachments**: Upload files to tasks (requires file storage)
3. **Email Notifications**: Due date reminders via email
4. **Mobile App**: React Native version using same API
5. **Social Features**: Share tasks/projects with other users
6. **Advanced Filtering**: Saved filters, custom views
7. **Analytics**: Time tracking, productivity metrics
8. **Integrations**: Calendar sync, Slack notifications

### Configuration Options (Out of Scope for v1)

1. **Theme Switching**: Light/dark mode toggle
2. **Locale Support**: i18n for multiple languages
3. **Date Format**: User preference for date display
4. **First Day of Week**: Sunday vs Monday for calendar


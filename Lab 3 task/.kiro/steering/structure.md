                                                                    # Project Structure

## Overview

This is a single-file web application with minimal project structure. All application code is contained within a single HTML file.

## File Organization

```
Lab 3 task/
├── .kiro/
│   ├── specs/              # Specification files for features
│   └── steering/           # AI assistant steering rules
│       ├── product.md      # Product overview
│       ├── tech.md         # Technology stack details
│       └── structure.md    # This file
└── index.html              # Main application file (everything in one file)
```

## Application Architecture

### Single HTML File Structure

The `index.html` contains all application code organized into sections:

#### 1. Head Section
- Meta tags (charset, viewport)
- Page title
- External CDN scripts (Tailwind CSS, Lucide Icons)
- Embedded CSS styles

#### 2. CSS Styles (in-file)
Custom styles organized by concern:
- Visibility overrides
- Layout helpers (sidebar, scrollbar)
- Component styles (task cards, checkboxes, modals, dropdowns)
- Animation keyframes
- Priority dot colors
- Tag pills
- Empty states

#### 3. Body Structure
HTML organized into major sections:

- **Sidebar** (`<aside id="sidebar">`)
  - Logo and branding
  - Search input
  - Navigation menu (Dashboard, Today, All Tasks, Tags, Trash)
  - Projects list (dynamically populated)
  - User profile section

- **Main Content** (`<main>`)
  - Sticky header with view title, sort/filter controls, add task button
  - View containers (switched dynamically):
    - Dashboard view (stats, progress, recent tasks)
    - Today view (today's tasks)
    - All Tasks view (all tasks)
    - Project view (tasks by project)
    - Tags view (tasks organized by tags)
    - Trash view (deleted tasks)

#### 4. JavaScript (not shown in file read)
Application logic includes:
- Navigation functions (`navigate()`)
- Task CRUD operations
- Project management
- Filter/sort logic
- Modal management
- Toast notifications
- LocalStorage persistence

## Key Design Patterns

### View Switching
- Only one view section visible at a time
- Views switched via `hidden` class
- Navigation highlights active view

### Component Reuse
- Task cards rendered dynamically
- Dropdowns toggle visibility
- Modals overlay content
- Toast notifications stack in corner

### State Management
- All data stored in localStorage
- UI re-renders on data changes
- No external state management library

## Development Conventions

### Naming Conventions
- IDs use hyphen-case: `#view-dashboard`, `#task-list`
- Functions use camelCase: `openAddTask()`, `toggleDropdown()`
- Data attributes use hyphen-case: `data-view`, `data-priority`

### CSS Organization
- Utility classes from Tailwind preferred
- Custom CSS for complex components (checkboxes, animations)
- BEM-like naming for custom classes: `.task-card`, `.task-check`, `.task-title`

### JavaScript Patterns
- Inline event handlers for buttons: `onclick="navigate('dashboard')"`
- DOM manipulation via getElementById
- No frameworks or libraries beyond CDN-loaded utilities

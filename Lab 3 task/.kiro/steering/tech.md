# Technology Stack

## Core Technologies

- **HTML5**: Semantic markup with modern document structure
- **CSS3**: Custom styles with modern features (flexbox, grid, animations)
- **JavaScript**: Vanilla JS for application logic and DOM manipulation

## External Dependencies

### Styling & UI
- **Tailwind CSS** (via CDN): Utility-first CSS framework for rapid UI development
  - Loaded from: `https://cdn.tailwindcss.com`
  - Used for: Layout, spacing, colors, responsive design

### Icons
- **Lucide Icons** (via UMD CDN): Open-source icon library
  - Loaded from: `https://unpkg.com/lucide@latest/dist/umd/lucide.js`
  - Used for: All UI icons throughout the application

## Architecture

### Single-Page Application (SPA) Pattern
- No build tools or bundlers required
- All code contained in a single HTML file
- In-file CSS styles (no external stylesheets)
- Client-side rendering and state management

### Data Persistence
- Uses browser's `localStorage` for data storage
- No backend database required
- Data persists across browser sessions

### Component Structure
- Sidebar navigation (fixed, 264px width)
- Main content area (views switch dynamically)
- Modal dialogs for task/project creation
- Toast notifications for user feedback

## Common Commands

This is a static web application with no build process. 

### Running the Application
Simply open `index.html` in a modern web browser. No server required for basic functionality.

### Development
- Edit `index.html` directly
- Refresh browser to see changes
- Use browser DevTools for debugging

### No Build/Test Commands
- No compilation, bundling, or transpilation needed
- No npm, yarn, or package manager required
- No test framework configured (all dependencies loaded via CDN)

## Browser Compatibility

Designed for modern browsers supporting:
- ES6+ JavaScript
- CSS Grid and Flexbox
- CSS Custom Properties
- localStorage API

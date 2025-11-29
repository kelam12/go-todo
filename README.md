# Go Todo Platform

This application demonstrates a complete web application architecture using Go's Echo framework with Templ templating language and HTMX for enhanced user interactions. The platform provides todo list management with user authentication and a responsive interface.

## Technology Stack

- **Backend**: Go with Echo web framework
- **Templating**: Templ language (compiles to Go code)
- **Frontend**: HTMX for dynamic interactions
- **Styling**: Tailwind CSS with DaisyUI components
- **Database**: SQLite with CRUD operations
- **Development**: Air for hot reloading

## Architecture

The application follows an onion architecture pattern with clear separation of concerns:

- **Handlers**: HTTP request handling and response management
- **Services**: Business logic and data processing
- **Database**: Data persistence layer
- **Views**: Templ templates for UI rendering
- **Middleware**: Session authentication and error handling

## Key Features

### Authentication & Security
- Session-based authentication with middleware protection
- Secure password handling with show/hide functionality
- Route protection for authenticated users only

### Todo Management
- Full CRUD operations for todo items
- Task creation, updating, and deletion
- Persistent storage with SQLite

### User Experience
- HTMX-powered interactions without page reloads
- Centralized HTTP error handling with user-friendly messages
- Responsive design with Tailwind CSS and DaisyUI
- Real-time alerts and notifications

### Development Experience
- Hot reloading with Air during development
- Strongly typed Templ templates with compile-time error checking
- Structured error handling across all layers

## Prerequisites

- Go 1.19+
- Node.js (for CSS processing)
- Air for hot reloading
- Templ binary for template compilation

## Installation & Setup

### CSS Processing
```bash
cd tailwind
npm install
npm run build-css-prod  # Production build
# or npm run watch-css for development
```

### Template Compilation
```bash
templ generate --watch
```

### Development
```bash
air  # Starts development server with hot reload
```

### Production Build
```bash
go build -ldflags="-s -w" -o ./bin/main .
./bin/main  # Run production binary
```

## Project Structure

```
cmd/          Application entry point
handlers/     HTTP request handlers
services/     Business logic layer
db/           Database operations and migrations
views/        Templ template files
assets/       Static assets
tailwind/     CSS processing configuration
```

## Development Tools

- **Air**: Hot reloading for Go development
- **Templ VS Code Extension**: Syntax highlighting and autocompletion
- **Templ CLI**: Template compilation and watching

## Error Handling

The application implements centralized HTTP error handling that provides consistent error responses across all routes. Errors are properly formatted and displayed to users with appropriate status codes and messages.

## Session Management

User sessions are managed through cookies with proper security measures. Middleware protects routes that require authentication and manages user state throughout the application.

## Related Projects

This project is a Go implementation similar to several other framework implementations including:
- Flask with HTMX and Jinja2
- Go Fiber with Templ and HTMX
- Rust Axum with Askama and HTMX

## License

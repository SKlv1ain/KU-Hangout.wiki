

# Code Base Rules

## General Rules
- Every function must have a comment explaining its purpose, parameters, and return values.
- Each commit must have a clear and descriptive commit message.
- For new features, always create a new branch instead of committing directly to `main`.
- Before merging, all pull requests must be reviewed by at least 2 team members.
- Follow consistent naming conventions:
  - Python: `snake_case` for functions and variables, `PascalCase` for classes
  - JavaScript: `camelCase` for functions and variables, `PascalCase` for components
  - React Components: `PascalCase` (e.g., `UserProfile.jsx`)
  - CSS Classes: `kebab-case` (e.g., `user-profile`)
- Do not leave unused variables, commented-out code, or debug prints in final commits.

## Frontend Rules
- Use functional components with hooks instead of class components
- Keep components small and focused on single responsibility
- Use React Context for global state management
- Implement proper error boundaries
- Use TypeScript-style prop validation with PropTypes or Zod
- Follow React Bootstrap component patterns

## Backend Rules
- Use Django REST Framework serializers for data validation
- Implement proper error handling with appropriate HTTP status codes
- Use Django's built-in authentication and permissions
- Write comprehensive tests for all API endpoints
- Use Django's migration system for database changes
- Follow Django's model naming conventions

## Branch Naming Conventions
- Development branches:
  - Backend → `dev-backend/feature-name`
  - Frontend → `dev-frontend/feature-name`
- Examples:
  - `dev-backend/user-auth`
  - `dev-frontend/login-page`
  - `dev-frontend/navbar-component`
  - `dev-backend/plan-management`

## File Organization
- Keep related files in appropriate directories
- Use descriptive file names
- Group similar functionality together
- Maintain consistent folder structure across frontend and backend

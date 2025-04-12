# My Recipe Book - Project Structure Documentation

## Overview
This project is a recipe management application built with a React frontend and Node.js/Express backend, using MongoDB as the database.

## Project Structure
```
my-recipe-book/
├── .devcontainer/ # Development container configuration
├── frontend/ # React frontend application
├── backend/ # Express backend application
├── doc/ # API documentation
└── docker-compose.yml # Docker composition for all services
```
## Frontend Structure (`/frontend`)
```
frontend/
├── app/ # Main application code
├── public/ # Static files
├── .react-router/ # React Router configuration
├── node_modules/ # Dependencies
├── Dockerfile.frontend # Frontend container configuration
├── package.json # Project dependencies and scripts
├── tsconfig.json # TypeScript configuration
├── vite.config.ts # Vite bundler configuration
└── react-router.config.ts # Router configuration
```
### Key Frontend Components
- `app/`: Contains React components, hooks, and business logic
- `public/`: Static assets like images, fonts, and the index.html
- `.react-router/`: Router configuration and route definitions
- `vite.config.ts`: Configuration for the Vite development server and build tools

## Backend Structure (`/backend`)
```
backend/
├── src/ # Source code
├── tests/ # Test files
├── node_modules/ # Dependencies
├── Dockerfile.backend # Backend container configuration
└── package.json # Project dependencies and scripts
```
```
backend/src/
├── app.js                 # Express app setup & server startup
├── config/
│   └── db.js              # Database connection configuration
├── models/
│   └── userModel.js       # User schema with UUID generation
├── repositories/
│   └── userRepository.js  # Data access for User model
├── services/
│   └── userService.js     # Business logic for user operations
├── controllers/
│   └── userController.js  # HTTP request handling
└── routes/
    └── userRoutes.js      # API route definitions
```
### Key Backend Components
- `src/`: Contains the Express server code, routes, controllers, and models
- `tests/`: Unit and integration tests
- `package.json`: Defines project dependencies and scripts like `npm run dev`

## Docker Configuration
- `docker-compose.yml`: Orchestrates three main services:
  - `frontend`: React application (port 5174)
  - `backend`: Express API (port 5000)
  - `database`: MongoDB instance (port 27017)
  - `prism-mock`: API mocking service (port 4010)

## Development Environment
- Uses VS Code Dev Containers for consistent development environment
- Includes pre-configured extensions for:
  - ESLint
  - Prettier
  - React/JS snippets
  - REST Client

## API Documentation
- OpenAPI/Swagger documentation located in `/doc/openapi.yaml`
- Can be tested using the Prism mock server

## Getting Started
1. Open in VS Code with Dev Containers extension
2. Frontend development server: `cd frontend && npm run dev`
3. Backend development server: `cd backend && npm run dev`
4. Access the application at:
   - Frontend: http://localhost:5174
   - Backend API: http://localhost:5000
   - Prism mock server: http://localhost:4010
   - DataBase: http://localhost:27017 


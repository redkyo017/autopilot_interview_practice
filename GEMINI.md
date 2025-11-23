# Project Overview

This is a full-stack application with a Go backend and a React frontend. The project is a modular monolith with a clean, layered architecture. It uses `mise` for environment management and Docker for services.

The backend is a Go application using the Chi router and Huma for the API. It uses PostgreSQL for the database and `dbmate` for migrations. The backend is divided into modules, such as `identity` and `payment`.

The frontend is a React application built with Vite. It uses React Router for routing, Tailwind CSS for styling, and `@tanstack/react-query` for data fetching. The project also includes a shared UI library built with Radix UI and `shadcn`.

# Building and Running

The project uses `mise` to manage dependencies and run scripts.

**Setup:**

1.  Install `mise`: `curl https://mise.run | sh`
2.  Trust the `.mise.toml` file: `mise trust`
3.  Install tools: `mise install`
4.  Install project dependencies: `mise setup`
5.  Setup Docker services: `mise reset`

**Development:**

*   Start all services: `mise dev`
*   View local development URLs: `mise domains`

**Testing:**

The `README.md` does not specify how to run tests.

*   **TODO:** Add instructions for running tests.

# Development Conventions

*   **Commits:** The project uses [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/).
*   **Backend:** The backend follows a modular monolith architecture. Each module has its own handlers, services, and stores.
*   **Frontend:** The frontend is a React application with a component-based architecture. It uses a shared UI library for components.
*   **API:** The API is defined using the OpenAPI specification. The frontend uses a generated client to interact with the API.
*   **Styling:** The project uses Tailwind CSS for styling.
*   **CI/CD:** The project has a CI/CD pipeline defined in `.github/workflows/ci.yml` that runs formatter/linter checks, security checks, and unit tests.

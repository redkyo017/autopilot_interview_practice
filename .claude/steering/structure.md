# Project Structure & Conventions

## Monorepo Organization

```
autopilot_interview/
├── apps/                      # Frontend applications
│   ├── dashboard/             # Main dashboard React app
│   └── assets/                # Static assets service
├── backends/                  # Backend services
│   ├── api/                   # API Gateway (modular monolith)
│   └── internal/              # Shared backend packages
├── packages/                  # Shared libraries
│   ├── api/                   # TypeScript API client (generated)
│   ├── ui/                    # Shared UI component library
│   └── typescript-config/     # Shared TypeScript configs
└── tools/                     # Development tools and utilities
```

## Backend Structure (Modular Monolith)

### Module Organization Pattern

Each backend module follows a consistent layered architecture:

```
backends/api/internal/{module}/
├── handler/                   # HTTP layer
│   └── v1/                    # API version
│       ├── {resource}.go      # Resource handlers (e.g., apikey.go)
│       └── v1.go              # Version registration
├── service/                   # Business logic layer
│   └── {service}.go           # Domain services
├── store/                     # Data access layer
│   └── {store}.go             # Database operations
├── model/                     # Domain models
│   └── {model}.go             # Data structures
├── module.go                  # Module registration
└── {module}.go                # Module core logic
```

### Existing Modules

1. **Identity Module** (`backends/api/internal/identity/`)
   - Authentication and authorization
   - API key management
   - User management
   - OAuth connections
   - Two-factor authentication
   - Session handling

2. **Payment Module** (`backends/api/internal/payment/`)
   - Payment processing
   - External payment processor integration
   - Payment domain models

### Shared Backend Packages (`backends/internal/`)

```
backends/internal/
├── cmd/                       # CLI commands
├── core/                      # Core services (DB, HTTP, Storage)
├── grpc/                      # gRPC utilities
├── http/                      # HTTP utilities
├── pb/                        # Protocol Buffer definitions
├── pbgen/                     # Generated gRPC code
└── types/                     # Shared types
```

### Backend Package Organization (`backends/api/pkg/`)

```
pkg/
├── app/                       # Application core
│   ├── mocks/                 # Mock implementations
│   ├── config.go              # Configuration management
│   ├── container.go           # Dependency injection container
│   └── turnstile.go           # Security features
├── httpx/                     # HTTP utilities
├── middleware/                # HTTP middleware
└── testutil/                  # Testing utilities
```

### Supporting Directories

```
backends/api/
├── migrations/                # Database migrations (dbmate)
├── seeders/                   # Database seed data
├── templates/                 # Email templates
├── locales/                   # i18n translation files
├── main.go                    # Application entry point
├── debug.go                   # Debug-mode configuration
└── release.go                 # Release-mode configuration
```

## Frontend Structure

### Dashboard App (`apps/dashboard/`)

```
apps/dashboard/
├── app/                       # Application code
│   ├── routes/                # File-based routes (React Router)
│   ├── components/            # Page-specific components
│   └── ...
├── public/                    # Static assets
├── vite.config.ts             # Vite configuration
├── react-router.config.ts     # React Router configuration
├── tsconfig.json              # TypeScript configuration
└── package.json               # Dependencies
```

### Shared UI Library (`packages/ui/`)

- Built with Radix UI primitives
- Styled with Tailwind CSS
- Components follow shadcn patterns
- Shared across all frontend apps

### API Client Library (`packages/api/`)

- Auto-generated from OpenAPI specification
- Type-safe API client for frontend apps
- Generated via `mise gen:openapi`

## Naming Conventions

### Go (Backend)

**Files:**
- Lowercase with underscores: `api_key.go`, `two_factor.go`
- Test files: `{name}_test.go`
- Main entry: `main.go`
- Module entry: `module.go`

**Packages:**
- Lowercase, single word preferred: `identity`, `payment`, `store`
- Version packages: `v1`, `v2`

**Types:**
- PascalCase for exported: `User`, `APIKey`, `PaymentProcessor`
- camelCase for unexported: `config`, `container`

**Functions/Methods:**
- PascalCase for exported: `CreateUser`, `ValidateAPIKey`
- camelCase for unexported: `hashPassword`, `generateToken`

### TypeScript/React (Frontend)

**Files:**
- camelCase for utilities: `apiClient.ts`, `useAuth.ts`
- PascalCase for components: `UserProfile.tsx`, `LoginForm.tsx`
- kebab-case for routes: `user-settings.tsx`

**Components:**
- PascalCase: `UserDashboard`, `PaymentForm`

**Functions/Hooks:**
- camelCase: `useUserAuth`, `fetchPayments`
- Hooks prefix: `use*`

**Types/Interfaces:**
- PascalCase: `User`, `PaymentRequest`, `AuthResponse`

## File Organization Patterns

### Creating a New Backend Module

1. Create module directory: `backends/api/internal/{module}/`
2. Implement layers in order:
   - `model/` - Define domain models
   - `store/` - Implement data access
   - `service/` - Implement business logic
   - `handler/v1/` - Implement HTTP handlers
   - `module.go` - Register module
3. Add migrations: `backends/api/migrations/`
4. Add tests: `*_test.go` files alongside implementation

### Creating a New API Endpoint

1. Define handler in `handler/v1/{resource}.go`
2. Use Huma for OpenAPI auto-generation
3. Implement service logic in `service/{service}.go`
4. Implement data operations in `store/{store}.go`
5. Run `mise gen:openapi` to update TypeScript client
6. Write tests with mocks using mockery

### Creating a New Frontend Feature

1. Add route file: `apps/dashboard/app/routes/{route}.tsx`
2. Create components in same directory or shared components
3. Use generated API client from `@autopilot/api`
4. Leverage UI components from `@autopilot/ui`
5. Use TanStack Query for data fetching

## Testing Patterns

### Backend Testing

**Location:** Tests live alongside implementation files as `{name}_test.go`

**Requirements:**
- Use `testify` for assertions
- Generate mocks with `mockery`
- Enable race detection
- Use table-driven tests for multiple cases
- Mock external dependencies (database, external APIs)

**Test Structure:**
```go
func TestServiceMethod(t *testing.T) {
    // Arrange
    mockStore := mocks.NewMockStore(t)
    service := NewService(mockStore)

    // Act
    result, err := service.Method()

    // Assert
    require.NoError(t, err)
    assert.Equal(t, expected, result)
}
```

**Run Tests:**
```bash
mise test              # All tests
mise test:backends     # Backend tests only
```

### Frontend Testing

**Note:** Testing instructions not yet specified in README (marked as TODO in GEMINI.md)

## Code Generation

### Automatic Generation

Run `mise gen` to generate all code:
- OpenAPI specification from Go handlers
- TypeScript API client from OpenAPI spec
- Go mocks from interfaces
- Type definitions for React Router

### Manual Generation

- `mise gen:openapi` - OpenAPI spec and TypeScript client only
- `mise gen:backends` - Go code generation and mocks
- `mise gen:apps` - Frontend type generation

## Database Patterns

### Migrations

**Location:** `backends/api/migrations/`

**Best Practices:**
- All schema changes via dbmate migrations
- Never manually modify production database
- Use descriptive migration names
- Each module can have isolated database tables

**Commands:**
```bash
mise api db:migrate    # Run pending migrations
mise api db:rollback   # Rollback last migration
```

### Module Data Isolation

- Each module owns its data store
- No direct cross-module database access
- Use service layer for cross-module communication
- Support for module-specific S3 buckets (e.g., `autopilot-development-identity`)

## API Design Patterns

### Versioning

- Version endpoints using path versioning: `/v1/users`, `/v2/users`
- Handlers organized in version directories: `handler/v1/`, `handler/v2/`
- Maintain backwards compatibility within major versions

### OpenAPI-First

- Define APIs using Huma's OpenAPI integration
- Auto-generate OpenAPI spec from Go handler annotations
- TypeScript client auto-generated from spec
- API documentation available via Scalar UI

### RESTful Conventions

- Follow patterns established in existing modules
- Use proper HTTP verbs: GET, POST, PUT, PATCH, DELETE
- Use conventional HTTP status codes
- Resource-oriented URLs

## Error Handling

### Backend

- Use structured logging with context
- Include trace IDs for request tracking
- Leverage OpenTelemetry for distributed tracing
- Wrap errors with context using `fmt.Errorf`
- Return appropriate HTTP status codes

### Frontend

- Handle errors in TanStack Query error boundaries
- Display user-friendly error messages
- Log errors with context for debugging

## Development Workflow

### Hot Reload

All services support hot reload:
- Backend: Changes to `.go` files trigger rebuild
- Frontend: Vite HMR for instant updates
- OpenAPI: Changes to handlers regenerate spec

### Pre-commit Hooks

Automatically runs on commit:
1. Code generation (`mise gen`)
2. Type checking and linting (`mise check`)
3. Verifies no uncommitted changes

### Code Quality Checks

Run `mise check` to run all checks:
- TypeScript type checking
- Biome linting/formatting
- Go vet and golangci-lint
- No warnings or errors allowed

## Environment Configuration

- Use `mise.toml` for tool versions and tasks
- Use `.env` files for secrets (never commit)
- Use `config.go` for application configuration
- Environment variables for runtime config

## Commit Conventions

**Format:** Conventional Commits (enforced by commitlint)

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:** `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`

**Example:**
```
feat(identity): add API key rotation endpoint

Implement endpoint to rotate API keys for security.
Includes validation and audit logging.

Closes #123
```

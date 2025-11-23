# Technology Stack

## Frontend Technologies

### Core Framework
- **React 19** - Latest React with modern features
- **TypeScript** - Strict type safety across frontend codebase
- **React Router 7** - File-based routing with type-safe routes

### Build & Development Tools
- **Vite 7** - Fast build tool with HMR (Hot Module Replacement)
- **PNPM** - Fast, efficient package manager for monorepo
- **Biome** - Fast linter and formatter for JavaScript/TypeScript

### UI & Styling
- **Tailwind CSS 4** - Utility-first CSS framework
- **Radix UI** - Headless UI component library
- **shadcn** - Component library built on Radix UI

### State & Data Management
- **TanStack Query** - Server state management and data fetching
- **React Query Devtools** - Development tools for debugging queries

### Internationalization
- **i18next** - Internationalization framework
- **react-i18next** - React bindings for i18next
- **i18next-browser-languagedetector** - Language detection
- **i18next-http-backend** - Backend loader for translations

### API Integration
- **@autopilot/api** - Generated TypeScript client from OpenAPI spec
- **Scalar API Reference** - Interactive API documentation

## Backend Technologies

### Core Framework & Language
- **Go 1.25+** - Modern Go version with latest features
- **Modular Monolith Architecture** - Clean module boundaries with monolithic deployment

### HTTP Framework
- **Huma v2** - Modern HTTP API framework with OpenAPI support
- **Chi Router v5** - Lightweight, composable HTTP router
- **Chi CORS** - CORS middleware
- **Chi HTTPRate** - Rate limiting middleware

### Database & Persistence
- **PostgreSQL** - Primary relational database (via pgx driver v5)
- **pgx/v5** - High-performance PostgreSQL driver
- **sqlx** - SQL extensions for Go
- **dbmate** - Database migration tool

### Caching & In-Memory Storage
- **Redis/Valkey Cluster** - Distributed caching and session storage
- **go-redis/v9** - Redis client for Go

### Background Jobs & Queues
- **River** - Background job processing for Go
- **RiverUI** - Web UI for monitoring background jobs

### File Storage
- **AWS S3** - Object storage (production)
- **MinIO** - S3-compatible storage (local development)
- **aws-sdk-go-v2** - AWS SDK for Go

### Email
- **go-mail** - Email sending library
- **Mailpit** - Email testing tool (local development)

### Authentication & Security
- **golang.org/x/crypto** - Cryptography packages
- **pquerna/otp** - One-time password (TOTP/HOTP) support
- **Turnstile** - Cloudflare Turnstile integration
- **go-qrcode** - QR code generation for 2FA

### Observability & Monitoring
- **OpenTelemetry** - Distributed tracing and metrics
  - `otel` - Core OpenTelemetry SDK
  - `otelhttp` - HTTP instrumentation
  - `otelgrpc` - gRPC instrumentation
  - `otlptrace` - OTLP trace exporter
- **Structured Logging** - Context-aware logging with trace IDs

### Payment & External Integrations
- **go-money** - Money handling library
- **Stripe Integration** - Payment processor
- **Adyen Integration** - Payment processor
- **FiatPE Integration** - Payout processor
- **XpressFlow Integration** - Payout processor

### Testing & Mocking
- **testify** - Testing toolkit with assertions and mocks
- **mockery** - Mock generation tool
- **gotestsum** - Enhanced test runner with better output
- **Race Detector** - Concurrent bug detection (enabled via `-race` flag)

### Code Quality & Linting
- **golangci-lint** - Go linter aggregator
- **commitlint** - Conventional commit message linting
- **Biome** - Frontend linting and formatting

### Development Tools
- **Mise** - Development environment and task management
- **Watchexec** - File watcher for auto-reload
- **Cobra** - CLI framework for Go commands

### Infrastructure
- **Docker & Docker Compose** - Container orchestration for local development
- **gRPC** - Internal service communication
- **Protocol Buffers** - Data serialization

## Development Workflow Tools

### Monorepo Management
- **PNPM Workspaces** - Frontend package management
- **Go Modules** - Backend dependency management

### Code Generation
- **OpenAPI Specification** - API contract definition
- **Huma OpenAPI Generator** - Auto-generate OpenAPI from Go handlers
- **TypeScript Client Generation** - Auto-generate API client from OpenAPI
- **mockery** - Mock generation from Go interfaces
- **stringer** - String method generation for enums

### CI/CD
- **Pre-commit Hooks** - Automated code generation and checks
- **GitHub Actions** - CI/CD pipeline (if configured)

## Technical Constraints

### Performance
- Hot reload required for both frontend and backend
- Fast feedback loops essential for interview setting
- Response times should be minimal for local development

### Security
- No hardcoded credentials
- Use environment variables for configuration
- Proper input validation (avoid OWASP Top 10 vulnerabilities)
- API key authentication for entity identification

### Best Practices
- **Error Handling**: Structured logging with context and trace IDs
- **Database**: Migration-first approach, no manual SQL changes
- **API Design**: Follow patterns in README.md and existing modules
- **Testing**: Focus on mocks, stubs, and spies as per interview criteria
- **Code Style**:
  - Go: Follow Go conventions, use golangci-lint
  - TypeScript: Use Biome for formatting and linting
  - Commits: Conventional commits enforced

## Version Requirements

**Go**: 1.24.0+ (specified in go.mod)
**Node.js**: 24.5.0 (specified in mise.toml)
**PNPM**: 10.15.0
**TypeScript**: 5.9.2+

## Local Development Services

- **PostgreSQL**: localhost:5432
- **Redis/Valkey**: localhost:6379
- **MinIO**: localhost:9000 (API), localhost:9001 (Console)
- **Mailpit**: localhost:8025
- **API Gateway**: localhost:3001
- **Dashboard**: localhost:3000
- **DB Admin UI**: localhost:8081

# Design Document: API Key Management System

## Overview

This design implements a complete **API Key Management System** for the Autopilot platform, enabling programmatic API access through the `X-Api-Key` HTTP header. The implementation follows the established **modular monolith architecture** with a clean layered pattern (handler → service → store) that mirrors the existing session-based authentication system.

**Key Design Principles:**
- **Extend, Don't Reinvent**: Leverage existing authentication infrastructure and patterns
- **Security First**: Follow OWASP best practices, use bcrypt hashing, implement proper authorization
- **Interview Ready**: Designed for 60-minute implementation with clear milestones
- **Production Quality**: Include proper error handling, audit logging, and testing

The system adds API key authentication as an alternative to session-based auth while maintaining the same authorization model (entity-based RBAC).

## Steering Document Alignment

### Technical Standards (tech.md)

**Technology Stack Compliance:**
- ✅ **Go 1.25+**: All code written in Go following project conventions
- ✅ **Huma v2**: HTTP handlers with OpenAPI auto-generation
- ✅ **Chi Router**: Middleware integration for authentication
- ✅ **PostgreSQL + pgx/v5**: Database with prepared statements
- ✅ **bcrypt**: Password hashing library (cost 12)
- ✅ **testify**: Unit testing with assertions
- ✅ **mockery**: Mock generation for interfaces
- ✅ **dbmate**: Database migrations

**Security Compliance:**
- ✅ Use `crypto/rand` for cryptographically secure random generation
- ✅ Never store plaintext secrets
- ✅ Structured logging with context (entity_id, user_id, trace_id)
- ✅ Input validation with parameterized queries
- ✅ OWASP Top 10 consideration (injection, broken authentication)

**Performance Standards:**
- ✅ Authentication lookup <10ms (indexed database query)
- ✅ Async updates for non-blocking operations (last_used_at)
- ✅ Connection pooling via existing `core.DB`

### Project Structure (structure.md)

**Module Organization:**
```
backends/api/internal/identity/
├── model/api_key.go           # NEW: API key domain model
├── store/api_key.go           # NEW: Database operations
├── service/api_key.go         # NEW: Business logic
├── handler/v1/api_key.go      # NEW: HTTP endpoints
└── auth.go                    # MODIFIED: Implement secretKey() method
```

**File Naming Compliance:**
- ✅ Lowercase with underscores: `api_key.go` (following pattern from `two_factor.go`)
- ✅ Test files: `api_key_test.go`
- ✅ Interface mocks: `store/mocks/mocks.go`, `service/mocks/mocks.go`

**Database Migration:**
```
backends/api/migrations/identity/
└── YYYYMMDDHHMMSS_create_api_keys_table.sql  # NEW
```

## Code Reuse Analysis

This design maximizes code reuse by following established patterns in the identity module:

### Existing Components to Leverage

**1. Authentication Middleware Pattern** (`auth.go:52-62`)
```go
// EXISTING SKELETON - We will implement this
func (s *Authentication) RequireSecretKey(ctx huma.Context, next func(huma.Context)) {
    token := ctx.Header("X-Api-Key")
    if token == "" {
        _ = huma.WriteErr(s.API, ctx, http.StatusUnauthorized, "Unauthenticated", httpx.ErrUnauthenticated)
        return
    }
    // TODO: Implement key validation (currently unimplemented)
}
```

**Our Implementation Strategy:**
- Extract key from `X-Api-Key` header
- Call `service.APIKey.Authenticate(ctx, key)` to validate
- Set `httpx.AuthInfo` in context with entity_id and user_id
- Call `next(ctx)` to proceed to handler

**2. Session Store Pattern** (`store/session.go:15-30`)
```go
// EXISTING PATTERN TO FOLLOW
func (s *Session) GetByToken(ctx context.Context, token string) (*model.Session, error) {
    var session model.Session
    query := `SELECT id, token, user_id, expires_at, ... FROM sessions WHERE token = $1`

    err := s.QueryRowContext(ctx, query, token).Scan(&session.ID, &session.Token, ...)
    if err == sql.ErrNoRows {
        return nil, nil  // Not found returns nil, not error
    }
    return &session, err
}
```

**Our Adaptation for API Keys:**
```go
// NEW METHOD TO ADD
func (s *APIKey) GetByKeyHash(ctx context.Context, keyHash string) (*model.APIKey, error) {
    var apiKey model.APIKey
    query := `SELECT id, entity_id, user_id, name, key_hash, ... FROM api_keys WHERE key_hash = $1`

    err := s.QueryRowContext(ctx, query, keyHash).Scan(&apiKey.ID, &apiKey.EntityID, ...)
    if err == sql.ErrNoRows {
        return nil, nil
    }
    return &apiKey, err
}
```

**3. Service Layer Error Handling** (`service/session.go:45-60`)
```go
// EXISTING PATTERN TO FOLLOW
func (s *Session) GetByTokenFull(ctx context.Context, token string) (*model.Session, error) {
    session, err := s.store.Session.GetByToken(ctx, token)
    if err != nil {
        return nil, httpx.ErrUnknown.WithInternal(err)
    }
    if session == nil {
        return nil, httpx.ErrUnauthenticated
    }
    // Business logic validation
    if session.ExpiresAt.Before(time.Now()) {
        return nil, httpx.ErrSessionExpired
    }
    return session, nil
}
```

**Our Adaptation:**
```go
// NEW METHOD TO ADD
func (s *APIKey) Authenticate(ctx context.Context, key string) (*model.APIKey, error) {
    // Hash the provided key
    keyHash, err := bcrypt.GenerateFromPassword([]byte(key), bcrypt.DefaultCost)

    // Query database
    apiKey, err := s.store.APIKey.GetByKeyHash(ctx, string(keyHash))
    if apiKey == nil {
        return nil, httpx.ErrUnauthenticated
    }

    // Validate status
    if apiKey.Status == model.APIKeyStatusRevoked {
        return nil, httpx.ErrAPIKeyRevoked  // NEW error code
    }

    // Validate expiration
    if apiKey.ExpiresAt != nil && apiKey.ExpiresAt.Before(time.Now()) {
        return nil, httpx.ErrAPIKeyExpired  // NEW error code
    }

    return apiKey, nil
}
```

**4. Handler Pattern with Huma** (`handler/v1/user.go:15-40`)
```go
// EXISTING PATTERN TO FOLLOW
func (v1 *V1) GetUser(ctx context.Context, input *GetUserInput) (*GetUserOutput, error) {
    authInfo := httpx.GetAuthInfo(ctx)  // Get authenticated user info

    user, err := v1.service.User.GetByID(ctx, input.ID)
    if err != nil {
        return nil, err  // Huma handles error response
    }

    return &GetUserOutput{
        Body: UserToResponse(user),  // Transform model to response DTO
    }, nil
}
```

**Our Adaptation:**
```go
// NEW HANDLER TO ADD
func (v1 *V1) CreateAPIKey(ctx context.Context, input *CreateAPIKeyInput) (*CreateAPIKeyOutput, error) {
    authInfo := httpx.GetAuthInfo(ctx)  // Session required

    apiKey, plaintextKey, err := v1.service.APIKey.Create(ctx, authInfo.EntityID, authInfo.UserID, input.Body.Name)
    if err != nil {
        return nil, err
    }

    return &CreateAPIKeyOutput{
        Status: http.StatusCreated,
        Body: APIKeyToResponseWithKey(apiKey, plaintextKey),  // Include plaintext ONCE
    }, nil
}
```

**5. Error Codes** (`pkg/httpx/error.go:20-100`)
```go
// EXISTING ERROR CODES WE'LL REUSE
var (
    ErrUnauthenticated   = &Error{Code: "unauthenticated", Message: "...", status: 401}
    ErrForbidden         = &Error{Code: "forbidden", Message: "...", status: 403}
    ErrUnknown           = &Error{Code: "unknown", Message: "...", status: 500}
)
```

**NEW ERROR CODES TO ADD:**
```go
var (
    ErrAPIKeyNotFound    = &Error{Code: "api_key_not_found", Message: "API key not found", status: 404}
    ErrAPIKeyNameExists  = &Error{Code: "api_key_name_exists", Message: "An API key with this name already exists", status: 400}
    ErrAPIKeyRevoked     = &Error{Code: "api_key_revoked", Message: "This API key has been revoked", status: 401}
    ErrAPIKeyExpired     = &Error{Code: "api_key_expired", Message: "This API key has expired", status: 401}
)
```

**6. AuthInfo Context** (`pkg/httpx/auth.go:10-25`)
```go
// EXISTING STRUCTURE - We'll populate this
type AuthInfo struct {
    Authenticated bool
    EntityID      string        // ← We'll set this from api_keys.entity_id
    UserID        string        // ← We'll set this from api_keys.user_id
    Mode          types.OperationMode
    APIKeyUsed    bool          // ← We'll set this to true
    EntityRole    types.Role
}
```

### Integration Points

**1. Authentication Middleware** (`auth.go`)
- **Entry Point**: `RequireSecretKey()` middleware (currently skeleton)
- **Integration**: Call new `service.APIKey.Authenticate()` method
- **Output**: Populate `httpx.AuthInfo` and call `next(ctx)`

**2. Database Connection** (`core.DB`)
- **Reuse**: Existing PostgreSQL connection pool
- **Pattern**: All stores embed `core.Querier` interface
- **Transaction Support**: `WithQuerier()` method for atomic operations

**3. Handler Registration** (`handler/v1/v1.go:30-50`)
```go
// EXISTING REGISTRATION PATTERN
huma.Register(api, huma.Operation{
    OperationID: "create-user",
    Method:      http.MethodPost,
    Path:        "/v1/users",
    Middlewares: huma.Middlewares{a.WithUserSession()},  // Session required
}, v1.CreateUser)
```

**NEW REGISTRATIONS TO ADD:**
```go
// Create API Key - Session required
huma.Register(api, huma.Operation{
    OperationID: "create-api-key",
    Method:      http.MethodPost,
    Path:        "/v1/api-keys",
    Middlewares: huma.Middlewares{a.WithUserSession()},
}, v1.CreateAPIKey)

// List API Keys - Session required
huma.Register(api, huma.Operation{
    OperationID: "list-api-keys",
    Method:      http.MethodGet,
    Path:        "/v1/api-keys",
    Middlewares: huma.Middlewares{a.WithUserSession()},
}, v1.ListAPIKeys)

// Revoke API Key - Session required
huma.Register(api, huma.Operation{
    OperationID: "revoke-api-key",
    Method:      http.MethodDelete,
    Path:        "/v1/api-keys/{id}",
    Middlewares: huma.Middlewares{a.WithUserSession()},
}, v1.RevokeAPIKey)
```

**4. Service Manager** (`service/service.go:10-20`)
```go
// EXISTING PATTERN
type Manager struct {
    User      Userer
    Session   Sessioner
    Entity    Entityer
    // ... more services
}
```

**ADD NEW SERVICE:**
```go
type Manager struct {
    User      Userer
    Session   Sessioner
    Entity    Entityer
    APIKey    APIKeyer  // ← NEW
    // ... existing services
}
```

**5. Store Manager** (`store/store.go:10-20`)
```go
// EXISTING PATTERN
type Manager struct {
    User         Userer
    Session      Sessioner
    Entity       Entityer
    // ... more stores
}
```

**ADD NEW STORE:**
```go
type Manager struct {
    User         Userer
    Session      Sessioner
    Entity       Entityer
    APIKey       APIKeyer  // ← NEW
    // ... existing stores
}
```

## Architecture

The API Key Management System follows a **four-layer architecture** mirroring the existing identity module:

```mermaid
graph TB
    subgraph "Client Layer"
        CLIENT[API Client]
        DASHBOARD[Dashboard UI]
    end

    subgraph "HTTP Layer"
        MIDDLEWARE[Authentication Middleware<br/>auth.go:RequireSecretKey]
        HANDLER[Handler Layer<br/>handler/v1/apikey.go]
    end

    subgraph "Business Logic Layer"
        SERVICE[Service Layer<br/>service/apikey.go]
    end

    subgraph "Data Access Layer"
        STORE[Store Layer<br/>store/apikey.go]
    end

    subgraph "Persistence Layer"
        DB[(PostgreSQL<br/>api_keys table)]
    end

    CLIENT -->|X-Api-Key: sk_dev_xxx| MIDDLEWARE
    DASHBOARD -->|POST /v1/api-keys<br/>Cookie: session| HANDLER

    MIDDLEWARE -->|Authenticate| SERVICE
    MIDDLEWARE -->|Set AuthInfo| HANDLER

    HANDLER -->|Create/List/Revoke| SERVICE

    SERVICE -->|Business Logic| SERVICE
    SERVICE -->|CRUD Operations| STORE

    STORE -->|SQL Queries| DB

    SERVICE -.->|bcrypt hashing| SERVICE
    SERVICE -.->|crypto/rand generation| SERVICE

    style MIDDLEWARE fill:#ffe6cc
    style HANDLER fill:#dae8fc
    style SERVICE fill:#d5e8d4
    style STORE fill:#f8cecc
    style DB fill:#e1d5e7
```

### Authentication Flow

```mermaid
sequenceDiagram
    participant Client
    participant Middleware as Authentication<br/>Middleware
    participant Service as APIKey<br/>Service
    participant Store as APIKey<br/>Store
    participant DB as PostgreSQL
    participant Handler as Protected<br/>Handler

    Client->>Middleware: Request with X-Api-Key: sk_dev_abc123

    Middleware->>Service: Authenticate(key)
    Service->>Service: Hash key with bcrypt
    Service->>Store: GetByKeyHash(hash)
    Store->>DB: SELECT * FROM api_keys WHERE key_hash = $1
    DB-->>Store: api_key record
    Store-->>Service: *model.APIKey

    alt Key is valid and active
        Service->>Service: Validate status == active
        Service->>Service: Validate expires_at > now()
        Service-->>Middleware: api_key (entity_id, user_id)

        Middleware->>Middleware: Set AuthInfo context:<br/>EntityID, UserID, APIKeyUsed=true
        Middleware->>Store: UpdateLastUsedAt(id) [async]
        Middleware->>Handler: Proceed with request
        Handler-->>Client: 200 OK + Response
    else Key is revoked
        Service-->>Middleware: ErrAPIKeyRevoked
        Middleware-->>Client: 401 Unauthorized<br/>"This API key has been revoked"
    else Key is expired
        Service-->>Middleware: ErrAPIKeyExpired
        Middleware-->>Client: 401 Unauthorized<br/>"This API key has expired"
    else Key not found
        Store-->>Service: nil
        Service-->>Middleware: ErrUnauthenticated
        Middleware-->>Client: 401 Unauthorized<br/>"Invalid API key"
    end
```

### API Key Creation Flow

```mermaid
sequenceDiagram
    participant Client
    participant Handler as Handler<br/>(v1/apikey.go)
    participant Service as APIKey<br/>Service
    participant Store as APIKey<br/>Store
    participant DB as PostgreSQL

    Client->>Handler: POST /v1/api-keys<br/>{"name": "Production Key"}
    Handler->>Handler: Get AuthInfo (session required)<br/>Extract entity_id, user_id

    Handler->>Service: Create(entity_id, user_id, name)

    Service->>Store: CheckNameExists(entity_id, name)
    Store->>DB: SELECT COUNT(*) FROM api_keys<br/>WHERE entity_id=$1 AND name=$2
    DB-->>Store: 0 (name available)
    Store-->>Service: false

    Service->>Service: Generate random key (32 bytes)<br/>crypto/rand.Read()
    Service->>Service: Format: sk_{env}_{random}
    Service->>Service: Hash key with bcrypt (cost 12)
    Service->>Service: Extract prefix (first 12 chars)

    Service->>Store: Create(apiKey)
    Store->>DB: INSERT INTO api_keys (id, entity_id, user_id,<br/>name, key_hash, key_prefix, status, ...)
    DB-->>Store: api_key record
    Store-->>Service: *model.APIKey

    Service-->>Handler: apiKey, plaintextKey
    Handler-->>Client: 201 Created<br/>{"id": "...", "key": "sk_dev_abc123...",<br/>"warning": "Store securely..."}

    Note over Client: Client must save the key now<br/>It will NEVER be returned again
```

## Components and Interfaces

### Component 1: API Key Model

**File**: `backends/api/internal/identity/model/api_key.go`

**Purpose**: Domain model representing API keys with validation

**Structure**:
```go
package model

import (
    "database/sql"
    "time"
)

// APIKeyStatus represents the current state of an API key
type APIKeyStatus string

const (
    APIKeyStatusActive  APIKeyStatus = "active"
    APIKeyStatusRevoked APIKeyStatus = "revoked"
)

// APIKey represents a programmatic access credential
type APIKey struct {
    ID         string         `db:"id"`           // UUID7
    EntityID   string         `db:"entity_id"`    // Owner entity
    UserID     string         `db:"user_id"`      // Creator
    Name       string         `db:"name"`         // Human-readable identifier
    KeyHash    string         `db:"key_hash"`     // bcrypt hash (never plaintext)
    KeyPrefix  string         `db:"key_prefix"`   // First 12 chars for UI display
    Status     APIKeyStatus   `db:"status"`       // active or revoked
    ExpiresAt  sql.NullTime   `db:"expires_at"`   // Optional expiration
    LastUsedAt sql.NullTime   `db:"last_used_at"` // Last authentication time
    CreatedAt  time.Time      `db:"created_at"`
    UpdatedAt  time.Time      `db:"updated_at"`
}

// IsValid returns true if the key can be used for authentication
func (k *APIKey) IsValid() bool {
    if k.Status != APIKeyStatusActive {
        return false
    }
    if k.ExpiresAt.Valid && k.ExpiresAt.Time.Before(time.Now()) {
        return false
    }
    return true
}
```

**Dependencies**: None (pure data structure)

**Reuses**: Follows same pattern as `model/session.go` and `model/user.go`

### Component 2: API Key Store

**File**: `backends/api/internal/identity/store/api_key.go`

**Purpose**: Data access layer for CRUD operations on api_keys table

**Interfaces**:
```go
package store

import (
    "context"
    "autopilot/backends/api/internal/identity/model"
    "autopilot/backends/internal/core"
)

type APIKeyer interface {
    Create(ctx context.Context, apiKey *model.APIKey) (*model.APIKey, error)
    GetByID(ctx context.Context, id string) (*model.APIKey, error)
    GetByKeyHash(ctx context.Context, keyHash string) (*model.APIKey, error)
    ListByEntityID(ctx context.Context, entityID string) ([]*model.APIKey, error)
    Update(ctx context.Context, apiKey *model.APIKey) error
    UpdateLastUsedAt(ctx context.Context, id string, lastUsedAt time.Time) error
    CheckNameExists(ctx context.Context, entityID, name string) (bool, error)
    WithQuerier(q core.Querier) APIKeyer  // For transaction support
}
```

**Implementation Pattern** (following `store/session.go`):
```go
type APIKey struct {
    core.Querier  // Embed database connection
}

func NewAPIKey(q core.Querier) *APIKey {
    return &APIKey{Querier: q}
}

func (s *APIKey) GetByKeyHash(ctx context.Context, keyHash string) (*model.APIKey, error) {
    var apiKey model.APIKey
    query := `
        SELECT id, entity_id, user_id, name, key_hash, key_prefix, status,
               expires_at, last_used_at, created_at, updated_at
        FROM api_keys
        WHERE key_hash = $1
    `

    err := s.QueryRowContext(ctx, query, keyHash).Scan(
        &apiKey.ID, &apiKey.EntityID, &apiKey.UserID, &apiKey.Name,
        &apiKey.KeyHash, &apiKey.KeyPrefix, &apiKey.Status,
        &apiKey.ExpiresAt, &apiKey.LastUsedAt,
        &apiKey.CreatedAt, &apiKey.UpdatedAt,
    )

    if err == sql.ErrNoRows {
        return nil, nil  // Not found is NOT an error
    }
    if err != nil {
        return nil, err
    }

    return &apiKey, nil
}

func (s *APIKey) UpdateLastUsedAt(ctx context.Context, id string, lastUsedAt time.Time) error {
    query := `UPDATE api_keys SET last_used_at = $1 WHERE id = $2`
    _, err := s.ExecContext(ctx, query, lastUsedAt, id)
    return err
}
```

**Dependencies**: `core.Querier`, `model.APIKey`

**Reuses**: `core.Querier` interface, SQL query patterns from `store/session.go`

### Component 3: API Key Service

**File**: `backends/api/internal/identity/service/api_key.go`

**Purpose**: Business logic for API key management and authentication

**IMPORTANT - Authentication Approach:**

Due to bcrypt's non-deterministic nature (different hash for same input due to salt), we **cannot** directly query the database by hashing the provided key. Instead, we use **HMAC-SHA256 for key lookup** with bcrypt as an optional additional security layer.

**Recommended Authentication Strategy (Simple - for interview)**:
- Store HMAC-SHA256 hash of the key (deterministic, indexable)
- Query database using HMAC-SHA256(provided_key, secret)
- Fast, secure, and interview-appropriate

**Alternative (Production-Ready)**:
- Store both HMAC-SHA256 (for lookup) AND bcrypt hash (for verification)
- Lookup by HMAC, verify with bcrypt
- More secure but adds complexity

**Interfaces**:
```go
package service

import (
    "context"
    "autopilot/backends/api/internal/identity/model"
)

type APIKeyer interface {
    Create(ctx context.Context, entityID, userID, name string) (*model.APIKey, string, error)
    GetByID(ctx context.Context, id string) (*model.APIKey, error)
    ListByEntityID(ctx context.Context, entityID string) ([]*model.APIKey, error)
    Revoke(ctx context.Context, id, entityID string) error
    Authenticate(ctx context.Context, key string) (*model.APIKey, error)
}
```

**Key Methods**:
```go
func (s *APIKey) Create(ctx context.Context, entityID, userID, name string) (*model.APIKey, string, error) {
    // 1. Validate name uniqueness
    exists, err := s.store.APIKey.CheckNameExists(ctx, entityID, name)
    if err != nil {
        return nil, "", httpx.ErrUnknown.WithInternal(err)
    }
    if exists {
        return nil, "", httpx.ErrAPIKeyNameExists
    }

    // 2. Generate secure random key (32 bytes)
    randomBytes := make([]byte, 32)
    _, err = rand.Read(randomBytes)
    if err != nil {
        return nil, "", httpx.ErrUnknown.WithInternal(err)
    }
    plaintextKey := fmt.Sprintf("sk_%s_%s", s.config.Environment, hex.EncodeToString(randomBytes))

    // 3. Hash the key with HMAC-SHA256 (deterministic for database lookup)
    h := hmac.New(sha256.New, []byte(s.config.SecretKey))
    h.Write([]byte(plaintextKey))
    keyHash := hex.EncodeToString(h.Sum(nil))

    // 4. Create API key record
    apiKey := &model.APIKey{
        ID:        uuid.New().String(),  // Use UUID7 in production
        EntityID:  entityID,
        UserID:    userID,
        Name:      name,
        KeyHash:   string(keyHash),
        KeyPrefix: plaintextKey[:12],
        Status:    model.APIKeyStatusActive,
        CreatedAt: time.Now(),
        UpdatedAt: time.Now(),
    }

    // 5. Save to database
    created, err := s.store.APIKey.Create(ctx, apiKey)
    if err != nil {
        return nil, "", httpx.ErrUnknown.WithInternal(err)
    }

    return created, plaintextKey, nil  // Return plaintext ONLY ONCE
}

func (s *APIKey) Authenticate(ctx context.Context, key string) (*model.APIKey, error) {
    // 1. Hash the provided key using HMAC-SHA256 (deterministic)
    h := hmac.New(sha256.New, []byte(s.config.SecretKey))
    h.Write([]byte(key))
    keyHash := hex.EncodeToString(h.Sum(nil))

    // 2. Query database by hash (fast, indexed lookup)
    apiKey, err := s.store.APIKey.GetByKeyHash(ctx, keyHash)
    if err != nil {
        return nil, httpx.ErrUnknown.WithInternal(err)
    }
    if apiKey == nil {
        return nil, httpx.ErrUnauthenticated
    }

    // 3. Validate status
    if apiKey.Status == model.APIKeyStatusRevoked {
        return nil, httpx.ErrAPIKeyRevoked
    }

    // 4. Validate expiration
    if apiKey.ExpiresAt.Valid && apiKey.ExpiresAt.Time.Before(time.Now()) {
        return nil, httpx.ErrAPIKeyExpired
    }

    // 5. Update last_used_at asynchronously (non-blocking)
    go func() {
        ctx := context.Background()
        _ = s.store.APIKey.UpdateLastUsedAt(ctx, apiKey.ID, time.Now())
    }()

    return apiKey, nil
}

// Note: key_hash stored as HMAC-SHA256, not bcrypt
// This allows fast indexed lookups while maintaining security
```

**Dependencies**: `store.APIKeyer`, `model.APIKey`, `crypto/rand`, `crypto/hmac`, `crypto/sha256`

**Reuses**: Error handling patterns from `service/session.go`, validation patterns from `service/user.go`

### Component 4: API Key Handler

**File**: `backends/api/internal/identity/handler/v1/api_key.go`

**Purpose**: HTTP endpoints for API key CRUD operations

**Request/Response DTOs**:
```go
// Create API Key
type CreateAPIKeyInput struct {
    Body struct {
        Name string `json:"name" minLength:"1" maxLength:"255" doc:"Human-readable key name"`
    }
}

type CreateAPIKeyOutput struct {
    Status int `json:"-"`
    Body   struct {
        ID        string    `json:"id"`
        Name      string    `json:"name"`
        Key       string    `json:"key"`         // Plaintext (ONLY time shown)
        KeyPrefix string    `json:"key_prefix"`
        EntityID  string    `json:"entity_id"`
        Status    string    `json:"status"`
        CreatedAt time.Time `json:"created_at"`
        Warning   string    `json:"warning"`
    }
}

// List API Keys
type ListAPIKeysInput struct{}

type ListAPIKeysOutput struct {
    Body struct {
        Data []struct {
            ID         string     `json:"id"`
            Name       string     `json:"name"`
            KeyPrefix  string     `json:"key_prefix"`
            Status     string     `json:"status"`
            LastUsedAt *time.Time `json:"last_used_at,omitempty"`
            ExpiresAt  *time.Time `json:"expires_at,omitempty"`
            CreatedAt  time.Time  `json:"created_at"`
        } `json:"data"`
    }
}

// Revoke API Key
type RevokeAPIKeyInput struct {
    ID string `path:"id" format:"uuid" doc:"API key ID"`
}

type RevokeAPIKeyOutput struct {
    Status int `json:"-"`  // 204 No Content
}
```

**Handler Methods**:
```go
func (v1 *V1) CreateAPIKey(ctx context.Context, input *CreateAPIKeyInput) (*CreateAPIKeyOutput, error) {
    authInfo := httpx.GetAuthInfo(ctx)

    apiKey, plaintextKey, err := v1.service.APIKey.Create(
        ctx,
        authInfo.EntityID,
        authInfo.UserID,
        input.Body.Name,
    )
    if err != nil {
        return nil, err  // Huma auto-handles error response
    }

    return &CreateAPIKeyOutput{
        Status: http.StatusCreated,
        Body: struct{...}{
            ID:        apiKey.ID,
            Name:      apiKey.Name,
            Key:       plaintextKey,  // Show ONLY ONCE
            KeyPrefix: apiKey.KeyPrefix,
            EntityID:  apiKey.EntityID,
            Status:    string(apiKey.Status),
            CreatedAt: apiKey.CreatedAt,
            Warning:   "Store this API key securely. It will not be shown again.",
        },
    }, nil
}
```

**Dependencies**: `service.APIKeyer`, `httpx.AuthInfo`

**Reuses**: Huma framework patterns from `handler/v1/user.go`, error handling from `handler/v1/session.go`

### Component 5: Authentication Middleware Update

**File**: `backends/api/internal/identity/auth.go` (MODIFY EXISTING)

**Purpose**: Implement API key authentication in existing middleware

**Current Skeleton** (lines 52-62):
```go
func (s *Authentication) RequireSecretKey(ctx huma.Context, next func(huma.Context)) {
    token := ctx.Header("X-Api-Key")
    if token == "" {
        _ = huma.WriteErr(s.API, ctx, http.StatusUnauthorized, "Unauthenticated", httpx.ErrUnauthenticated)
        return
    }
    // Currently unimplemented - just returns unauthenticated
}
```

**New Implementation**:
```go
func (s *Authentication) RequireSecretKey(ctx huma.Context, next func(huma.Context)) {
    key := ctx.Header("X-Api-Key")
    if key == "" {
        _ = huma.WriteErr(s.API, ctx, http.StatusUnauthorized, "Unauthenticated", httpx.ErrUnauthenticated)
        return
    }

    // Authenticate the API key
    apiKey, err := s.service.APIKey.Authenticate(ctx.Context(), key)
    if err != nil {
        _ = huma.WriteErr(s.API, ctx, http.StatusUnauthorized, err.Error(), err)
        return
    }

    // Set auth context
    authInfo := httpx.AuthInfo{
        Authenticated: true,
        EntityID:      apiKey.EntityID,
        UserID:        apiKey.UserID,
        APIKeyUsed:    true,
        Mode:          s.config.OperationMode,
        // EntityRole would need to be fetched from membership (future enhancement)
    }
    httpx.WithAuthInfo(ctx, authInfo)

    // Proceed to handler
    next(ctx)
}
```

**Dependencies**: `service.APIKeyer`, `httpx.AuthInfo`

**Reuses**: Middleware pattern from `RequireAuthenticated()` (lines 64-78)

## Data Models

### Database Schema

**Table**: `api_keys`

```sql
CREATE TABLE api_keys (
    id            TEXT PRIMARY KEY,                          -- UUID7
    entity_id     TEXT NOT NULL REFERENCES entities(id) ON DELETE CASCADE,
    user_id       TEXT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    name          VARCHAR(255) NOT NULL,
    key_hash      VARCHAR(255) NOT NULL,                     -- bcrypt hash
    key_prefix    VARCHAR(20) NOT NULL,                      -- First 12 chars
    status        TEXT NOT NULL DEFAULT 'active',            -- 'active' or 'revoked'
    expires_at    TIMESTAMP WITH TIME ZONE,                  -- NULL = never expires
    last_used_at  TIMESTAMP WITH TIME ZONE,
    created_at    TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_at    TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),

    -- Constraints
    CONSTRAINT api_keys_status_check CHECK (status IN ('active', 'revoked')),
    CONSTRAINT api_keys_entity_name_unique UNIQUE (entity_id, name)
);

-- Indexes for performance
CREATE UNIQUE INDEX idx_api_keys_key_hash ON api_keys(key_hash);
CREATE INDEX idx_api_keys_entity_id ON api_keys(entity_id);
CREATE INDEX idx_api_keys_user_id ON api_keys(user_id);
CREATE INDEX idx_api_keys_status ON api_keys(status);
```

**Migration File**: `backends/api/migrations/identity/YYYYMMDDHHMMSS_create_api_keys_table.sql`

### API Key Format

**Plaintext Key Structure**:
```
sk_{environment}_{random_hex}

Examples:
sk_development_1a2b3c4d5e6f7g8h9i0j1k2l3m4n5o6p
sk_production_9z8y7x6w5v4u3t2s1r0q9p8o7n6m5l4k
```

**Components**:
- `sk_` - Secret key prefix (distinguishes from publishable keys like `pk_`)
- `{environment}` - `development`, `staging`, or `production`
- `{random_hex}` - 64 hex characters (32 random bytes)

**Total Length**: ~90 characters

### Go Struct (Already shown in Component 1)

## Error Handling

### Error Scenarios

**1. Duplicate API Key Name**
- **Trigger**: User tries to create a key with a name that already exists for their entity
- **Handling**:
  - Service layer checks `store.APIKey.CheckNameExists()` before creation
  - Returns `httpx.ErrAPIKeyNameExists`
- **HTTP Response**:
  ```json
  {
    "status": 400,
    "code": "api_key_name_exists",
    "message": "An API key with this name already exists for this entity"
  }
  ```
- **User Impact**: User must choose a different name

**2. API Key Not Found**
- **Trigger**: User tries to revoke a non-existent API key ID
- **Handling**:
  - Service layer queries `store.APIKey.GetByID()`
  - Returns `httpx.ErrAPIKeyNotFound` if nil
- **HTTP Response**:
  ```json
  {
    "status": 404,
    "code": "api_key_not_found",
    "message": "API key not found"
  }
  ```
- **User Impact**: User should verify the key ID

**3. Unauthorized Access to API Key**
- **Trigger**: User tries to revoke an API key belonging to a different entity
- **Handling**:
  - Service layer compares `apiKey.EntityID` with `authInfo.EntityID`
  - Returns `httpx.ErrForbidden` if mismatch
- **HTTP Response**:
  ```json
  {
    "status": 403,
    "code": "forbidden",
    "message": "You do not have permission to revoke this API key"
  }
  ```
- **User Impact**: User can only manage keys for their current entity

**4. Revoked API Key Authentication**
- **Trigger**: Client attempts to authenticate with a revoked API key
- **Handling**:
  - Service layer checks `apiKey.Status == APIKeyStatusRevoked`
  - Returns `httpx.ErrAPIKeyRevoked`
- **HTTP Response**:
  ```json
  {
    "status": 401,
    "code": "api_key_revoked",
    "message": "This API key has been revoked"
  }
  ```
- **User Impact**: Client must obtain a new API key

**5. Expired API Key Authentication**
- **Trigger**: Client attempts to authenticate with an expired API key
- **Handling**:
  - Service layer checks `apiKey.ExpiresAt.Before(time.Now())`
  - Returns `httpx.ErrAPIKeyExpired`
- **HTTP Response**:
  ```json
  {
    "status": 401,
    "code": "api_key_expired",
    "message": "This API key has expired"
  }
  ```
- **User Impact**: Client must obtain a new API key

**6. Invalid API Key**
- **Trigger**: Client provides an API key that doesn't exist or hash doesn't match
- **Handling**:
  - Service layer compares bcrypt hash
  - Returns `httpx.ErrUnauthenticated` if no match
- **HTTP Response**:
  ```json
  {
    "status": 401,
    "code": "unauthenticated",
    "message": "Invalid API key"
  }
  ```
- **User Impact**: Client should verify the API key is correct

**7. Database Connection Failure**
- **Trigger**: Database is unreachable during key creation/lookup
- **Handling**:
  - Store layer returns database error
  - Service layer wraps with `httpx.ErrUnknown.WithInternal(err)`
  - Internal error is logged but NOT exposed to client
- **HTTP Response**:
  ```json
  {
    "status": 500,
    "code": "unknown",
    "message": "An unexpected error occurred"
  }
  ```
- **User Impact**: User should retry; operations team is alerted via logs

### Error Code Additions

**Step 1**: Add error codes to `backends/api/pkg/httpx/errorcode.go` enum:

```go
const (
    // ... existing codes ...
    ErrAccountLocked ErrorCode = iota + 10_000
    // ... existing service/module codes ...

    // API Key errors (ADD THESE)
    ErrAPIKeyNotFound
    ErrAPIKeyNameExists
    ErrAPIKeyRevoked
    ErrAPIKeyExpired
)
```

**Step 2**: Register in `errCodeMap` in the same file:

```go
var errCodeMap = map[ErrorCode]errEntry{
    // ... existing entries ...

    // API Key errors (ADD THESE)
    ErrAPIKeyNotFound:    mkErr("API key not found", http.StatusNotFound),
    ErrAPIKeyNameExists:  mkErr("An API key with this name already exists for this entity", http.StatusBadRequest),
    ErrAPIKeyRevoked:     mkErr("This API key has been revoked", http.StatusUnauthorized),
    ErrAPIKeyExpired:     mkErr("This API key has expired", http.StatusUnauthorized),
}
```

**Step 3**: Error codes will be accessible via `httpx.ErrAPIKeyNotFound`, etc.

## Testing Strategy

### Unit Testing

**Test Files to Create:**
1. `model/apikey_test.go` - Model validation tests
2. `store/apikey_test.go` - Data access tests with mocks
3. `service/apikey_test.go` - Business logic tests with mocked store
4. `handler/v1/apikey_test.go` - HTTP handler tests
5. `auth_test.go` - Middleware authentication tests

**Testing Pattern** (Table-Driven Tests):
```go
func TestAPIKeyService_Create(t *testing.T) {
    tests := []struct {
        name        string
        entityID    string
        userID      string
        keyName     string
        setupMock   func(*mocks.MockAPIKeyer)
        want        *model.APIKey
        wantKey     string  // Non-empty if success
        wantErr     error
    }{
        {
            name:     "success - creates API key with valid name",
            entityID: "entity-123",
            userID:   "user-456",
            keyName:  "Production Key",
            setupMock: func(m *mocks.MockAPIKeyer) {
                m.On("CheckNameExists", mock.Anything, "entity-123", "Production Key").Return(false, nil)
                m.On("Create", mock.Anything, mock.AnythingOfType("*model.APIKey")).Return(&model.APIKey{...}, nil)
            },
            want: &model.APIKey{
                EntityID: "entity-123",
                UserID:   "user-456",
                Name:     "Production Key",
                Status:   model.APIKeyStatusActive,
            },
            wantKey: "sk_development_",  // Should have prefix
            wantErr: nil,
        },
        {
            name:     "error - duplicate name",
            entityID: "entity-123",
            userID:   "user-456",
            keyName:  "Duplicate Key",
            setupMock: func(m *mocks.MockAPIKeyer) {
                m.On("CheckNameExists", mock.Anything, "entity-123", "Duplicate Key").Return(true, nil)
            },
            want:    nil,
            wantKey: "",
            wantErr: httpx.ErrAPIKeyNameExists,
        },
        // More test cases...
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            // Arrange
            mockStore := mocks.NewMockAPIKeyer(t)
            tt.setupMock(mockStore)
            service := NewAPIKeyService(mockStore, config)

            // Act
            got, gotKey, err := service.Create(context.Background(), tt.entityID, tt.userID, tt.keyName)

            // Assert
            if tt.wantErr != nil {
                assert.ErrorIs(t, err, tt.wantErr)
                return
            }
            require.NoError(t, err)
            assert.Equal(t, tt.want.EntityID, got.EntityID)
            assert.Equal(t, tt.want.Name, got.Name)
            assert.NotEmpty(t, gotKey)
            assert.Contains(t, gotKey, "sk_")
        })
    }
}
```

**Mock Generation**:
```bash
# Generate mocks for store and service interfaces
mockery --name=APIKeyer --dir=./backends/api/internal/identity/store --output=./backends/api/internal/identity/store/mocks
mockery --name=APIKeyer --dir=./backends/api/internal/identity/service --output=./backends/api/internal/identity/service/mocks
```

### Integration Testing

**Recommended Test Scenarios:**
1. **Full Authentication Flow**:
   - Create API key via POST /v1/api-keys
   - Extract plaintext key from response
   - Make authenticated request with X-Api-Key header
   - Verify entity_id is correctly resolved

2. **Key Revocation Flow**:
   - Create API key
   - Authenticate successfully
   - Revoke key via DELETE /v1/api-keys/{id}
   - Attempt authentication with revoked key
   - Verify 401 response with "api_key_revoked" code

3. **Duplicate Name Prevention**:
   - Create API key with name "Test Key"
   - Attempt to create another key with same name
   - Verify 400 response with "api_key_name_exists" code

### End-to-End Testing

**Manual Testing Steps**:
1. Start development environment (`mise dev`)
2. Login to dashboard (admin@acme.com / Strongpa$$w0rd!)
3. Create API key via POST /v1/api-keys
4. Copy the returned key
5. Use curl to test authentication:
   ```bash
   curl -H "X-Api-Key: sk_development_xxx" http://localhost:3001/v1/users/@me
   ```
6. Verify response includes user and entity information
7. Revoke the key
8. Retry authentication and verify 401 error

## Implementation Checklist

Following the 60-minute practice timeline:

### Phase 1: Database Schema (10 minutes)

- [ ] Create migration file: `backends/api/migrations/identity/YYYYMMDDHHMMSS_create_api_keys_table.sql`
- [ ] Define api_keys table with all columns
- [ ] Add foreign key constraints
- [ ] Add unique constraints
- [ ] Create indexes
- [ ] Run migration: `mise api db:migrate`
- [ ] Verify schema in database

### Phase 2: Model Layer (5 minutes)

- [ ] Create `model/api_key.go`
- [ ] Define `APIKey` struct with db tags
- [ ] Define `APIKeyStatus` enum
- [ ] Add `IsValid()` method
- [ ] Add model constants

### Phase 3: Store Layer (8 minutes)

- [ ] Create `store/api_key.go`
- [ ] Define `APIKeyer` interface
- [ ] Implement `Create()` method
- [ ] Implement `GetByID()` method
- [ ] Implement `GetByKeyHash()` method
- [ ] Implement `ListByEntityID()` method
- [ ] Implement `Update()` method
- [ ] Implement `UpdateLastUsedAt()` method
- [ ] Implement `CheckNameExists()` method
- [ ] Add to `store.Manager`

### Phase 4: Service Layer (10 minutes)

- [ ] Create `service/api_key.go`
- [ ] Define `APIKeyer` interface
- [ ] Implement `Create()` method with:
  - [ ] Name uniqueness check
  - [ ] Random key generation (crypto/rand)
  - [ ] Key formatting (sk_{env}_{random})
  - [ ] HMAC-SHA256 hashing (deterministic for lookup)
  - [ ] Prefix extraction
  - [ ] Database save
- [ ] Implement `Authenticate()` method with:
  - [ ] HMAC-SHA256 hash generation
  - [ ] Database lookup by hash
  - [ ] Status validation
  - [ ] Expiration check
  - [ ] Async last_used_at update
- [ ] Implement `ListByEntityID()` method
- [ ] Implement `Revoke()` method
- [ ] Add to `service.Manager`

### Phase 5: Handler Layer (10 minutes)

- [ ] Create `handler/v1/api_key.go`
- [ ] Define request/response DTOs
- [ ] Implement `CreateAPIKey()` handler
- [ ] Implement `ListAPIKeys()` handler
- [ ] Implement `RevokeAPIKey()` handler
- [ ] Register routes in `handler/v1/v1.go`

### Phase 6: Middleware Update (5 minutes)

- [ ] Modify `auth.go:RequireSecretKey()`
- [ ] Extract X-Api-Key header
- [ ] Call service.APIKey.Authenticate()
- [ ] Set httpx.AuthInfo context
- [ ] Call next(ctx)

### Phase 7: Error Codes (2 minutes)

- [ ] Add error codes to `pkg/httpx/errorcode.go`:
  - [ ] Add to ErrorCode enum (Service/Module section, 10_000+)
  - [ ] Register in errCodeMap with mkErr()
  - [ ] Codes: ErrAPIKeyNotFound, ErrAPIKeyNameExists, ErrAPIKeyRevoked, ErrAPIKeyExpired

### Phase 8: Testing (10 minutes)

- [ ] Create `service/api_key_test.go`
- [ ] Write table-driven test for Create()
- [ ] Write table-driven test for Authenticate()
- [ ] Generate mocks: `mockery`
- [ ] Run tests: `mise test`
- [ ] Verify >80% coverage

### Phase 9: Integration Verification (10 minutes)

- [ ] Generate OpenAPI spec: `mise gen:openapi`
- [ ] Start dev server: `mise dev`
- [ ] Test create endpoint (POST /v1/api-keys)
- [ ] Test list endpoint (GET /v1/api-keys)
- [ ] Test authentication with X-Api-Key
- [ ] Test revoke endpoint (DELETE /v1/api-keys/{id})
- [ ] Verify entity_id resolution

## Design Review Questions

**For Interviewer Discussion:**

1. **Security Design**:
   - Why use HMAC-SHA256 instead of bcrypt for API key hashing?
   - What prevents timing attacks in key comparison?
   - Why show the plaintext key only once?
   - Trade-offs: HMAC (fast, deterministic) vs bcrypt (slow, non-deterministic)?

2. **Performance Considerations**:
   - Why update last_used_at asynchronously?
   - What's the performance impact of HMAC-SHA256 vs bcrypt?
   - Should we add caching for frequently used keys?
   - How does indexed HMAC lookup compare to bcrypt comparison?

3. **Architecture Decisions**:
   - Why separate API key authentication from session authentication?
   - Could we combine both into a single middleware?
   - How does this design scale to millions of API keys?

4. **Alternative Approaches**:
   - Why HMAC-SHA256 chosen over bcrypt? (indexability, performance)
   - Could we support both for defense-in-depth? (HMAC for lookup, bcrypt for verification)
   - Scoped API keys (read-only, resource-specific permissions)
   - Key rotation strategies (versioned keys, graceful deprecation)

5. **Edge Cases**:
   - What happens if entity is deleted while API key is being used?
   - How do we handle concurrent key creation with same name?
   - Should we rate-limit API key authentication attempts?

## Next Steps After Implementation

**Extension Exercises:**
1. Add API key scopes (limit permissions to specific resources/actions)
2. Implement key rotation (create new key, mark old as deprecated)
3. Add rate limiting per API key
4. Create React UI for key management in dashboard
5. Add webhooks for key usage notifications
6. Implement key usage analytics (requests per day, endpoints accessed)

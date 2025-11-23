# Implementation Plan: API Key Management System

## Task Overview

This implementation plan breaks down the API Key Management System into **atomic, executable tasks** designed for completion within a 60-minute interview timeframe. Each task is scoped to 1-3 files and achieves one specific, testable outcome.

The tasks follow the **layered architecture** pattern (database → model → store → service → handler → middleware → testing) to build incrementally from data layer to presentation layer.

## Steering Document Compliance

**Following structure.md conventions:**
- File naming: `api_key.go` (lowercase with underscores, matching `two_factor.go` pattern)
- Directory structure: `model/`, `store/`, `service/`, `handler/v1/`
- Testing: Co-located `*_test.go` files with table-driven tests
- Mocks: Generated via `mockery` in `*/mocks/` directories

**Following tech.md patterns:**
- Database: PostgreSQL migrations via dbmate
- Hashing: HMAC-SHA256 for deterministic API key lookup
- Testing: testify for assertions, mockery for mocks
- Error handling: Custom error codes in `httpx.errorcode.go`

## Atomic Task Requirements

Each task meets these criteria:
- **File Scope**: Touches 1-3 related files maximum
- **Time Boxing**: Completable in 3-8 minutes
- **Single Purpose**: One testable outcome per task
- **Specific Files**: Exact file paths specified
- **Agent-Friendly**: Clear input/output with minimal context

## Tasks

### Phase 1: Database Layer (10 minutes)

- [ ] **1. Create basic api_keys table structure**
  - **File**: `backends/api/migrations/identity/$(date +%Y%m%d%H%M%S)_create_api_keys_table.sql`
  - Create table with 11 columns (id, entity_id, user_id, name, key_hash, key_prefix, status, expires_at, last_used_at, created_at, updated_at)
  - Column types: id TEXT, entity_id TEXT, user_id TEXT, name VARCHAR(255), key_hash VARCHAR(255), key_prefix VARCHAR(20), status TEXT DEFAULT 'active', expires_at/last_used_at TIMESTAMP WITH TIME ZONE NULL, created_at/updated_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW()
  - Add primary key on id
  - Add status check constraint: `status IN ('active', 'revoked')`
  - _Requirements: 1.1_
  - _Leverage: Table structure pattern from `20250105074014_create_initial_tables.sql`_

- [ ] **2. Add foreign key constraints to api_keys table**
  - **File**: `backends/api/migrations/identity/$(same file from task 1)`
  - Add FK constraint: `entity_id` → `entities(id)` ON DELETE CASCADE
  - Add FK constraint: `user_id` → `users(id)` ON DELETE CASCADE
  - _Requirements: 1.2_
  - _Leverage: FK pattern from `create_initial_tables.sql` (see sessions table FKs)_

- [ ] **3. Add indexes and unique constraints to api_keys**
  - **File**: `backends/api/migrations/identity/$(same file from tasks 1-2)`
  - Create UNIQUE INDEX `idx_api_keys_key_hash` ON `api_keys(key_hash)`
  - Add UNIQUE constraint on `(entity_id, name)` (no duplicate names per entity)
  - Create INDEX `idx_api_keys_entity_id` ON `api_keys(entity_id)`
  - Create INDEX `idx_api_keys_user_id` ON `api_keys(user_id)`
  - Create INDEX `idx_api_keys_status` ON `api_keys(status)`
  - _Requirements: 1.1, 1.2_
  - _Leverage: Index patterns from `create_initial_tables.sql`_

- [ ] **4. Run migration and verify schema**
  - **Command**: `mise api db:migrate`
  - **Verify with SQL**:
    - `psql -c "\d api_keys"` - Check 11 columns exist
    - `psql -c "SELECT constraint_name, constraint_type FROM information_schema.table_constraints WHERE table_name='api_keys';"` - Check 4 constraints
    - `psql -c "SELECT indexname FROM pg_indexes WHERE tablename='api_keys';"` - Check 5 indexes
  - Expected: 11 columns, 4 constraints (PK, 2 FK, 1 CHECK), 5 indexes
  - _Requirements: 1.1, 1.2_
  - _Leverage: Existing `mise api` CLI and psql verification commands_

### Phase 2: Model Layer (5 minutes)

- [ ] **5. Create API key domain model**
  - **File**: `backends/api/internal/identity/model/api_key.go`
  - **Imports needed**: `database/sql`, `time`
  - Define `APIKeyStatus` type (string) with constants `APIKeyStatusActive = "active"` and `APIKeyStatusRevoked = "revoked"`
  - Define `APIKey` struct with 11 fields matching database schema
  - Use `db` struct tags for database mapping (e.g., `` `db:"id"` ``)
  - Use `sql.NullTime` for nullable timestamps (`expires_at`, `last_used_at`)
  - Add `IsValid()` method that checks `status == APIKeyStatusActive` AND `(ExpiresAt is null OR ExpiresAt > now)`
  - _Requirements: 1.1_
  - _Leverage: Struct pattern from `model/session.go`, NullTime usage from `model/user.go`_

### Phase 3: Store Layer (12 minutes)

- [ ] **6. Define APIKeyer interface with core CRUD methods**
  - **File**: `backends/api/internal/identity/store/api_key.go`
  - **Imports needed**: `context`, `time`, `database/sql`, `autopilot/backends/api/internal/identity/model`, `autopilot/backends/internal/core`
  - Define `APIKeyer` interface with method signatures:
    - `Create(ctx context.Context, apiKey *model.APIKey) (*model.APIKey, error)`
    - `GetByID(ctx context.Context, id string) (*model.APIKey, error)`
    - `GetByKeyHash(ctx context.Context, keyHash string) (*model.APIKey, error)`
    - `ListByEntityID(ctx context.Context, entityID string) ([]*model.APIKey, error)`
  - _Requirements: 2.1, 3.1, 5.1_
  - _Leverage: Interface method signature pattern from `store/session.go:Sessioner`_

- [ ] **7. Add update methods to APIKeyer interface**
  - **File**: `backends/api/internal/identity/store/api_key.go` (continue from task 6)
  - Add to `APIKeyer` interface:
    - `Update(ctx context.Context, apiKey *model.APIKey) error`
    - `UpdateLastUsedAt(ctx context.Context, id string, lastUsedAt time.Time) error`
    - `CheckNameExists(ctx context.Context, entityID, name string) (bool, error)`
    - `WithQuerier(q core.Querier) APIKeyer` - for transaction support
  - _Requirements: 4.1, 4.2, 5.2_
  - _Leverage: `WithQuerier` transaction pattern from `store/session.go:WithQuerier()`_

- [ ] **8. Implement APIKey struct and constructor**
  - **File**: `backends/api/internal/identity/store/api_key.go` (continue from task 7)
  - Create `APIKey` struct: `type APIKey struct { core.Querier }`
  - Implement constructor: `func NewAPIKey(q core.Querier) *APIKey { return &APIKey{Querier: q} }`
  - Implement `WithQuerier`: `func (s *APIKey) WithQuerier(q core.Querier) APIKeyer { return NewAPIKey(q) }`
  - _Requirements: All store operations_
  - _Leverage: Struct embedding and constructor pattern from `store/session.go:NewSession()`_

- [ ] **9. Implement store CRUD methods**
  - **File**: `backends/api/internal/identity/store/api_key.go` (continue from task 8)
  - Implement `Create()`: `INSERT INTO api_keys (...) VALUES (...) RETURNING *` with all 11 fields
  - Implement `GetByID()`: `SELECT * FROM api_keys WHERE id = $1`, return nil if `sql.ErrNoRows` (NOT an error)
  - Implement `GetByKeyHash()`: `SELECT * FROM api_keys WHERE key_hash = $1`, return nil if not found (uses unique index)
  - Implement `ListByEntityID()`: `SELECT * FROM api_keys WHERE entity_id = $1 ORDER BY created_at DESC`
  - Use parameterized queries ($1, $2, etc.) to prevent SQL injection
  - Follow pattern: `sql.ErrNoRows` returns `(nil, nil)`, NOT `(nil, error)`
  - _Requirements: 2.1, 3.1, 4.1, 5.1_
  - _Leverage: Query pattern from `store/session.go:GetByToken()` (nil on not found), INSERT RETURNING from `store/user.go:Create()`_

- [ ] **10. Implement store utility methods**
  - **File**: `backends/api/internal/identity/store/api_key.go` (continue from task 9)
  - Implement `Update()`: `UPDATE api_keys SET name=$1, status=$2, updated_at=$3 WHERE id=$4`
  - Implement `UpdateLastUsedAt()`: `UPDATE api_keys SET last_used_at = $1 WHERE id = $2` (fast, single column update)
  - Implement `CheckNameExists()`: `SELECT COUNT(*) FROM api_keys WHERE entity_id = $1 AND name = $2`, return `count > 0`
  - _Requirements: 2.2, 3.1, 4.2, 5.2_
  - _Leverage: UPDATE pattern from existing store methods_

- [ ] **11. Add APIKey store to store.Manager**
  - **File**: `backends/api/internal/identity/store/store.go` (modify existing)
  - Add `APIKey APIKeyer` field to `Manager` struct (after existing fields like User, Session, Entity)
  - Initialize in `NewManager()` constructor: `APIKey: NewAPIKey(q),`
  - _Requirements: 2.1, 3.1, 4.1, 5.1 (infrastructure for all CRUD operations)_
  - _Leverage: Existing Manager initialization pattern with User, Session, Entity_

### Phase 4: Service Layer (15 minutes)

- [ ] **12. Create API key service interface**
  - **File**: `backends/api/internal/identity/service/api_key.go`
  - **Imports needed**: `context`, `time`, `crypto/rand`, `crypto/hmac`, `crypto/sha256`, `encoding/hex`, `autopilot/backends/api/internal/identity/model`, `autopilot/backends/api/pkg/httpx`
  - Define `APIKeyer` interface with methods:
    - `Create(ctx context.Context, entityID, userID, name string) (*model.APIKey, string, error)` - returns (apiKey, plaintextKey, error)
    - `GetByID(ctx context.Context, id string) (*model.APIKey, error)`
    - `ListByEntityID(ctx context.Context, entityID string) ([]*model.APIKey, error)`
    - `Revoke(ctx context.Context, id, entityID string) error` - validates ownership before revoking
    - `Authenticate(ctx context.Context, key string) (*model.APIKey, error)` - validates and returns API key
  - Create `APIKey` struct with `store store.Manager` and `config *app.Config` fields
  - Implement `NewAPIKey(store store.Manager, config *app.Config) *APIKey` constructor
  - _Requirements: 2.1, 3.1, 4.1, 5.1_
  - _Leverage: Service struct pattern from `service/session.go:Session` and `service/user.go:User`_

- [ ] **13. Implement API key validation and name checking**
  - **File**: `backends/api/internal/identity/service/api_key.go` (continue from task 12)
  - Implement `Create()` method - Part 1: Validation
  - Validate inputs: name 1-255 chars, non-empty, no leading/trailing whitespace
  - Check name uniqueness: `s.store.APIKey.CheckNameExists(ctx, entityID, name)`
  - If exists, return `(nil, "", httpx.ErrAPIKeyNameExists)`
  - _Requirements: 2.2, 2.3_
  - _Leverage: Error wrapping pattern from `service/user.go:Create()` (ErrEmailExists check)_

- [ ] **14. Implement API key generation and hashing**
  - **File**: `backends/api/internal/identity/service/api_key.go` (continue from task 13)
  - Implement `Create()` method - Part 2: Generation
  - Generate random key: `randomBytes := make([]byte, 32); crypto/rand.Read(randomBytes)`
  - Encode to hex: `hex.EncodeToString(randomBytes)`
  - Format: `plaintextKey := fmt.Sprintf("sk_%s_%s", s.config.Environment, hexString)`
  - **Hash with HMAC-SHA256** (NOT bcrypt - must be deterministic for database lookup):
    ```go
    h := hmac.New(sha256.New, []byte(s.config.SecretKey))
    h.Write([]byte(plaintextKey))
    keyHash := hex.EncodeToString(h.Sum(nil))
    ```
  - Extract prefix: `keyPrefix := plaintextKey[:12]` (first 12 chars)
  - Store keyHash (64 hex chars) in database for indexed lookup
  - _Requirements: 2.1, 2.4_
  - _Leverage: `crypto/rand` for secure random, `crypto/hmac` and `crypto/sha256` for deterministic hashing_

- [ ] **15. Persist API key to database**
  - **File**: `backends/api/internal/identity/service/api_key.go` (continue from task 14)
  - Implement `Create()` method - Part 3: Persistence
  - Create model: `apiKey := &model.APIKey{ ID: uuid.New().String(), EntityID: entityID, UserID: userID, Name: name, KeyHash: keyHash, KeyPrefix: keyPrefix, Status: model.APIKeyStatusActive, CreatedAt: time.Now(), UpdatedAt: time.Now() }`
  - Call: `created, err := s.store.APIKey.Create(ctx, apiKey)`
  - If error, wrap: `return nil, "", httpx.ErrUnknown.WithInternal(err)`
  - Return: `(created, plaintextKey, nil)` - plaintext key shown ONLY ONCE (never stored, never shown again)
  - _Requirements: 2.1, 2.4_
  - _Leverage: Store interaction and error wrapping from `service/session.go:Create()`, UUID generation_

- [ ] **16. Implement service Authenticate method**
  - **File**: `backends/api/internal/identity/service/api_key.go` (continue from task 15)
  - **Hash provided key with HMAC-SHA256** (same secret and algorithm as creation):
    ```go
    h := hmac.New(sha256.New, []byte(s.config.SecretKey))
    h.Write([]byte(key))
    keyHash := hex.EncodeToString(h.Sum(nil))
    ```
  - Query database: `apiKey, err := s.store.APIKey.GetByKeyHash(ctx, keyHash)` - fast indexed lookup
  - If nil, return `httpx.ErrUnauthenticated` (key not found or hash doesn't match)
  - Validate status: if `apiKey.Status == model.APIKeyStatusRevoked`, return `httpx.ErrAPIKeyRevoked`
  - Validate expiration: if `apiKey.ExpiresAt.Valid && apiKey.ExpiresAt.Time.Before(time.Now())`, return `httpx.ErrAPIKeyExpired`
  - Launch goroutine (async, non-blocking): `go func() { bgCtx := context.Background(); _ = s.store.APIKey.UpdateLastUsedAt(bgCtx, apiKey.ID, time.Now()) }()`
  - Return: `(apiKey, nil)` - valid API key with entity_id and user_id
  - _Requirements: 5.1, 5.2, 5.3, 5.4, 5.5, 5.6, 5.7_
  - _Leverage: HMAC deterministic hashing for fast lookup, error handling from `service/session.go:GetByTokenFull()`, async goroutine pattern with background context_

- [ ] **17. Implement service List and Revoke methods**
  - **File**: `backends/api/internal/identity/service/api_key.go` (continue from task 16)
  - Implement `ListByEntityID()`: call `s.store.APIKey.ListByEntityID(ctx, entityID)`, wrap errors with `httpx.ErrUnknown.WithInternal(err)`
  - Implement `Revoke()`:
    - Get key: `apiKey, err := s.store.APIKey.GetByID(ctx, id)`
    - If nil, return `httpx.ErrAPIKeyNotFound`
    - Validate ownership: if `apiKey.EntityID != entityID`, return `httpx.ErrForbidden`
    - If already revoked (`apiKey.Status == model.APIKeyStatusRevoked`), return nil (idempotent operation)
    - Update fields: `apiKey.Status = model.APIKeyStatusRevoked`, `apiKey.UpdatedAt = time.Now()`
    - Call: `err = s.store.APIKey.Update(ctx, apiKey)`
    - Wrap errors: `httpx.ErrUnknown.WithInternal(err)`
  - Implement `GetByID()`: call `s.store.APIKey.GetByID(ctx, id)`, wrap errors, return `ErrAPIKeyNotFound` if nil
  - _Requirements: 3.1, 3.2, 3.3, 3.4, 4.1, 4.2, 4.3, 4.4_
  - _Leverage: Error wrapping and ownership validation from `service/user.go` methods_

- [ ] **18. Add APIKey service to service.Manager**
  - **File**: `backends/api/internal/identity/service/service.go` (modify existing)
  - Add `APIKey APIKeyer` field to `Manager` struct (after User, Session, Entity, etc.)
  - Initialize in `NewManager()` constructor: `APIKey: NewAPIKey(store, config),`
  - _Requirements: 2.1, 3.1, 4.1, 5.1 (infrastructure for all service operations)_
  - _Leverage: Existing Manager initialization pattern with User, Session, Entity services_

### Phase 5: Handler Layer (10 minutes)

- [ ] **19. Create API key handler with DTOs**
  - **File**: `backends/api/internal/identity/handler/v1/api_key.go`
  - **Imports needed**: `context`, `net/http`, `time`, `autopilot/backends/api/pkg/httpx`, Huma framework
  - Define request/response DTOs:
    - `CreateAPIKeyInput` with `Body struct { Name string 'json:"name" minLength:"1" maxLength:"255" doc:"API key name"' }`
    - `CreateAPIKeyOutput` with `Status int`, `Body struct { ID, Name, Key, KeyPrefix, EntityID, Status string; CreatedAt time.Time; Warning string }`
    - `ListAPIKeysInput` (empty struct for consistency)
    - `ListAPIKeysOutput` with `Body struct { Data []APIKeyResponse }` where `APIKeyResponse` has id, name, key_prefix, status, last_used_at, expires_at, created_at
    - `RevokeAPIKeyInput` with `ID string 'path:"id" format:"uuid" doc:"API key ID to revoke"'`
    - `RevokeAPIKeyOutput` with `Status int` (will be 204)
  - Add handler stub methods: `CreateAPIKey()`, `ListAPIKeys()`, `RevokeAPIKey()` (return nil for now)
  - _Requirements: 6.1_
  - _Leverage: DTO pattern and Huma validation tags from `handler/v1/user.go:CreateUserInput`, response structure from `handler/v1/session.go`_

- [ ] **20. Implement CreateAPIKey handler**
  - **File**: `backends/api/internal/identity/handler/v1/api_key.go` (continue from task 13)
  - Get auth info: `httpx.GetAuthInfo(ctx)` to extract entityID and userID
  - Call service: `v1.service.APIKey.Create(ctx, authInfo.EntityID, authInfo.UserID, input.Body.Name)`
  - Handle error: Huma auto-converts service errors to HTTP responses
  - Build response: map model to output DTO, include plaintext key and warning message
  - Return: `&CreateAPIKeyOutput{Status: 201, Body: ...}`
  - _Requirements: 2.1, 2.2, 2.3, 2.4, 6.1_
  - _Leverage: Handler pattern from `handler/v1/user.go:CreateUser()`, auth context from `GetAuthInfo()`_

- [ ] **15. Implement ListAPIKeys and RevokeAPIKey handlers**
  - **File**: `backends/api/internal/identity/handler/v1/api_key.go` (continue from task 14)
  - Implement `ListAPIKeys()`:
    - Get entityID from `httpx.GetAuthInfo(ctx)`
    - Call `service.APIKey.ListByEntityID(ctx, entityID)`
    - Map models to response DTOs (exclude key_hash, plaintext key)
    - Return `&ListAPIKeysOutput{Body: Data: ...}`
  - Implement `RevokeAPIKey()`:
    - Get entityID from `httpx.GetAuthInfo(ctx)`
    - Call `service.APIKey.Revoke(ctx, input.ID, entityID)`
    - Return `&RevokeAPIKeyOutput{Status: 204}` on success
  - _Requirements: 3.1, 3.2, 3.3, 3.4, 4.1, 4.2, 4.3, 4.4, 6.1_
  - _Leverage: List pattern from existing handlers, delete/revoke pattern_

- [ ] **22. Register API key endpoints in handler router**
  - **File**: `backends/api/internal/identity/handler/v1/v1.go` (modify existing)
  - Add three Huma operation registrations (in `Register()` function):
    - `huma.Register(api, huma.Operation{OperationID: "create-api-key", Method: http.MethodPost, Path: "/v1/api-keys", Middlewares: huma.Middlewares{a.WithUserSession()}}, v1.CreateAPIKey)`
    - `huma.Register(api, huma.Operation{OperationID: "list-api-keys", Method: http.MethodGet, Path: "/v1/api-keys", Middlewares: huma.Middlewares{a.WithUserSession()}}, v1.ListAPIKeys)`
    - `huma.Register(api, huma.Operation{OperationID: "revoke-api-key", Method: http.MethodDelete, Path: "/v1/api-keys/{id}", Middlewares: huma.Middlewares{a.WithUserSession()}}, v1.RevokeAPIKey)`
  - All endpoints require session auth (user must be logged in to manage API keys)
  - _Requirements: 6.1, 6.2_
  - _Leverage: Route registration pattern from existing endpoints in same file (see user endpoints, session endpoints)_

### Phase 6: Authentication Middleware (5 minutes)

- [ ] **23. Implement RequireSecretKey middleware**
  - **File**: `backends/api/internal/identity/auth.go` (modify existing, lines 52-62)
  - Extract key from header: `ctx.Header("X-Api-Key")`
  - If empty, return 401 Unauthenticated
  - Call service: `s.service.APIKey.Authenticate(ctx.Context(), key)`
  - If error, write error response and return
  - Build AuthInfo: `httpx.AuthInfo{Authenticated: true, EntityID: apiKey.EntityID, UserID: apiKey.UserID, APIKeyUsed: true, Mode: s.config.OperationMode}`
  - Set context: `httpx.WithAuthInfo(ctx, authInfo)`
  - Call next: `next(ctx)` to proceed to handler
  - _Requirements: 5.1, 5.2, 5.3, 5.4, 5.5, 5.6, 5.7_
  - _Leverage: Middleware pattern from `RequireAuthenticated()` at lines 64-97, AuthInfo from `httpx.GetAuthInfo()`_

### Phase 7: Error Codes (2 minutes)

- [ ] **24. Add API key error codes to errorcode.go**
  - **File**: `backends/api/pkg/httpx/errorcode.go` (modify existing)
  - **Step 1**: Add to `ErrorCode` enum in Service/Module errors section (starting at `ErrAccountLocked ErrorCode = iota + 10_000`):
    ```go
    // API Key errors
    ErrAPIKeyNotFound
    ErrAPIKeyNameExists
    ErrAPIKeyRevoked
    ErrAPIKeyExpired
    ```
  - **Step 2**: Register in `errCodeMap` map using `mkErr()` helper:
    ```go
    ErrAPIKeyNotFound:    mkErr("API key not found", http.StatusNotFound),
    ErrAPIKeyNameExists:  mkErr("An API key with this name already exists for this entity", http.StatusBadRequest),
    ErrAPIKeyRevoked:     mkErr("This API key has been revoked", http.StatusUnauthorized),
    ErrAPIKeyExpired:     mkErr("This API key has expired", http.StatusUnauthorized),
    ```
  - Error codes will be accessible as `httpx.ErrAPIKeyNotFound`, etc. in service layer
  - _Requirements: 2.3, 4.2, 4.3, 4.4, 5.3, 5.4, 5.5_
  - _Leverage: Existing error code enum and map registration pattern (see ErrAccountLocked, ErrSessionExpired)_

### Phase 8: Testing (10 minutes)

- [ ] **25. Create service tests for API key creation**
  - **File**: `backends/api/internal/identity/service/api_key_test.go`
  - Write table-driven test `TestAPIKeyService_Create` with cases:
    - Success: Creates API key with valid name, returns plaintext key with `sk_` prefix
    - Error: Duplicate name returns `ErrAPIKeyNameExists`
    - Error: Empty name validation
    - Success: Verify key hash is HMAC-SHA256 (64 hex chars)
    - Success: Verify key prefix extraction (first 12 chars)
  - Use `mockery` generated mocks for `store.APIKeyer`
  - Use `testify/assert` and `testify/require` for assertions
  - Mock `CheckNameExists()` and `Create()` store methods
  - _Requirements: 2.1, 2.2, 2.3, 2.4_
  - _Leverage: Table-driven test pattern from existing tests, mock setup pattern_

- [ ] **20. Create service tests for API key authentication**
  - **File**: `backends/api/internal/identity/service/api_key_test.go` (continue from task 19)
  - Write table-driven test `TestAPIKeyService_Authenticate` with cases:
    - Success: Valid active key returns api_key model
    - Error: Invalid key (not found) returns `ErrUnauthenticated`
    - Error: Revoked key returns `ErrAPIKeyRevoked`
    - Error: Expired key returns `ErrAPIKeyExpired`
    - Success: HMAC hash matches (deterministic)
  - Mock `GetByKeyHash()` store method
  - Verify async `UpdateLastUsedAt()` is called (use mock expectations)
  - _Requirements: 5.1, 5.2, 5.3, 5.4, 5.5_
  - _Leverage: Error case testing pattern, mock verification_

- [ ] **27. Generate mocks and run tests**
  - **Check mockery**: `which mockery` or `mise which mockery` to verify installation
  - **Generate store mocks**: `mockery --name=APIKeyer --dir=./backends/api/internal/identity/store --output=./backends/api/internal/identity/store/mocks --filename=mocks.go`
  - **Generate service mocks** (if needed for handler tests): `mockery --name=APIKeyer --dir=./backends/api/internal/identity/service --output=./backends/api/internal/identity/service/mocks --filename=mocks.go`
  - **Run tests**: `mise test` (all tests) or `gotestsum -- -count=1 -race -v ./backends/api/internal/identity/service/api_key_test.go` (specific file)
  - Verify all tests pass (green output)
  - Check coverage: `go test -cover ./backends/api/internal/identity/service/api_key_test.go` - target >80%
  - _Requirements: 2.1, 2.2, 2.3, 2.4, 5.1, 5.2, 5.3, 5.4, 5.5, 5.6 (test coverage for implemented features)_
  - _Leverage: Mockery automation for interface mocks, mise test runner, gotestsum for formatted output, race detector for concurrency bugs_

### Phase 9: Integration & Verification (10 minutes)

- [ ] **28. Generate OpenAPI spec and verify endpoints**
  - **Command**: `mise gen:openapi`
  - Verify OpenAPI spec includes:
    - POST /v1/api-keys (requestBody, 201 response)
    - GET /v1/api-keys (200 response with array)
    - DELETE /v1/api-keys/{id} (204 response)
  - Check TypeScript client generated in `packages/api/`
  - _Requirements: 6.1, 6.2_
  - _Leverage: Huma OpenAPI auto-generation_

- [ ] **23. Manual integration test - Create and authenticate with API key**
  - **Start server**: `mise dev`
  - **Login via dashboard**: http://localhost:3000 (admin@acme.com / Strongpa$$w0rd!)
  - **Create API key**: `curl -X POST http://localhost:3001/v1/api-keys -H "Cookie: session=..." -d '{"name":"Test Key"}'`
  - **Copy plaintext key** from response
  - **Test authentication**: `curl -H "X-Api-Key: sk_development_..." http://localhost:3001/v1/users/@me`
  - **Verify response**: Should return user info with entity_id resolved
  - **Verify entity_id**: Check response includes correct entity context
  - _Requirements: 2.1, 5.1, 5.7_
  - _Leverage: Existing dev environment_

- [ ] **31. Manual test: List and revoke API key**
  - **List keys** (replace `<session-cookie>`):
    ```bash
    curl http://localhost:3001/v1/api-keys -H "Cookie: session=<session-cookie>"
    ```
  - **Verify list response**: Should show array with key object containing `key_prefix` (e.g., "sk_dev_abc..."), `status: "active"`, `created_at`, `last_used_at` (if authenticated in task 30)
  - **Note API key ID** from list response for revocation
  - **Revoke key** (replace `<id>` and `<session-cookie>`):
    ```bash
    curl -X DELETE http://localhost:3001/v1/api-keys/<id> -H "Cookie: session=<session-cookie>"
    ```
  - **Verify revocation response**: Should return 204 No Content (empty body)
  - **Test revoked key authentication** (replace `<api-key>`):
    ```bash
    curl -H "X-Api-Key: <api-key>" http://localhost:3001/v1/users/@me
    ```
  - **Verify error response**: Should return 401 Unauthorized with JSON: `{"code": "api_key_revoked", "message": "This API key has been revoked", "status": 401}`
  - _Requirements: 3.1, 3.2, 4.1, 4.4, 5.4_
  - _Leverage: Existing API endpoints, curl for REST API testing, JSON response inspection_

## Task Execution Guidelines

**Sequential Execution:**
Tasks are ordered by dependency - complete in sequence for best results.

**Time Management:**
- Phase 1 (Database): 10 min
- Phase 2 (Model): 5 min
- Phase 3 (Store): 8 min
- Phase 4 (Service): 10 min
- Phase 5 (Handler): 10 min
- Phase 6 (Middleware): 5 min
- Phase 7 (Error Codes): 2 min
- Phase 8 (Testing): 10 min
- Phase 9 (Integration): 10 min
**Total: 70 minutes** (10 min buffer for debugging)

**Checkpoints:**
- After Phase 3: Database and data access working
- After Phase 4: Business logic complete
- After Phase 5: API endpoints functional
- After Phase 6: Authentication working
- After Phase 8: Tests passing

**Success Criteria:**
- [ ] All 24 tasks completed
- [ ] Migration creates api_keys table successfully
- [ ] Can create API key via POST /v1/api-keys
- [ ] Plaintext key returned only once at creation
- [ ] Can list API keys via GET /v1/api-keys
- [ ] Can revoke API key via DELETE /v1/api-keys/{id}
- [ ] Can authenticate with X-Api-Key header
- [ ] Entity ID correctly resolved from API key
- [ ] At least 10 table-driven tests passing
- [ ] Code follows project conventions (file naming, error handling)

## Common Pitfalls to Avoid

1. **File Naming**: Use `api_key.go` (with underscore), not `apikey.go` or `apiKey.go`
2. **HMAC Secret**: Use `config.SecretKey` from environment, never hardcode
3. **Error Handling**: Store methods return `nil` for not found, NOT an error
4. **SQL Injection**: Always use parameterized queries ($1, $2, etc.)
5. **Plaintext Keys**: Only return in Create() response, never store or log
6. **Timing Attacks**: HMAC comparison is timing-safe (built-in)
7. **Transaction Support**: Use `WithQuerier()` pattern for database transactions
8. **Null Timestamps**: Use `sql.NullTime` for nullable database columns
9. **Async Updates**: Use goroutine for `UpdateLastUsedAt()` to avoid blocking
10. **Error Codes**: Register in BOTH enum and errCodeMap in errorcode.go

## Interview Discussion Points

After completing implementation, be prepared to discuss:

1. **Why HMAC-SHA256 over bcrypt?**
   - HMAC is deterministic (same input → same hash) enabling database indexing
   - bcrypt is non-deterministic (random salt) preventing indexed lookups
   - HMAC provides fast O(1) authentication vs O(n) with bcrypt

2. **How does API key → entity ID resolution work?**
   - API key stored with `entity_id` foreign key
   - Authentication looks up key by hash, returns associated entity_id
   - Middleware sets entity_id in request context for handlers

3. **Security considerations:**
   - HMAC secret must be kept secure (environment variable)
   - Plaintext key shown only once (user must save it)
   - Revocation is immediate (no grace period)
   - Foreign key cascades handle entity/user deletion

4. **Scalability:**
   - Indexed key_hash enables fast lookups (100k+ keys)
   - Async last_used_at updates prevent blocking
   - Could add caching layer for hot keys
   - Could partition by entity_id for sharding

5. **Alternative approaches:**
   - Hybrid: HMAC for lookup + bcrypt for verification (defense-in-depth)
   - Scoped keys: Add permissions column limiting access
   - Key rotation: Add deprecated_at field for graceful transition
   - Rate limiting: Track requests per key for abuse prevention

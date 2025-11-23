# Requirements Document: API Key Management System

## Introduction

This feature implements a complete **API Key Management System** for the Autopilot interview platform. API keys enable programmatic access to the platform's APIs without requiring session-based authentication, which is essential for integrating third-party services, automation scripts, and service-to-service communication.

This user story is specifically designed as a **comprehensive practice exercise** to prepare candidates for the 60-minute technical interview. It covers all key competencies evaluated during the assessment:
- Database schema design and migrations
- RESTful API development with proper error handling
- Business logic implementation with validation
- Authentication and security patterns
- Testing strategies (unit tests with mocks, table-driven tests)
- Following established architectural patterns

### Why This Feature?

The README explicitly states: **"It's important to understand how API key authentication is done and how to retrieve entity ID from it."**

Currently, the platform has:
- ✅ Complete session-based authentication
- ✅ Authentication middleware skeleton prepared
- ⚠️ **Incomplete API key implementation** (perfect for practice!)

This exercise bridges that gap by implementing the missing API key infrastructure.

## Alignment with Product Vision

From `product.md`, this feature supports:

**Interview Assessment Goals:**
1. **Problem-Solving**: Breaking down API key authentication into modular components (model → store → service → handler)
2. **Code Quality**: Following the established modular monolith architecture with clean separation of concerns
3. **Technical Skills**:
   - Database schema design (api_keys table with proper indexes and foreign keys)
   - API development (CRUD endpoints with versioning)
   - Integration testing (validating API key authentication flow)
4. **Adaptability**: Working with Go, Huma framework, PostgreSQL, and the project's existing patterns
5. **Communication**: Documenting design decisions and explaining authentication flow

**Success Metrics:**
- Complete implementation within practice timeframe (aligns with 60-minute interview constraint)
- Proper test coverage using testify and mockery
- Follows project conventions (file naming, error handling, code style)
- Demonstrates understanding of API key → entity ID resolution (critical knowledge area)

## Requirements

### Requirement 1: API Key Data Model

**User Story:** As a backend developer, I want to define the API key data structure, so that the system can store and manage API keys with proper metadata and security.

#### Acceptance Criteria

1. **WHEN** defining the API key model **THEN** the system **SHALL** include the following fields:
   - `id` (UUID7) - Unique identifier
   - `entity_id` (UUID7, FK to entities) - Owner of the API key
   - `user_id` (UUID7, FK to users) - User who created the key
   - `name` (VARCHAR 255) - Human-readable key name
   - `key_hash` (VARCHAR 255) - Hashed API key value (never store plaintext)
   - `key_prefix` (VARCHAR 20) - First characters for identification (e.g., "sk_live_abc...")
   - `status` (ENUM: active, revoked) - Current key state
   - `expires_at` (TIMESTAMP, nullable) - Optional expiration date
   - `last_used_at` (TIMESTAMP, nullable) - Last usage timestamp
   - `created_at`, `updated_at` (TIMESTAMP) - Audit timestamps

2. **WHEN** creating the database migration **THEN** the system **SHALL** include:
   - Primary key on `id`
   - Foreign key constraint: `entity_id` → `entities(id)` with CASCADE delete
   - Foreign key constraint: `user_id` → `users(id)` with CASCADE delete
   - UNIQUE constraint on `key_hash`
   - UNIQUE constraint on `(entity_id, name)` - no duplicate names per entity
   - Index on `entity_id` for fast lookups
   - Index on `key_hash` for authentication performance

3. **IF** the API key is revoked or expired **THEN** the system **SHALL NOT** accept it for authentication

### Requirement 2: API Key Generation and Storage

**User Story:** As an entity administrator, I want to create API keys with descriptive names, so that I can programmatically access the API on behalf of my entity.

#### Acceptance Criteria

1. **WHEN** a user creates an API key **THEN** the system **SHALL**:
   - Generate a cryptographically secure random key (32 bytes minimum)
   - Format the key as: `sk_{environment}_{random}` (e.g., `sk_development_1a2b3c4d5e6f7g8h`)
   - Store only the hashed version using bcrypt (cost 12, same as passwords)
   - Store the first 12 characters as `key_prefix` for identification
   - Return the plaintext key **ONLY ONCE** in the response
   - Set initial status as `active`
   - Record `created_at` timestamp

2. **WHEN** creating an API key **THEN** the system **SHALL** validate:
   - User is authenticated via session (require session middleware)
   - User has an active entity context (entity_id from auth context)
   - Key name is 1-255 characters, non-empty
   - Key name is unique within the entity (no duplicates)
   - User is not suspended or locked

3. **IF** the key name already exists for the entity **THEN** the system **SHALL** return:
   - HTTP 400 Bad Request
   - Error code: `ERR_API_KEY_NAME_EXISTS`
   - Message: "An API key with this name already exists for this entity"

4. **WHEN** the API key is successfully created **THEN** the system **SHALL** return:
   - HTTP 201 Created
   - Response body containing:
     - `id` - UUID of the created key
     - `name` - Key name
     - `key` - Full plaintext key (**never shown again**)
     - `key_prefix` - Prefix for identification
     - `entity_id` - Owner entity
     - `created_at` - Timestamp
   - WARNING message: "Store this API key securely. It will not be shown again."

### Requirement 3: API Key Listing

**User Story:** As an entity administrator, I want to view all API keys for my entity, so that I can manage and audit which keys are active.

#### Acceptance Criteria

1. **WHEN** a user requests the list of API keys **THEN** the system **SHALL**:
   - Require session-based authentication
   - Filter keys by the user's current active entity (from auth context)
   - Return all keys (active and revoked) for that entity
   - Order by `created_at` descending (newest first)

2. **WHEN** returning API keys in the list **THEN** the system **SHALL** include:
   - `id` - Key UUID
   - `name` - Key name
   - `key_prefix` - Prefix for identification (e.g., "sk_dev_abc...")
   - `status` - Current status (active/revoked)
   - `expires_at` - Expiration date (if set)
   - `last_used_at` - Last usage timestamp (if ever used)
   - `created_at` - Creation timestamp

3. **WHEN** returning API keys **THEN** the system **SHALL NOT** include:
   - `key_hash` - Security risk
   - Full plaintext key - Security risk (only shown once at creation)

4. **IF** no API keys exist for the entity **THEN** the system **SHALL** return:
   - HTTP 200 OK
   - Empty array `[]`

### Requirement 4: API Key Revocation

**User Story:** As an entity administrator, I want to revoke compromised or unused API keys, so that I can prevent unauthorized access.

#### Acceptance Criteria

1. **WHEN** a user revokes an API key **THEN** the system **SHALL**:
   - Require session-based authentication
   - Validate the key belongs to the user's active entity
   - Update the key's `status` to `revoked`
   - Record the update timestamp in `updated_at`
   - Return HTTP 204 No Content on success

2. **IF** the API key does not exist **THEN** the system **SHALL** return:
   - HTTP 404 Not Found
   - Error code: `ERR_API_KEY_NOT_FOUND`
   - Message: "API key not found"

3. **IF** the API key belongs to a different entity **THEN** the system **SHALL** return:
   - HTTP 403 Forbidden
   - Error code: `ERR_FORBIDDEN`
   - Message: "You do not have permission to revoke this API key"

4. **IF** the API key is already revoked **THEN** the system **SHALL**:
   - Return HTTP 204 No Content (idempotent operation)
   - Not modify the database

5. **WHEN** an API key is revoked **THEN** the system **SHALL**:
   - Immediately reject authentication attempts using that key
   - Preserve the key record in the database for audit purposes (soft delete)

### Requirement 5: API Key Authentication

**User Story:** As a third-party service, I want to authenticate API requests using an API key, so that I can access protected endpoints without managing user sessions.

#### Acceptance Criteria

1. **WHEN** a request includes the `X-Api-Key` header **THEN** the system **SHALL**:
   - Extract the key value from the header
   - Hash the provided key using bcrypt
   - Query the database for a matching `key_hash`
   - Validate the key is not revoked (`status = 'active'`)
   - Validate the key is not expired (`expires_at IS NULL OR expires_at > NOW()`)

2. **WHEN** a valid API key is authenticated **THEN** the system **SHALL**:
   - Extract the `entity_id` from the api_keys record
   - Extract the `user_id` from the api_keys record
   - Update `last_used_at` to current timestamp (async, non-blocking)
   - Set the auth context with:
     - `Authenticated = true`
     - `EntityID = key.entity_id`
     - `UserID = key.user_id`
     - `APIKeyUsed = true`
     - `Mode = types.OperationMode (based on environment)`
   - Allow the request to proceed to the handler

3. **IF** the API key is invalid (not found in database) **THEN** the system **SHALL** return:
   - HTTP 401 Unauthorized
   - Error code: `ERR_UNAUTHENTICATED`
   - Message: "Invalid API key"

4. **IF** the API key is revoked **THEN** the system **SHALL** return:
   - HTTP 401 Unauthorized
   - Error code: `ERR_API_KEY_REVOKED`
   - Message: "This API key has been revoked"

5. **IF** the API key is expired **THEN** the system **SHALL** return:
   - HTTP 401 Unauthorized
   - Error code: `ERR_API_KEY_EXPIRED`
   - Message: "This API key has expired"

6. **IF** the `X-Api-Key` header is missing **THEN** the system **SHALL** return:
   - HTTP 401 Unauthorized
   - Error code: `ERR_UNAUTHENTICATED`
   - Message: "Unauthenticated"

7. **WHEN** authentication succeeds **THEN** protected endpoints **SHALL** have access to:
   - Entity ID via `httpx.GetAuthInfo(ctx).EntityID`
   - User ID via `httpx.GetAuthInfo(ctx).UserID`
   - API key usage flag via `httpx.GetAuthInfo(ctx).APIKeyUsed`

### Requirement 6: API Endpoints

**User Story:** As a developer, I want RESTful API endpoints for managing API keys, so that I can integrate key management into my applications.

#### Acceptance Criteria

1. **WHEN** defining API endpoints **THEN** the system **SHALL** implement:

   **Create API Key:**
   - Method: `POST`
   - Path: `/v1/api-keys`
   - Auth: Session required (user must be logged in)
   - Request body:
     ```json
     {
       "name": "Production Integration Key"
     }
     ```
   - Response (201 Created):
     ```json
     {
       "id": "01JJABCD1234567890ABCDEFGH",
       "name": "Production Integration Key",
       "key": "sk_development_1a2b3c4d5e6f7g8h9i0j1k2l3m4n5o6p",
       "key_prefix": "sk_dev_1a2b",
       "entity_id": "01JJENTITY123456789",
       "status": "active",
       "created_at": "2025-01-23T10:30:00Z",
       "warning": "Store this API key securely. It will not be shown again."
     }
     ```

   **List API Keys:**
   - Method: `GET`
   - Path: `/v1/api-keys`
   - Auth: Session required
   - Response (200 OK):
     ```json
     {
       "data": [
         {
           "id": "01JJABCD1234567890ABCDEFGH",
           "name": "Production Integration Key",
           "key_prefix": "sk_dev_1a2b",
           "status": "active",
           "last_used_at": "2025-01-23T14:22:00Z",
           "expires_at": null,
           "created_at": "2025-01-23T10:30:00Z"
         }
       ]
     }
     ```

   **Revoke API Key:**
   - Method: `DELETE`
   - Path: `/v1/api-keys/{id}`
   - Auth: Session required
   - Response: 204 No Content

2. **WHEN** implementing handlers **THEN** the system **SHALL**:
   - Follow the existing Huma framework patterns
   - Use version directory: `handler/v1/apikey.go`
   - Register routes in `handler/v1/v1.go`
   - Apply session middleware for all endpoints
   - Validate request inputs using Huma's built-in validation
   - Return proper HTTP status codes
   - Use structured error responses

3. **WHEN** errors occur **THEN** the system **SHALL** return consistent error format:
   ```json
   {
     "code": "ERR_API_KEY_NAME_EXISTS",
     "message": "An API key with this name already exists for this entity",
     "status": 400
   }
   ```

## Non-Functional Requirements

### Performance

1. **API Key Lookup Performance:**
   - Authentication lookup must complete in <10ms (database query with index on `key_hash`)
   - Use database connection pooling (already configured in `core.DB`)
   - Update `last_used_at` asynchronously to avoid blocking request

2. **Concurrent Access:**
   - Support multiple simultaneous API key authentications
   - Use proper database transaction isolation for key creation
   - Ensure thread-safe operation (Go's concurrency model handles this)

### Security

1. **Cryptographic Requirements:**
   - Use `crypto/rand` for secure random key generation
   - Use bcrypt with cost 12 for hashing (same as passwords)
   - Never log plaintext API keys
   - Never return plaintext keys after creation (only show once)

2. **Input Validation:**
   - Sanitize key names to prevent SQL injection (use parameterized queries)
   - Validate UUID format for entity_id and user_id
   - Prevent timing attacks in key comparison (bcrypt.CompareHashAndPassword handles this)

3. **Authorization:**
   - Users can only create keys for entities they belong to
   - Users can only view/revoke keys owned by their active entity
   - API keys inherit the permissions of the entity they belong to

4. **Audit Trail:**
   - Record `created_at` for compliance
   - Record `last_used_at` for monitoring
   - Preserve revoked keys (soft delete) for audit purposes

### Reliability

1. **Error Handling:**
   - Use existing error codes from `pkg/httpx/error.go`
   - Add new error codes:
     - `ERR_API_KEY_NOT_FOUND` = "api_key_not_found"
     - `ERR_API_KEY_NAME_EXISTS` = "api_key_name_exists"
     - `ERR_API_KEY_REVOKED` = "api_key_revoked"
     - `ERR_API_KEY_EXPIRED` = "api_key_expired"
   - Log errors with context (entity_id, user_id) using structured logging

2. **Database Constraints:**
   - Foreign key constraints ensure data integrity
   - UNIQUE constraints prevent duplicate names per entity
   - Cascading deletes handle entity/user deletion gracefully

3. **Graceful Degradation:**
   - If API key lookup fails, return 401 (don't expose internal errors)
   - If `last_used_at` update fails, log but don't block request

### Usability

1. **Developer Experience:**
   - Clear API documentation (auto-generated from Huma OpenAPI)
   - Descriptive error messages
   - Example requests/responses in OpenAPI spec
   - Warning message when key is created (store securely)

2. **Key Management:**
   - Key prefix helps users identify keys without full plaintext
   - Human-readable names for organization
   - List view shows last usage for monitoring

### Testing Requirements

1. **Unit Tests (Required):**
   - Test API key model validation
   - Test store CRUD operations with mocks
   - Test service business logic (key generation, validation)
   - Test authentication middleware with valid/invalid/revoked/expired keys
   - Use table-driven tests for multiple scenarios
   - Achieve >80% code coverage

2. **Integration Tests (Recommended):**
   - Test full authentication flow (create key → authenticate → access endpoint)
   - Test key revocation flow
   - Test error scenarios (duplicate names, unauthorized access)

3. **Testing Tools:**
   - `testify/assert` and `testify/require` for assertions
   - `mockery` for generating mocks
   - `gotestsum` for running tests
   - Enable race detection with `-race` flag

### Practice Exercise Guidelines

**Suggested Time Allocation (60 minutes total):**

1. **Requirements Clarification (5 min):**
   - Review this requirements document
   - Understand API key authentication flow
   - Identify existing patterns to follow

2. **Database Schema Design (10 min):**
   - Create migration file for `api_keys` table
   - Define columns, constraints, indexes
   - Run migration and verify schema

3. **API Development & Testing (35 min):**
   - Create model (`model/apikey.go`) - 5 min
   - Create store (`store/apikey.go`) - 8 min
   - Create service (`service/apikey.go`) - 10 min
   - Create handler (`handler/v1/apikey.go`) - 10 min
   - Update auth middleware (`auth.go`) - 5 min
   - Write basic tests - 10 min

4. **Closing Discussion (10 min):**
   - Demo the implementation
   - Discuss design decisions
   - Explain security considerations

**Success Criteria:**
- [ ] Migration creates api_keys table with proper constraints
- [ ] Can create API key and receive plaintext key once
- [ ] Can list API keys (without plaintext)
- [ ] Can revoke API key
- [ ] Can authenticate using X-Api-Key header
- [ ] Retrieve entity_id from authenticated API key
- [ ] At least 5 table-driven tests written
- [ ] Code follows existing project patterns

**Extension Exercises (if time permits):**
- Add API key scopes/permissions (limit to specific resources)
- Implement key rotation (generate new key, deprecate old)
- Add rate limiting per API key
- Create frontend UI for key management

## Interview Assessment Alignment

This user story directly addresses the interview evaluation criteria:

**Problem-Solving Approach:** ✅
- Break down API key authentication into modular components
- Identify existing patterns (session auth) and adapt them
- Design database schema with proper relationships

**Code Quality & Architecture:** ✅
- Follow modular monolith architecture (handler → service → store)
- Use existing error handling patterns
- Implement clean separation of concerns

**Testing Strategies:** ✅
- Write table-driven unit tests
- Use mocks for store/service dependencies
- Test authentication edge cases (revoked, expired, invalid)

**Communication Skills:** ✅
- Document design decisions in code comments
- Explain authentication flow diagram
- Articulate security trade-offs

**Adaptability:** ✅
- Learn Huma framework patterns
- Understand bcrypt hashing
- Work with existing database migration tool (dbmate)

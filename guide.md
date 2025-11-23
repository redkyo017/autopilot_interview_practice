---
  Approach 1: Manual Implementation (Recommended for Learning)

  Work through all 31 tasks sequentially, referring to the tasks.md file:

  Step-by-Step Process:

  1. Set Up Your Environment
  # Make sure your dev environment is running
  mise dev

  # In another terminal, prepare for database work
  mise api db:migrate  # Run existing migrations first

  2. Follow the Task Order (Phase by Phase)

  Open .claude/specs/first_practice_user_story/tasks.md and work through tasks 1-31:

  Phase 1: Database (Tasks 1-4)
  # Task 1-3: Create migration file
  cd backends/api/migrations/identity
  touch $(date +%Y%m%d%H%M%S)_create_api_keys_table.sql

  # Edit the file and add SQL from task requirements
  # Then run task 4
  mise api db:migrate
  psql -c "\d api_keys"  # Verify

  Phase 2: Model (Task 5)
  # Create the file
  touch backends/api/internal/identity/model/api_key.go
  # Implement the APIKey struct following task 5

  Phase 3: Store (Tasks 6-11)
  # Create store file
  touch backends/api/internal/identity/store/api_key.go
  # Implement each task sequentially: interface → methods → manager registration

  Phase 4: Service (Tasks 12-18)
  # Create service file
  touch backends/api/internal/identity/service/api_key.go
  # Implement: interface → validation → generation → authentication → manager

  Phase 5: Handler (Tasks 19-22)
  # Create handler file
  touch backends/api/internal/identity/handler/v1/api_key.go
  # Implement: DTOs → handlers → route registration

  Phase 6: Middleware (Task 23)
  # Modify existing file
  # Edit backends/api/internal/identity/auth.go
  # Implement RequireSecretKey middleware

  Phase 7: Error Codes (Task 24)
  # Edit backends/api/pkg/httpx/errorcode.go
  # Add 4 new error codes

  Phase 8: Testing (Tasks 25-27)
  # Create test file
  touch backends/api/internal/identity/service/api_key_test.go
  # Write table-driven tests
  mockery --name=APIKeyer --dir=./backends/api/internal/identity/store --output=./backends/api/internal/identity/store/mocks
  mise test

  Phase 9: Integration (Tasks 28-31)
  # Generate OpenAPI and test manually
  mise gen:openapi
  mise dev
  # Follow curl commands in tasks 29-31

  ---
  Approach 2: AI-Assisted Implementation (Faster)

  Use Claude Code to help implement each task:

  For Each Task:

  Ask Claude Code to implement:
  Please implement task 6 from the first_practice_user_story specification:
  - Define APIKeyer interface with core CRUD methods
  - File: backends/api/internal/identity/store/api_key.go
  - Follow the requirements exactly as specified

  Or use this pattern:
  I'm working on Phase 3, Store Layer.
  Can you implement tasks 6-8 from first_practice_user_story/tasks.md?
  Focus on following the existing patterns from store/session.go

  Benefits:
  - Learn by reviewing generated code
  - Compare AI approach vs your own ideas
  - Faster iteration for practice

  ---
  Approach 3: Task Command Workflow (Most Structured)

  Generate individual slash commands for each task:

  Setup:

  # Generate 31 individual task commands
  npx claude-code-spec-workflow generate-task-commands first_practice_user_story

  Then Restart Claude Code

  After restart, you'll have commands like:
  - /first-practice-task-1 - Create basic api_keys table structure
  - /first-practice-task-2 - Add foreign key constraints
  - /first-practice-task-3 - Add indexes and unique constraints
  - ... (up to task 31)

  Execute Tasks:

  Just type:
  /first-practice-task-1

  Claude Code will:
  1. Load the task requirements
  2. Implement it following the spec
  3. Mark it complete
  4. Guide you to the next task

  ---
  📖 Learning Focus for Each Phase

  Phase 1 (Database):

  - Learn: PostgreSQL constraints, indexes, foreign keys, dbmate migrations
  - Key Skill: Database schema design for production

  Phase 2 (Model):

  - Learn: Go struct tags, sql.NullTime for nullable columns
  - Key Skill: Domain modeling

  Phase 3 (Store):

  - Learn: Parameterized queries, handling sql.ErrNoRows, interface patterns
  - Key Skill: Data access layer isolation

  Phase 4 (Service):

  - Learn: HMAC-SHA256 hashing, crypto/rand, error wrapping, async patterns
  - Key Skill: Business logic separation, security implementation

  Phase 5 (Handler):

  - Learn: Huma framework, DTOs, validation tags, auth context
  - Key Skill: REST API design

  Phase 6 (Middleware):

  - Learn: Chi middleware, request context, authentication flow
  - Key Skill: Understanding API key → entity_id resolution (critical!)

  Phase 7 (Error Codes):

  - Learn: Error code registration, HTTP status mapping
  - Key Skill: Consistent error handling

  Phase 8 (Testing):

  - Learn: Table-driven tests, mockery, testify assertions
  - Key Skill: Test coverage and mocking strategies

  Phase 9 (Integration):

  - Learn: OpenAPI generation, curl testing, E2E verification
  - Key Skill: Full-stack testing

  ---
  ✅ Verification Checkpoints

  After each phase, verify your work:

  After Phase 1:
  psql -c "\d api_keys"  # Should show 11 columns, 4 constraints, 5 indexes

  After Phase 3:
  go build ./backends/api  # Should compile without errors

  After Phase 4:
  go build ./backends/api  # Check service compiles

  After Phase 5:
  mise gen:openapi  # Should generate spec with 3 new endpoints

  After Phase 8:
  mise test  # All tests should pass

  After Phase 9:
  # Successful curl test means you're done!
  curl -H "X-Api-Key: sk_development_..." http://localhost:3001/v1/users/@me

  ---
  🎓 Interview Simulation Mode

  To practice for the real 60-minute interview:

  Timed Practice:

  # Set a 60-minute timer
  # Try to complete tasks 1-27 (skip manual testing)
  # Focus on:
  1. Database migration (10 min)
  2. Model + Store (17 min)
  3. Service (15 min)
  4. Handler + Middleware (15 min)
  5. Testing (10 min)

  Interview Questions to Prepare:

  After implementation, practice explaining:
  1. "Why HMAC-SHA256 instead of bcrypt?" → Deterministic hashing enables indexed lookups
  2. "How does API key → entity_id work?" → Authenticate extracts entity_id from key record, sets in context
  3. "What security considerations?" → Plaintext shown once, HMAC secret protected, input validation
  4. "How would you add API key scopes?" → Add permissions column, validate in middleware

  ---
  💡 My Recommendation

  For Maximum Learning:

  1. Week 1: Do Approach 1 (Manual) for tasks 1-11 (Database + Store)
    - Really understand SQL, Go interfaces, store patterns
  2. Week 2: Do Approach 2 (AI-Assisted) for tasks 12-22 (Service + Handler)
    - Review generated code, compare to existing patterns
  3. Week 3: Do Approach 3 (Task Commands) for tasks 23-31 (Middleware + Testing)
    - Fast iteration, focus on testing strategies
  4. Week 4: Do full 60-minute timed run through all 31 tasks
    - Simulate interview conditions

  ---
  🚀 Ready to Start?

  Pick your approach and let me know:

  Option A: "Start with task 1 (database migration)" - I'll guide you through it
  Option B: "Implement tasks 1-4 for me" - I'll do them with detailed explanations
  Option C: "Generate task commands" - I'll run the generator command

  Which approach feels right for you? I'm here to help however you want to practice! 🎯

# Product Vision

## Purpose

This is a **technical interview assessment platform** designed to evaluate product engineer candidates at Autopilot. The project provides a production-grade environment that mirrors Autopilot's internal development stack, allowing candidates to demonstrate their skills through real-world scenarios.

## Target Users

**Primary Users:**
- Product engineer candidates applying to Autopilot
- Interviewers conducting 60-minute technical assessments

**User Journey:**
- Candidates familiarize themselves with the tech stack
- Complete timed technical challenges covering database design, API development, and testing
- Demonstrate problem-solving, code quality, and communication skills

## Key Features

### Identity & Authentication Module
- User management and session handling
- API key authentication system (critical for interview assessment)
- OAuth connection support
- Two-factor authentication (2FA)
- Multi-provider authentication

### Payment Processing Module
- Payment transaction handling
- Integration with external processors (Adyen, Stripe)
- Domain-driven payment models

### Payout Management Module
- Payout processing and management
- Support for multiple payout methods
- Integration with payout processors (FiatPE, XpressFlow)

### Dashboard Application
- Main interface for candidates to interact with the system
- Authentication flow demonstration
- Basic administrative features

## Business Objectives

### Interview Assessment Goals
1. **Evaluate Problem-Solving**: How candidates break down requirements and tackle complex challenges
2. **Assess Code Quality**: Clean, maintainable code with sound architectural decisions
3. **Test Technical Skills**: Database schema design, API development, integration testing
4. **Measure Adaptability**: Ability to work with unfamiliar tools and frameworks
5. **Gauge Communication**: Clear articulation of thought process and technical decisions

### Success Metrics
- Candidate completion rate within 60-minute timeframe
- Code quality assessment scores
- Testing coverage and strategy evaluation
- Effective time management across interview phases:
  - Self-Introduction (5 min)
  - Requirements Clarification (5 min)
  - Database Schema Implementation (10 min)
  - API Development & Testing (35 min)
  - Closing Discussion (5 min)

## Important Context

**Critical Knowledge Area:**
Candidates must understand how API key authentication works and how to retrieve entity IDs from API keys. This is explicitly noted as important in the assessment.

**Project Nature:**
This is a **prototype/assessment platform**, not a production application. Features should be:
- Functional and demonstrable
- Well-architected but pragmatic
- Focused on showcasing technical skills
- Time-conscious (60-minute constraint)

## Product Constraints

- Must mirror Autopilot's production stack for realistic assessment
- Setup should be straightforward to minimize setup time
- Hot reload capabilities essential for rapid iteration
- Clear documentation for candidates unfamiliar with the stack

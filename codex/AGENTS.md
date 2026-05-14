# AGENTS.md

*Sub-bullets serve as examples and should be replaced when filling out the file. Headers should be maintained.*

## Overview
- Application(s) under test and their purpose
- Test types covered (E2E, API, integration, visual, accessibility, performance)
- Target environments (local, dev, staging, prod-like)
- Key user journeys and critical paths validated

## Test Levels & Coverage Shape
- Levels present (unit, integration, API/contract, e2e, visual, performance)
- Rough coverage concentration across levels
- Cross-level overlap policy (what gets validated at which level)
- Assertion depth: UI-only vs underlying state (API, DB, events)
- Multi-step validation expectations per journey
- Requirement or journey traceability (test IDs, tags, links to tickets)

## Architecture & Patterns
- Folder structure (tests, fixtures, pages, components, utils, data)
- Page Object Model or screenplay pattern boundaries
- Fixture and dependency injection patterns
- API client and service layer organization

## Stack Best Practices
- Test framework conventions (Playwright, Cypress, WebdriverIO, etc.)
- Locator strategy (role-based, data-testid, accessibility-first)
- Async/await and auto-waiting patterns, no hard-coded sleeps
- Assertion style and custom matchers
- Parallelization, sharding, and worker configuration

## Anti-Patterns
- Hard-coded waits (sleep, setTimeout) instead of web-first assertions
- Brittle CSS or XPath selectors tied to styling
- Shared mutable state between tests
- Secrets or tokens committed to the repo
- Conditional logic in tests (if/else around assertions)
- Tests that depend on execution order

## Test Layout Conventions
- One spec file per feature or user journey
- Naming conventions for specs, fixtures, and test IDs
- Tagging strategy (@smoke, @regression, @critical)
- Shared setup via fixtures, not beforeAll side effects
- Page objects vs. component objects boundaries

## Test Data Hygiene
- Test data generation (factories, fakers, seeded data)
- Environment variable management and .env conventions
- Secrets handling (1Password, GitHub Actions secrets, vaults)
- Data cleanup and isolation between test runs
- PII and compliance considerations in fixtures
- DB seed vs API-driven setup decision

## Authentication & Session Handling
- Login mechanism (UI form, API token, storage state, SSO mock)
- Where auth lives (global setup, fixture, helper)
- Per-test cost (once globally, once per worker, once per test)
- Multi-role and multi-tenant handling
- Session/storage state reuse and invalidation
- Secrets source for credentials (env var, vault, never hardcoded)

## Test Reporters & Metrics
- Reporter configuration (HTML, JUnit, Allure, blob)
- Trace, video, and screenshot retention policy
- Flaky test detection and quarantine process
- CI dashboards and trend tracking
- Coverage signals (requirements, journeys, endpoints)

## Commands & Scripts
- Install and setup (browsers, dependencies)
- Run all tests, run by tag, run a single spec
- Headed vs. headless and UI mode
- Debug and trace viewer commands
- Codegen and recorder commands
- CI-specific invocation and sharding
- Report generation and merge commands

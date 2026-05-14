# Environment Setup

Choose the folder for the AI coding tool you have chosen and follow the homework instructions.

- **`claude-code/`** - Claude Code setup (CLAUDE.md template + skills)
- **`codex/`** - Codex setup (`AGENTS.md` template + skills)
- **`github-copilot/`** - GitHub Copilot setup (instructions + prompts)
- **`cursor/`** - Cursor setup (rules + skills)

## Context File Conventions (CLAUDE.md / AGENTS.md)

Whichever tool you use, the project-level context file (`CLAUDE.md` for Claude Code, `AGENTS.md` for Codex, equivalent rules files for Cursor and Copilot) should follow the same structure so a QA test automation repo gives the agent consistent grounding.

Use these headers, in order:

- `## Overview` - apps under test, test types covered, target environments, critical journeys
- `## Test Levels & Coverage Shape` - levels present, coverage concentration, assertion depth (UI vs underlying state), traceability
- `## Architecture & Patterns` - folder structure, Page Object Model or screenplay boundaries, fixtures, API clients
- `## Stack Best Practices` - framework conventions, locator strategy, auto-waiting, parallelization
- `## Anti-Patterns` - hard-coded waits, brittle selectors, shared state, committed secrets, order-dependent tests
- `## Test Layout Conventions` - spec-per-journey, naming, tagging (@smoke, @regression, @critical), fixture-driven setup
- `## Test Data Hygiene` - factories, env vars, secret vaults, cleanup, PII policy, seed vs API-driven setup
- `## Authentication & Session Handling` - login mechanism, location, per-test cost, multi-role, session reuse, credential source
- `## Test Reporters & Metrics` - reporter config, trace/video retention, flake quarantine, coverage signals
- `## Commands & Scripts` - install, run by tag, headed/UI mode, debug, codegen, CI sharding, report merge

Keep entries short. Sub-bullets are examples and should be replaced with what is actually true for the repo. Headers stay fixed so agents and humans know where to look.


# Environment Setup

Choose the folder for the AI coding tool you have chosen and follow the homework instructions.

- **`claude-code/`** - Claude Code setup (CLAUDE.md template + skills)
- **`codex/`** - Codex setup (`AGENTS.md` template + skills)
- **`github-copilot/`** - GitHub Copilot setup (instructions + prompts)
- **`cursor/`** - Cursor setup (rules + skills)

The shared QA skills pack lives in `skills/`. Copy it into the skills path for your tool: `.claude/skills/` for Claude Code, `.cursor/skills/` for Cursor, `.agents/skills/` for Codex, `.github/skills/` for Copilot. Do not overwrite skills you already have, merge the folders.

Several of these skills use Microsoft's [`playwright-cli`](https://github.com/microsoft/playwright-cli) skill, which is not bundled here. Install it from Microsoft, in the root of your repo:

```bash
npm install -g @playwright/cli@latest
playwright-cli install --skills
```

In Claude Code, use `playwright-cli install --skills=claude` for the second command.

## Session 2 Workshop

Two parts, both in a working session.

**Part one, in your own test repo.** Get the files in place, on a branch.

1. `git checkout -b context-rules`
2. Copy `skills/` into the skills path for your tool
3. Create a context file: `/init` in Claude Code or Codex, or start from the template in your tool's folder here
4. Commit and push the branch

**Part two, in the practice repo.** Get your machine past every install, on the repo that Foundational Training and the Deep Dive both start in.

1. `git clone https://github.com/devclarityai/tests-demo-devclarity` (if GitHub says the repository is not found, ask your instructor for access)
2. `npm install`
3. Run the `environment-check` skill and work through what it reports, until every dependency is set up. The skill is already in the repo, so there is nothing to copy in
4. Open Chrome, go to the `BASE_URL` in your `.playwright.env`, log in, and explore the app we will be testing

The `environment-check` skill takes a machine from a fresh clone to a passing Playwright test. It checks node and npm, repo dependencies, browser binaries, `playwright-cli`, the Playwright MCP server, and `.playwright.env`, then runs one test to prove the chain works. It verifies everything before it changes anything and asks before every install. macOS, Windows, and WSL are all covered, with the platform-specific failures in `skills/environment-check/references/os-notes.md`.

The canonical copy lives here in `skills/environment-check/`. It is also committed into the practice repo, which is why part two has no copy step.

Your `.playwright.env` values (`BASE_URL`, login, API keys) are shared in chat during the session, one environment per attendee.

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


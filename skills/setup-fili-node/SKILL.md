---
name: setup-fili-node
description: Set up agent instructions for working with commands in a Node.js project.
disable-model-invocation: true
---

# Set Up Node.js Harness

Configure project instructions so agents discover and use existing commands for tests, linting, builds, and other checks.

1. Require a root `package.json`. If it is missing, report that and stop.
2. Inspect the root `package.json`, lockfiles, workspace structure, and existing agent instructions. Identify available scripts and the package manager; if its configuration is missing or conflicting, report the ambiguity and do not guess.
3. Update the root `AGENTS.md` by default, or a more specific `AGENTS.md` when the existing project structure calls for it. Preserve unrelated instructions and change only gaps or conflicts; avoid duplicating existing guidance. Do not copy a list of scripts that can become stale.
4. Adapt the following guidance to the project, then verify it against the project structure and summarize changes and any missing or ambiguous configuration.

## Project Commands

Before running checks, inspect the relevant `package.json` scripts and identify the package manager from `packageManager` and lockfiles. Use existing scripts through that manager; if its configuration is ambiguous, report it rather than guessing. If no suitable script exists, report that and choose verification based on the project configuration.

When targeting a specific test, check how the script and package manager pass arguments. In a monorepo, inspect both the affected package's and root `package.json`, and use workspace commands or filters where appropriate.

Use a suitable script instead of invoking `node_modules/.bin` directly. Do not create or change project scripts unless requested or necessary for the task.

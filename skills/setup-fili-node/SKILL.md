---
name: setup-fili-node
description: Set up agent instructions for working with commands in a Node.js project.
disable-model-invocation: true
---

# Set Up Node.js Harness

Configure project instructions so agents can quickly find and run the project's existing checks.

1. Require a root `package.json`. If it is missing, report that and stop.
2. Inspect the root `package.json`, lockfiles, workspace structure, relevant package manifests, project documentation, and existing agent instructions. Identify the package manager, useful check scripts, and how to run checks for a specific workspace or test. Establish command syntax from project evidence or command help; run checks only when appropriate. If configuration or syntax is ambiguous, report it rather than guessing.
3. Update the root `AGENTS.md` by default, or a more specific `AGENTS.md` when the existing project structure calls for it. Preserve unrelated instructions, change only gaps or conflicts, and avoid duplicating existing guidance.
4. Write concise, project-specific command guidance based on the findings:
   - Name the package manager and provide verified commands for relevant checks, such as tests, linting, type checking, and builds.
   - For workspaces, give root commands and the pattern for running a check in one package. Include meaningful package-specific exceptions. Give a targeted-test command or pattern when its syntax is established.
   - Point to the relevant `package.json` files as the source of truth for other scripts and for checking commands that are missing or fail. Avoid an exhaustive list of scripts.
   - Include the rule below. Omit unsupported commands and summarize any missing or ambiguous configuration.

## Project Commands

Use a suitable script instead of invoking `node_modules/.bin` directly. Do not create or change project scripts unless requested or necessary for the task.

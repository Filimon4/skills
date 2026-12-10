---
name: setup-fili-skills
description: "Set up or upgrade a repo's issue tracker, triage labels, domain docs, and optional company restrictions for the engineering skills."
disable-model-invocation: true
---

# Setup Matt Pocock's Skills

Scaffold the per-repo configuration that the engineering skills assume:

- **Issue tracker**: where issues live (GitHub by default; local markdown is also supported out of the box)
- **Triage labels**: the strings used for the five canonical triage roles
- **Domain docs**: where `GLOSSARY.md` and ADRs live, and the consumer rules for reading them
- **Company restrictions**: optional rules for company repositories in the root agent guidance

This is a prompt-driven skill, not a deterministic script. Explore, present what you found, confirm with the user, then write.

When prior setup exists, treat a rerun as a compatibility upgrade unless the user asks to switch choices or start over. Preserve recorded choices, project-specific instructions, and established conventions. Compare existing guidance with the current skills and templates, and propose only changes needed for compatibility. Templates are starting points, not replacements for existing files. Reuse choices supported by the existing configuration; ask only about missing, ambiguous, or conflicting decisions. A remote host alone does not override the configured tracker.

## Process

### 1. Explore

Look at the current repo to understand its starting state. Read whatever exists; don't assume:

- `git remote -v` and `.git/config`: is this a GitHub repo? Which one?
- `AGENTS.md` and `CLAUDE.md` at the repo root: does either exist? Is there already an `## Agent skills` section in either?
- `GLOSSARY.md` and `GLOSSARY-MAP.md` at the repo root, and the legacy `CONTEXT.md` / `CONTEXT-MAP.md`. Keep legacy names unless current skill requirements need a rename; if so, propose the rename and all affected reference changes together.
- `docs/adr/` and any `src/*/docs/adr/` directories
- `docs/agents/`: read existing setup files and any referenced project guidance, including custom tracker, label, domain, and company rules.
- `.scratch/`: inspect existing conventions, including how new task directories are named. Directory names alone may not establish the intended convention.
- Is the `triage` skill installed? (a `triage` skill folder alongside this one, or `triage` in your available skills.) This decides whether Section B runs at all.
- [Bounded contexts](https://martinfowler.com/bliki/BoundedContext.html), in the DDD sense. Almost every repo has just one.

### 2. Present findings and ask

Summarise what's present, what's missing, and any compatibility changes. For an upgrade, retain existing answers and ask only unresolved questions in the relevant sections below; if guidance conflicts with a current requirement, explain the conflict and ask how to resolve it. Take remaining sections in order. One section, one answer, then the next.

Lead each section with the recommended answer so the user can accept it in a word. Give a one-line explainer only when the choice genuinely branches; skip the section entirely when exploration already settled it (Section B when `triage` isn't installed, Section C when there's only one bounded context).

**Section A: Issue tracker.**

> Explainer: The "issue tracker" is where issues live for this repo. Skills like `to-tickets`, `triage`, and `to-spec` read from and write to it. They need to know whether to call `gh issue create`, write a markdown file under `.scratch/`, or follow some other workflow you describe. Pick the place you actually track work for this repo.

Default posture: these skills were designed for GitHub. If a `git remote` points at GitHub, propose that. If a `git remote` points at GitLab (`gitlab.com` or a self-hosted host), propose GitLab. Otherwise (or if the user prefers), offer:

- **GitHub**: issues live in the repo's GitHub Issues (uses the `gh` CLI)
- **GitLab**: issues live in the repo's GitLab Issues (uses the [`glab`](https://gitlab.com/gitlab-org/cli) CLI)
- **Local markdown**: issues live as files under `.scratch/<feature>/` in this repo (good for solo projects or repos without a remote)
- **Other** (Jira, Linear, etc.): ask the user to describe the workflow in one paragraph; the skill will record it as freeform prose

For a new local-markdown setup, ask what format their company task IDs use, requesting an example (such as `ABC-123`). Record the answer in `docs/agents/issue-tracker.md` using the local template. If they have no company task ID convention, use descriptive directory names. Do not ask for the company tracker's name or URL. For an upgrade, preserve the existing naming convention for future work, including a supplied branch name if that is the convention; ask if it cannot be inferred. Adapt every affected template path and instruction to that convention.

Record the choice in `docs/agents/issue-tracker.md`. The GitHub and GitLab templates carry a "PRs as a request surface" flag, defaulted **off**. Leave it off: a user who wants external PRs in the triage queue can flip the flag in the file later.

A GitHub or GitLab tracker needs a reachable repo. When the user picks one and no `git remote` points at that host, get the repo URL from them and wire it up (`git init` if needed, `git remote add origin <url>`). For an upgrade, include that action in the draft and wait for approval before changing the remote. Verify with `gh repo view` / `glab repo view` from inside this directory; if it can't print the project, stop and tell the user what's missing.

**Section B: Triage label vocabulary.** Skip questions for a new setup if the `triage` skill isn't installed. On an upgrade, preserve any existing label mapping and guidance even if `triage` is unavailable; reuse a complete existing mapping without asking.

If it is installed and the mapping is not already settled, ask exactly one question:

> Do you want to keep the default triage labels? (recommended: **yes**)

The defaults are the five canonical roles, each label string equal to its name: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. On **yes**, write them as-is. Only if the user says no, usually because their tracker already uses other names (e.g. `bug:triage` for `needs-triage`), collect the overrides so `triage` applies existing labels instead of creating duplicates.

**Section C: Domain docs.** Preserve an existing layout. For a new setup, default to **single-context** (one `GLOSSARY.md` + `docs/adr/` at the repo root). This fits almost every repo; write it without asking.

Offer **multi-context** (a root `GLOSSARY-MAP.md` pointing to per-context `GLOSSARY.md` files) only when exploration found several bounded contexts. Then confirm which layout they want.

**Section D: Company restrictions.** Preserve existing restrictions and reuse answers already established by the guidance. Ask unresolved company-repository questions. If this is not a company repository, omit new company restrictions and use the existing file-selection rules in step 4.

Ask which exact branch names to protect, recommending `main`, `master`, and `test`; allow the user to add or remove names. Ask for any additional company-specific policies. Prepare the following restrictions, using the chosen branch names and additional policies:

- Work on a feature branch. Never commit or push directly to a protected branch, even if asked; changing this restriction is a separate decision.
- Do not put credentials, personal data, or confidential company information into commits, issue trackers, external AI tools, or public services without explicit authorization.
- Obtain explicit approval before changing production systems, deployment settings, company-wide configuration, or shared infrastructure.
- Obtain explicit approval before sending messages, creating external tickets, publishing documentation, or inviting people. Preparing drafts is allowed.
- Follow the project's dependency and license policies when adding dependencies; obtain explicit approval before changing the project's license.
- Obtain explicit approval before deleting shared branches or company data, or rewriting published Git history.

### 3. Confirm and edit

Show the user a draft of:

- The `## Agent skills` block to add to whichever of `CLAUDE.md` / `AGENTS.md` is being edited (see step 4 for selection rules)
- For a company repository, the company restrictions to add directly to the selected root guidance file
- The contents of `docs/agents/issue-tracker.md`, `docs/agents/domain.md`, and `docs/agents/triage-labels.md` (the last only when `triage` is installed)

Let them edit before writing.

For an upgrade, show the proposed changes to each affected file, distinguishing additions from behavior changes, and explain any compatibility conflict. Include proposed renames and remote actions such as creating labels or changing remotes. Obtain approval of the draft before writing or performing those actions. If everything is already compatible, report that and make no changes.

### 4. Write

**Pick the file to edit:**

- If `CLAUDE.md` exists, edit it.
- Else if `AGENTS.md` exists, edit it.
- If neither exists, ask the user which one to create; don't pick for them.

Never create `AGENTS.md` when `CLAUDE.md` already exists (or vice versa); always edit the one that's already there.

For a company repository, add the confirmed restrictions directly to the selected file under a `## Company restrictions` heading. Update an existing section in place and preserve its custom rules and surrounding content. For a non-company repository, do not add company restrictions.

If an `## Agent skills` block already exists in the chosen file, update its contents in-place rather than appending a duplicate. Don't overwrite user edits to the surrounding sections.

The block:

```markdown
## Agent skills

### Issue tracker

[one-line summary of where issues are tracked]. See `docs/agents/issue-tracker.md`.

### Triage labels

[one-line summary of the label vocabulary]. See `docs/agents/triage-labels.md`.

### Domain docs

[one-line summary of layout: "single-context" or "multi-context"]. See `docs/agents/domain.md`.
```

On GitLab, end the `### Issue tracker` summary with: "Write merge request (MR) descriptions with the `pr` skill."

For a new setup, include the `### Triage labels` sub-block and write `docs/agents/triage-labels.md` only when `triage` is installed and Section B ran. On an upgrade, preserve existing triage guidance even if the skill is unavailable.

When Section B ran on GitHub or GitLab, create each configured label the tracker lacks (`gh label create` / `glab label create`). During an upgrade, perform remote changes only if included in the approved draft.

Then write the docs files using the seed templates in this skill folder as a starting point. For an upgrade, merge needed changes into existing content rather than replacing it:

- [issue-tracker-github.md](./issue-tracker-github.md): GitHub issue tracker
- [issue-tracker-gitlab.md](./issue-tracker-gitlab.md): GitLab issue tracker
- [issue-tracker-local.md](./issue-tracker-local.md): local-markdown issue tracker
- [triage-labels.md](./triage-labels.md): label mapping (only if `triage` is installed)
- [domain.md](./domain.md): domain doc consumer rules + layout

For "other" issue trackers, write `docs/agents/issue-tracker.md` from scratch using the user's description.

### 5. Done

Tell the user the setup or compatibility upgrade is complete, or that no changes were needed. Mention they can edit `docs/agents/*.md` directly later or rerun this skill to upgrade or change the setup.

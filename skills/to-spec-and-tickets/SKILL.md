---
name: to-spec-and-tickets
description: Turn a conversation into a published spec and an approved set of implementation tickets.
---

# To Spec and Tickets

Turn the current conversation into a spec, then break that spec into tickets. Follow both phases in order:

1. Read [the spec workflow](references/to-spec.md) and follow it through publication, including checking the proposed testing seams with the user. Synthesize the existing conversation rather than interviewing the user about the feature.
2. Read [the ticket workflow](references/to-tickets.md). Use the published spec as the source, including its full body and any comments. Present the ticket breakdown for feedback and obtain the user's approval before publishing the tickets. Link the tickets to the spec as the parent when the tracker supports it.
3. Report the published spec and tickets, with links or local paths and their blocking relationships.

Both phases use the configured issue tracker and triage vocabulary. If these have not been provided, tell the user to run `/setup-matt-pocock-skills` before publishing.

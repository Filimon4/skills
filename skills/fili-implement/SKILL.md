---
name: fili-implement
description: "Implement a piece of work based on a spec or set of tickets."
disable-model-invocation: true
---

Implement the work described by the user in the spec or tickets.

If the user passes a ticket reference, fetch it (and its spec, if any) from the issue tracker and state its title before starting. If the reference is ambiguous, ask.

Before implementation, ask the user whether to use the `tdd` skill and which skill to use for committing. Offer `git-commit` as the default commit skill, or let the user choose another skill or no commit skill. Honor choices already provided by the user.

If the user chooses TDD, find and use the `tdd` skill at pre-agreed seams. Otherwise, implement without it.

Run typechecking regularly, single test files regularly, and the full test suite once at the end.

Once done, commit your work to the current branch. Find and use the chosen commit skill; by default, search for `git-commit`. If the chosen skill is unavailable, ask the user how to proceed. If the user chose no commit skill, don't commit at all.

# Claude Code Guidelines

## What this project is

<!-- FILL IN (via /init-project): In about 10 lines, say what this is, who uses it, what is out of scope, and what result counts as done. Name or link any project guarantees that change implementation or review decisions. -->

## Project reference library

Use this index to find the project facts you need. `/recall <topic>` can also look them up.

| Looking for | Read |
|---|---|
| How the system fits together, including data flow, auth, and state | [Architecture](.claude/reference/architecture.md) |
| What features exist and where they live in the code | [Features](.claude/reference/features.md) |
| How to run, build, and check the project | [Commands](.claude/reference/commands.md) |
| Which tools the project chose and why | [Tech stack](.claude/reference/tech-stack.md) |
| Where the project runs and how to release or roll back | [Deployment](.claude/reference/deployment.md) |
| Which environment variables the project uses | [Secrets and environment variables](.claude/reference/secrets.md) |
| Known gotchas and fixes | [Pitfalls](.claude/reference/pitfalls.md) |

Before opening or updating a PR, check whether the change made any reference stale with `node .claude/scripts/memory-audit.mjs --diff`.

### Glossary

<!-- Add terms the team uses in briefs, reviews, or code that an agent could misread without project context. Define each in one line. Link to the relevant reference when the term has rules of its own. Remove this subsection if the project has no special terms. -->

## Verification

<!-- FILL IN (via /init-project): Name the checks that decide pass or fail and where they run. Link the commands. Record any project-specific verification limits or exceptions. -->

Run the checks that cover the change. Run the full test suite only when the user asks. Report what passed, what failed, and what you skipped. Add unit or type tests only when the user asks.

If two fixes leave the same failure, state the assumption they share and test it directly before trying again.

## Environment & deploy target

<!-- FILL IN (via /init-project): Say where the project runs and what needs owner approval. Link machine setup, deployment steps, and rollback instructions from .claude/reference/. -->

## Codex review on every PR

Opening or updating a PR triggers `/codex-review` against the default branch in the same turn. Use the `/merge` review loop when the user types `/merge`. A plain merge request follows the regular review path.

The owner's approval is required for reruns outside `/merge`. If review is unavailable, leave the PR open.

Force-push and destructive Git operations require an explicit request.

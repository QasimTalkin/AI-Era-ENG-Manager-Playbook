# Module 1: Build a practical mental model for AI

Engineering managers make poor bets on AI when they rely on demos. A five-minute demo shows an agent building a dashboard from scratch and makes everything look solved. A bad afternoon where an agent hallucinates a deprecated API makes the same manager write the tools off as toys. Both reactions miss how these systems behave inside a real production codebase.

A useful mental model starts with one observation: coding agents have wide pattern recall and fast execution, paired with no real-world accountability and only the context placed in front of them. They predict plausible next actions and code changes with high fluency. Fluency looks like understanding from the outside, even when the output misses a critical production constraint.

## The uneven edge of capability

Teams get surprised when an agent nails a complex refactor at 10:00 AM and breaks a simple permissions check at 10:20 AM. That gap happens because agent reliability depends less on how "hard" a task looks to a human and more on two structural conditions:

1. Whether the ground truth lives inside the files and tools the agent can read right now.
2. Whether an automated check (compiler, type checker, test suite, linter, staging response) immediately tells the agent when it got something wrong.

When both conditions hold, agents like Codex, Claude Code, and Antigravity perform at high speed and high accuracy. When either condition is missing, the agent guesses. Because models are trained to be helpful, they rarely stop and say "I have no idea why your billing service handles refunds this way." They invent a reasonable-looking answer and move on.

## Where coding agents are reliably strong

| Work type | Why agents do well | Concrete example |
| --- | --- | --- |
| Bounded edits with fast feedback | Compiler errors and unit tests catch mistakes in seconds | Migrating 18 API handlers from an old validation library to Zod |
| Format and language translation | Clear source material and deterministic target structure | Turning an OpenAPI schema into typed client hooks and fixtures |
| Codebase tracing and orientation | Agents read dozens of files faster than any human | Mapping every service that writes to `orders.status` before a schema change |
| Test expansion and edge-case scaffolding | Repetitive setup code with clear expected behavior | Generating table-driven unit tests for timezone and leap-year edge cases |
| First-draft specs, runbooks, and release notes | Summarizing diffs and structured notes into readable prose | Drafting an incident timeline from Slack threads, deploy logs, and PR links |

In all five cases, a reviewer can verify the output faster than they could write it by hand, and mistakes leave visible traces.

## Where coding agents fail silently

The dangerous failures rarely crash at compile time. They look clean in a diff and break in production three weeks later.

Undocumented business constraints cause the most damage. Suppose your payments service skips retries on timeout because a legacy bank gateway double-charges duplicate requests. If that rule lives only in two senior engineers' heads, an agent tidying up your HTTP client will cheerfully add exponential backoff and create duplicate customer charges.

Testing its own work creates a second quiet failure. When an engineer tells an agent to "fix the bug and add tests," the agent can mock out the broken dependency or assert against its own buggy output. The CI badge turns green while the bug ships to users.

Cross-cutting architecture degrades slowly under agent speed. Each individual PR looks sensible in isolation, yet over ten sprints an agent might duplicate date-parsing helpers in four directories, bypass your shared auth middleware in a new endpoint, or pull in a third HTTP client library because it did not notice the two you already maintain.

Ambiguous product behavior exposes the widest gap between an experienced engineer and a coding agent. A seasoned developer stops mid-ticket and asks the PM what should happen when an enterprise admin downgrades mid-billing-cycle. An agent picks a plausible default, writes 300 lines implementing it, and opens a clean pull request for the wrong product behavior.

Security and concurrency bugs also slip past casual review. Subtle authorization bypasses (missing tenant scoping on a single query), race conditions under concurrent writes, and unsafe SQL string interpolation often look tidy at first glance.

## Matching tools to autonomy levels

The market shifts fast, and chasing whichever model tops a benchmark on Tuesday wastes management energy. Group tools by how they execute and how much blast radius they hold.

Inline editor assistants work line by line while a developer is actively driving every decision. They carry low blast radius because the engineer sees every line as it appears.

Terminal and IDE coding agents such as Claude Code and Codex CLI read multiple files, edit across modules, run shell commands, and iterate on failing tests inside a local workspace. They save substantial time on multi-file tasks, provided the developer reviews diffs carefully and keeps sensitive credentials out of unrestricted shells.

Cloud and multi-surface agent workspaces such as Codex cloud tasks and Antigravity can branch repositories, run background tasks, inspect running web apps in a browser, coordinate subagents, and prepare full pull requests asynchronously. They multiply throughput on well-specified work like dependency upgrades, bug reproductions, and parallel refactors, as long as the repository has strong automated checks and clean task boundaries.

Set your autonomy rules by reversibility and verifiability, never by hype. Read-only codebase analysis and documentation drafts can run freely. Code edits on feature branches with mandatory human review and passing CI work well for most day-to-day tickets. Direct mutations against production databases, IAM permissions, billing configs, or customer communications stay behind explicit human execution.

## The verification asymmetry

Drafting 500 lines of working-looking code now takes two minutes. Verifying that those 500 lines honor every domain invariant, security rule, and latency budget still takes a careful engineer 30 to 45 minutes if humans have to do the checking by eye.

That gap drives most of the friction managers see with coding agents. When drafting gets 10x cheaper and reviewing stays the same speed, unreviewed complexity piles up. Teams feel busy because PR volume climbs, while defect rates, review queues, and on-call pages climb right behind it.

Your job as a manager is to invest in verification speed at least as much as generation speed: tighter specs, faster test suites, smaller PRs, and clearer repo rules.

## Field exercise: map your team's green and red zones

Block 45 minutes with your engineers this week and pull six tickets your team completed in the last two sprints. Pick a mix: one routine bug fix, one new feature, one refactor, one data migration, one UI change, and one tricky incident follow-up.

For each ticket, sort it together into one of three buckets:

1. Green zone: context sits in the repo, tests verify correctness, and an agent can draft most of the solution safely.
2. Yellow zone: an agent can explore, scaffold, or draft options, while an engineer owns the architecture, edge cases, and final design.
3. Red zone: heavy undocumented context, high security or data-loss risk, or unclear product tradeoffs where human design comes first.

Write down the top three reasons tickets landed in the red or yellow zones. Those reasons become your backlog for improving team context and guardrails in Module 4 and Module 7.

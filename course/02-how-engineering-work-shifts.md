# Module 2: How engineering work and time shift

Before coding agents existed, most software engineers spent roughly a third of their week writing new code. The rest went to clarifying requirements, reading unfamiliar modules, waiting on code reviews, debugging staging failures, fixing flaky CI, and answering questions in Slack.

Cut the coding slice in half with Codex, Claude Code, or Antigravity, and total delivery speed rises by far less than leadership expects. Amdahl's law applies to teams just like it applies to distributed systems: speeding up one stage shifts the bottleneck immediately to the stages sitting next to it.

## How each SDLC stage changes

| SDLC stage | What changes when agents draft code | New bottleneck for managers to watch |
| --- | --- | --- |
| Discovery and scoping | Wrong assumptions turn into pull requests in hours instead of weeks | Engineers building polished implementations of fuzzy tickets |
| Design and architecture | Written boundaries and interfaces directly govern agent quality | Skipping short design notes because "we can just prompt and see" |
| Implementation | Routine CRUD, glue code, refactors, and scripts finish much faster | Parallel work spawning too many open branches per developer |
| Code review | Diff volume climbs and formatting looks clean even when logic is subtly wrong | Senior engineers spending half their week reviewing agent-heavy PRs |
| Testing and QA | Agents draft unit tests rapidly but often mock away the real failure mode | High coverage numbers paired with weak integration assertions |
| Operations and maintenance | More lines enter the repo every sprint | On-call engineers debugging code nobody fully understands |

Implementation used to act as a natural speed bump. While an engineer spent two days typing a feature, they noticed contradictory requirements, spotted an existing helper in another package, and talked through edge cases at standup. Agents remove that pause. Unless your team moves design thinking earlier in the workflow, you ship mistakes faster.

## Failure modes that appear in the first 90 days

Teams rarely notice the bottleneck shift right away because activity metrics shoot up. Within two or three months, the hidden friction shows up in production and review queues.

Pull request queues usually back up first. When every developer opens twice as many PRs, reviewers drown. Median time to first review slips from four hours to two days. Developers get tired of waiting, start a third and fourth branch while the first two sit idle, and spend Friday untangling merge conflicts and stale context.

Codebase bloat follows soon after. Agents prefer adding clean new code in the current folder over hunting down and extending a shared utility in another package. Left unchecked, a team ends up with three date parsers, two slightly incompatible feature-flag clients, and dead paths nobody dares delete.

Ownership also thins out under high PR velocity. During a Friday afternoon incident, the engineer whose name sits on the commit cannot explain why a background worker drops retries after the second attempt because an agent generated the handler and the author only checked that tests passed. Whoever merges the PR still owns the pager at 3:00 AM.

## Redirecting the saved hours

If coding agents save an engineer five to eight hours a week, those hours evaporate into bigger PR queues and extra meetings unless you claim them for specific work.

Sharper problem framing deserves the biggest share. Spend 30 minutes with product and design before coding starts to write down acceptance criteria, failure states, and out-of-scope items. An agent fed clear acceptance criteria produces far cleaner diffs than an agent fed a two-line Jira ticket.

Review quality and PR discipline need the next slice. Large 1,200-line AI-generated PRs get rubber-stamped with "LGTM" because no reviewer has the patience to read 25 files carefully. Enforce strict PR size norms and split mechanical refactors from behavior changes.

Spend whatever time remains on deletion and repo hygiene. Deleting unused endpoints, simplifying brittle test fixtures, and documenting module invariants makes every future agent run more reliable.

## Rebalancing team flow

Start with work-in-progress limits. Cap each engineer at two active PRs in review before pulling a new ticket. When a developer's queue hits the cap, their next job is reviewing a teammate's PR, unblocking CI, or pairing on a spec.

Schedule dedicated review windows so senior engineers stop losing their entire afternoon to random Slack pings. Two 30-minute review blocks per day (for example, 10:30 AM and 3:30 PM) keep median review wait time under four hours without shredding deep focus time.

Track cycle time from PR open to merge alongside post-merge revert rate. If PR throughput climbs while review wait time or rollback rate climbs with it, your team has a verification bottleneck, and adding more agent seats will make delivery worse until you clear the queue.

## Field exercise: audit your last 15 pull requests

Pull the last 15 merged PRs from your team's main repository and drop five numbers into a simple spreadsheet for each one:

1. Lines added and deleted (excluding lockfiles and generated snapshots).
2. Hours from first commit to PR opened.
3. Hours from PR opened to first substantive review comment.
4. Hours from PR opened to merge.
5. Whether a follow-up fix PR or rollback landed within seven days.

Share the sheet in your next retrospective. Ask the team one plain question: where did work sit waiting, and which single bottleneck would save the most time if we cut it in half next sprint?

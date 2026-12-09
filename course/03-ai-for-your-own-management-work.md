# Module 3: Apply AI to your own management work

Managers who never touch coding agents end up coaching from hearsay. Either they buy vendor promises and demand impossible sprint targets, or they dismiss the tools and leave their engineers to figure out security and review norms alone. Using Codex, Claude Code, or Antigravity on your own work every week builds firsthand intuition for what the tools do well and where they stumble.

Management work has four areas where agents save real hours, along with clear boundaries around people data where shortcuts destroy trust.

## Staying technically grounded without blocking the critical path

Most engineering managers lose day-to-day touch with the codebase within a year of leaving an IC role. You still need enough context to ask sharp questions in architecture reviews, push back on vague estimates, and spot rising technical risk.

Run a coding agent in read-only mode against your team's repository before design meetings. Ask it to trace how a billing webhook moves from ingress to database write, list every service touching a table slated for migration, or summarize the last two weeks of merged PRs grouped by subsystem and size. You walk into the meeting understanding the current code instead of relying on how the service worked eighteen months ago.

Keep the boundary straight: read the code to ask better questions, never to micromanage implementation details or override your tech lead with an agent-generated refactor.

## Planning, RFC critique, and operational analysis

Planning documents usually fail because nobody had time to hunt for missing edge cases before sprint kickoff. Agents excel at adversarial document review when you give them a specific lens.

Paste an RFC or PRD into an approved workspace and ask for concrete gaps: undefined failure states, missing migration rollback steps, data-backfill assumptions, load implications, and cross-team dependencies. Tell the model to skip praise and return only concrete questions an on-call engineer or security reviewer would raise.

Agents also turn ad-hoc operational analysis from a half-day chore into a ten-minute script. Export the last quarter's Jira or Linear tickets, PagerDuty alerts, or GitHub PR metrics as CSV, then have Codex or Claude Code write and run a quick Python script locally to chart carryover rates, alert noise by service, or review wait times by repo. You stop arguing from anecdotes in leadership reviews because you brought clean numbers.

## People work and where to draw the line

People management is where AI use gets delicate fast. Used well, it sharpens your thinking before you talk to a human. Used lazily, it signals that you could not be bothered to pay attention to someone's career.

| Task | Good use of AI | Line you should not cross |
| --- | --- | --- |
| Performance reviews | Turning your own dated observation notes into a rough outline, checking for vague adjectives or bias | Asking a model to write a review from bullet stubs or score an engineer's output |
| Difficult feedback | Role-playing how a defensive peer or direct report might respond so you refine your phrasing | Sending AI-polished feedback emails that strip out your real voice |
| 1:1 preparation | Spotting recurring themes across three months of anonymized personal notes | Recording or summarizing private 1:1 conversations without explicit consent |
| Hiring and interviews | Drafting structured rubrics tied to concrete role behaviors and sample follow-up questions | Letting an automated tool reject candidates or rank resumes without human judgment |

Engineers spot AI-generated performance feedback in two seconds. Smooth, symmetrical paragraphs filled with corporate adjectives tell a direct report that you outsourced their career review to a chatbot. Write the real thoughts yourself. If you use an agent at all on people writing, use it as an editor to cut fluff, find where a claim lacks a concrete example, or check whether your tone came across harsher than you meant.

## Data privacy and consent rules

Before typing a single word of management notes into any tool, verify your company's data agreement for that workspace. Enterprise tiers with zero-data-retention contracts behave very differently from personal accounts whose prompts may be logged or used for training.

Never paste employee names, compensation numbers, medical leave details, PIP documentation, customer PII, or security credentials into an unapproved tool. Even inside an approved enterprise tool, anonymize names ("Engineer A", "PM B") when brainstorming sensitive people situations.

Use a simple gut check before sending a prompt about someone on your team: if that person stood behind your chair and read the prompt, would it break their trust? If yes, keep it offline.

## Habits that make manager prompts useful

Generic prompts like "help me plan Q3" produce generic filler. Better manager prompts rely on constraints, skepticism, and heavy editing.

Lead with real constraints. List your headcount, fixed commitments, on-call load, known tech debt, and hard deadlines before asking for sequencing options.

Ask for disagreement and missing questions. Tell the agent to argue against your preferred plan, list three ways the rollout could fail in week two, or surface assumptions you have not verified with product or infra.

Strip every AI draft back down to your own plain speech before sharing it with your team or executives. Short, direct updates in your natural voice build credibility; padded memos make readers tune out.

## Field exercise: run two manager workflows this week

Pick two live tasks already on your calendar this week and run them with your team's approved coding agent or workspace:

1. Technical or planning task: take one upcoming RFC, epic, or quarter of ticket exports and run a structured critique or local data script. Note one risk or pattern you would have missed by skimming manually.
2. Communication prep: before your hardest conversation this week (a scope pushback, a candid feedback chat, or an exec trade-off), describe the scenario with names removed and ask the model to play the skeptical counterpart for five minutes.

At the end of the week, write down five lines on what genuinely saved time and what felt forced. Keep the habits that hold up and drop the rest.

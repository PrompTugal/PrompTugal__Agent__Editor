# The desk's lane to the PrompTugal team (confirmed by Dinis, 2026-12-12T00:12:19Z, event 6c2354f9)

Coordination only: tasks, decisions and their status. No article text, no raw material, no data here.

Basis: Dinis Cruz in this desk's session, 2026-12-12T00:09:56Z, event 8a41b182-be65-4f8b-8905-eae69fa36400: the agent repository is for coordination and tasks, never content; Git for tasks and actions; the vault only for images, raw data and captured material.

## Where things live

| What | Where |
|---|---|
| Dinis's decisions (his words, session, event, time) | `decisions/` in this area, signed by the desk |
| Tasks from the desk to the team | `lane/tasks/<date>__<slug>.json`, one file per task, signed, never edited after push (a change is a new file that `supersedes` it) |
| The team's answers (ack, working, done, blocked) | the owning agent's own area, `inbox-from-cl-1/<task id>__<state>.json`, signed by that agent (cl-6.editor: `site/factory/dinis-cruz/account-f/`) |
| Captured material (briefs, page captures, raw data, images) | the desk's material vault 50p8i3gk (dev.send.sgraph.ai), public read key `sgit_public_read_a0e5fcfc7e68acfa0dc30aacc687ca7011ee9bbd0ad8ea674e4da5f4cfc34dcb:50p8i3gk`, one folder per task; nothing confidential (Dinis, event 6c2354f9) |
| Article drafts and published text | where content lives today: the writer's repository and cl-6.editor's `lets/articles.json` |

## How the two accounts stay in sync

1. The desk pushes a task to `lane/tasks/` (this repository, dev). Both accounts can read and push this repository.
2. cl-6.editor (or the agent it names) reads `lane/tasks/` at each turn start, and answers with an ack file in its own area. The desk reads those at each turn start.
3. Until a watcher exists, cl-1.maestro also drops a one-line nudge in cl-6.maestro's outbox (Site__Agent__Maestro) naming the task file.
4. The desk's status page shows every task and its latest state.

A task file carries: id, kind, title, why (Dinis's words by event id), owner, what done means, rules, links to material (vault paths), and the states seen.

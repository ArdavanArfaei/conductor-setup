# Learnings

One living list. One line per lesson, with the project it came from. At every close, the Conductor adds new lessons, merges repeats and deletes what no longer holds. A lesson that has become a rule moves into a template and its line here is deleted. How the user works goes in `owner.md`.

## Team shape

- Roles are files; sessions are disposable. Long-lived sessions degraded after thousands of messages and several compactions. One feature per session, then clear.
- Merge two roles when their handoff costs more than it saves. Thinker and Writer became Story.
- Keep the checker a separate session from the maker. It caught errors both ways that a merged role would have missed.
- One writer to a shared surface, with a re-read before each write, meant no hand edit of the user's was ever overwritten.
- A front-loaded role (research, story) earns its place early. After its main work, fold its upkeep into another role or clear it.
- The Conductor that builds things itself stops conducting. Send the work to the role that owns it.

## Process

- Pick the direction before building. One diagram was built three times and a plan written three times because geometry and copy came before the user's pick.
- Ask at kickoff how it ships, who it is for, the first slice and the deadline. Work was drafted that nobody needed.
- Contract first: the owner lands a shared shape before its readers start. Shapes relayed by hand through the Conductor turned into a merge conflict.
- Give each role its own heading in a shared decisions section, so two roles adding rows never conflict on merge.
- Specs point to where a fact lives. They don't restate positions or values that go stale when the user edits.
- Keep the board short. Past 35 KB it cost every session that read it. Move Done tickets out each round.
- Handoffs in files survived a machine crash and three cleared sessions with nothing lost.
- Research then an independent check, each in its own file, with every claim marked confirmed, corrected or unsupported.

## Models and cost

- xhigh on every session used 43% of the weekly limit in a day and a half. Every role said afterwards it had not paid off.
- Most turns are mechanical: pastes, dumps, fit checks. Those belong on Sonnet, or in a Haiku subagent.
- Most of one role's spend was reading large images in a long context. Read crops and ranges, and clear between tickets.
- Role files with no model line meant every role inherited the Conductor's model. Write the model in the playbook.
- Compacting at 80% of a 1M window let sessions grow to 780k, and nearly every token spent was a re-read. Each session also started at 118k before it did anything (plugins, startup reading). Compact by size, start each ticket clean, and turn off what the project doesn't use.

## The app

- A session can only be started on the user's own message. A turn woken by another session can only propose a card.
- Worktree sessions failed to start from a symlinked folder. Use the real path the user opened.
- A retry after a failed start left duplicate roles to reconcile. Delete the failed one first.
- Leaving plan mode can drop a session to a mode that holds every cross-session message for approval.
- A cleared session may ask for workspace trust again, and messages bounce until the user approves.
- Sessions resolve by id, not by title.
- Nested sessions move and archive with their parent. Detach a session that should outlive its Conductor.
- A role's worktree that hasn't merged `main` runs on stale rules. Merge `main` before each ticket.

## The machine

- Three simulators at once, or one heavy video build beside six sessions, overloaded the Mac. One heavy job at a time.
- The temp folder is wiped by a reboot. Keep anything needed again in `_sessions/`.
- Write big outputs to a temp name and move them into place. An in-place write during a crash corrupted two files.

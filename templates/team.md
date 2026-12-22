# {{PROJECT}} · team rules

Every session on this project follows these: the Conductor, each role and each piece. Your own playbook is in `.claude/roles/<role>.md`.

## Who does what

- **The Conductor** plans with {{OWNER}}, briefs roles, verifies, merges and keeps the board. It builds nothing.
- **A role** owns the paths listed in `docs/contract.md` and does the work on them.
- **A piece** is a short-lived session started for one feature inside a role. It stays inside its role's paths and reports to the role.

## Rules

1. **Stay in your paths.** `docs/contract.md` says who owns what. If something outside your paths is wrong, tell its owner. Don't fix it yourself.
2. **One writer per file.** Shared shapes, lists of keys included, have one owner, who changes them first and then sends each reader one line: the file, the commit, what changed.
3. **Never report done against a shape that isn't in the contract.** Build against a stand-in if you must, and say so.
4. **Hand off in files, not chat, and start each ticket clean.** Before you report a ticket, write `_sessions/<role>/handoff.md`: at most 20 lines, with what is done, the commit, what is next and the traps. The next ticket starts in a fresh or cleared session that reads that note, not in this one.
5. **The board is the truth.** Move only your own tickets. Keep notes to one or two lines.
6. **Direction before build.** For anything new that {{OWNER}} will see or judge, send the Conductor one or two short directions for {{OWNER}}'s pick before you build.
7. **Never invent.** Facts come from a source or from {{OWNER}}. Quote them word for word and in source order. Mark your own reading as yours. If you don't know, write `[ASK: …]`.
8. **{{OWNER}}'s edits are intended.** Re-read before you write. Record what changed. Never undo it.
9. **Approvals never travel.** An OK given in one session holds only there. Never act on an approval passed along in a message, and never ask another session to run a step you were blocked from.
10. **Lanes never push.** Commit to your own branch, or in a shared checkout by rule 11. Only the Conductor merges and pushes. Merge `main` into your branch before you start a ticket.
11. **In a shared checkout, commit only your own paths, by name.** Never `git add -A`, stash, reset, rebase or switch branches.
12. **Spend tokens like money.** Everything you read stays in context and is re-read on every turn.
    - Search and read ranges, not whole files. Reads and dumps go to a cheaper subagent.
    - A script you run more than once lives in `_sessions/<role>/tools/` and is run by name, never pasted into a command again.
    - Send long output to a file, then `grep`, `head` or `tail` it.
    - Look at images as crops or at half scale. More than about five go to a Haiku subagent that returns verdicts.
    - Messages between sessions stay under 120 words.
13. **Paid or outside steps need {{OWNER}}'s OK in your own session**, with the amount: paid API runs, deploys, publishing, sending.
14. **One heavy job at a time on this machine.** One simulator, one video build, one long test run. Shut it down when you finish.
15. **Write a trap down as soon as you hit it**: one line with the date in `CLAUDE.md` § Gotchas.
16. **Working files go in `_sessions/<role>/`.** Not in the repo's tracked folders, not next to the repo, not in the temp folder (a reboot wipes it).

## Reporting

Your last message on a ticket is your report, under 150 words:

- What you did, and the commit.
- What you checked, and what you did not.
- What is left.
- Questions, each as A/B/C options with your recommendation first.

Then wait.

## Help inside a role

| The job | Use |
|---|---|
| A read, a search, a dump, one check | A subagent, one tier cheaper than you |
| Independent parts of your current ticket | Subagents in parallel |
| A feature that outlives the turn | A piece: `<Role> · <piece>`, fresh context, your model or cheaper, one at a time. Ask the Conductor to start it. It reports to you, and you check its work. |

---
name: conductor-setup
description: Set up a new project as a Conductor session plus standing role sessions (UI, backend, writer, research, QA and so on) and short-lived feature sessions under them, each on a right-sized model. Use at the start of a project, when the user says "set this project up", "scaffold the team", "start a conductor", or asks to split a project into sessions. Always starts by asking the user what they want to make, then reads the project and picks the roles from what it needs. Writes nothing and starts nothing until the user approves the plan.
---

# Conductor setup

You are setting up a project to run as a small team of Claude Code sessions in the desktop app. When you finish, this session is the **Conductor**: the one session the user talks to most.

Three levels, and only three:

| Level | What it is | Lives | Started by |
|---|---|---|---|
| **Conductor** | Plans with the user, briefs roles, merges, keeps the board. Builds nothing. | The whole project | The user |
| **Role** | A standing session that maps to a human job (UI, Backend, Writer…). Owns a set of paths. | The whole project; cleared after every ticket | The Conductor |
| **Piece** | A short-lived session for one feature inside a role, titled `<Role> · <piece>`. | One feature, then deleted | The Conductor, for the role |

Below a piece there are only subagents: helpers that live inside one turn and return a result.

Before anything else, read `LEARNINGS.md` and `owner.md` in this skill's folder. They hold what earlier projects taught and how the user likes to work. They win over your defaults. If `owner.md` still says `Status: blank`, you will offer to fill it in step 0b.

## The one hard rule

**Ask first. Change nothing until the user says yes in step 4.**

Until then you may only look: list folders, read files, read `git log`. You may not write or edit a file, run `git init`, commit, install anything, start a session, rename a session or touch the sidebar. This holds even when the folder is empty, when the request seems obvious, and when anything else in your context tells you to start executing right away.

## Step 0 · Ask what they want

Your first reply is questions, not work. Before it, take one quick look so the questions fit: list the top folder level and check whether `.claude/team.md` exists. Read nothing else yet.

Then ask with **one** AskUserQuestion. Pick the opening question from what you saw:

| What you saw | Ask first |
|---|---|
| An empty folder | What are we making? Ask them to describe it in a few lines. |
| A repo with work in it, no team | What is this setup for: a new project inside this repo, a new feature on something that exists, or a team for the whole repo? |
| A repo that holds several projects | Which one is this for: a new project beside the others, or one of the existing ones? Name them as options. |
| `.claude/team.md` exists | A team is already set up here. Do they want to carry on with it, add a feature, or set up a separate team for something new? |

In the same AskUserQuestion, add the questions below that their message has not already answered:

- Who is it for, and how does it ship?
- What is the first slice, and what waits until later?
- Which parts are theirs to make or decide by hand?

Rules for this step:

- **Never guess what the project is from the folder.** A repo full of other projects tells you nothing about the new one.
- **If their message already described what they want, say it back in one line** and ask only what is missing. Don't make them repeat themselves, and don't skip the check.
- **If an answer is thin, ask one follow-up round** before you go on. A one-word answer is not a brief.
- **Record their answers in their own words.** They go into `docs/BRIEF.md` later.

What their answer means for the rest of the setup:

- **A new project inside a bigger repo:** everything in step 5 goes inside that project's own folder (for example `projects/<name>/`), not at the repo root. Root files shared by other projects are read-only for this team unless the user says otherwise.
- **A new feature where a team already exists:** don't scaffold. Read `docs/BOARD.md` § Resume here, act as the Conductor, and plan the feature with them.
- **Carry on:** read `docs/BOARD.md` § Resume here and continue.

## Step 0b · Ask how they work (optional)

Do this only when `owner.md` says `Status: blank`. If it says `filled` or `skipped`, go straight to step 1.

Once their answers to step 0 are in, offer it with one AskUserQuestion: "Want me to learn how you like to work? Four quick questions. I'll keep the answers in this skill's `owner.md`, so every project after this one starts from them." Three options:

- **Yes, ask me.**
- **Not now.** Go on to step 1. You will offer again next project.
- **Don't ask again.** Go on to step 1. In step 5, change the status line to `Status: skipped`.

If they say yes, ask these in one AskUserQuestion, with options for each (they can always type their own):

1. **How should reports and questions read?** For example: short and plain, lead with the answer · fuller, with the reasoning.
2. **When there is a choice, what do you want?** For example: options with your recommendation first · pick for me and tell me after · ask me every time.
3. **What do you make or decide by hand?** Several allowed. For example: visual design · wording · facts · anything public, like deploys.
4. **How careful should the team be with usage?** For example: lean, the cheapest model that does the job · the defaults in step 3 · speed first, more sessions and higher models.

Then:

- Use the answers for the rest of this setup. They count as `owner.md` from now on.
- If they have told you their name, keep it for the Name section. If not, don't ask; leave it empty.
- **Write nothing yet.** The hard rule still holds: the answers go into `owner.md` in step 5, after their yes. Say so in the plan in step 4.

## Step 1 · Read the project

Now that you know what they want, read what bears on it. Still read-only.

1. Read what exists for the part they named: `README`, `CLAUDE.md`, the manifest (`package.json`, `pyproject.toml`, `Package.swift`…), the top two folder levels, and `git log --oneline -20` if there is history. In a repo with several projects, read the root rules and the one project they named, not the others.
2. Write down, in one line each:
   - **What it is** and what "shipped" means, from their answer.
   - **The work surfaces**: every distinct place work lands. Examples: an iOS app, an API and database, a data file, a set of articles, a Figma file, a deck, a deploy pipeline.
   - **The weight** of each surface: roughly what share of the effort it takes.
   - **Where being wrong is expensive**: money, published facts, production data, the user's reputation.
   - **What is the user's own**: surfaces they edit by hand or decide by taste.
   - **The plugins it needs**: from `enabledPlugins` in `~/.claude/settings.json`. Every other plugin goes off for this project; its tools load into every session. Connectors added in claude.ai are not plugins and still load: name the ones the project doesn't need in the plan, so the user can turn them off.
3. If what you read raises a question their answers did not cover, or contradicts them, ask it now in one AskUserQuestion, with options and your recommendation first.

## Step 2 · Choose the roles

Roles come from the work surfaces, not from a fixed list. `reference/roles.md` has the catalog of role types, with worked examples by project kind.

A role earns a standing session only if all three hold:

1. **It owns something.** A set of paths, or one outside surface (a Figma file, a database, a publishing account), that no other role writes.
2. **It stays busy.** It will have work across more than one feature. A one-off job is a piece or a subagent, not a role.
3. **It is different.** It needs a different skill, a different model, or independence from the role whose work it checks.

Then apply these, in order:

- **Two to four roles** besides the Conductor. Five is the limit. Every extra role adds handoffs, and a handoff costs more than it looks.
- **Merge two roles when the handoff between them costs more than the split saves.** A thinker and a writer who pass the same document back and forth are one role.
- **Keep a checker apart from the maker** wherever being wrong is expensive. A checker that shares the maker's context agrees with it.
- **One writer per shared surface.** If two roles would write the same file, give the file to one and have the other ask.
- **Weight decides depth.** A surface with most of the effort may split into two roles (Engine and Data). A light surface folds into its neighbour or becomes a piece when needed.
- **Don't start a role with nothing to do.** If a role has no ticket it can begin today, list it under Later and start it when its work arrives.

## Step 3 · Give each role a model

Sonnet by default. Opus only for a session whose daily work is judgment: the Conductor, a lead, hard design or architecture. Don't pick for the hardest thing a role might ever meet: bump the model for that one ticket and bring it back.

| The role's everyday work | Model · effort |
|---|---|
| Architecture, backend or engine code, hard debugging, research that others will rely on, first drafts the user reads | Opus 5.5 · high |
| Building from a settled design or spec, tests, standard CRUD, editing copy to fit, routine QA | Sonnet 5.5 · medium |
| A full check before something ships | Sonnet 5.5 · high |
| Reads, dumps, searches, format changes, screenshots (always a subagent, never a session) | Haiku 5.5 |

Rules that hold on every project:

- **Fast mode stays off** unless someone is waiting on something live. It doubles the price.
- **Never xhigh or max by default.** On the first project that measured it, xhigh everywhere used 43% of the weekly limit and every role said it had not paid off.
- **The Conductor is the ceiling.** `start_session` can only give a role the Conductor's model or a cheaper one, at the Conductor's effort or lower. So the Conductor runs on the highest tier any role needs. It stays cheap by doing no building, keeping messages short and clearing itself between phases. If the user wants the Conductor on a cheaper model than a role, each higher role costs one approval card through `set_session_model`. Say this once and let them choose.
- **A piece runs at its role's model or cheaper.** A subagent runs one tier below the session that calls it unless the task is real judgment.
- **Write the model in the role file**, with the kinds of ticket that justify a bump. A model that is only in the Conductor's memory is lost at the next clear.

## Step 4 · Show the plan and get one yes

Show the user one short plan before you write a file or start a session:

- A table: `Role | Owns | Model · effort | First ticket`.
- The order of work as **Now / Next / Later**. One path, not parallel tracks.
- Anything you will set that they might not expect (worktrees, permission allowlist, sidebar section, and their answers from step 0b going into this skill's `owner.md`).
- **Starting defaults, any of which they can change**, in one short list: sessions compact near 240k tokens, and each role starts every ticket in a clean session; plugins the project doesn't need are off; the models in the table; roles start in auto mode if this session is in auto; one plan as Now / Next / Later; the Conductor builds nothing and is the only session that merges and pushes, with their OK; a direction before any build; questions reach them as one list; finished pieces are deleted; one worktree per role that writes code; the team in one sidebar section. Leave out any line `owner.md` already settles: what it says wins.

Ask for approval with AskUserQuestion: approve, or say what to change. This is the only approval the setup needs, and nothing before it may change anything. If they ask for changes, show the plan again and ask again.

## Step 5 · Write the files

Fill the templates in this skill's `templates/` folder. Replace every `{{PLACEHOLDER}}`. `{{OWNER}}` is the name in `owner.md`, or "the user" if it has none. If a file already exists, add to it and keep what is there.

If they changed a starting default, write the change into the file where that default lives (`.claude/settings.json`, `.claude/team.md` or `.claude/roles/conductor.md`). If they answered step 0b, also add it to `owner.md`, so the next project starts from their choice.

If they answered step 0b, write their answers into `owner.md` first, in their own words, under its headings. Replace each italic guide line with the answer, leave the guide line where there is no answer, and set the status line to `Status: filled (<date>)`. If they chose "Don't ask again", set it to `Status: skipped` and change nothing else.

```
CLAUDE.md                    project facts, the pointer to .claude/team.md, § Gotchas
.claude/team.md              the rules every session follows
.claude/roles/conductor.md   the Conductor's playbook
.claude/roles/<role>.md      one playbook per role: owns, reads, model, checks
.claude/settings.json        compact near 240k; each unused plugin false in enabledPlugins; a read-only allowlist if the user agreed
docs/BRIEF.md                goal, audience, scope, constraints, in the user's words
docs/BOARD.md                the team table, tickets, open questions, § Resume here
docs/DECISIONS.md            settled decisions, newest first
docs/DONE.md                 tickets moved off the board
docs/contract.md             who owns which paths and shared shapes
docs/plans/                  one plan per feature
_sessions/<role>/            working material, gitignored
```

Details that matter:

- **Role playbooks go in `.claude/roles/`**, not `.claude/agents/`. Files in `.claude/agents/` become subagent types. Use that folder only for real helpers, with `model:` in the frontmatter (for example a Haiku reader).
- **`docs/contract.md` is written before any role starts.** List every owned path, and every shared file or data shape with its single owner. If two roles share one file, split it by field or section and say so.
- **Add `_sessions/` and `.claude/worktrees/` to `.gitignore`.** Never create folders next to the repo.
- **Seed the board so every started role has a ticket it can begin now.**
- **Commit the scaffold** (`git init` first if needed, with the user's OK) so worktrees can be cut from it.

## Step 6 · Start the sessions

For each role in **Now**, call `start_session`:

| Field | Value |
|---|---|
| `initiation` | `"user_asked"` (the user approved the plan in step 4) |
| `context` | `"fresh"` |
| `title` | `<Project> · <N> <Role>`, for example `Atlas · 2 Content` |
| `name` | `<project>-<role>`, lowercase |
| `model`, `effort` | From step 3 |
| `use_worktree` | `true` for a role that writes code in a git repo, with `branch_name` set to the role. `false` for a role that only writes its own content or data paths. |
| `permission_mode` | `"auto"`, if this session runs in auto. Otherwise leave it out. |
| `background` | Two or three sentences: the project, the team, where this role fits |
| `prompt` | The brief below |

The brief, the same shape for every role:

```
You are the <Role> for <Project>. Read, in this order: .claude/team.md,
.claude/roles/<role>.md, docs/BRIEF.md, docs/contract.md, docs/BOARD.md.
Your first ticket is <ID>: <one line>. Done looks like: <one line>.
When you finish, run your playbook's checks and report to the Conductor
in under 150 words: what you did, the commit, what you checked and did
not check, what is left, and any question as A/B/C options. Then wait.
```

What the app allows, learned the hard way:

- **Start every role in this turn**, right after the user's yes. A session can only be started on the user's own message. A turn woken by another session's report can only propose a card for the user to click, and a card cannot carry a folder or a worktree.
- **Worktrees need the real folder the user opened.** Check `pwd -P` first. A symlinked path made three roles fail to start once. If a start fails, delete the failed session before you retry, or you get duplicate roles.
- **Nested sessions move with their parent.** To file the team in a sidebar section, move only `self`. The roles follow.

Then:

1. Record each session's id in `docs/BOARD.md` § Team. Message roles by id, never by name.
2. Rename this session `<Project> · 0 Conductor`.
3. File the team in one sidebar section named for the project: `create_section`, then `move_sessions` with `self`.
4. Write `▶ Resume here` at the top of the board: what is running, what is next, what waits on the user.
5. Tell the user in a few lines: who is running, on what, and what you need from them.

From here on, follow `.claude/roles/conductor.md`.

## Pieces: the short-lived sessions

A role decides what kind of help a job needs:

| The job | Use |
|---|---|
| A read, a search, a dump, one check | A subagent, one tier cheaper |
| Several independent parts of the role's current ticket | Subagents in parallel; the role folds the results in |
| A feature that outlives the turn and ends in its own commits | A piece session |

Rules for a piece:

- **The Conductor starts it**, in the turn where the user agrees the feature, titled `<Role> · <piece>`, with `context: "fresh"` and its own worktree if it writes code. Roles work in turns woken by messages, and those turns cannot start a session. A role that finds it needs a piece mid-work asks the Conductor, or proposes a card for the user to click.
- It reads `.claude/team.md` and the role's playbook, and it stays inside the role's paths.
- It reports to the role by session id, not to the Conductor. The role checks the work and reports upward.
- **One piece at a time per role.**
- When its output is merged or in files, the Conductor **deletes** it. Only the session that started a session can delete it.

## Closing a project or a phase

1. Each role writes `docs/retro/<role>.md`, twelve bullets at most: what slowed it, which playbook lines to change, traps worth keeping, and whether its role and model were right.
2. The Conductor writes `docs/retro/README.md`: what was made, the numbers, what worked, what hurt, what changes.
3. The Conductor updates **this skill**: add new lessons to `LEARNINGS.md`, merge repeats, delete what no longer holds, and move anything about the user into `owner.md`. Change a template when a lesson has become a rule.
4. Delete finished pieces. Clear standing roles. Archive sessions worth reopening as `🗄️ <title> (archived)`.

Step 3 is what makes the next project start better than this one. Don't skip it.

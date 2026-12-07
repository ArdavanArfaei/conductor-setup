# Conductor setup

Made by Ardavan Arfaei · [ardavan.ai/skills/conductor](https://ardavan.ai/skills/conductor)

A Claude Code skill that sets a project up as a small team of sessions: one Conductor you talk to, and two to four role sessions that each own one part of the work, on the model that part needs.

It runs in the Claude desktop app, in the Code tab, because it starts and files sessions there.

## Install in two steps

**1. Put the skill in your skills folder**, `~/.claude/skills/`. Two ways:

- **The zip.** Download it from ardavan.ai/skills/conductor or this repo’s Releases, and double-click it to unpack. In Finder, press ⌘⇧G, type `~/.claude/skills`, and drag the `conductor-setup` folder in. (`.claude` is a hidden folder, which is why Finder needs the shortcut. If `skills` isn’t there yet, make it.)
- **Or in Terminal:**

  ```bash
  git clone https://github.com/ArdavanArfaei/conductor-setup ~/.claude/skills/conductor-setup
  ```

Either way, you should end up with `~/.claude/skills/conductor-setup/SKILL.md`.

**2. Start a new session** in the Code tab, in the folder for your project. An empty folder is fine. Type `/conductor-setup`, or just say “set this project up”.

## What happens next

The skill asks before it does anything. First it asks what you want to make, who it's for and what comes first. The first time, it also offers to learn how you like to work (four questions, and you can skip them). Then it reads your project and shows you a plan: which roles, what each one owns, which model each one runs on, and what each one does first. The plan also lists the starting defaults the team will follow, such as when sessions compact and who may push, and you can change any of them.

Nothing is written and no session starts until you say yes to that plan. After your yes, it writes the team's files into your project, starts the role sessions, and this session becomes the Conductor.

## Why work this way

One long session doing everything wears out as the work grows. Its context fills with things that have nothing to do with the task in front of it, and it runs every job, hard or easy, on the same model.

A team splits that up. Each role owns its own files, so two sessions never write the same one. Each runs on the model its everyday work needs: the expensive one for hard design and first drafts, a cheaper one for building to a settled plan. The plan, the rules and every handoff live in files in your project, so a session can be cleared or restarted and nothing is lost. And you talk mostly to one session, the Conductor, which plans with you and checks the others' work but builds nothing itself.

## What's in the folder

- `SKILL.md`: the steps the skill follows.
- `owner.md`: how you like to work. It starts blank, and the skill fills it in if you answer its questions. Edit it whenever you like.
- `LEARNINGS.md`: lessons from earlier projects. At the end of each project, the Conductor adds what that one taught.
- `templates/`: the files it writes into your project (the brief, the board, the rules, one playbook per role).
- `reference/roles.md`: the kinds of role it picks from, with the model each one usually needs.

## Updating

If you cloned it, one line:

```bash
git -C ~/.claude/skills/conductor-setup pull
```

The skill writes your answers into `owner.md` and adds lessons to `LEARNINGS.md`, so those two files are yours. If git says your local changes would be overwritten, save them first with `git -C ~/.claude/skills/conductor-setup commit -am "My notes"`, then pull again.

If you used the zip, copy your `owner.md` and `LEARNINGS.md` somewhere safe, unzip the new version over the old folder, then put those two files back.

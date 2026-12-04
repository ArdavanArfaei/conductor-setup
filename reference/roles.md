# Role catalog

Role types to pick from in step 2. These are starting points. Rename them to fit the project (a "Backend" on a data project may be "Engine"), and write each one's real paths into its playbook.

## The types

| Role type | Owns | Everyday work | Model · effort | Bump to Opus high for |
|---|---|---|---|---|
| **Conductor** | Board, brief, decisions, contract, plans, merges, pushes | Planning, briefing, verifying, merging | Opus 5.5 · high (the ceiling, see SKILL.md step 3) | |
| **Backend / Engine** | Server code, schema, API contract, infra, tests for them | Design and code where a mistake costs data or money | Opus 5.5 · high | |
| **UI / Frontend** | App or site code, design tokens, UI fixtures | Building screens from a settled direction | Sonnet 5.5 · medium | New architecture, hard layout or motion, a first screen that sets the pattern |
| **AI / Prompts** | Prompts, evals, model-cost rules | Prompt work measured by evals | Opus 5.5 · high | |
| **Data** | Data files, importers, validation | Collecting, cleaning, validating | Sonnet 5.5 · medium | Schema design, a messy source |
| **Research** | Findings, sources, fact fields | Finding and weighing sources others rely on | Opus 5.5 · high | |
| **Story / Writer** | Structure, specs, voice guide, every word | First drafts and options the user reads | Opus 5.5 · high for drafts; Sonnet 5.5 · medium for fitting and upkeep | |
| **Design / Figma** | The one writer to the design file | Pastes, moves, link fixes | Sonnet 5.5 · medium | New builds, geometry |
| **Content / Assets** | Images, video, exports, the asset manifest | Capture and compositing | Opus 5.5 · high | |
| **Marketing** | Site copy, decks, launch material | Drafting from the brief and the product | Sonnet 5.5 · medium | Positioning, the first version of the pitch |
| **Tooling** | Scripts, pipelines, internal tools, CI | Small tools others depend on | Sonnet 5.5 · medium | A pipeline other roles block on |
| **QA / Checker** | The findings file | Diffs, scans, spot checks | Sonnet 5.5 · medium | A full pass before shipping runs at Sonnet 5.5 · high |

Routine exports, dumps and contact sheets inside any role go to a Haiku 5.5 or Sonnet 5.5 subagent.

## Picking by project kind

Read the weights from step 1, then start from the nearest row and adjust.

| The project is mostly… | Start with | Notes |
|---|---|---|
| **Content** (articles, a course, an essay site) | Research, Writer, UI | Add a separate checker when facts get published. Research and Writer can share one data file if the contract splits it by field. |
| **Backend** (an API, a service, a pipeline) | Backend, Tooling, QA | Split Backend in two (for example API and Data) only when both halves have weeks of work. UI is a piece when it is needed. |
| **A product with an app** | UI, Backend, plus AI or Marketing as the weight says | Contracts first: Backend lands the shape, UI builds against it. |
| **Data and engine** (a recommender, a solver, a tool with rules) | Data, Engine, UI | Engine owns the tests. Data owns the files. |
| **Design or a deck** | Story, Content, Design, QA | One writer to the design file. The user edits it live. |
| **Small or unclear** | One role beside the Conductor | Add a role when a second surface shows real weight. Don't start with a full team on a guess. |

## Tests to run on your pick

- Can you name each role's paths without overlap? If not, fix the contract before starting anything.
- Does each role in **Now** have a ticket it can begin today?
- Is there a checker wherever a wrong fact or a bad deploy would hurt, and is it a different session from the maker?
- Would a human team this size have this many people? If your team is bigger, merge.
- Is anything on Opus whose everyday work is mechanical? Move it to Sonnet and note the bump tickets.

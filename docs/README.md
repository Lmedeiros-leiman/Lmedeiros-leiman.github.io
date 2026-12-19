# docs

Shared context for everyone working on this site: Leonardo, the planning model (Claude Fable or Opus), and the building agent (Codex Astra). Nothing in this folder is built or deployed; Astro only reads `src/` and `public/`.

## How work flows

1. **Plan.** Leonardo describes an idea in plain words. The planning model turns it into a plan in `plans/`, and, for visual or interactive work, a brief in `briefs/` that uses [`3d-vocabulary.md`](3d-vocabulary.md) to name what he means.
2. **Approve.** Leonardo reads the plan, answers its open questions, and sets its status to `approved`.
3. **Build.** Astra builds one step of an approved plan per pull request, following [`context.md`](context.md) and the repo's `AGENTS.md`. It does not start on a plan whose status is not `approved`.
4. **Prototype first for 3D.** Interactive work starts with one moment built roughly, reviewed in a PR, before the full build. Decisions from that review go back into the brief.
5. **Close.** When a step's PR merges, the plan goes back to `approved` with the step marked done and a link to the PR; after the last step it becomes `done`. Decisions that outlive the plan move into `context.md`.

## Files

| Path | What it holds |
|---|---|
| [`context.md`](context.md) | Who the site is for, what exists today, decisions already made, and information still missing. Read this first. |
| [`3d-vocabulary.md`](3d-vocabulary.md) | Words for 3D and motion effects, so ideas can be described precisely. |
| [`plans/`](plans/) | One file per piece of work: goal, scope, steps, acceptance criteria, status. |
| [`briefs/`](briefs/) | Visual briefs for interactive or 3D pages. [`briefs/TEMPLATE.md`](briefs/TEMPLATE.md) is the starting point. |
| [`briefs/references/`](briefs/references/) | Screenshots and clips of sites you like, each with a note on what to take from it. |

## Plan statuses

`draft` (being written, questions open) → `approved` (Leonardo signed off; Astra may build) → `in-progress` (a PR for one step is open) → back to `approved` while steps remain → `done` (last step merged). A plan that is dropped becomes `dropped` with one line saying why.

Name plans `NNN-short-name.md`, numbered in the order they were created.

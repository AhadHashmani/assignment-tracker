# Assignment Tracker

A single-page checklist for LaunchCode SWD section 2608 and UT Austin MSDS, Fall 2026.
Every assignment is one tickable row; sections collapse; ticks are saved so the page
keeps its place between visits.

## Open it

| Where | Link | Ticks saved in |
|---|---|---|
| Claude artifact | https://claude.ai/artifact/3HxHCgGGru7Ezw1JejXzsi | Your Claude account, so ticks follow you across devices |
| GitHub Pages | https://ahadhashmani.github.io/assignment-tracker/ | `localStorage`, so ticks stay in whichever browser you ticked them in |

The artifact copy is the one to use day to day. The Pages copy is the shareable,
no-sign-in version — it works for anyone with the link, but each visitor gets
their own independent set of ticks.

## What is in it

**77 items across two tracks.**

LaunchCode — Software Development, Unit 1 (27 items)

- Final project milestones 2B through 3D, dated from the 2608 PT SWD class schedule
- React State Management, Unit 1 Final Module, Developing an Application,
  Using JSON, React Basics, Software Development Workplace, APIs and the internet

UT Austin — Fall 2026 (50 items)

| Course | Items |
|---|---|
| DSC 395T — Data Structures & Algorithms | 1 |
| A I 394D — Deep Learning | 30 |
| A I 391L — Machine Learning | 7 |
| DSC 395T — Principles of Data Science | 1 |
| DSC 381 — Probability & Simulation Inference | 3 |
| NSC 098D — Investigating Career Options (STEM) | 8 |

The UT items were pulled from the Canvas API on 4 December 2026. They cover
everything due from Sunday 12/6 onward, plus the NSC 098D work that is already
past due. Nineteen of them were already submitted in Canvas, so they start ticked.

## How it works

One file, `index.html`, with no build step and no dependencies beyond two Google
fonts. Open it from disk and it works.

Each row's tick is stored under a stable id. Items Canvas already showed as
submitted carry a `pre: true` flag; on first load the page ticks those and records
their ids in a `seeded` list, so unticking one afterwards actually sticks instead
of coming back on the next visit.

State is written to `localStorage` every time, and additionally to the Claude
artifact database when the page is running as an artifact. Section collapse
state is saved the same way.

## Updating the list

The whole list lives in the `GROUPS` array near the top of the `<script>` block.
Add an object with `id`, `name` and optionally `url`, `due`, `level`
(`"urgent"` or `"soon"`), `pts`, `kind` (`"submit"` or `"view"`), `note` and
`pre`. Ids must stay stable or saved ticks will be orphaned.


## v3: users, adding tasks, Canvas feed

- **Users**: pick or add a user at the top. Each user has their own tasks and ticks.
- **Add / edit / delete tasks** from the page. Due dates feed the countdown tiles.
- **Canvas**: paste your Canvas Calendar Feed link, or upload the downloaded `.ics`.
  Re-import to refresh; ticks are kept.
- **Export / Import** a user as JSON to move between devices.

All data lives in each visitor's own browser (`localStorage`). There is no server,
so users on the shared link do not see each other's tasks.

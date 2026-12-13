# Directing AI coding agents on a commercial game

*A case study in scoped prompts, reviewable branches and checkable output. Project title withheld. The architecture of the same project has its own case study: [Keeping a fast-growing game codebase correct](ARCHITECTURE_CASE_STUDY.md).*

## Summary
I am the sole developer of a commercial PC game in Godot 4 (GDScript). I design each feature and draft a scoped build prompt with the help of chat assistants, and an AI coding agent builds it on its own branch. I review it, play it, and merge it through a pull request. The process is built so that a change is small enough to review, can be rolled back one step at a time, and ships with evidence of what was and was not checked.

## By the numbers (as of late October 2026)
| | |
|---|---|
| Commits | 399 merged to main, 2026-09-21 to 2026-10-30 |
| Batches (one branch each) | 42 `claude/*` branches; 22 older `codex/*` branches built with Codex |
| Merged pull requests | 44, 2026-10-07 to 2026-10-27 |
| Build prompts | 43 completed and archived, 7 queued |
| Lab reports (one per batch) | 62 |
| Automated tests | about 2,800 passing across 158 suites |
| Releases | none yet; milestone tags are cut only when I call a build one |

![Merged pull requests, one per batch; names replaced](img/pr-list.jpg)

*Merged pull requests, one per batch. Repository, owner and batch names replaced.*

## The workflow
```
idea -> design call (ledger) -> build prompt -> agent builds on claude/<batch>
     -> report + pull request, agent stops -> I review and play it -> merge to main
```
- **`main` is the last build I reviewed.** It passes the full suite, and changes arrive only through a pull request, so there is always a known-good build to return to.
- **One batch at a time.** Two batches built side by side from the same base conflicted in the shared docs and had to be merged by hand. I stopped doing that. Stacking on an unmerged branch happens only when I ask, and the PR names its base.
- **One commit per prompt section, pushed each time.** Any step can be reverted alone, and GitHub always matches the working folder.
- **The agent stops after the PR.** It does not start the next prompt, so I decide what is built next.

## What a build prompt contains
Each prompt is a short spec the agent can follow without guessing:
1. **Ground rules:** the batch name (it becomes the branch, the report and the PR title), one commit per numbered section, and what is out of scope.
2. **Numbered sections,** each separable, naming the data and the code it touches.
3. **A design-calls table.** Every decision gets a verdict, a status (decided by me or provisional) and a "reopen if" condition. The agent copies these into a decision ledger, so I can revisit a call on purpose when its condition is met.
4. **Design constraints the agent must keep,** and a request to report any call that strains one. For each new feature the prompt asks for how a player can notice it, how to counter it, how to avoid it and what it costs.
5. **Required tests and a seeded sweep script.** Tests, printers and reports are never optional scope.
6. **"Report, then stop."**

## How output is checked
- **Tests first.** The full suite runs after every commit step. The suite has a known set of failing tests inherited from older work (33 in the example below). The count is tracked in every PR so a new failure cannot hide in it.
- **Seeded sweeps.** Most batches add a script that runs hundreds of seeded cases (typically 500) and exits non-zero on any failed check. Several also apply an integrity audit after every random step.
- **A three-part statement in every report:** what was seen in the running game, what only tests cover, and what was not verified at all (usually how it feels).
- **My part.** I play the build in the project folder, read the report, and merge. Issues found in play are collected into a fix batch (`playtest-fixes`) that runs through the same loop.
- **Guard rails for the agent.** It stages only its own files, never merges or pushes to `main`, and leaves my uncommitted edits alone.

## Example batch (redacted): `inventory-ui-core`, merged 2026-10-27
*What.* The player's carried inventory changes from a counted list to a grid. Items have footprints and rotate 90 degrees, and a pickup goes to the first place it fits. The panel becomes a grid the player can click, drag, rotate and rearrange, with keyboard equivalents. An item with no room waits in a "pending" slot. Other containers stay plain lists.

*Process.* Five commit steps: model, panel, model tests, save-format tests, then sweep script, screenshots, docs and report. The agent explained why steps 3 and 4 are test-only commits: the model, placement and save format are one mechanism, and splitting the code along the prompt's sections would have left no step that could run.

*Evidence.* Tests rose from 2,720 to 2,743 (23 new), with the same 33 known failures before and after. A sweep covered 500 seeds across 21 character variants: 10,500 starting inventories placed, 10,500 old saves laid out with no fallback, and 40,000 random moves with an audit after each. Exit code 0.

*What broke.* Eight older test suites needed slack or a hand-laid layout, because first-fit placement means a pack that is full by count is not always full by shape.

*Reviewer notes.* First-fit order is as specified, so a character with a carry bonus cannot pick up a second large item until they rearrange. One key changed meaning. The branch was stacked on an unmerged branch and was retargeted to `main` once that merged.

## How the process has changed
- Early batches were built in separate worktree folders. I moved to one working folder with GitHub as the single record, because parallel batches collided.
- Design decisions that were reversed or superseded are moved to an archive file, word for word, with the reason and a pointer left behind. Features I cut after review were handled this way, so the history of why is kept.
- The completed-prompt archive and the ledger are the memory of the project, so the agent starts each batch from `main`, the code guide and the one prompt it is given.

## Batch log excerpt
The repo has no CHANGELOG file or version tags yet. The README keeps at most two lines per batch, with detail in the report. Examples, redacted:
- `inventory-ui-core`: carried inventory becomes a rotatable grid; other containers unchanged.
- `combat-screen`: combat screen redesigned, presentation only; the same action ids reach the rules code.
- `enemy-roster`: new enemy types, each with its own behavior fields, tests and fight tables.
- `ui-overhaul-phase-1`: shared style kit, re-laid-out HUD, inventory panel and journal; presentation only.

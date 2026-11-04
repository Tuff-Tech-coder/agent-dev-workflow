# pause-menu

Batch name: `pause-menu`. Read `docs/CODE_GUIDE.md`, then this whole prompt, before you edit anything. It assumes `main` is up to date.

## Goal
Pressing Escape freezes gameplay and shows a menu with Resume, Settings and Quit.

## Ground rules
- Build label: `pause-menu`.
- One commit per numbered section (1-4), each able to be rolled back on its own.
- **Out of scope:** new settings, saving, art, controller support.

## 1. Pause state
One place holds "is paused". Game time, physics and timers stop while it is true. Nothing outside this place may freeze the game.

## 2. Menu UI
Three buttons wired to the state. Escape toggles the menu. Escape does nothing on the title screen.

## 3. Tests
- Pausing stops movement and timers; resuming restores them.
- Escape twice returns to play.
- Quit from the menu returns to the title screen and clears the paused state.

## 4. Report and ledger
Add a decision-ledger row for each call below. Write `docs/reports/pause-menu.md` using `docs/LAB_REPORT_TEMPLATE.md`.

## Design calls
| Decision | Verdict | Status | Reopen if |
|---|---|---|---|
| Escape key | Toggles the menu | Decided | A controller layout is added |
| Pausing during an animation | Animations freeze with the game | Provisional | Players report visual glitches on resume |

## Constraints to keep
- The pause state is one source of truth.
- Report any call here that strains this, in the report.

## Report, then stop
Push the branch, open a PR into `main` with the report's summary, and stop. Do not start the next batch.

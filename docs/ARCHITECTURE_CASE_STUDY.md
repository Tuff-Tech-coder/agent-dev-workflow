# Case study: keeping a fast-growing game codebase correct

*As of December 12, 2026. Project title withheld. The workflow behind this project has its own case study: [Directing AI coding agents on a commercial game](CASE_STUDY.md).*

## Summary
I designed and built a systems-heavy single-player game in Godot 4 (GDScript), and kept it correct through 44 feature batches in 12 weeks by enforcing four architectural invariants with automated checks. The game is unannounced, so this study covers architecture and engineering process only; its name, content and mechanics are left out.

Figures are as of December 12, 2026. The [workflow case study](CASE_STUDY.md) gives its own figures as of late October 2026.

| Measure | Value |
|---|---|
| Development time | 12 weeks (Sep to Dec 2026): merged to main through late October, later work on branches still under review |
| Commits merged to main | 399 |
| Commits across all branches | 455 |
| Merged pull requests | 44 |
| Game code | about 57,000 lines in 116 scripts |
| Test code | about 96,000 lines: 164 suites, about 2,900 tests |
| Seed-sweep and trace printers | 111 |
| Lab reports (one per batch) | 63 |

The four invariants:

1. **One owner for long-lived state.** All persistent state lives in one object with one reset path; shorter-lived state is a small record swapped in and out of it.
2. **Items are moved, never copied.** An audit walks 17 kinds of container and fails on any item found in two places.
3. **Every random draw is keyed, not sequenced.** A draw depends only on the seed, the thing's id and a label, so adding a feature never reshuffles an existing world.
4. **The combat rules have no UI.** A resolver takes actions and returns events; the game only presents them, so every fight can be tested headless.

## The problem: state that has to stay right for a long time
The game keeps a large world state that lives across many play sessions and many save and load cycles, and most of it is generated from a seed. It also grew fast: every batch added systems that read and write that state.

That makes ordinary bugs expensive:

- A duplicated item is not a one-off glitch; it is saved, and it stays.
- A random draw that shifts when a feature is added changes every seeded world a tester was already playing.
- Rules that depend on screen code cannot be replayed or checked at scale.
- With one developer moving quickly, nobody remembers why a rule exists unless it is written down.

Each invariant below answers one of these.

## Invariant 1: one owner for long-lived state
All persistent state has exactly one owner, `RunState`, and exactly one place that may reset it, the new-game flow in `main.gd`. Shorter-lived state, one play session's worth, is a small record created from the run state and folded back into it when the session ends.

![State ownership: main.gd starts a run; RunState holds all long-lived state; session state is created from it each session and folded back when the session ends; the play scene calls rule functions on RunState and holds no rules](img/state-ownership.png)

The play scene never owns a rule: it calls rule functions on `RunState`, so the same rules run in the game, in tests and in seed sweeps.

- **Save and load come free.** The whole run is one snapshot of one object.
- **Rule functions have pure twins.** Many actions have a `_block` function that checks a request without changing anything, so the interface can show why a button is disabled using the same rule that would refuse it.
- **The scene is layered, not monolithic.** The play scene is one class split into 28 scripts, each extending the one above it, one concern per layer.

## Invariant 2: items are moved, never copied
Every item is an instance with a unique id, and the only legal operation is to move it from one container to another. A single function, `audit_items()`, proves this: it walks every container in the world and fails if any id appears twice, or appears anywhere after it was retired (sold, spent or consumed).

```gdscript
func _audit_note(seen: Dictionary, duplicates: Array, iid: String, where: String) -> void:
	if seen.has(iid):
		duplicates.append({"iid": iid, "places": [String(seen[iid]), where]})
	else:
		seen[iid] = where
```

- **17 container kinds are walked today,** from the player's pack and the ground to storage, locked containers and things fixed in place.
- **A failure names both places,** so a duplicate points straight at the two code paths involved.
- **The pack is checked spatially too.** Inventory is a grid, and the same audit fails on any item outside the grid or overlapping another.
- **Tests call it 474 times,** after item moves, and the seed sweeps run it on hundreds of generated runs.

The rule that made it work: every new feature that holds items must add its container to the audit in the same change. A container the audit cannot see is a place items can be duplicated without anyone knowing.

## Invariant 3: every random draw is keyed, not sequenced
With one shared random generator, any new draw shifts every draw after it, so a new feature silently changes every seeded world. Here each draw gets its own generator, seeded from a string of a label, the run seed, the thing's id and a counter.

![Sequenced vs keyed random streams: with one generator for everything, adding a feature shifts the loot and creature draws and produces a different world; with one keyed stream per thing, every existing draw stays identical](img/keyed-random-streams.png)

```gdscript
static func stream_seed(run_seed: int, id: String, label: String, counter: int) -> int:
	return ("%s|%d|%s|%d" % [label, run_seed, id, counter]).hash()
```

- **Draws are pure functions.** The same seed, id and counter give the same result in any order, so tests can check one draw without replaying a run.
- **Placement is fingerprinted.** A printer hashes every kind of seeded content; running it on two builds and diffing the output proves a batch moved nothing it should not have.
- **Sweeps check hundreds of seeds.** Generator and placement rules are checked on 500 seeds per feature, and the printers exit non-zero on any failure.

## Invariant 4: the combat rules have no UI
Every fight goes through one class, `CombatResolver`, which contains no scene or interface code. It takes the fight's starting state and then one action at a time, and returns a list of events (`{"type": "enemy_killed", ...}`); the game's fight screen only replays them.

![Combat resolver and its callers: the game, the combat test suites and the encounter simulator all send actions to CombatResolver; it sends events to the fight screen, which replays them, and exchanges persistent fight state with RunState](img/combat-resolver.png)

- **Fights are testable without the engine running a scene.** Test suites drive the resolver directly and assert on the events.
- **Balance is measured, not guessed.** An encounter simulator plays scripted strategies against every enemy through the same resolver and prints comparison tables.
- **What outlives a fight goes back to one owner.** Any fight state that must persist goes into the resolver when the fight starts and comes back out to the run state when it ends, written in one place.
- **The screen can change freely.** A full redesign of the fight screen changed presentation only: the same action ids reach the same resolver.

## Process: an AI-assisted pipeline with human gates
The code was written with an AI coding agent (Claude Code) working from my specifications; my job was design, specification, architecture and verification. The process was built so that I could trust the result without reading every line. The [workflow case study](CASE_STUDY.md) covers this process in more detail.

| Stage | What it is | What it guarantees |
|---|---|---|
| Build brief | One written brief per feature batch: rules, numbers, required tests and printers | Scope is fixed before code is written |
| Branch and commits | One branch per batch, one commit per section of the brief, pushed after each | Any section can be rolled back alone |
| Decision ledger | Every design call recorded with a "Reopen if" condition; more than 1,500 rows, reversed ones archived | No rule exists without a recorded reason |
| Tests and sweeps | Suites per feature, plus printers that check hundreds of seeds and exit non-zero on failure | Rules hold across generated worlds, not one example |
| Lab report | One per batch, each with a three-part statement: seen in a real run, verified by tests only, not verified at all | The gap between tested and felt is written down |
| Pull request | I review and merge every batch; the agent never merges to main | A human gate on every change |

The three-part statement mattered most. It stops "all tests pass" from standing in for "it works", and it lists what still needs a human playtest.

The project instructions also constrain how the agent works on a shared machine: one engine process at a time, a time limit on every headless run, and only its own files staged.

## Results and what I'd do differently
The invariants held through 44 batches: features as different as a new inventory model and a procedural level generator landed without breaking item conservation or reshuffling existing worlds.

What I would change:

- **Split the run state earlier.** `run_state.gd` grew to about 7,750 lines. One owner of persistent state was the right call; one file for it was not. I would give each subsystem its own state module behind the same snapshot and audit.
- **Budget the test suite.** The full suite now takes 10 to 15 minutes and runs in four parts. A time budget per suite from the start would have kept the feedback loop short.
- **Fewer feature switches in tests.** Seven newer systems are switched off for older suites so their fixtures stay valid. It works, but each switch is a world no player sees; I would rebuild old fixtures sooner instead.
- **Plan the presentation layer earlier.** The combat resolver's event model made a later redesign of the fight screen a presentation-only change; I would give the exploration screen the same seam from day one.

# 04 — Save, Profile & Timeline Architecture

**Status:** APPROVED BASELINE for player-facing rules; implementation details are PROPOSED.  
**Last updated:** 2026-12-10

## 1. Goals

The Save System must:
- Preserve meaningful player progress.
- Make an activated Main Loop persistent and non-bypassable through old saves.
- Allow multiple independent campaigns and Replay branches.
- Allow correction of major past mistakes only by replaying a completed level in a new Timeline, not by freely undoing the current run.
- Stay local and manageable for a solo-developed game.

## 2. Data hierarchy

```text
Local Game Data
└── Player Profile
    ├── Profile Settings/metadata (where applicable)
    ├── Timeline A — Original Campaign
    │   ├── Current campaign state
    │   ├── One current checkpoint
    │   ├── Multiple manual save slots
    │   ├── Main Loop Save Barrier / Loop Epoch
    │   ├── Area Entry Snapshots
    │   └── Area Completion Records
    ├── Timeline B — Replay Branch
    │   └── Independent campaign and save state
    └── Timeline C — New Campaign or another Replay Branch
```

### Profile

- Local player profile created/selected at the start of the player flow.
- Different Profiles have independent campaigns and save data.
- No online identity or server required in the initial release.

### Timeline

A Timeline is an independent linear campaign progression.

- A New Campaign creates a new Timeline starting at Area 01.
- A Replay of a completed level creates a new Timeline branch.
- Timelines never share writable progression or save slots.
- Statistics are separate per Timeline; do not aggregate Profile-wide time/statistics.

## 3. Replay rules

Approved:
- Replay is available only for a level already completed in the selected Timeline.
- The active/incomplete level cannot be replayed. This prevents using Replay to escape an active Main Loop or Save Barrier.
- A new Replay Timeline is created; the source Timeline is untouched.
- Areas before the selected replay area are inherited as immutable historical records.
- The selected area restarts from its beginning using the appropriate Area Entry Snapshot.
- Later areas proceed linearly in the new Timeline when unlocked/completed.
- No merging of Man, Ex, story choices, environment states or statistics between Timelines.
- A Replay cannot directly load a completed snapshot as if the level were already completed; the selected level must be played through again.

## 4. Save types

### Checkpoint

- Exactly one checkpoint per Timeline at a time.
- A new checkpoint automatically overwrites the previous checkpoint.
- Checkpoints are local to the current Timeline and loop epoch.

### Manual Save

- Multiple independent manual save files per Timeline.
- Manual Save is allowed only at the one designated Safe Zone in each level.
- Each level has exactly one Safe Zone.
- Manual save slots remain isolated by Profile, Timeline and loop epoch.

### Main Loop Autosave / Save Barrier

On the transition from Main Loop inactive to active:
1. Immediately create a full autosave of current state.
2. Include Loop Active state, event progress, relevant environment state, active level, playtime and hint/failure-cycle state needed for consistent resume.
3. Verify that the new autosave is successfully written.
4. Invalidate all earlier Checkpoint and Manual Save files in the current Timeline (pre-loop epoch).
5. Do not invalidate saves in other Profiles, other Timelines, or the Replay Archive.

Rules:
- The loop remains active after load.
- Loading an older checkpoint/manual save must not bypass an already activated loop.
- Repeated failed loop cycles do not retrigger the Save Barrier. Only the first activation transition does.
- New checkpoint/manual saves can be made after activation, subject to normal rules, until the next Main Loop Barrier.
- The next Main Loop activation invalidates saves from the prior epoch in that Timeline.

### Area Transition Autosave and Replay Archive

- A separate Area Entry Snapshot is recorded for replay-branch creation.
- An Area Completion Record stores completion time, Man/Ex counts and status.
- These records survive Save Barriers.
- They are not direct campaign restore points and cannot be loaded to bypass a Main Loop Barrier.
- They are immutable branch-source/history data.

## 5. Safe Zone

- Exactly one Safe Zone per level.
- It provides a calmer, warmer and more reassuring atmosphere.
- It is the only place where Manual Save is permitted.
- It must remain reachable through a plausible route in Main Loop Active state.
- Manual Save UI and exact slot-management flow remain to be designed.

## 6. Suggested identifiers and data model

Implementation proposal, not final schema:

- `profile_id`
- `timeline_id`
- `parent_timeline_id` (nullable)
- `branch_area_id` (nullable)
- `current_area_id`
- `loop_epoch`
- `main_loop_active`
- `checkpoint_id` / checkpoint payload
- `manual_save_id` / slot payloads
- `event_states` keyed by unique Event ID
- `environment_states` keyed by stable object/state IDs
- `area_entry_snapshots`
- `area_completion_records`
- `area_playtime_seconds`
- `total_playtime_seconds`
- `schema_version`

Use stable IDs, not scene-tree order or node names that may change.

## 7. Crash safety and data integrity

- Write new loop autosave to a temporary file or new generation first.
- Validate that it can be read/parsed and has expected version/IDs.
- Only then mark previous-epoch manual/checkpoint saves invalid.
- Use atomic replacement where supported; keep a recovery strategy for interrupted writes.
- Validate Profile and Timeline ownership on every load operation.
- Never silently load a save from a different Timeline.
- Include save schema version and a migration policy for future changes.

## 8. Continue / load UX (OPEN IMPLEMENTATION DETAIL)

To be decided in UI implementation:
- Whether Continue always resumes the last active Timeline.
- How players choose a Profile and Timeline.
- How multiple Manual Save files are named/displayed.
- Profile deletion and confirmation behavior.
- Number of Profile and Manual Save slots.
- How a player selects a completed area for Replay.

These details must preserve all approved rules above.

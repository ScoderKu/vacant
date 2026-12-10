# 04 — Save, Profile & Timeline Architecture

**Status:** APPROVED BASELINE for player-facing rules; implementation details remain PROPOSED.  
**Last updated:** 2026-12-10

## 1. Goals

The Save System must:
- Preserve meaningful player progress.
- Make an activated Main Loop persistent and non-bypassable through older saves.
- Support multiple independent Player Profiles and Campaign Timelines.
- Allow major past mistakes to be revisited only by replaying a completed level in a new Timeline, not by freely undoing the current run.
- Remain local and manageable for a solo-developed game.

## 2. Data hierarchy

~~~text
Local Game Data
└── Player Profile
    ├── Timeline A — Original Campaign
    │   ├── Current campaign state
    │   ├── One current Checkpoint
    │   ├── Multiple Manual Save slots
    │   ├── Main Loop Save Barrier / Loop Epoch
    │   ├── Area Entry Snapshots
    │   └── Area Completion Records
    ├── Timeline B — Replay Branch
    │   └── Independent campaign and save state
    └── Timeline C — New Campaign or another Replay Branch
        └── Independent campaign and save state
~~~

### Player Profile

- A local Player Profile is created or selected during the initial player flow.
- Different Profiles have independent campaigns, Timelines, saves and statistics.
- No online identity or server is required for the initial release.
- Device-level preferences such as display and audio settings may be stored separately from campaign progress.

### Timeline

A Timeline is an independent, linear campaign progression.

- A New Campaign creates a new Timeline starting at Area 01.
- Replaying a completed level creates a new Replay Timeline.
- Timelines never share writable progression or save slots.
- Statistics are separate per Timeline. Do not aggregate playtime or completion statistics across a Profile.

## 3. Replay rules

Approved rules:
- Replay is available only for a level already completed in the selected Timeline.
- The active/incomplete level cannot be replayed. Replay cannot be used to escape an active Main Loop or Save Barrier.
- A new Replay Timeline is created; the source Timeline remains unchanged.
- Areas before the selected replay area are inherited as immutable historical records.
- The selected area restarts from its beginning, using the appropriate Area Entry Snapshot.
- Later areas proceed linearly in the new Timeline when unlocked and completed.
- Do not merge Man, Ex, story choices, environment states or statistics between Timelines.
- A Replay cannot directly load the completed state of the source level. The selected level must be played through again.
- A Replay Timeline has its own Checkpoint, Manual Saves, Loop Epoch, playtime and completion records.
- Statistics remain separate per Timeline. There is no combined Profile-wide playtime or achievement total.

## 4. Save types

### Checkpoint

- Exactly one current Checkpoint per Timeline.
- Creating a new Checkpoint automatically overwrites the previous one.
- A Checkpoint belongs to the current Timeline and Loop Epoch.

### Manual Save

- Multiple independent Manual Save files may exist per Timeline.
- Manual Save is allowed only inside the single designated Safe Zone in each level.
- Every level has exactly one Safe Zone.
- Manual Save files are isolated by Profile, Timeline and Loop Epoch.

### Main Loop Autosave / Save Barrier

On the transition from Main Loop Inactive to Main Loop Active:

1. Immediately create a full autosave of the current state.
2. Include Loop Active state, event progress, relevant environment state, active level, playtime, and hint/failed-cycle state required for consistent resume.
3. Write and validate the new autosave successfully.
4. Only after validation, invalidate all earlier Checkpoint and Manual Save files in the current Timeline (the previous Loop Epoch).
5. Do not invalidate saves in other Profiles, other Timelines, or the Replay Archive.

Additional rules:
- Main Loop remains active after load.
- Loading an older Checkpoint or Manual Save must never bypass an already activated Main Loop.
- Repeated failed loop cycles do not retrigger the Save Barrier. Only the transition into Active does.
- New Checkpoints and Manual Saves may be created after activation, subject to normal rules, until the next Main Loop Barrier.
- The next Main Loop activation invalidates saves from the prior epoch in that Timeline.
- A failed or interrupted Loop Autosave must not cause old valid saves to be deleted. Use a crash-safe write/verify/commit process.

### Area Transition Autosave and Replay Archive

- Record an Area Entry Snapshot as an immutable source for future Replay branch creation.
- Record an Area Completion Record containing completion status, area playtime, and Man/Ex results.
- These records survive Save Barriers.
- They are not direct campaign restore points and cannot be loaded to bypass a Main Loop Barrier.
- A Replay branch starts from the relevant Entry Snapshot, not from the completed state of the source level.
- The source Timeline's Archive is not modified by the Replay branch.

## 5. Safe Zone

- Exactly one Safe Zone per level.
- It provides a calmer, warmer and more reassuring atmosphere.
- It is the only place where Manual Save is permitted.
- It must remain reachable through a plausible route while Main Loop is Active.
- Manual Save UI and exact slot-management flow remain implementation details to design.

## 6. Suggested identifiers and data model

Implementation proposal, not a final schema:
- profile_id
- timeline_id
- parent_timeline_id (nullable)
- branch_area_id (nullable)
- current_area_id
- loop_epoch
- main_loop_active
- checkpoint_id and checkpoint payload
- manual_save_id and slot payloads
- event_states keyed by unique Event ID
- environment_states keyed by stable object/state IDs
- area_entry_snapshots
- area_completion_records
- area_playtime_seconds
- total_playtime_seconds
- schema_version

Use stable IDs rather than scene-tree order or node names that may change.

## 7. Crash safety and data integrity

- Write a new Loop Autosave to a temporary file or new generation first.
- Validate that it can be read/parsed and has the expected version and IDs.
- Only then mark previous-epoch Checkpoint/Manual Save files invalid.
- Use atomic replacement where supported; keep a recovery strategy for interrupted writes.
- Validate Profile and Timeline ownership on every load operation.
- Never silently load a save from a different Timeline.
- Include a save schema version and migration policy for future changes.

## 8. Continue / load UX — implementation details OPEN

To be decided during UI implementation:
- Whether Continue always resumes the last active Timeline in the selected Profile.
- How players choose a Profile and Timeline.
- How multiple Manual Save files are named and displayed.
- Profile deletion and confirmation behavior.
- Number of Profile and Manual Save slots.
- How a player selects a completed area for Replay.

These details must preserve all approved rules above.
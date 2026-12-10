# Plan: Ophelia: AprilTags

| | |
|---|---|
| Part of | Overloade |
| Model | Opus |
| When | Day 2 |
| Depends on | Lodestar; camera choice at Kickoff. |
| Feeds | Rosemary. |

## Summary
AprilTag detection and pose measurements for the 2027 field layout.

## Scope
- 2027 field tag layout
- Camera calibration process
- Per-camera pose measurements with timestamps and uncertainty, per Lodestar

**Not in scope:** Fusing measurements (Rosemary)

## Phases
### Setup
- [ ] Field layout
- [ ] Calibration

### Detection
- [ ] Pose measurements

### Sim
- [ ] Redwall camera tests

## Done when
Correct poses from Redwall's simulated tags within tolerance; real calibration in build season.

## Open questions for Kickoff
- Limelight, PhotonVision or another camera system?


## Review (by reviewer agents)
Three fresh reviewer agents, none of them the author: **correctness**, **spec** (matches Lodestar, tests are real), **rules and privacy**. Findings must name a concrete failure. The author fixes, reviewers recheck, at most two rounds; anything still disputed goes to Thalia as a decision. 
Thalia gives the final yes or no to merge; nothing is pushed to `main` without it.

## Rules
See [RULES.md](../RULES.md) (recheck against the 2027 manual at Kickoff). R707/R905: wired cameras only.
No student names, emails or driving data in code, commits, logs or test fixtures.

## Agent brief
Work on a branch in this repo. Read Lodestar first (from day 2). Build must pass, Rosetta's tests must pass (from day 2), Crucible must be green (from day 4). Report what is done, what is not, and what the reviewers found.

# Plan: Rosemary: sensor fusion

| | |
|---|---|
| Part of | Overloade |
| Model | Opus (switch only if fusion misbehaves) |
| When | Day 3 |
| Depends on | Ophelia; Lodestar; LiDAR choice. |
| Feeds | RA9, Wintermute, Red Summer, Overloade, Kestrel. |

## Summary
One continuously corrected robot pose from odometry, gyro, AprilTags and LiDAR.

Earlier, more detailed 2026-era plan (C++, roboRIO; needs updating for 2027): [Project-QuIST `rosemary` plan.md](https://github.com/MiamiBeachBots/Project-QuIST/blob/rosemary/plan.md)

## Scope
- Pose estimator with odometry, gyro and Ophelia measurements
- LiDAR input if the robot has one
- Rejection of bad measurements
- Pose published per Lodestar

**Not in scope:** Path following

## Phases
### Estimator
- [ ] Odometry and gyro
- [ ] Vision measurements

### LiDAR
- [ ] Driver and fusion

### Sim
- [ ] Redwall drift and outlier tests

## Done when
In sim, pose error stays within tolerance over a full match with noise and outliers.

## Open questions for Kickoff
- Which LiDAR, and what is its laser class? (R203)


## Review (by reviewer agents)
Three fresh reviewer agents, none of them the author: **correctness**, **spec** (matches Lodestar, tests are real), **rules and privacy**. Findings must name a concrete failure. The author fixes, reviewers recheck, at most two rounds; anything still disputed goes to Thalia as a decision. 
Thalia gives the final yes or no to merge; nothing is pushed to `main` without it.

## Rules
See [RULES.md](../RULES.md) (recheck against the 2027 manual at Kickoff). R203: Class 1 lasers only.
No student names, emails or driving data in code, commits, logs or test fixtures.

## Agent brief
Work on a branch in this repo. Read Lodestar first (from day 2). Build must pass, Rosetta's tests must pass (from day 2), Crucible must be green (from day 4). Report what is done, what is not, and what the reviewers found.

# Plan: Spitwire: logging

| | |
|---|---|
| Part of | Overloade |
| Model | Opus |
| When | Day 2 |
| Depends on | Lodestar. |
| Feeds | Every project's debugging; Fluoroscope; Overloade's decision logs. |

## Summary
Match logging for every project: structured logs on the robot, collected after matches.

## Scope
- Log format and topics per Lodestar
- On-robot logging to local storage
- Post-match collection and replay
- Keeps driving data private: logs never go into public repos

**Not in scope:** Camera frame capture for training (the old QuIST spitwire plan; belongs with Roxane)

## Phases
### Format
- [ ] Topics and schema

### Logging
- [ ] On-robot writer

### Collection
- [ ] Post-match download and replay

## Done when
A Redwall match produces a complete log that replays correctly.

## Open questions for Kickoff
- The old QuIST spitwire plan was frame capture; confirm it moves to Roxane.


## Review (by reviewer agents)
Three fresh reviewer agents, none of them the author: **correctness**, **spec** (matches Lodestar, tests are real), **rules and privacy**. Findings must name a concrete failure. The author fixes, reviewers recheck, at most two rounds; anything still disputed goes to Thalia as a decision. 
Thalia gives the final yes or no to merge; nothing is pushed to `main` without it.

## Rules
See [RULES.md](../RULES.md) (recheck against the 2027 manual at Kickoff). R704: logging stays local, not streamed over the field link. Driving data stays private.
No student names, emails or driving data in code, commits, logs or test fixtures.

## Agent brief
Work on a branch in this repo. Read Lodestar first (from day 2). Build must pass, Rosetta's tests must pass (from day 2), Crucible must be green (from day 4). Report what is done, what is not, and what the reviewers found.

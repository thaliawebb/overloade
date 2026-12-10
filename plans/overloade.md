# Plan: Overloade: the strategy brain

| | |
|---|---|
| Part of | Overloade |
| Model | **Fable** |
| When | Day 5 (last: it reads everything else) |
| Depends on | Lodestar; Rosemary; Wintermute; HK-47; Kestrel; RA9. |
| Feeds | Ab Initio (match decisions). |

> **Design waiting for Fable.** This plan sets scope, inputs, outputs and what counts as done. The design itself is Fable's job at Kickoff; nothing below decides it.

## Summary
Decides what the robot should do next in a match: which task, which path, when to defend or score, using everything the other projects know.

## Scope
- Decision model for the 2027 game
- Inputs: pose, other robots, predictions, game state, match time
- Outputs: goals for RA9/Wintermute and mechanisms
- Explainability: logs why it chose each action (via Spitwire)

**Not in scope:** Low-level motion control

## Phases
### Design (Fable)
- [ ] Decision approach for the 2027 game

### Build (Fable)
- [ ] Implementation
- [ ] Redwall match simulations

## Done when
In Redwall full-match sims it picks legal, sensible actions and every choice is logged with a reason.

## Open questions for Kickoff
- Where Overloade ends and Blindsight begins: Overloade decides strategy for a human-driven or assisted robot; Blindsight runs the whole match on its own using Overloade.


## Review (by reviewer agents)
Three fresh reviewer agents, none of them the author: **correctness**, **spec** (matches Lodestar, tests are real), **rules and privacy**. Findings must name a concrete failure. The author fixes, reviewers recheck, at most two rounds; anything still disputed goes to Thalia as a decision. One reviewer is Fable.
Thalia gives the final yes or no to merge; nothing is pushed to `main` without it.

## Rules
See [RULES.md](../RULES.md) (recheck against the 2027 manual at Kickoff). G402/G403 in AUTO.
No student names, emails or driving data in code, commits, logs or test fixtures.

## Agent brief
Work on a branch in this repo. Read Lodestar first (from day 2). Build must pass, Rosetta's tests must pass (from day 2), Crucible must be green (from day 4). Report what is done, what is not, and what the reviewers found.

# Board template

Copy this into the board file at the start of a session. Keep only the mode lane that matches the current mode. Add the lane for a new mode when the session switches, and keep the old lane above it.

Entry tags: plain text = the user's words · `❓` = open question from the agent · `📎` = fact from the agent, with source · `~~struck~~` = ruled out by the user (keep it visible, add why).

```markdown
# 🧠 <Problem in the user's words>

**Mode:** decide · **Hint level:** L1 · **Started:** <date>

## Problem
<The user's statement of the problem.>

## Leading idea
<The user's current best idea.>

## Assumptions
| Assumption | Status |
|---|---|
| <assumption> | unverified / verified (📎 source) / ~~broken~~ (why) |

## <Mode lane — see below>

## Open questions
- ❓ <question the user hasn't answered yet>

## Decision
<Empty until Close. Then the user's own summary, verbatim.>

---
### Changelog
- <time> — <what moved, in one line>
```

## Mode lanes

**Decide**
```markdown
## Criteria
1. <most important criterion, per the user>

## Options
| Option | Wins on | Loses on | Status |
|---|---|---|---|
| <option> | <criteria> | <criteria> | leading / open / ~~ruled out~~ (why) |
```

**Design**
```markdown
## Purpose & constraints
- **For:** <who> · **Success looks like:** <measure>
- **Hard constraints:** <list>

## Trade-offs accepted
| Chose | Over | Because |
|---|---|---|
```

**Diagnose**
```markdown
## Symptoms
- <observation> (since <when>, where / where not)

## Hypotheses
| Hypothesis | Evidence for | Evidence against | Next test | Status |
|---|---|---|---|---|
| <hypothesis> | | | <cheapest test> | open / ~~ruled out~~ / confirmed |
```

# Drift Detection

Drift detection ensures the implementation stays aligned with the original specification throughout the build process. It operates at three frequencies: per-task (lightweight), periodic (every 3 tasks), and full (Phase 5 verification).

---

## Per-Task Alignment Check (Lightweight)

After each task completes and passes review, the Conductor verifies:

1. **Requirement Coverage**: Does this task's code address the requirement(s) it was assigned to?
2. **No Scope Creep**: Did the implementer add functionality NOT traceable to any requirement?

This takes < 30 seconds and is done by the Conductor reading the task's file changes and comparing to the task's `requirements` field in task-graph.json.

**If scope creep detected:**
- Log in decisions.md: "Scope creep in Task N: [description of extra work]"
- Decide: Is the extra work genuinely needed for the requirement to work?
  - Yes → Add a new requirement to decisions.md (NOT to spec-anchor.md) and note it
  - No → Create a removal task to strip the extra code

---

## Periodic Drift Check (Every 3 Tasks)

Every 3 completed tasks, the Conductor performs a deeper analysis:

### Process

1. **Read** `.forge/spec-anchor.md` (the immutable spec)
2. **Read** the current codebase state via `git diff` from the initial commit
3. **For each requirement in spec-anchor.md**, assess:
   - Is this requirement being addressed by the current code?
   - Has the implementation diverged from what was intended?
   - Is there code that doesn't serve any requirement?

### Implementation

Dispatch a **read-only subagent** using `Task` tool with `subagent_type: "Explore"` (this agent type cannot edit files). Provide:
- Only spec-anchor.md content
- Only the git diff (not the full implementation context)
- No knowledge of implementation decisions

This prevents bias — the drift checker doesn't know WHY the code looks the way it does, only whether it matches the spec.

### Subagent Prompt Template

```
You are a specification compliance auditor. You have NO context about implementation
decisions or why the code was written this way. Your ONLY job is to compare the
specification against the code changes.

## Specification
[paste spec-anchor.md content]

## Code Changes (git diff)
[paste git diff output]

## Your Task
For each requirement in the specification:
1. Is there code that addresses this requirement? (YES/NO/PARTIAL)
2. Does the code match the intent of the requirement? (YES/NO/UNCLEAR)
3. Is there code NOT traceable to any requirement? (list files/functions)

Output format:
REQUIREMENT_STATUS:
- R1: [YES|NO|PARTIAL] - [brief note]
- R2: [YES|NO|PARTIAL] - [brief note]
...

UNTRACKED_CODE:
- [file:line] - [what it does] - [which requirement it might serve, or NONE]

DRIFT_DETECTED: [true|false]
DRIFT_SEVERITY: [none|minor|major|critical]
```

### Response Handling

- **No drift**: Log timestamp of check, continue
- **Minor drift** (cosmetic differences, slight over-implementation): Log in decisions.md, continue
- **Major drift** (requirement partially addressed wrong way): Generate correction task, insert as next task
- **Critical drift** (requirement completely missed or implemented backwards):
  - Stop current task queue
  - Generate targeted fix tasks
  - Insert before remaining tasks

---

## Full Verification Drift Check (Phase 5)

The most thorough check. Produces the traceability matrix.

### Traceability Matrix Format

```markdown
# Traceability Matrix

Generated: [timestamp]
Spec: .forge/spec-anchor.md
Code: [git SHA]

## Requirement Coverage

| ID | Requirement | Task(s) | Test(s) | Code Files | Status |
|----|-------------|---------|---------|------------|--------|
| R1 | User signup | T3 | test_signup_* | src/auth/signup.ts | PASS |
| R2 | Dashboard | T5, T6 | test_dash_* | src/pages/dashboard.tsx | PASS |
| R3 | API auth | T4 | test_auth_* | src/api/middleware.ts | PARTIAL |
| R4 | Export CSV | - | - | - | MISSING |

## Summary
- Total requirements: 12
- PASS: 10 (83%)
- PARTIAL: 1 (8%)
- MISSING: 1 (8%)
- FAIL: 0 (0%)

## Action Items
1. R3 (PARTIAL): Missing refresh token implementation. Generate fix task.
2. R4 (MISSING): CSV export not implemented. Was in Task 8 (blocked). Document as known limitation.
```

### Coverage Thresholds

| Coverage | Action |
|----------|--------|
| 100% PASS | Proceed to Phase 6 |
| > 90% PASS, rest PARTIAL | Generate fix tasks, return to Phase 4 |
| > 80% PASS | Generate fix tasks, return to Phase 4 (max 2 attempts) |
| < 80% PASS | Consider architecture regression (Phase 2) |

---

## Scope Creep Detection

The drift checker also identifies **additions** not in the spec:

### Signs of Scope Creep
- Files/functions not traceable to any requirement
- Extra API endpoints not in the spec
- Additional UI components beyond what was specified
- Configuration options nobody asked for
- "Nice to have" features the implementer added

### Response to Scope Creep
1. **Benign scope creep** (helper functions, utilities needed by required features): Allow, log
2. **Feature scope creep** (extra features nobody asked for): Generate removal task
3. **Architecture scope creep** (extra abstraction layers, premature optimization): Flag for review, keep if removal is risky

---

## Drift Prevention Best Practices

These are embedded in the system design but worth documenting:

1. **Immutable spec**: spec-anchor.md never changes. Period.
2. **Fresh context per task**: Implementers get only their task + relevant spec section, not the full evolving codebase context
3. **Requirement tracing**: Every task in task-graph.json links to specific requirements
4. **Independent drift checker**: Uses a read-only agent with no implementation context
5. **Regular cadence**: Every 3 tasks, not just at the end
6. **Decision logging**: Every deviation is documented with rationale

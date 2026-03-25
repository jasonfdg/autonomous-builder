# Self-Healing Protocol

The Self-Healing system enables the Autonomous Builder to recover from failures without human intervention. It operates at three levels: task-level, phase-level, and system-level.

---

## Level 1: Task-Level Recovery

### When a Test Fails After Implementation

```
Test fails
  |
  v
1. READ the error output carefully (don't skip)
2. CHECK attempt-journal.md for this task
     → Has this exact approach been tried? If yes, MUST try different approach
3. DIAGNOSE using systematic-debugging:
     a. Read the error message (line number, error type, stack trace)
     b. Reproduce the failure
     c. Trace the data flow to find root cause
     d. Form a hypothesis
4. FIX the root cause (not the symptom)
5. RE-RUN tests
     → Pass? → Continue
     → Fail? → Log attempt in attempt-journal.md, increment failure counter
6. CHECK failure counter:
     → 1st failure: Try a different fix approach
     → 2nd failure: Rewrite the task from scratch (new file, new approach)
     → 3rd failure: Mark task as BLOCKED, skip it, document in delivery summary
```

### Attempt Journal Entry Format

```markdown
## Task [ID]: [Name]

### Attempt [N] (FAILED)
**Timestamp:** [ISO]
**Approach:** [What was tried]
**Error:** [Exact error message]
**Root Cause:** [What went wrong]
**Why It Failed:** [Analysis]
**What NOT to Try Next:** [Explicit exclusion for future attempts]
```

### Diversity Enforcement

Before any fix attempt, the agent MUST:
1. Read all attempt-journal entries for this task
2. List the approaches already tried
3. Explicitly state how the new approach differs
4. If unable to find a genuinely different approach: escalate to Level 2

---

## Level 2: Phase-Level Recovery

### When Implementation Phase Stagnates

Stagnation = no tasks completed in 3 consecutive Ralph loops.

```
Stagnation detected
  |
  v
1. READ .forge/state.json — how many tasks are blocked?
2. READ .forge/attempt-journal.md — what patterns emerge in failures?
3. ANALYZE:
     → Are failures concentrated in one module? → Architecture issue in that module
     → Are failures spread across modules? → Foundational issue (wrong library, wrong approach)
     → Are all remaining tasks blocked? → Consider marking as known limitations
4. DECISION:
     → If concentrated: Re-design that module only, generate new tasks
     → If widespread: Regress to Phase 2 (Architecture), try different approach
     → If all blocked: Advance to Phase 5 with what we have
5. LOG decision in decisions.md
6. RESET consecutive_failures counter in state.json
```

### When Verification Phase Fails Repeatedly

If Phase 5 (Verification) fails, use this decision tree to determine what to do. **This tree provides the logic; `phase-gates.md` provides the retry limit (max 3 gate attempts).** After 3 total gate attempts — regardless of regressions — accept current state per the gate override protocol.

```
1. COMPARE remaining gaps vs total requirements
     → If < 20% of requirements failing: Fix what you can, document the rest
     → If > 20% failing: Regress to Phase 4 with a focused fix plan
     → If > 50% failing: Regress to Phase 2 (fundamental architecture issue)
2. After regression, increment phase_attempts counter
3. If phase_attempts["verification"] >= 3: Accept current state, document limitations
```

### Phase Regression Protocol

When regressing to an earlier phase:
1. DO NOT modify spec-anchor.md (it's immutable)
2. DO append a "Phase Regression" entry to decisions.md explaining why
3. DO preserve all existing code (don't start from scratch)
4. DO focus only on the specific modules/tasks that are failing
5. DO update state.json with the new phase and reset task counters

---

## Level 3: System-Level Recovery

### Ralph Circuit Breaker Integration

Ralph's circuit breaker provides the outer safety net:
- No file changes for 3 loops → HALT
- Same error for 5 loops → HALT
- Output decline > 70% → HALT

When Ralph halts:
1. The Conductor should have been logging enough context in .forge/ to resume
2. Human reviews .forge/delivery-summary.md (or generates one if missing)
3. Human can restart with `ralph --reset-circuit`

### API Rate Limit Recovery

When Claude API 5-hour limit is hit:
1. Ralph automatically waits and retries (existing behavior)
2. .forge/ state is preserved (file-based, survives restarts)
3. Conductor reads state.json on next loop and resumes from current phase/task

### Context Window Management

When context fills up during a long task:
1. The Conductor's key state is in .forge/ files (not in context)
2. Each implementer/reviewer agent gets fresh context (existing pattern)
3. The Conductor itself is reset by Ralph on each loop, but reads .forge/state.json to resume
4. No critical information lives only in context — everything is persisted to .forge/

---

## Recovery Decision Tree

```
Failure Type?
├── Test failure → Task-Level Recovery (attempt journal + 3-strike)
├── Build failure → Parse error → dispatch targeted fix
├── Review rejection → Send feedback → implementer fixes → re-review
├── Stagnation → Phase-Level Recovery (re-design or regress)
├── All tasks blocked → Accept and document
├── API limit → Wait (Ralph handles)
├── Circuit breaker → Human reviews .forge/
└── Unknown error → Log everything, mark task blocked, continue
```

---

## Escalation Thresholds

| Metric | Threshold | Action |
|--------|-----------|--------|
| Consecutive task failures | 3 | Mark blocked, skip |
| Consecutive loop stagnation | 3 | Phase regression |
| Phase regression attempts | 3 | Accept current state |
| Total blocked tasks | > 30% of total | Generate partial delivery |
| Total decisions flagged must-review | > 10 | Note in delivery summary |

---

## What Self-Healing Does NOT Do

- **It does not modify the spec.** If the spec is wrong, it logs a concern and continues.
- **It does not ask the human.** It makes decisions using the Decision Engine.
- **It does not retry the same approach.** Diversity enforcement ensures each attempt is different.
- **It does not run forever.** Escalation thresholds ensure the system eventually accepts and delivers.
- **It does not hide failures.** Everything is logged in attempt-journal.md and surfaced in the delivery summary.

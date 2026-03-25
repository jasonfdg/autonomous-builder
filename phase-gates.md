# Phase Gates

Every phase transition requires passing through a gate. Gates are not optional. They are checked by the Conductor before advancing state.json to the next phase.

---

## Gate Definitions

### Gate 1: INTAKE → ARCHITECTURE

**Check:** Does `.forge/spec-anchor.md` exist and meet minimum quality?

```
REQUIRED:
  [ ] spec-anchor.md exists
  [ ] Goal statement present (non-empty)
  [ ] >= 3 functional requirements (numbered R1, R2, R3...)
  [ ] Each requirement has >= 1 acceptance criterion
  [ ] Non-functional requirements section exists
  [ ] Out-of-scope section is non-empty
  [ ] acceptance-tests.md exists

FAIL ACTIONS:
  - If < 3 requirements: Re-run intake with more probing questions
  - If missing acceptance criteria: Generate criteria from requirements
  - If no out-of-scope: Add default "Out of scope: [nothing specified]"
```

### Gate 2: ARCHITECTURE → PLANNING

**Check:** Does `.forge/architecture.md` provide enough detail to generate tasks?

```
REQUIRED:
  [ ] architecture.md exists
  [ ] Module list with responsibilities (>= 2 modules)
  [ ] Data flow description
  [ ] Technology choices with rationale (each choice logged in decisions.md)
  [ ] At least one technology decision in decisions.md

FAIL ACTIONS:
  - If no modules: Re-run architecture phase
  - If no tech choices: Use Decision Engine to select defaults
  - If no rationale: Generate rationale from principles
```

### Gate 3: PLANNING → IMPLEMENTATION

**Check:** Is the implementation plan executable?

```
REQUIRED:
  [ ] plan.md exists with >= 1 task
  [ ] task-graph.json exists with valid JSON
  [ ] Every task has: files (create/modify), test command, requirements mapping
  [ ] Every requirement in spec-anchor.md maps to >= 1 task
  [ ] Dependency ordering is acyclic (no circular dependencies)

FAIL ACTIONS:
  - If orphan requirements: Generate tasks for unmapped requirements
  - If circular dependencies: Flatten dependency chain
  - If missing test commands: Add default test commands based on tech stack
```

### Gate 4: IMPLEMENTATION → VERIFICATION

**Check:** Is implementation substantially complete?

```
REQUIRED:
  [ ] All tasks in progress.json are "complete" or "blocked"
  [ ] No tasks are "in_progress" or "pending"
  [ ] No open review issues (all reviews approved or waived)
  [ ] Integration tests pass (if any were run)
  [ ] Build succeeds

FAIL ACTIONS:
  - If tasks still pending: Continue implementation
  - If open reviews: Re-dispatch reviewer
  - If build fails: Dispatch build fix subagent
```

### Gate 5: VERIFICATION → POLISH

**Check:** Does the software meet its requirements (functional AND design)?

```
REQUIRED:
  [ ] traceability-matrix.md exists
  [ ] All acceptance tests pass (or documented as known limitations)
  [ ] Build succeeds
  [ ] Linter passes (if configured)
  [ ] Type checks pass (if TypeScript/typed language)
  [ ] No MISSING requirements (all at least PARTIAL)

REQUIRED (UI projects only — when has_ui: true):
  [ ] design-critique.md exists (impeccable:critique output)
  [ ] design-audit.md exists (impeccable:audit output)
  [ ] No Critical issues in design critique
  [ ] No Critical a11y or anti-pattern issues in design audit
  [ ] AI Slop Test: PASS (no anti-pattern failures)
  [ ] polish-queue.md written with Medium-severity items for Phase 6

FAIL ACTIONS:
  - If requirements FAIL: Generate fix tasks, return to Phase 4
  - If requirements MISSING: Generate implementation tasks, return to Phase 4
  - If build/lint/types fail: Dispatch targeted fix
  - If Critical design issues: Generate UI fix tasks, return to Phase 4
  - If AI Slop Test fails: Generate redesign tasks targeting anti-patterns, return to Phase 4
  - Max 3 attempts before proceeding with documented gaps
```

### Gate 6: POLISH → DELIVERY

**Check:** Is the software production-ready (code quality AND design excellence)?

```
REQUIRED:
  [ ] Code review complete (no Critical issues open)
  [ ] Important issues either fixed or documented
  [ ] README.md exists (or equivalent documentation)
  [ ] No hardcoded secrets detected
  [ ] Error handling covers main paths

REQUIRED (UI projects only — when has_ui: true):
  [ ] Impeccable polish pipeline complete (harden → clarify → adapt → normalize → animate → optimize → polish)
  [ ] Final critique passes AI Slop Test
  [ ] All Critical/High design audit issues resolved
  [ ] design-final.md exists with final quality assessment
  [ ] Responsive design verified across breakpoints
  [ ] All interactive elements have complete state coverage (default/hover/focus/active/disabled/loading/error/success)
  [ ] prefers-reduced-motion respected in all animations

FAIL ACTIONS:
  - If Critical issues: Fix them
  - If Important issues: Attempt fix, document if unable
  - If no README: Generate one
  - If secrets detected: Remove and add to .env
  - If AI Slop Test fails: Re-run relevant impeccable skill (colorize/bolder/distill)
  - If missing states: Run impeccable:harden again with specific targets
  - If responsive issues: Run impeccable:adapt again
```

---

## Gate Enforcement Logic

The Conductor runs this check before every phase transition:

```
function check_gate(current_phase, next_phase):
  gate = get_gate_definition(current_phase, next_phase)

  for each requirement in gate:
    if not satisfied(requirement):
      log_failure(requirement)
      execute_fail_action(requirement)
      return BLOCKED

  # All requirements met
  update_state(phase=next_phase)
  return PASSED
```

### Retry Limits

Each gate has a maximum retry count:

| Gate | Max Retries | On Exhaustion |
|------|-------------|---------------|
| 1 (Intake→Arch) | 3 | Use minimal spec, proceed |
| 2 (Arch→Plan) | 3 | Use simplest possible architecture |
| 3 (Plan→Impl) | 2 | Use flat task list (no dependencies) |
| 4 (Impl→Verify) | 5 | Accept current state, document gaps |
| 5 (Verify→Polish) | 3 | Accept current state, document gaps |
| 6 (Polish→Deliver) | 2 | Deliver with known issues documented |

---

## Gate Override

In exceptional circumstances, the Conductor can override a gate:

1. Only after max retries exhausted
2. Must log override in decisions.md with full rationale
3. Must add all unmet requirements to delivery-summary.md as known limitations
4. Must set `"Review Flag": "must-review"` for the override decision

The system prefers to deliver something imperfect over getting stuck forever.

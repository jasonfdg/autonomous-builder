# Dispatch Patterns for Phase 4 (Implementation)

This document defines how the Conductor orchestrates **two execution engines** during the Implementation phase:

- **Codex CLI (GPT-5.4)** — Primary engine for all implementation and review tasks
- **MiniMax Mini-Agent** — Lightweight fallback for fix tasks and documentation only

Codex is the default engine. GPT-5.4 brings native computer-use, 1M context window (experimental), stronger tool use, and built-in code review — making it the right choice for nearly all tasks. MiniMax is reserved for narrow, scoped work where Codex would be overkill.

The Conductor (Claude Code) orchestrates and routes. The engines build.

---

## Architecture

```
Conductor (Claude Code)
  │
  ├─ Reads task from task-graph.json
  ├─ Routes: Codex (default) or MiniMax (fixes/docs only)
  │
  ├─ CODEX PATH (all implementation tasks):
  │  ├─ codex exec --full-auto -c model="gpt-5.4" "$(cat prompt)"
  │  └─ Captures output to .forge/tasks/task-N-output.log
  │
  ├─ MINIMAX PATH (fix tasks and docs only):
  │  ├─ mini-agent -w . -t "$(cat prompt)"
  │  └─ Captures output to .forge/tasks/task-N-output.log
  │
  ├─ REVIEW (always Codex):
  │  ├─ codex exec review (for code quality) OR
  │  ├─ codex exec --full-auto -c model="gpt-5.4" "$(cat review-prompt)" (for spec compliance)
  │  └─ Captures review to .forge/tasks/task-N-review.log
  │
  └─ Parses review verdict → update state or dispatch fix
```

**Key principles:**
- Codex is the default engine — use it unless there's a specific reason not to
- Every invocation gets a complete, self-contained prompt file
- Neither engine has memory between invocations — treat each as a fresh contractor
- Reviews always go to Codex (use built-in `codex exec review` for code quality checks)
- MiniMax is only for scoped fix tasks and documentation; if it fails, escalate to Codex immediately
- For UI tasks, pass screenshots to Codex reviewer via `--image` flag for visual verification

---

## Task Routing

### Default: Codex for Everything

GPT-5.4 in Codex is fast enough and capable enough to handle all task types. The routing is simple:

| Task Type | Engine | Rationale |
|-----------|--------|-----------|
| All implementation tasks | **Codex** | GPT-5.4 handles low/medium/high complexity well |
| All reviews | **Codex** | Use built-in `codex exec review` or custom review prompt |
| Fix tasks (scoped, specific) | **MiniMax** | Narrow fixes with clear instructions — MiniMax is sufficient |
| Documentation-only tasks | **MiniMax** | Pure prose, no code reasoning needed |
| Everything else | **Codex** | When in doubt, use Codex |

### Override Rules

**Route to MiniMax only when:**
- Fix tasks from review feedback (the fix prompt is already scoped and specific)
- Documentation-only tasks (README, comments, changelog)

**Always route to Codex:**
- All new implementation (any complexity)
- All reviews (spec compliance + code quality)
- All test writing (tests need to understand the code they're testing)
- Config/boilerplate tasks (Codex handles these quickly with GPT-5.4)
- Any retry after MiniMax failed the same task

### Routing in Practice

The Conductor decides the engine when writing the prompt file. Log the choice:

```bash
# In the prompt file header (both engines ignore this, it's for the Conductor's records)
echo "ENGINE: minimax" >> .forge/tasks/task-7-prompt.md  # or "ENGINE: codex"
```

And in progress.json:
```json
{ "7": { "status": "complete", "engine": "minimax", "attempts": 1, "reviewer_approved": true } }
```

---

## Directory Structure

```
.forge/tasks/
  task-1-prompt.md          # Implementation instructions for task 1
  task-1-pre-sha.txt        # Git SHA before engine ran
  task-1-output.log         # Engine stdout/stderr (Codex or MiniMax)
  task-1-review-prompt.md   # Review instructions (always Codex)
  task-1-review.log         # Reviewer verdict
  task-1-fix-1-prompt.md    # Fix instructions (if review failed)
  task-1-fix-1-output.log   # Fix output
```

Create the directory at the start of Phase 4:
```bash
mkdir -p .forge/tasks
```

---

## Implementer Prompt Template

Write this to `.forge/tasks/task-[ID]-prompt.md` before dispatching. **Same template for both engines** — the prompt is engine-agnostic:

```markdown
You are implementing one task for an autonomous software build.

## Your Task

Task [ID]: [Name]

### Description
[Full task text from plan.md — paste everything, don't reference external files]

### Files to Create/Modify
[Exact file paths from task-graph.json]

### Requirements This Task Addresses
[From task-graph.json requirements field, with full text from spec-anchor.md]

### Architecture Context
[Relevant excerpt from architecture.md — module boundaries, data flow for this component]

### Previous Failed Approaches (if any)
[From attempt-journal.md — if this task has been attempted before]
DO NOT use any of these approaches. You MUST try something different.

## How to Work

1. **Write the failing test first** (TDD)
2. **Run the test** to verify it fails for the right reason
3. **Implement the minimum code** to make the test pass
4. **Run all tests** to verify nothing is broken
5. **Self-review**: Check completeness, quality, YAGNI
6. **Commit** with message: "feat(task-[ID]): [descriptive message]"

## Rules

- Follow existing codebase patterns and conventions
- Use the tech stack specified (don't introduce new dependencies without reason)
- Handle errors gracefully
- Write clear, self-documenting code
- Do NOT implement anything not in the task description (no scope creep)
- If you encounter ambiguity: choose the simpler, more reversible option

[IF UI_TASK — append the Frontend Design Context block below]

## When Done

Print a summary:
- What you implemented
- Test results (pass/fail counts)
- Files changed
- Any decisions you made (with rationale)
- Any issues or concerns
```

---

## Reviewer Prompt Template

Write this to `.forge/tasks/task-[ID]-review-prompt.md` before dispatching. **Always dispatched to Codex.**

```markdown
You are reviewing code for an autonomous software build. You perform two reviews
in sequence: spec compliance first, then code quality.

DO NOT modify any files. This is a read-only review.

## Review 1: Spec Compliance

### What Was Required
[Relevant requirement text from spec-anchor.md]

### Code Changes to Review
Run: git diff [pre-sha]..HEAD
Or read these files: [list changed files]

### CRITICAL: Verify Independently
Do NOT trust any prior claims. Read the actual code and verify:
- Did they implement everything required?
- Did they add anything NOT required (scope creep)?
- Did they misinterpret any requirements?
- Do the tests actually verify the requirements?

Print: SPEC_PASS or SPEC_FAIL with specific issues.

---

## Review 2: Code Quality (only if Review 1 passes)

Read the changed files and assess:
- Clean separation of concerns?
- Proper error handling?
- Type safety (if applicable)?
- DRY principle followed?
- Edge cases handled?
- Tests actually test logic (not just mocks)?
- No security vulnerabilities?

Print: QUALITY_PASS or QUALITY_ISSUES:
- [Issue type: Critical|Important|Minor]
- [File:line]
- [What's wrong]
- [How to fix]
```

---

## Fix Prompt Template

When a review fails, write this to `.forge/tasks/task-[ID]-fix-[N]-prompt.md`. **Fix tasks route to MiniMax by default** (the fix is scoped and specific). If MiniMax fails the fix, escalate to Codex:

```markdown
You are fixing review feedback for Task [ID].

## What the Reviewer Found

[Paste the specific issues from the review log]

## What to Fix

1. [Issue]: [Specific fix instruction]
2. [Issue]: [Specific fix instruction]

## Rules

- Fix ONLY the issues listed above
- Do NOT change anything else
- Run all tests after fixing
- Commit with message: "fix(task-[ID]): address review feedback"

Print what you fixed and test results when done.
```

---

## Dispatch Commands

### Codex Dispatch (default — all implementation tasks)

```bash
# Record pre-state
git rev-parse HEAD > .forge/tasks/task-7-pre-sha.txt

# Dispatch implementer via Codex (GPT-5.4)
codex exec --full-auto -c model="gpt-5.4" \
  "$(cat .forge/tasks/task-7-prompt.md)" \
  --json 2>&1 | tee .forge/tasks/task-7-output.log

# Code quality review (built-in Codex review)
codex exec review \
  2>&1 | tee .forge/tasks/task-7-quality-review.log

# Spec compliance review (custom prompt, always Codex)
codex exec --full-auto -c model="gpt-5.4" \
  "$(cat .forge/tasks/task-7-review-prompt.md)" \
  2>&1 | tee .forge/tasks/task-7-review.log
```

**For UI tasks**, pass screenshots to the reviewer for visual verification:
```bash
# After implementation, capture screenshot if possible
# Then include in review
codex exec --full-auto -c model="gpt-5.4" \
  --image .forge/tasks/task-7-screenshot.png \
  "$(cat .forge/tasks/task-7-review-prompt.md)" \
  2>&1 | tee .forge/tasks/task-7-review.log
```

### MiniMax Dispatch (fix tasks and docs only)

```bash
# Record pre-state
git rev-parse HEAD > .forge/tasks/task-3-pre-sha.txt

# Dispatch fix via MiniMax
mini-agent -w . -t "$(cat .forge/tasks/task-3-fix-1-prompt.md)" \
  2>&1 | tee .forge/tasks/task-3-fix-1-output.log

# Review still goes to Codex
codex exec --full-auto -c model="gpt-5.4" \
  "$(cat .forge/tasks/task-3-review-prompt.md)" \
  2>&1 | tee .forge/tasks/task-3-review.log
```

### Parallel tasks (independent modules)

Run multiple Codex instances in parallel for independent tasks:

```bash
# Task 3 → Codex
codex exec --full-auto -c model="gpt-5.4" \
  "$(cat .forge/tasks/task-3-prompt.md)" \
  --json 2>&1 | tee .forge/tasks/task-3-output.log &
PID1=$!

# Task 4 → Codex
codex exec --full-auto -c model="gpt-5.4" \
  "$(cat .forge/tasks/task-4-prompt.md)" \
  --json 2>&1 | tee .forge/tasks/task-4-output.log &
PID2=$!

# Task 5 → Codex
codex exec --full-auto -c model="gpt-5.4" \
  "$(cat .forge/tasks/task-5-prompt.md)" \
  --json 2>&1 | tee .forge/tasks/task-5-output.log &
PID3=$!

# Wait for all
wait $PID1 $PID2 $PID3
```

**Max parallel:** 3 total. Configurable via `config.max_parallel_agents` in state.json.

**Conflict prevention:** Only parallelize tasks that modify DIFFERENT files. If tasks touch the same files, run them sequentially.

---

## Parsing Output

After each engine run, the Conductor reads the output log and extracts:

1. **Implementation result**: Look for the summary section at the end
2. **Test results**: Look for pass/fail counts
3. **Errors**: Look for error messages, stack traces, or "blocked" signals
4. **Review verdict**: Look for `SPEC_PASS`, `SPEC_FAIL`, `QUALITY_PASS`, `QUALITY_ISSUES`

Both engines produce similar output. If the output is unclear, fall back to:
```bash
# Check what changed
git diff $(cat .forge/tasks/task-N-pre-sha.txt)..HEAD --stat

# Run tests independently
[test command from task-graph.json]
```

---

## Fallback Protocol

### MiniMax → Codex Fallback

If MiniMax fails a task (error, no output, or tests fail):

1. **First failure**: Log in attempt-journal.md with `engine: minimax`
2. **Re-dispatch to Codex** with the same prompt file (no rewrite needed)
3. Log the engine switch in decisions.md: "Task N escalated from MiniMax to Codex: [reason]"
4. In progress.json, record: `"engine": "codex (escalated from minimax)"`

**Never retry MiniMax on the same task after it fails.** Escalate to Codex immediately.

### MiniMax Unavailable

If MiniMax returns API errors (insufficient balance, rate limit, down):

1. Log in decisions.md: "MiniMax unavailable: [error]. Routing all tasks to Codex."
2. Set a flag: all remaining tasks go to Codex for the rest of Phase 4
3. Do NOT retry MiniMax on subsequent tasks in the same session — assume it's down

### Codex Fails

Follow the standard error recovery from self-healing.md (3-strike rule, etc).

---

## Error Recovery

### Engine Exits With Error
1. Read the output log for error details
2. If API error (rate limit, timeout): wait and retry (Codex) or escalate (MiniMax → Codex)
3. If engine couldn't understand the task: rewrite prompt with more context, dispatch to Codex
4. If engine made changes but tests fail: dispatch fix (via MiniMax for scoped fixes)
5. Log attempt in `.forge/attempt-journal.md` with engine name

### Engine Makes No Changes
1. Check if the code already exists (from a previous attempt)
2. If already implemented: verify with tests, mark complete if passing
3. If genuinely stuck: check output log, rewrite prompt, retry with Codex
4. After 3 attempts total (across both engines): mark task blocked

### Review Loop Prevention
If a task bounces between implementer and reviewer more than 3 times:
1. The Conductor reads the review feedback itself
2. Decides: Is the reviewer being too strict, or is the implementation genuinely flawed?
3. If reviewer is strict on Minor issues: Accept and move on
4. If genuine flaw: Mark task as blocked, document the issue

### Parallel Conflict
If parallel processes modify the same files (shouldn't happen with proper task planning):
1. Check `git status` for merge conflicts
2. If conflicts: revert one, re-run sequentially
3. Update task-graph.json to prevent future parallel scheduling of conflicting tasks

---

## Frontend Design Context (for UI Tasks)

When a task has `"ui_task": true` in task-graph.json and `"has_ui": true` in state.json, append this block to the implementer prompt after the Rules section. This ensures UI code is built with design quality from the start, rather than bolting on quality later.

```markdown
## Frontend Design Guidelines

You are building a user-facing interface. Follow these design principles strictly:

### The AI Slop Test
If you showed this to someone and said "AI made this," would they believe you immediately? If yes, that's the problem. Avoid these anti-patterns:
- Cyan/purple gradients on dark backgrounds
- Glassmorphism everywhere
- Inter/Roboto/Arial as primary font
- Card-in-card nesting
- Identical card grids
- Sparklines as decoration
- Generic hero sections with stock-looking gradients

### Typography
- Use distinctive fonts (never Inter, Roboto, Arial for display text)
- Modular type scale with `clamp()` for fluid sizing
- Vary weights and sizes intentionally for hierarchy
- Line length 45-75 characters for body text

### Color System
- Use OKLCH or color-mix() for color manipulation
- Tinted neutrals (never pure gray, never pure black, never pure white)
- Never use gray text on colored backgrounds
- WCAG AA contrast ratios minimum

### Layout & Space
- Visual rhythm through varied spacing
- Intentional asymmetry (break the grid on purpose)
- Container queries for responsive components
- 44x44px minimum touch targets

### Motion
- Only animate `transform` and `opacity` (GPU-accelerated)
- Easing: ease-out-quart (0.25, 1, 0.5, 1) or ease-out-expo (0.16, 1, 0.3, 1)
- Never bounce or elastic easing
- Durations: 100-150ms (feedback), 200-300ms (state changes), 300-500ms (layout)
- Always respect `prefers-reduced-motion`

### States
Every interactive element needs: default, hover, focus-visible, active, disabled, loading, error, success states.

### Resilience
- Handle empty states with helpful messaging
- Handle loading states with skeletons (not spinners)
- Handle error states with retry actions
- Handle text overflow with truncation/clamping
- Handle long content gracefully
```

The Conductor reads the `impeccable:teach-impeccable` output (if it was run in Phase 1) and appends any project-specific design context (brand colors, aesthetic direction, target users) after the generic guidelines above.

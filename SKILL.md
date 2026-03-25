---
name: autonomous-builder
description: |
  Use when the user wants to autonomously build a complete application, feature, or complex system
  without constant human supervision. Triggers on phrases like "build this autonomously", "run for
  24 hours", "ship this without me", "autonomous mode", or when handed a spec/PRD to execute end-to-end.
  This is the master orchestration skill that composes all other Superpowers skills into a self-directed
  pipeline. It replaces the human in the loop with a Decision Engine, Memory Layer, and Self-Healing system.
  For projects with UI/frontend components, it automatically integrates the Impeccable design skills
  (frontend-design, critique, audit, polish, animate, harden, adapt, optimize, etc.) to produce
  production-grade interfaces that avoid generic AI aesthetics.
---

# Autonomous Builder

**Announce at start:** "Activating Autonomous Builder. I'll take this from spec to shipped code without stopping."

## Overview

The Autonomous Builder is a seven-phase pipeline that transforms a request (vague or detailed) into working, tested, production-ready software. It runs inside Ralph's outer loop for 24+ hours, answers its own questions via the Decision Engine, recovers from failures via Self-Healing, and maintains alignment with requirements via Drift Detection.

**Core principle:** Compose existing skills (brainstorming, writing-plans, systematic-debugging, verification-before-completion, and the Impeccable design suite) with Codex CLI dispatch for implementation. Never reinvent what already works.

**Design principle:** For projects with UI/frontend components, the Impeccable skills are woven into every relevant phase — from establishing design context in Intake, through frontend-design-guided implementation, to critique/audit verification and a multi-pass polish pipeline. The goal is production-grade interfaces that pass the "AI Slop Test" — if someone could tell AI made it, that's the problem.

---

## Phase 0: Bootstrap

Before any work begins, initialize the `.forge/` memory layer and git repository.

### Step 1: Create `.forge/` directory

```bash
mkdir -p .forge
```

### Step 2: Initialize git (if needed)

If the project directory is NOT already a git repository:
```bash
git init && git add -A && git commit -m "Initial commit (pre-autonomous-builder)"
```
Store the initial commit SHA in state.json as `"initial_commit"` (used by drift detection for `git diff`).

### Step 3: Create the 4 bootstrap files

These are the **state-tracking files** needed before Phase 1. Content files (spec-anchor.md, architecture.md, etc.) are created by their respective phases.

1. **`.forge/state.json`** — Copy from `~/.claude/skills/autonomous-builder/memory-templates/state.json`, then:
   - Set `"phase_started_at"` to current ISO timestamp
   - Set `"last_updated_at"` to current ISO timestamp
   - Set `"initial_commit"` to the current HEAD SHA
   - Keep `"phase": "bootstrap"` (do NOT change to "intake" yet)
2. **`.forge/decisions.md`** — Copy from `memory-templates/decisions-template.md`
3. **`.forge/attempt-journal.md`** — Copy from `memory-templates/attempt-journal-template.md`
4. **`.forge/progress.json`** — Initialize as `{}`

### Step 4: Parse configuration (if PROMPT.md has config)

If the PROMPT.md (or user prompt) contains configuration lines like `MAX_PARALLEL_AGENTS: 3`, extract them and store in state.json under a `"config"` key:
```json
"config": {
  "max_parallel_agents": 3,
  "drift_check_frequency": 3,
  "max_task_retries": 3,
  "skip_polish_phase": false,
  "skip_design_polish": false
}
```
If no config found, use these defaults.

### Step 5: Verify and transition

Verify:
- All 4 files exist in `.forge/`
- `state.json` is valid JSON with `"phase": "bootstrap"`
- Git repo exists with at least one commit

Then update state.json: `"phase": "intake"`, update `"phase_started_at"` to now.

**This two-step transition (bootstrap → intake) is crash-safe.** If context resets after creating files but before updating the phase, the next loop will see `"phase": "bootstrap"` and re-verify rather than skipping to intake.

---

## Phase 1: INTAKE

**Purpose:** Transform the user's request into an unambiguous specification.

**Process:**
1. Read the input (user prompt, PRD file, or spec document)
2. **Detect UI scope:** Determine if the project has frontend/UI components. Set `"has_ui": true/false` in state.json. If true, also run `impeccable:teach-impeccable` to establish design context (brand, aesthetic direction, target users, design principles). This writes design guidelines to the project's AI config and informs all downstream UI work.
3. If input is vague (< 5 specific requirements), run self-dialogue to expand:
   - "What is the user really trying to build?"
   - "What are the functional requirements?"
   - "What are the non-functional requirements?"
   - "What is explicitly out of scope?"
   - "What are the acceptance criteria?"
4. Research the domain (WebSearch for APIs, libraries, best practices)
5. Write `.forge/spec-anchor.md` with:
   - **Goal**: One sentence
   - **Functional Requirements**: Numbered list (R1, R2, R3...)
   - **Non-Functional Requirements**: Performance, security, accessibility, etc.
   - **Acceptance Criteria**: Testable conditions for each requirement
   - **Out of Scope**: What we explicitly will NOT build
   - **Tech Stack**: Languages, frameworks, libraries (or "to be determined in Architecture phase")
5. Write `.forge/acceptance-tests.md` with high-level behavioral tests for each requirement:
   ```markdown
   # Acceptance Tests

   ## R1: [Requirement Name]
   - [ ] GIVEN [precondition] WHEN [action] THEN [expected result]
   - [ ] GIVEN [precondition] WHEN [action] THEN [expected result]

   ## R2: [Requirement Name]
   - [ ] GIVEN [precondition] WHEN [action] THEN [expected result]
   ```

**Exit Gate** (see `phase-gates.md` Gate 1 for full checklist):
- spec-anchor.md exists with >= 3 functional requirements
- Each requirement has at least one acceptance criterion
- Out-of-scope section is non-empty
- acceptance-tests.md exists with at least one test per requirement

**CRITICAL: spec-anchor.md is IMMUTABLE after this phase. If you later discover it's wrong, log it in decisions.md as a "spec concern" and continue with the original spec. Flag it in the delivery summary.**

**Update state.json:** `"phase": "architecture"`

---

## Phase 2: ARCHITECTURE

**Purpose:** Design the technical approach.

**Process:**
1. Read spec-anchor.md
2. Research: WebSearch for relevant libraries, patterns, prior art
3. If tech stack is "to be determined": use Decision Engine to select (see `decision-engine.md`)
4. Generate 2-3 architectural options via self-dialogue:
   - Option A: [approach] — Tradeoffs: [pros/cons]
   - Option B: [approach] — Tradeoffs: [pros/cons]
5. Score each option against: simplicity, testability, reversibility, convention
6. Select winner, log decision in decisions.md
7. Write `.forge/architecture.md`:
   - **Overview**: 2-3 sentence approach
   - **Module Boundaries**: Component list with responsibilities
   - **Data Flow**: How data moves through the system
   - **API Contracts**: Key interfaces between modules
   - **Technology Choices**: With rationale for each
   - **Dependency Graph**: Module dependencies
   - **Risk Assessment**: What could go wrong, mitigation strategies

**Exit Gate:**
- architecture.md has: module list, data flow, technology choices with rationale
- All technology choices logged in decisions.md

**Update state.json:** `"phase": "planning"`

---

## Phase 3: PLANNING

**Purpose:** Break architecture into implementable tasks.

**Process:**
1. Invoke `superpowers:writing-plans` skill
2. Read spec-anchor.md + architecture.md
3. Generate implementation plan with:
   - Tasks ordered by dependency (foundational first)
   - Each task specifies: files to create/modify, test to write first, implementation steps, verification command
   - Task groups marked for parallel execution (independent modules)
4. Write `.forge/plan.md` (full plan document)
5. Write `.forge/task-graph.json`:

```json
{
  "tasks": [
    {
      "id": 1,
      "name": "Database schema and models",
      "files": ["src/db/schema.ts", "src/db/models.ts"],
      "test_files": ["tests/db/schema.test.ts"],
      "depends_on": [],
      "parallel_group": "foundation",
      "complexity": "medium",
      "requirements": ["R1", "R2"],
      "ui_task": false
    },
    {
      "id": 3,
      "name": "Dashboard page",
      "files": ["src/pages/dashboard.tsx", "src/components/DashboardChart.tsx"],
      "test_files": ["tests/pages/dashboard.test.tsx"],
      "depends_on": [1],
      "parallel_group": "features",
      "complexity": "high",
      "requirements": ["R3"],
      "ui_task": true
    }
  ],
  "parallel_groups": {
    "foundation": [1, 2],
    "features": [3, 4, 5],
    "integration": [6, 7]
  }
}
```

**UI task tagging (when `has_ui: true` in state.json):** Mark each task with `"ui_task": true/false`. UI tasks are those that create or modify frontend components, pages, styles, or user-facing interfaces. This tag controls whether `impeccable:frontend-design` context is included in the implementer prompt and whether the task's output goes through the design critique/audit pipeline in Phase 5.

**Exit Gate:**
- plan.md exists with all tasks having file paths and test commands
- task-graph.json exists with dependency information
- Every requirement in spec-anchor.md traced to at least one task

**Update state.json:** `"phase": "implementation"`, `"total_tasks": <count>`

---

## Phase 4: IMPLEMENTATION

**Purpose:** Build the software using two execution engines, routed by complexity.

**This is the longest phase (8-16 hours typically).**

### Execution Engines: Codex CLI + MiniMax Mini-Agent

The Conductor routes tasks to two engines based on complexity:

| Engine | Used For | Command |
|--------|----------|---------|
| **Codex CLI** | Complex tasks (multi-file, architecture, high/medium complexity) | `codex --approval-mode full-auto --quiet` |
| **MiniMax Mini-Agent** | Simple tasks (tests, single-file, config, fixes, low complexity) | `mini-agent -w . -t` |

**Reviews always go to Codex** (deeper reasoning needed for spec compliance analysis).

**Routing heuristic** (see `team-patterns.md` for full rules):
- `complexity: low` in task-graph.json → MiniMax
- `complexity: medium/high` → Codex
- Test-only tasks, single-file tasks, fix tasks → MiniMax (override)
- 3+ files, core architecture, retries after MiniMax failure → Codex (override)

**Fallback:** If MiniMax fails a task, escalate to Codex immediately. If MiniMax is unavailable (API errors), route ALL remaining tasks to Codex.

### Per-Task Workflow

For each task in task-graph.json:

#### Step 1: Route and write the task prompt

1. Read the task's `complexity` field and file list from task-graph.json
2. Apply routing rules from `team-patterns.md` to choose engine
3. **If `ui_task: true`:** Append the Impeccable frontend-design context block to the prompt (see `team-patterns.md` "Frontend Design Context" section). This embeds the key anti-patterns, typography rules, color system, and motion guidelines directly into the implementer's instructions so UI code is built right the first time.
4. Write the full task instructions to `.forge/tasks/task-[ID]-prompt.md` (same template for both engines)
5. Log the engine choice in the prompt file header: `ENGINE: codex` or `ENGINE: minimax`

#### Step 2: Dispatch implementer

```bash
# Record git state
git rev-parse HEAD > .forge/tasks/task-[ID]-pre-sha.txt

# CODEX (complex tasks):
codex --approval-mode full-auto --quiet \
  "$(cat .forge/tasks/task-[ID]-prompt.md)" \
  2>&1 | tee .forge/tasks/task-[ID]-output.log

# OR MINIMAX (simple tasks):
mini-agent -w . -t "$(cat .forge/tasks/task-[ID]-prompt.md)" \
  2>&1 | tee .forge/tasks/task-[ID]-output.log
```

The engine will:
- Read the codebase
- Write failing tests first (TDD — instructed in the prompt)
- Implement the code
- Run tests
- Commit with a descriptive message

#### Step 3: Assess Codex output

After Codex exits, the Conductor reads:
1. **Exit code** — did Codex succeed or error out?
2. **`.forge/tasks/task-[ID]-output.log`** — what did it report?
3. **`git diff [pre-sha]..HEAD`** — what files changed?
4. **Test results** — run the task's test command to verify independently

#### Step 4: Dispatch Codex reviewer

Write the review prompt to `.forge/tasks/task-[ID]-review-prompt.md` (see `team-patterns.md` for the reviewer prompt template). Include the git diff and spec requirements.

```bash
codex --approval-mode full-auto --quiet \
  "$(cat .forge/tasks/task-[ID]-review-prompt.md)" \
  2>&1 | tee .forge/tasks/task-[ID]-review.log
```

The reviewer Codex instance:
- Reads the actual code changes (not the implementer's claims)
- Checks spec compliance (SPEC_PASS / SPEC_FAIL)
- Checks code quality (QUALITY_PASS / QUALITY_ISSUES)
- Writes its verdict to stdout (captured in the log)

#### Step 5: Handle review results

Parse the review log:
- **SPEC_PASS + QUALITY_PASS** → task complete
- **SPEC_FAIL or QUALITY_ISSUES (Critical/Important)** → write fix prompt, re-dispatch Codex implementer with the specific feedback
- After fix, re-dispatch Codex reviewer
- Max 3 review loops per task before accepting or marking blocked

#### Step 6: Update state

- `.forge/progress.json`: Set task status with engine
  ```json
  { "1": { "status": "complete", "engine": "minimax", "attempts": 1, "reviewer_approved": true } }
  ```
- `.forge/state.json`: Increment `current_task_index`, `tasks_completed`, reset `consecutive_failures` to 0, update `last_updated_at`, write a brief `phase_summary`
- On failure: increment `consecutive_failures` and `tasks_failed` instead
- On blocked (3 strikes): add task ID to `blocked_tasks` array, increment `tasks_blocked`

#### Step 7: Periodic checks

- **Drift check** every 3 completed tasks (see `drift-detection.md`)
- **Integration test** every 5 completed tasks (run full test suite)

**Resume note:** When resuming Phase 4 after context reset, read `progress.json` and skip any task already marked "complete". Resume from `current_task_index` in state.json.

### Failure Handling

See `self-healing.md` for the complete protocol. Summary:

- **Test failure**: Re-dispatch Codex with error output + systematic-debugging instructions
- **Build failure**: Parse error, dispatch targeted Codex fix
- **Review rejection**: Write fix prompt with specific feedback, re-dispatch Codex
- **3 consecutive failures on same task**: Mark blocked, skip, add to delivery summary
- **Phase stagnation (no progress for 3 Ralph loops)**: Re-read spec, consider re-architecture

### Parallel Execution

For independent task groups (tasks that don't modify the same files):

```bash
# Dispatch up to 3 Codex processes in parallel
codex --approval-mode full-auto --quiet "$(cat .forge/tasks/task-3-prompt.md)" \
  2>&1 | tee .forge/tasks/task-3-output.log &
PID1=$!

codex --approval-mode full-auto --quiet "$(cat .forge/tasks/task-4-prompt.md)" \
  2>&1 | tee .forge/tasks/task-4-output.log &
PID2=$!

# Wait for all to finish
wait $PID1 $PID2
```

**Max parallel Codex processes:** 3 (configurable). More = more API usage.
**Conflict prevention:** Tasks in the same parallel group must not modify the same files. If they do, run sequentially instead.

**Exit Gate** (see `phase-gates.md` Gate 4):
- All tasks in progress.json are "complete" or "blocked"
- No open review issues
- Integration tests pass (if any completed tasks exist)

**Fast-path:** If ALL tasks are blocked (zero completed), skip directly to Phase 7 (Delivery) with a delivery summary documenting what went wrong. Do not attempt verification or polish on zero implemented code.

**Update state.json:** `"phase": "verification"` (or `"delivery"` for fast-path)

---

## Phase 5: VERIFICATION

**Purpose:** Full-system quality check — functional correctness AND design quality.

**Process:**
1. Invoke `superpowers:verification-before-completion` skill
2. Run all tests, linters, type checks, build
3. Generate traceability matrix (`.forge/traceability-matrix.md`):

```markdown
| Requirement | Task(s) | Test(s) | Status |
|---|---|---|---|
| R1: User signup | Task 3 | test_signup_happy, test_signup_validation | PASS |
| R2: Dashboard | Task 5, 6 | test_dashboard_render, test_dashboard_data | PASS |
| R3: API auth | Task 4 | test_auth_jwt, test_auth_refresh | FAIL - missing refresh |
```

4. For any FAIL or MISSING:
   - Generate specific fix tasks
   - Return to Phase 4 with ONLY those tasks
   - After fixes, return to Phase 5
5. If Phase 5 fails 3 times: log remaining gaps in delivery summary, proceed

### Design Verification (when `has_ui: true`)

After functional verification passes, run the Impeccable design verification pipeline on all UI components:

6. **`impeccable:critique`** — Evaluate design effectiveness across 10 dimensions: AI slop detection, visual hierarchy, information architecture, emotional resonance, discoverability, composition, typography, color purpose, states/edge cases, microcopy. Write results to `.forge/design-critique.md`.

7. **`impeccable:audit`** — Systematic quality audit across accessibility, performance, theming, responsive design, and anti-patterns. Produces a severity-rated issue report. Write results to `.forge/design-audit.md`.

8. **Triage audit/critique findings:**
   - **Critical/High issues** → Generate fix tasks, return to Phase 4 with ONLY those tasks (same as functional failures)
   - **Medium issues** → Queued for Phase 6 (Polish) — written to `.forge/polish-queue.md`
   - **Low issues** → Documented as known limitations in delivery summary
   - **Anti-pattern failures** (AI Slop Test) → Always treated as Critical — the whole point is to not look like generic AI output

**Exit Gate:**
- Traceability matrix complete
- All requirements PASS (or documented as known limitations)
- Build succeeds, tests pass, linter clean
- (UI projects) Design critique has no Critical issues; audit has no Critical a11y/anti-pattern issues

**Update state.json:** `"phase": "polish"`

---

## Phase 6: POLISH

**Purpose:** Production readiness — code quality AND design excellence.

**Process:**

### Step 1: Code Review (all projects)
1. Dispatch code-reviewer agent for full implementation review
2. Address Critical and Important issues (Minor issues documented, not fixed)
3. Security review: any hardcoded secrets, SQL injection, XSS risks?

### Step 2: Documentation (all projects)
4. Generate/update:
   - README.md (if not exists)
   - Inline code comments for complex logic
   - API documentation (if applicable)

### Step 3: Impeccable Design Polish Pipeline (when `has_ui: true`)

This is the heart of design quality. Run the Impeccable skills in a specific order — each builds on the previous. Read `.forge/polish-queue.md` (from Phase 5) for Medium-severity issues that need attention.

**Pass 1: Structural hardening**
5. **`impeccable:harden`** — Error handling, i18n support, text overflow, edge cases. Make the interface resilient before making it beautiful. Covers: network errors with retry, form validation, empty/loading/error states, long text truncation, `prefers-reduced-motion`, keyboard nav.
6. **`impeccable:clarify`** — Fix unclear UX copy, error messages, microcopy, labels. Good copy is invisible; bad copy stops users cold.
7. **`impeccable:adapt`** — Responsive design: ensure all layouts work across screen sizes. Container queries, 44x44px touch targets, no horizontal scroll.

**Pass 2: Visual refinement**
8. **`impeccable:normalize`** — Align everything to the project's design system. Consistent tokens, spacing, typography conventions. If no design system exists, `impeccable:extract` first to establish one.
9. **`impeccable:animate`** — Add purposeful motion. One orchestrated hero moment beats scattered micro-interactions. Ease-out-quart/quint/expo only — never bounce/elastic. Only animate transform + opacity. Respect `prefers-reduced-motion`.
10. **`impeccable:optimize`** — Performance pass: lazy loading, code splitting, image optimization, 60fps animations, Core Web Vitals (LCP < 2.5s, CLS < 0.1).

**Pass 3: Final polish**
11. **`impeccable:polish`** — The last pass before shipping. Pixel-perfect alignment, spacing consistency, typography refinement, interaction states (every element needs: default/hover/focus/active/disabled/loading/error/success), no console.logs, no `any` types.

**Optional passes (Conductor decides based on critique/audit findings):**
- **`impeccable:colorize`** — If the audit flagged "monochromatic" or "lacks visual warmth"
- **`impeccable:bolder`** — If the critique found the design "too safe" or "generic"
- **`impeccable:quieter`** — If the critique found the design "overstimulating" or "too aggressive"
- **`impeccable:delight`** — If the project is consumer-facing and could benefit from joy/personality
- **`impeccable:distill`** — If the critique found "too many elements" or "visual noise"
- **`impeccable:onboard`** — If the project has onboarding flows, empty states, or first-time UX
- **`impeccable:extract`** — If repeated patterns were spotted that should be systematized

### Step 4: Final Design Verification (when `has_ui: true`)
12. Re-run `impeccable:critique` to verify the polish pipeline resolved the Phase 5 issues
13. If new Critical issues surface: loop back to the relevant pass (max 2 polish loops)
14. Write final design quality assessment to `.forge/design-final.md`

**Exit Gate:**
- Code review: no Critical or Important issues open
- Documentation exists
- No security vulnerabilities detected
- (UI projects) Final critique passes AI Slop Test
- (UI projects) All Critical/High audit issues resolved
- (UI projects) Responsive design verified across breakpoints

**Update state.json:** `"phase": "delivery"`

---

## Phase 7: DELIVERY

**Purpose:** Package and present.

**Process:**
1. Generate `.forge/delivery-summary.md`:
   - What was built (feature list mapped to requirements)
   - Architecture decisions made (link to decisions.md)
   - Known limitations (blocked tasks, spec concerns)
   - Test results and coverage
   - Setup/deployment instructions
   - Decisions that should be human-reviewed
2. Commit all changes
3. Set RALPH_STATUS EXIT_SIGNAL: true

**Exit Gate:**
- delivery-summary.md exists
- All code committed
- EXIT_SIGNAL sent to Ralph

---

## State Machine

The Conductor reads `.forge/state.json` on EVERY Ralph loop iteration and resumes from the current phase. This is what enables 24-hour runs — state survives context resets.

```
INTAKE → ARCHITECTURE → PLANNING → IMPLEMENTATION → VERIFICATION → POLISH → DELIVERY
                                         ↑                |
                                         └── fix tasks ───┘
                           ↑                                      |
                           └──── re-architecture (if stagnated) ──┘
```

---

## RALPH_STATUS Block

Every Conductor response MUST end with this block (Ralph parses it):

```
RALPH_STATUS:
  STATUS: [WORKING|BLOCKED|COMPLETE]
  PHASE: [bootstrap|intake|architecture|planning|implementation|verification|polish|delivery]
  PROGRESS: [X/Y tasks complete]
  NEXT_ACTION: [what happens next]
  EXIT_SIGNAL: [true|false]
```

---

## Telegram Notifications

If `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID` are set in `~/.claude/.env`, the Conductor sends progress updates via Telegram using `~/.claude/scripts/telegram-notify.sh`.

### When to Notify

| Event | Command | Example |
|-------|---------|---------|
| Phase transition | `telegram-notify.sh --phase <name>` | Entering implementation phase |
| Task completed | `telegram-notify.sh --task <n> <total> passed` | Task 5/12 passed |
| Task failed | `telegram-notify.sh --task <n> <total> failed` | Task 7/12 failed |
| Task blocked | `telegram-notify.sh --task <n> <total> blocked` | Task 9/12 blocked (3 strikes) |
| Error/crash | `telegram-notify.sh --error "message"` | Codex exited with error |
| Ralph heartbeat | `telegram-notify.sh --heartbeat` | Periodic ping (Ralph calls this) |
| Build complete | `telegram-notify.sh --delivery` | Final delivery notification |

### Integration Points

The Conductor runs these at:
1. **Every phase transition** (after updating state.json): `~/.claude/scripts/telegram-notify.sh --phase <new_phase>`
2. **After each task** (after updating progress.json): `~/.claude/scripts/telegram-notify.sh --task <current> <total> <status>`
3. **On failure** (after logging to attempt-journal): `~/.claude/scripts/telegram-notify.sh --error "<brief description>"`
4. **Phase 7 delivery**: `~/.claude/scripts/telegram-notify.sh --delivery`

**Graceful degradation:** If the script fails (no credentials, network down), log the failure but do NOT stop the build. Notifications are nice-to-have, not mission-critical.

```bash
# Safe notification call (never blocks the build)
~/.claude/scripts/telegram-notify.sh --phase implementation 2>/dev/null || true
```

---

## Integration with Existing Skills

| Phase | Skill Used | How |
|-------|-----------|-----|
| 1 | brainstorming (self-dialogue mode) | Expand vague requirements |
| 1 | **impeccable:teach-impeccable** | Establish design context (brand, aesthetic, users) — UI projects only |
| 3 | writing-plans | Generate TDD implementation plan |
| 4 | Codex CLI (complex tasks) | Multi-file implementation, architecture-level work |
| 4 | MiniMax Mini-Agent (simple tasks) | Tests, single-file, config, boilerplate, fixes |
| 4 | Codex CLI (all reviews) | Spec compliance + code quality review |
| 4 | **impeccable:frontend-design** | Design context embedded in UI task prompts |
| 4 | systematic-debugging | When engine output shows test failures |
| 4 | test-driven-development | Embedded in implementer prompts (both engines) |
| 5 | verification-before-completion | Full verification checklist |
| 5 | **impeccable:critique** | Evaluate design effectiveness across 10 dimensions |
| 5 | **impeccable:audit** | Systematic quality audit (a11y, perf, theming, responsive) |
| 6 | requesting-code-review | Full code review |
| 6 | **impeccable:harden** | Error handling, i18n, text overflow, edge cases |
| 6 | **impeccable:clarify** | Fix unclear UX copy, error messages, labels |
| 6 | **impeccable:adapt** | Responsive design across screen sizes |
| 6 | **impeccable:normalize** | Align to design system tokens/patterns |
| 6 | **impeccable:animate** | Purposeful motion and micro-interactions |
| 6 | **impeccable:optimize** | Performance: loading, rendering, Core Web Vitals |
| 6 | **impeccable:polish** | Final pixel-perfect pass before shipping |
| 6 | **impeccable:colorize/bolder/quieter/delight/distill/onboard/extract** | Optional — triggered by critique/audit findings |
| 7 | finishing-a-development-branch | Commit/PR workflow |

---

## Operating Modes

### Mode 1: Inside Ralph (recommended for 24-hour runs)

When running inside Ralph's loop, the Conductor:
- Gets invoked fresh each loop (context resets)
- Reads `.forge/state.json` to resume from where it left off
- Ends every response with the RALPH_STATUS block (Ralph parses it)
- Relies on Ralph for rate limiting, circuit breaking, session management

### Mode 2: Interactive Claude Code Session

When invoked directly in a Claude Code session (not inside Ralph):
- The RALPH_STATUS block is still written (for state tracking) but not parsed by an outer loop
- Context persists within the session (no forced resets)
- The Conductor runs all phases sequentially in a single session
- For very large projects, recommend switching to Ralph mode for resilience
- Codex CLI dispatch works identically (stateless — no session recovery needed)

**Key difference**: In interactive mode, if context fills up, use `/compact` to preserve decisions. The `.forge/` state files ensure continuity regardless.

---

## Quick Start

### Option 1: Via Ralph (recommended for 24-hour runs)

1. Create a project: `ralph-setup my-project && cd my-project`
2. Copy the autonomous PROMPT template: `cp ~/.claude/skills/ralph/templates/PROMPT-autonomous.md PROMPT.md`
3. Edit `PROMPT.md` — replace `[YOUR SPECIFICATION HERE]` with your spec
4. Run: `ralph --monitor --timeout 30`
5. Walk away. Come back to working software.

### Option 2: Interactive Claude Code Session

```
> Build me an autonomous todo app with user auth and teams
```

The skill triggers on phrases like "build this autonomously", "autonomous mode", "ship this without me".

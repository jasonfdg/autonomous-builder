# Autonomous Builder

A multi-agent system that builds complete software from specification to delivery without human intervention. Runs inside Ralph's loop for 24+ hours, answering its own questions, debugging its own failures, and maintaining alignment with requirements.

## Quick Start

### Option 1: Via Ralph (recommended for 24-hour runs)

```bash
# 1. Create a project
ralph-setup my-project
cd my-project

# 2. Copy the autonomous template
cp ~/.claude/skills/ralph/templates/PROMPT-autonomous.md PROMPT.md

# 3. Edit PROMPT.md — replace [YOUR SPECIFICATION HERE] with your spec
#    Can be as vague as "Build a CLI todo app" or as detailed as a full PRD

# 4. Launch
ralph --monitor --timeout 30

# 5. Walk away. Come back to working software.
```

### Option 2: Via Claude Code (for interactive use)

```
> Build me an autonomous todo app with user auth and teams

Claude: "Activating Autonomous Builder. I'll take this from spec to shipped code..."
```

The skill triggers on phrases like:
- "build this autonomously"
- "run for 24 hours"
- "ship this without me"
- "autonomous mode"

---

## How It Works

### Seven Phases

```
1. INTAKE       → Transform request into unambiguous spec
2. ARCHITECTURE → Design technical approach
3. PLANNING     → Break into TDD tasks with dependencies
4. IMPLEMENTATION → Build with Codex CLI + MiniMax (routed by complexity)
5. VERIFICATION → Full quality check + traceability matrix
6. POLISH       → Code review + docs + security audit
7. DELIVERY     → Package, commit, signal completion
```

### Four Key Innovations

**Decision Engine** — Resolves ambiguity without human input:
Spec > Convention > Research > Principles (simplicity, reversibility, testability)

**Memory Layer** — `.forge/` directory persists state across context resets:
Immutable spec, append-only decision log, attempt journal, progress tracking

**Self-Healing** — Recovers from failures automatically:
3-strike rule, diversity enforcement, phase regression, stagnation detection

**Drift Prevention** — Keeps implementation aligned with spec:
Periodic drift checks, traceability matrix, scope creep detection

---

## File Structure

```
~/.claude/skills/autonomous-builder/
  SKILL.md                              # Master orchestration skill
  decision-engine.md                    # Ambiguity resolution protocol
  self-healing.md                       # Error recovery system
  drift-detection.md                    # Spec alignment checking
  phase-gates.md                        # Phase transition gates
  team-patterns.md                      # Dual-engine dispatch (Codex + MiniMax)
  README.md                            # This file
  memory-templates/
    state.json                         # Initial state template
    spec-anchor-template.md            # Spec document template
    decisions-template.md              # Decision log template
    attempt-journal-template.md        # Failed approaches template
    acceptance-tests-template.md       # Behavioral test template
    progress-template.json             # Task progress tracker
    delivery-summary-template.md       # Final delivery template

~/.claude/agents/conductor.md           # Conductor agent configuration

~/.claude/skills/ralph/templates/
  PROMPT-autonomous.md                  # Ralph prompt template
```

### Project .forge/ Directory (created at runtime)

```
.forge/
  state.json              # Current phase, task index, counters (machine-readable)
  spec-anchor.md          # Immutable specification (north star)
  acceptance-tests.md     # Behavioral tests per requirement
  architecture.md         # Technical design
  plan.md                 # Implementation plan
  task-graph.json         # Tasks with dependencies
  decisions.md            # Append-only decision log
  attempt-journal.md      # Failed approaches
  progress.json           # Task-level progress
  traceability-matrix.md  # Requirement → test mapping (Phase 5)
  delivery-summary.md     # Final output summary (Phase 7)
```

---

## Configuration

In the PROMPT-autonomous.md template, you can configure:

| Setting | Default | Description |
|---------|---------|-------------|
| MAX_PARALLEL_ENGINES | 3 | Max simultaneous engine processes (any mix of Codex + MiniMax) |
| DRIFT_CHECK_FREQUENCY | 3 | Drift check every N tasks |
| MAX_TASK_RETRIES | 3 | Failures before marking blocked |
| SKIP_POLISH_PHASE | false | Skip code review + docs |
| TECH_STACK | auto-detect | Override tech stack choice |

---

## Composed Skills

The Autonomous Builder composes these existing skills:

| Skill | Used In | Purpose |
|-------|---------|---------|
| brainstorming | Phase 1 | Expand vague requirements |
| writing-plans | Phase 3 | Generate TDD task plan |
| Codex CLI | Phase 4 | Complex tasks (multi-file, architecture) |
| MiniMax Mini-Agent | Phase 4 | Simple tasks (tests, single-file, fixes) |
| systematic-debugging | Phase 4 | When engine output shows test failures |
| test-driven-development | Phase 4 | Embedded in implementer prompts (both engines) |
| verification-before-completion | Phase 5 | Full verification |
| requesting-code-review | Phase 6 | Code quality review |
| finishing-a-development-branch | Phase 7 | Commit/delivery |

---

## Research Foundations

This system's design incorporates lessons from:

- **Devin (Cognition Labs)**: Long-term context, multi-agent dispatch, confidence self-assessment
- **OpenHands**: Event-sourced state, modular architecture, sandboxed execution
- **SWE-Agent (Princeton)**: Agent-computer interfaces, recurring problem-solving patterns
- **LangGraph**: Supervisor pattern, scatter-gather parallelism, checkpoint persistence
- **OpenAI Codex CLI**: Full-auto execution mode, sandboxed implementation, stateless dispatch
- **MiniMax Mini-Agent**: Lightweight CLI agent for fast task execution, cost-effective for simple tasks
- **Anthropic Context Engineering**: Structured note-taking, context management for long-running tasks

And engineering philosophies from:
- **Kent Beck**: TDD, incremental design, "make it work, make it right, make it fast"
- **John Carmack**: Systematic debugging, deep focus, fix the actual bug
- **Amazon**: Working backwards from the customer, PR/FAQ before code
- **Google**: Design docs process, graduated quality gates

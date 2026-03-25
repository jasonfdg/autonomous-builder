# Decision Engine

The Decision Engine resolves ambiguity without human input. It is invoked whenever the Conductor, an implementer, or any other agent encounters a question that would normally require human judgment.

## The Decision Cascade

When ambiguity is detected, follow this cascade **in order**. Stop at the first level that resolves the question.

### Level 1: Spec Check
**Question:** Is the answer in `.forge/spec-anchor.md`?

Read spec-anchor.md. Search for keywords related to the question. If the spec addresses this topic — even indirectly — use its guidance.

- If found: Use the spec's answer. Done.
- If not found: Proceed to Level 2.

### Level 2: Convention Check
**Question:** Does the project or codebase have an established pattern?

Search the codebase:
1. `grep -r` for similar patterns
2. Check project CLAUDE.md for conventions
3. Check `docs/DESIGN_SYSTEM.md` if UI-related
4. Look at recent git history for how similar decisions were made

- If a clear pattern exists: Follow it. Done.
- If no clear pattern: Proceed to Level 3.

### Level 3: Research
**Question:** Can web search resolve this?

Use WebSearch for:
- Official documentation (API docs, framework guides)
- Best practices for the specific technology
- Common patterns for the type of problem

- If authoritative answer found: Use the most credible source. Done.
- If conflicting information: Proceed to Level 4.

### Level 4: Principle-Based Decision
Apply these heuristics **in priority order**:

| Priority | Principle | Rule |
|----------|-----------|------|
| 1 | **Simplicity (YAGNI)** | Choose the option with fewer moving parts |
| 2 | **Reversibility** | Choose the option easier to undo later |
| 3 | **Testability** | Choose the option easier to verify with automated tests |
| 4 | **Convention** | Choose the option matching existing patterns in the ecosystem |
| 5 | **Security** | When in doubt, choose the more secure option |
| 6 | **Explicit > Implicit** | Make behavior visible and predictable |

If two options tie on all heuristics: choose the first one alphabetically (deterministic tiebreaker).

### Level 5: Log and Proceed

**Every decision** (regardless of which level resolved it) gets logged in `.forge/decisions.md`:

```markdown
## Decision #[N]: [Title]
**Phase:** [current phase]
**Task:** [task ID if applicable]
**Timestamp:** [ISO]

**Question:** [The ambiguity that was encountered]

**Options Considered:**
1. [Option A] — [brief description]
2. [Option B] — [brief description]

**Resolution Level:** [spec|convention|research|principle]
**Chosen:** [Option N]
**Rationale:** [Why this option was selected]
**Confidence:** [high|medium|low]

**Reversible:** [yes|no]
**Review Flag:** [none|should-review|must-review]
```

### Level 6: Low-Confidence Gate

If confidence is **"low"**:
1. Mark the decision as **provisional**
2. Set `"Review Flag": "must-review"` in the decision log
3. Add a TODO to revisit during verification phase
4. **Implement the simplest reversible option**
5. Continue — do NOT stop to ask the human

If confidence is **"medium"**:
1. Set `"Review Flag": "should-review"` in the decision log
2. Proceed normally

If confidence is **"high"**:
1. Set `"Review Flag": "none"`
2. Proceed normally

---

## Self-Dialogue Protocol for Complex Decisions

For architectural decisions (Phase 2) or any decision with 3+ viable options:

```
Step 1: STATE the question clearly
  "Should we use REST or GraphQL for the API layer?"

Step 2: ADVOCATE for Option A
  "REST advantages: simpler, more widely understood, better caching..."

Step 3: ADVOCATE for Option B
  "GraphQL advantages: flexible queries, single endpoint, type safety..."

Step 4: CRITIQUE each option (adversarial)
  "REST weakness: over-fetching, multiple round trips..."
  "GraphQL weakness: complexity, N+1 queries, caching harder..."

Step 5: SCORE against principles
  | Principle | REST | GraphQL |
  |-----------|------|---------|
  | Simplicity | 9 | 6 |
  | Testability | 8 | 7 |
  | Convention | 8 | 6 |
  | Total | 25 | 19 |

Step 6: SELECT and document
  "Choosing REST. Score: 25 vs 19. Primary driver: simplicity."
```

---

## When NOT to Decide

Some decisions genuinely require human input. The Decision Engine should flag these and continue with the safest default:

- **Business logic ambiguity**: "Should deleted users be soft-deleted or hard-deleted?"
  - Default: Soft-delete (more reversible)
  - Flag: `must-review`

- **Brand/design decisions**: "What should the primary color be?"
  - Default: Use project design system, or neutral palette
  - Flag: `should-review`

- **Cost/pricing decisions**: "Should we use the free tier or paid API?"
  - Default: Free tier
  - Flag: `must-review`

- **Legal/compliance**: "Do we need GDPR consent?"
  - Default: Yes (more conservative)
  - Flag: `must-review`

The system never stops for these. It picks the safest default, flags it, and moves on. The delivery summary surfaces all flagged decisions for human review.

---

## Decision Statistics

The Conductor tracks decision statistics in state.json:
- `decisions_count`: Total decisions made
- Low-confidence decisions: Count of `must-review` flags
- Decision distribution: How many resolved at each level

This is surfaced in the delivery summary so the human can assess the system's confidence in its own work.

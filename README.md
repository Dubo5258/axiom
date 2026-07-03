# Axiom

> **A closed-loop development methodology for AI-assisted software engineering.**
>
> Four phases. Four gates. Zero shortcuts.
>
> PRD → ADR → TDD → BDD

---

## What is Axiom?

Axiom is a set of [Claude Code](https://claude.ai/code) skills that enforce a rigorous, traceable development methodology. It ensures that AI agents (and humans) follow a complete engineering pipeline — from requirements through architecture, implementation, and verification — without skipping steps or taking shortcuts.

**An axiom is a self-evident truth that requires no proof. The four phases of Axiom are the axioms of professional software engineering.**

## The Problem

AI coding agents are powerful but undisciplined. They jump straight to implementation, skip architecture decisions, write tests after code (if at all), and never verify business alignment. The result:

- Code that works but solves the wrong problem
- Architecture decisions made implicitly, re-litigated endlessly
- Tests that verify implementation, not requirements
- No traceability from "what was needed" to "what was built"

## The Solution: A Closed Loop

```
 PRD                  ADR                  TDD                  BDD
"What to build"      "Why this way"       "Build it right"     "Is it right?"

   │                    │                    │                    │
   │  User Stories      │  Tech choices      │  RED → GREEN       │  Given/When/Then
   │  Acceptance Crit   │  Trade-offs        │  → REFACTOR        │  Business alignment
   │  NFRs              │  Consequences      │  Unit-level        │  Feature-level
   │                    │                    │                    │
   └────────┬───────────┴────────┬───────────┴─────────┬──────────┘
            │                    │                     │
            └─── Forward Traceability (every artifact references its source) ───┘
            └─── Reverse Feedback (failures flow back to root cause) ───────────┘
```

## The Four Phases

| Phase | Skill | Iron Law |
|-------|-------|----------|
| **PRD** — Product Requirements Document | `@product-requirements-document` | No implementation without a written, reviewed, accepted PRD |
| **ADR** — Architecture Decision Records | `@architecture-decision-records` | No significant technical decision without a written ADR |
| **TDD** — Test-Driven Development | `@test-driven-development` | No production code without a failing test first |
| **BDD** — Behavior-Driven Development | `@behavior-driven-development` | No feature is complete until BDD scenarios pass |

## The Five Rules

1. **No Phase Skipping** — Every feature goes through all four phases
2. **No Phase Reordering** — PRD → ADR → TDD → BDD, always in that order
3. **Forward Traceability** — Every artifact references its upstream source
4. **Reverse Feedback** — Failures flow backward to root cause, not patched silently
5. **No Silent Changes** — Don't change code to pass tests; fix the right level

## Gate System

Each phase has a gate. You cannot proceed until it's satisfied:

```
                  GATE 1           GATE 2           GATE 3           GATE 4
                    ┆                ┆                ┆                ┆
  IDEA ────► PRD ACCEPTED ──► ADR ACCEPTED ──► TDD GREEN ──► BDD GREEN ──► DONE
```

## Installation

Copy the skill directories into your Claude Code skills folder:

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/axiom.git

# Copy skills to Claude Code
cp -r axiom/*/ ~/.claude/skills/
```

Or use them directly if your `.claude/skills/` is a symlink to this repo.

## Usage

### Option 1: Use the Unified Skill (Recommended)

Invoke `@full-development-cycle` at the start of any feature. One skill orchestrates the entire pipeline.

```
User: "I need to add SMS account recovery to the login flow"

Agent loads @full-development-cycle → checks for PRD → writes PRD if needed →
gets acceptance → writes ADRs → writes BDD scenarios → TDD implementation →
BDD verification → DONE
```

### Option 2: Use Individual Skills

For deep work in a specific phase:

```
@product-requirements-document   — Define what to build
@architecture-decision-records   — Decide how to build it
@test-driven-development         — Build it correctly
@behavior-driven-development     — Verify it's right
```

### Option 3: Use the Integration Protocol

`@development-methodology` provides the cross-phase rules, artifact ID system, and agent compliance checks.

## Quick Start: The Shortest Valid Path

For the smallest feature (~50 minutes total):

1. **PRD** (5 min) — One problem statement, one user story, one acceptance criterion, one quantified NFR
2. **ADR** (10 min) — One decision, two alternatives, honest consequences
3. **BDD** (10 min) — One scenario per acceptance criterion, see them fail
4. **TDD** (20 min) — RED → GREEN → REFACTOR for each unit
5. **BDD execution** (5 min) — All scenarios pass → DONE

## File Structure

```
axiom/
├── full-development-cycle/SKILL.md          # Unified entry point (recommended)
├── product-requirements-document/SKILL.md   # PRD phase
├── architecture-decision-records/SKILL.md   # ADR phase
├── test-driven-development/
│   ├── SKILL.md                             # TDD phase
│   └── testing-anti-patterns.md             # 5 common testing anti-patterns
├── behavior-driven-development/SKILL.md     # BDD phase
├── development-methodology/SKILL.md         # Integration protocol & rules
├── tdd-quality-review/SKILL.md              # TDD code review companion
└── README.md
```

## Artifact Traceability

All artifacts use a unified ID system for end-to-end traceability:

| Artifact | ID Format | Example |
|----------|-----------|---------|
| PRD User Story | `US-{category}-{number}` | `US-AUTH-001` |
| ADR | `ADR-{YYYYMMDD}-{sequence}` | `ADR-20260703-001` |
| BDD Scenario | `SC-{US-ID}-{sequence}` | `SC-US-AUTH-001-01` |
| TDD Test | `{module}/{function}.test.{ext}` | `auth/recovery.test.ts` |

## The Bottom Line

```
PRD + ADR + TDD + BDD = Engineering
Missing any one = Guessing

TDD PASS + BDD PASS = Feature DONE
TDD PASS + BDD FAIL = Wrong thing built correctly
TDD FAIL + BDD PASS = Right thing built wrong
TDD FAIL + BDD FAIL = Nothing works, back to TDD
```

The methodology is not bureaucratic. It's the minimum viable process for building software you can trust. Each phase exists because skipping it causes demonstrable, predictable failures.

**Follow the pipeline. Trust the pipeline. The pipeline exists because shortcuts don't work.**

---

## License

MIT

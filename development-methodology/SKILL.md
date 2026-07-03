---
name: development-methodology
description: The unified development methodology — PRD → ADR → TDD → BDD closed loop. Use as the entry point for any feature work. Ensures agents follow the complete pipeline.
---

# Development Methodology: The Closed Loop

## Overview

This is the master protocol that governs how features are built. Four phases, each with a dedicated skill. No phase is optional. No phase can be skipped. No phase can be reordered.

```
PRD ──────► ADR ──────► TDD ──────► BDD
(What)      (How/Why)   (Correct)    (Right)
   │           │            │           │
   │           │            │           └── Validates PRD acceptance criteria
   │           │            └── Ensures code is correct per ADR
   │           └── Records architecture decisions for PRD requirements
   └── Defines what to build and what success means

   ◄─────────── FEEDBACK LOOP ────────────►
   BDD failures → TDD fixes or ADR changes or PRD amendments
```

## Phase Gates

Each phase has a gate. You CANNOT proceed past a gate until all conditions are met.

```
                    GATE 1              GATE 2              GATE 3              GATE 4
                      ┆                   ┆                   ┆                   ┆
    IDEA ──────► PRD ACCEPTED ──► ADR ACCEPTED ──► TDD GREEN ──► BDD GREEN ──► DONE
                      ┆                   ┆                   ┆                   ┆
                 PRD reviewed      ADR reviewed        All unit tests      All BDD scenarios
                 by stakeholder    by engineer         pass                pass against
                 & product         & architect                             running system
```

## The Pipeline Rules

### Rule 1: No Phase Skipping
```
Requirement → PRD → ADR → TDD → BDD → DONE
     ✗          ✗     ✗     ✗     ✗
  Skip PRD?   Skip ADR?  Skip TDD?  Skip BDD?
  Building    No record  Untested   Unverified
  blind       of why     code       product
```

### Rule 2: No Phase Reordering
PRD before ADR before TDD before BDD. Always. This order exists for a reason:
- PRD first: You must know what to build before deciding how
- ADR second: You must know the architecture before writing code
- TDD third: You must write tests before implementation
- BDD fourth: You must verify behavior after implementation

### Rule 3: Forward Traceability
Every downstream artifact MUST reference its upstream source:

| Artifact | Must Reference |
|----------|---------------|
| ADR | PRD User Story ID(s) |
| TDD test file | ADR ID |
| BDD scenario | PRD Acceptance Criterion ID |

**Cannot trace an artifact upstream? It shouldn't exist.**

### Rule 4: Reverse Feedback
Failures flow backward through the chain:

```
BDD FAILURE
    ├── Code bug? → Back to TDD (write failing unit test, fix, re-run BDD)
    ├── Architecture wrong? → Back to ADR (amend or supersede, then fix code)
    └── Requirement wrong? → Back to PRD (amend, re-accept, cascade changes)

TDD FAILURE
    ├── Implementation bug? → Fix code (stay in TDD cycle)
    └── Architecture constraint impossible? → Back to ADR

ADR FAILURE (decision proves wrong)
    └── Back to ADR (new ADR superseding old one)

PRD FAILURE (requirement proves wrong)
    └── Back to PRD (amendment, re-review)
```

### Rule 5: No Silent Changes
- Don't change code to make BDD pass if the scenario is correct
- Don't change ADR without updating the PRD reference
- Don't add features not in the PRD (YAGNI enforced by the pipeline)
- Don't skip TDD because "BDD covers it" (different scope, different purpose)

## Artifact ID System

All artifacts use a unified ID system for traceability:

```
PRD:    US-{category}-{number}          Example: US-AUTH-001
ADR:    ADR-{YYYYMMDD}-{sequence}       Example: ADR-20260703-001
BDD:    SC-{US-ID}-{sequence}           Example: SC-US-AUTH-001-01
TDD:    {module}/{function}.test.{ext}  Example: auth/recovery.test.ts
                                       (references ADR-20260703-001 in header)
```

## File Structure Convention

```
project/
├── docs/
│   ├── prd/
│   │   ├── PRD-001-account-recovery.md     # Each PRD is a file
│   │   └── PRD-002-two-factor-auth.md
│   └── adr/
│       ├── README.md                        # Index of all ADRs
│       ├── ADR-20260703-001-use-postgresql.md
│       └── ADR-20260703-002-rest-api.md
├── src/
│   └── features/
│       └── account-recovery/
│           ├── recovery.service.ts
│           └── recovery.service.test.ts     # TDD tests reference ADR
├── tests/
│   └── bdd/
│       └── account-recovery.feature         # BDD scenarios reference PRD ACs
└── CLAUDE.md                                # Project context for agents
```

## TDD Test File Header Convention

Every TDD test file MUST include a header identifying its ADR and PRD:

```typescript
/**
 * Feature: SMS Account Recovery
 * PRD: US-RECOVERY-001 (PRD-001-account-recovery.md)
 * ADR: ADR-20260703-001 (PostgreSQL), ADR-20260703-002 (REST API)
 *
 * Test scope: Recovery service unit tests
 */
```

## BDD Feature File Header Convention

Every BDD feature file MUST include a header identifying its PRD:

```gherkin
# Feature: SMS Account Recovery
# PRD: PRD-001-account-recovery.md
# Acceptance Criteria: AC-US-RECOVERY-001 through AC-US-RECOVERY-005
```

## Agent Compliance Rules

When an agent is asked to implement a feature, it MUST:

1. **Check for PRD** — Is there an ACCEPTED PRD? No? Write one first. Do not write code.
2. **Check for ADR** — Are there ACCEPTED ADRs for the technical decisions? No? Write them first. Do not write code.
3. **Write BDD scenarios** — From PRD acceptance criteria. Before TDD. See them fail.
4. **Execute TDD** — RED → GREEN → REFACTOR for each unit. Reference ADR in test files.
5. **Execute BDD** — Run scenarios against the system. All must pass.
6. **Verify traceability** — Can every test and scenario be traced back to PRD?

**An agent that writes code before completing phases 1-4 is violating the methodology.**

## The Agent Self-Check Script

Before any agent claims "done," it must run this mental checklist:

```
□ I have read the ACCEPTED PRD for this feature
□ I have read all relevant ACCEPTED ADRs
□ I wrote BDD scenarios BEFORE implementing
□ I followed TDD cycle for EVERY unit of code
□ All TDD tests pass
□ All BDD scenarios pass
□ Every TDD test file references its ADR
□ Every BDD scenario references its PRD acceptance criterion
□ I did not skip any phase
□ I did not reorder any phase
□ Any failures during implementation were resolved through the correct feedback path
```

**Cannot check all boxes? The work is not done.**

## Red Flags — Methodology Violation

These are system-level violations that span multiple phases:

| Violation | What it means |
|-----------|---------------|
| Code exists without a PRD | Building without knowing what to build |
| PRD exists but no ADR | Architecture decisions are implicit (debt) |
| ADR exists but TDD tests don't reference it | ADR is documentation theater, not governance |
| TDD green but BDD not written | Code works but product correctness is unknown |
| BDD fails but "we'll fix it later" | Shipping known-broken product |
| BDD scenarios added after implementation | Testing what was built, not what was needed |
| Cross-references missing | Traceability broken; can't audit |
| "This feature is too small for the full pipeline" | Rationalization. Every feature benefits from clarity. |

## Skills Reference

Each phase has its own skill with detailed rules, examples, and anti-patterns:

| Phase | Skill |
|-------|-------|
| Define what to build | **@product-requirements-document** |
| Record architecture decisions | **@architecture-decision-records** |
| Ensure code correctness | **@test-driven-development** |
| Verify business alignment | **@behavior-driven-development** |

## Future: Unified Meta-Skill

The four individual skills can be invoked independently. For streamlined usage, a unified `full-development-cycle` meta-skill can be created that orchestrates all four phases in sequence, ensuring agents follow the complete pipeline without needing to invoke each skill separately.

This meta-skill would:
1. Invoke PRD skill → gate check
2. Invoke ADR skill → gate check
3. Invoke BDD skill (scenario writing) → gate check
4. Invoke TDD skill (implementation) → gate check
5. Invoke BDD skill (execution) → gate check
6. Verify traceability → DONE

## The Bottom Line

```
PRD + ADR + TDD + BDD = Engineering
Missing any one = Guessing
```

The methodology is not bureaucratic. It's the minimum viable process for building software you can trust. Each phase exists because skipping it causes demonstrable, predictable failures.

**Follow the pipeline. Trust the pipeline. The pipeline exists because shortcuts don't work.**

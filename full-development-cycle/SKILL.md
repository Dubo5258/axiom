---
name: full-development-cycle
description: The unified development methodology — use as the single entry point for any feature work. Orchestrates PRD → ADR → TDD → BDD in a strict closed loop. Agents must follow this pipeline for every feature, no exceptions.
---

# Full Development Cycle: PRD → ADR → TDD → BDD

## Overview

This is the unified development methodology. One skill. Four phases. Zero shortcuts.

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

**The Iron Law of Development:**

```
NO FEATURE SHALL BE BUILT WITHOUT COMPLETING ALL FOUR PHASES IN ORDER.

PRD first. ADR second. TDD third. BDD fourth.
Skip any phase → building blind.
Reorder phases → building on sand.
```

---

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

---

## Phase 1: PRD — Product Requirements Document

### Purpose

Define **what** to build, for whom, and why. Before anyone writes a single line of code.

### Iron Law

```
NO IMPLEMENTATION WITHOUT A WRITTEN, REVIEWED, ACCEPTED PRD
```

### Required Sections

Every PRD must contain these sections. No section is optional.

#### 1.1 Problem Statement

What user pain are we solving? Quantify it. Current state → Target state.

```markdown
## Problem Statement
Users who sign up with email/password cannot recover their account
if they lose access to their email. 12% of support tickets are
"can't log in" requests. Average resolution time: 3 days.

Current state: account recovery requires email access only.
Target state: users can set up SMS or TOTP backup recovery methods.
```

**Concrete, quantified, user-centric.** Not "Add 2FA because security is important."

#### 1.2 User Stories

Format: `US-{category}-{number}`. Every story: who + what + why + priority + scope.

```markdown
### US-RECOVERY-001
**As a** user who lost email access,
**I want** to recover my account using a pre-configured SMS number
**so that** I can regain access without waiting for support.

**Priority:** P0 (blocks 12% of support tickets)
**Scope:** MVP
```

#### 1.3 Acceptance Criteria

Per user story. Concrete, testable. Given/When/Then format. These directly become BDD scenarios.

```markdown
### AC-US-RECOVERY-001: SMS Recovery

1. Given a user with SMS recovery configured,
   When they click "Forgot Password" and enter their phone number,
   Then they receive a 6-digit verification code via SMS.

2. Given a user enters an incorrect code 3 times,
   When they attempt a 4th time,
   Then the recovery session is locked for 30 minutes.
```

**"works", "secure", "gracefully" are not testable. Rewrite them.**

#### 1.4 Non-Functional Requirements (NFRs)

Every NFR has a number. "Fast" means nothing. "p95 < 10 seconds" means something.

```markdown
- SMS delivery: p95 < 10 seconds
- Code entry page: load time < 2 seconds on 3G
- Rate limiting: max 5 SMS per phone number per hour
- Accessibility: WCAG 2.1 AA compliant
```

#### 1.5 Scope & Boundaries

What's IN (MVP), what's OUT (future), explicit non-goals.

#### 1.6 Success Metrics

How will we know this worked? Define before building.

```markdown
- Support tickets for "can't log in": reduce from 12% to <5% within 30 days
- SMS recovery success rate: >95%
- Average recovery time: reduce from 3 days to <5 minutes
```

### PRD Gate Checklist

Before marking PRD ACCEPTED:

- [ ] Problem statement is concrete and quantified
- [ ] Every user story has: who, what, why, priority, scope
- [ ] Every acceptance criterion is testable (can become a BDD scenario)
- [ ] Every NFR has a number
- [ ] Scope boundaries are explicit (what's IN, what's OUT)
- [ ] Success metrics are defined and measurable
- [ ] At least one other person has reviewed
- [ ] No implementation details (frameworks, databases, APIs — that's ADR's job)
- [ ] User story IDs follow format: US-{category}-{number}

**Cannot check all boxes? PRD is not ACCEPTED. Do not proceed to ADR.**

### PRD Red Flags

- User stories without acceptance criteria
- "Should," "could," "maybe" in requirements
- No priority labels (P0/P1/P2)
- NFRs without numbers
- "Fast," "secure," "intuitive," "robust" without quantification
- PRD written to justify a decision already made
- Solution described in PRD (that's ADR's job)
- Skipping review because "everyone agrees"

---

## Phase 2: ADR — Architecture Decision Records

### Purpose

Record **why** you chose this architecture, not just what you chose.

### Iron Law

```
NO SIGNIFICANT TECHNICAL DECISION WITHOUT A WRITTEN ADR
```

An undocumented decision will be second-guessed and re-litigated forever.

### ADR Structure

Every ADR must contain these sections. No section is optional.

#### 2.1 Title

Format: `ADR-{YYYYMMDD}-{sequence}: {decision summary}`

Example: `ADR-20260703-001: Use PostgreSQL for primary data store`

#### 2.2 Status

One of: `Proposed | Accepted | Deprecated | Superseded by ADR-XXX`

#### 2.3 Context

What problem are we solving? What constraints exist? Reference PRD user stories. Quantify everything.

```markdown
## Context

We need a primary data store for the account recovery feature
(PRD: US-RECOVERY-001, US-RECOVERY-002).

Requirements:
- Store user phone numbers and TOTP secrets securely
- Support high read volume (recovery codes verified on every login attempt)
- Team expertise is primarily in relational databases
- Must comply with SOC 2 data residency requirements

Constraints:
- Recovery codes have a 10-minute TTL (AC-US-RECOVERY-001)
- Must handle 10,000 verification attempts/minute at peak
- No dedicated DBA on the team
```

#### 2.4 Decision

Be specific. Name versions. Be so precise that someone could implement it without asking.

```markdown
## Decision

Use PostgreSQL 16.x on AWS RDS, single-AZ, db.t4g.medium.

- Encryption at rest via AWS KMS
- Encryption in transit via TLS 1.3
- Connection pooling via PgBouncer (sidecar)
- Migrations managed via Prisma Migrate
- Backup: automated daily snapshots with 30-day retention
```

**"Use Postgres" is not a decision. It's a habit.**

#### 2.5 Alternatives Considered

At least 2 alternatives with honest pros AND cons. This is the heart of the ADR.

```markdown
### Option A: PostgreSQL (selected)
- **Pros:** Team expertise, ACID compliance, SOC 2 compliant
- **Cons:** Vertical scaling limits, no native TTL
- **Risk:** Low

### Option B: DynamoDB
- **Pros:** Auto-scaling, native TTL, pay-per-request
- **Cons:** No team experience, vendor lock-in, harder ad-hoc queries
- **Risk:** Medium — learning curve would delay delivery by 2-3 sprints

### Option C: Redis (as primary store)
- **Pros:** Native TTL, extremely fast
- **Cons:** Not designed as durable primary store, data loss risk
- **Risk:** High — durability concerns conflict with security requirements
```

#### 2.6 Consequences

What becomes easier? What becomes harder? Concrete action items with owners.

```markdown
**Positive:**
- Team can start immediately with existing expertise
- ACID guarantees simplify recovery code verification logic

**Negative:**
- Must implement TTL cleanup in application layer (cron job)
- Vertical scaling ceiling: may need read replicas if traffic exceeds 50K/min

**Action items:**
- [ ] Set up RDS instance with encryption (Ops, Sprint 1)
- [ ] Implement TTL cleanup job (Backend, Sprint 2)
- [ ] Write runbook for RDS failover scenarios (Ops, Sprint 3)
```

### ADR Lifecycle

```
PROPOSED → ACCEPTED → ACTIVE → DEPRECATED or SUPERSEDED
```

- Never delete an ADR. It's a historical record.
- When a decision changes, supersede — don't delete.
- ADRs live in the project repo: `docs/adr/`
- ADRs go through the same PR process as code.

### ADR Gate Checklist

Before marking ADR ACCEPTED:

- [ ] Title follows format: ADR-{date}-{sequence}: {summary}
- [ ] Context references specific PRD user stories
- [ ] Constraints are quantified (numbers, not adjectives)
- [ ] Decision is specific enough to implement without asking
- [ ] At least 2 alternatives were seriously considered
- [ ] Each alternative has honest pros AND cons
- [ ] Consequences section is not empty and not exclusively positive
- [ ] Action items have owners and deadlines
- [ ] At least one other engineer has reviewed

**Cannot check all boxes? ADR is not ACCEPTED. Do not proceed to TDD.**

### ADR Red Flags

- Decision section is one sentence ("Use X")
- No alternatives listed
- Only listing the selected option's strengths and alternatives' weaknesses
- Skipping the consequences section
- No PRD reference (decision not traceable to a user need)
- "We'll figure out the details during implementation"
- ADR written after implementation (justifying, not deciding)

---

## Phase 3: TDD — Test-Driven Development

### Purpose

Ensure the code is **correct**. Write the test first. Watch it fail. Write minimal code to pass.

### Iron Law

```
NO PRODUCTION CODE WITHOUT A FAILING TEST FIRST
```

Write code before the test? Delete it. Start over. No exceptions.

### The TDD Cycle: RED → GREEN → REFACTOR

```
RED ──────────► GREEN ──────────► REFACTOR
Write failing   Minimal code      Clean up
test            to pass           (keep green)
```

Every cycle is non-negotiable. Every step is mandatory.

#### RED — Write a Failing Test

Write one minimal test showing what should happen. Clear name. Tests real behavior. One thing.

```typescript
test('retries failed operations 3 times', async () => {
  let attempts = 0;
  const operation = () => {
    attempts++;
    if (attempts < 3) throw new Error('fail');
    return 'success';
  };

  const result = await retryOperation(operation);

  expect(result).toBe('success');
  expect(attempts).toBe(3);
});
```

#### VERIFY RED — Watch It Fail (MANDATORY)

```bash
npm test path/to/test.test.ts
```

Confirm:
- Test fails (not errors)
- Failure message is expected
- Fails because feature missing (not typos)

**Test passes?** You're testing existing behavior. Fix test.
**Test errors?** Fix error, re-run until it fails correctly.

#### GREEN — Minimal Code

Write the simplest code to pass the test. Don't add features. Don't refactor other code. Just enough to pass.

#### VERIFY GREEN — Watch It Pass (MANDATORY)

```bash
npm test path/to/test.test.ts
```

Confirm:
- Test passes
- Other tests still pass
- Output pristine (no errors, warnings)

#### REFACTOR — Clean Up

After green only: remove duplication, improve names, extract helpers. Keep tests green. Don't add behavior.

### Test File Header Convention

Every TDD test file MUST include a header:

```typescript
/**
 * Feature: SMS Account Recovery
 * PRD: US-RECOVERY-001 (PRD-001-account-recovery.md)
 * ADR: ADR-20260703-001 (PostgreSQL), ADR-20260703-002 (REST API)
 *
 * Test scope: Recovery service unit tests
 */
```

### TDD Gate Checklist

- [ ] Every new function/method has a test
- [ ] Watched each test fail before implementing
- [ ] Each test failed for expected reason (feature missing, not typo)
- [ ] Wrote minimal code to pass each test
- [ ] All tests pass
- [ ] Output pristine (no errors, warnings)
- [ ] Tests use real code (mocks only if unavoidable)
- [ ] Edge cases and errors covered
- [ ] Every test file references its ADR

**Cannot check all boxes? You skipped TDD. Start over.**

### TDD Rationalizations — REJECT THEM ALL

| Excuse | Reality |
|--------|---------|
| "Too simple to test" | Simple code breaks. Test takes 30 seconds. |
| "I'll test after" | Tests passing immediately prove nothing. |
| "Already manually tested" | Ad-hoc ≠ systematic. No record, can't re-run. |
| "Deleting X hours is wasteful" | Sunk cost fallacy. Keeping unverified code is debt. |
| "Keep as reference, write tests first" | You'll adapt it. That's testing after. Delete means delete. |
| "Need to explore first" | Fine. Throw away exploration, start with TDD. |
| "Test hard = design unclear" | Listen to test. Hard to test = hard to use. |
| "TDD will slow me down" | TDD faster than debugging. Pragmatic = test-first. |

### TDD Red Flags — STOP and Start Over

- Code before test
- Test after implementation
- Test passes immediately
- Can't explain why test failed
- Rationalizing "just this once"
- "I already manually tested it"
- "Keep as reference" or "adapt existing code"

**All of these mean: Delete code. Start over with TDD.**

---

## Phase 4: BDD — Behavior-Driven Development

### Purpose

Verify that the system behaves as the business expects. The final gate.

### Iron Law

```
NO FEATURE IS COMPLETE UNTIL BDD SCENARIOS PASS AGAINST THE RUNNING SYSTEM
```

TDD proves the code works. BDD proves the product is RIGHT. Both are required.

### BDD vs TDD: Division of Labor

| Aspect | TDD | BDD |
|--------|-----|-----|
| **Scope** | Unit/component level | Feature/acceptance level |
| **Speed** | Milliseconds | Seconds to minutes |
| **Fail means** | Code has a bug | Product doesn't meet requirements |
| **Format** | Test framework (Jest, pytest) | Gherkin (Cucumber, SpecFlow) |
| **Traces to** | ADR (architecture decisions) | PRD (acceptance criteria) |

### BDD Scenario Structure

Every scenario uses Given/When/Then. Scenario ID: `SC-{US-ID}-{sequence}`

```gherkin
Feature: SMS Account Recovery

  As a user who lost email access
  I want to recover my account using SMS
  So that I can regain access without waiting for support

  Scenario: SC-US-RECOVERY-001-01: Successful SMS recovery
    Given a user "alice@example.com" with phone "+15551234567"
      And SMS recovery is configured for this account
    When the user requests password recovery for "+15551234567"
    Then an SMS with a 6-digit code is sent to "+15551234567"
      And the user is shown the code entry page

  Scenario: SC-US-RECOVERY-001-02: Correct code resets password
    Given a recovery session is active for "+15551234567"
      And the valid verification code is "482916"
    When the user enters the code "482916"
    Then the user is prompted to enter a new password
      And the new password must be at least 12 characters
```

Each scenario: ONE behavior, traceable to a specific AC, independently executable.

### Critical Rule: BDD BEFORE TDD Implementation

```
PRD ACCEPTED
    ↓
Write BDD scenarios (before TDD implementation)
    ↓
BDD scenarios FAIL (RED) — feature doesn't exist yet
    ↓
TDD cycle: RED → GREEN → REFACTOR (implement the feature)
    ↓
BDD scenarios PASS (GREEN) — feature meets acceptance criteria
    ↓
Feature DONE
```

If you write BDD after implementation:
- You write scenarios that match what you built, not what was required
- You never see BDD fail for the right reason (feature missing)
- Your scenarios are biased by your implementation choices

### Implementation Patterns

**Pattern 1: Integration BDD (API level)** — Preferred. Fast. Reliable.

```typescript
describe('Feature: SMS Account Recovery', () => {
  describe('Scenario: SC-US-RECOVERY-001-01', () => {
    it('sends SMS code and shows code entry page', async () => {
      // Given
      const user = await createUser({ email: 'alice@example.com' });
      await configureSmsRecovery(user.id, '+15551234567');

      // When
      const response = await request(app)
        .post('/api/auth/recovery/request')
        .send({ phone: '+15551234567' });

      // Then
      expect(response.status).toBe(200);
      expect(response.body.nextStep).toBe('enter-code');
      expect(smsProvider.sentMessages[0].to).toBe('+15551234567');
    });
  });
});
```

**Pattern 2: E2E BDD (UI level)** — Use sparingly, only for critical user journeys.

### BDD Feature File Header

```gherkin
# Feature: SMS Account Recovery
# PRD: PRD-001-account-recovery.md
# Acceptance Criteria: AC-US-RECOVERY-001 through AC-US-RECOVERY-005
```

### When BDD Fails — The Feedback Protocol

```
BDD test fails
    │
    ├── Implementation bug? → Go back to TDD. Write failing unit test. Fix. Re-run BDD.
    │
    ├── PRD acceptance criterion was wrong? → Propose PRD amendment. Get re-acceptance.
    │   Then update BDD scenarios. Then implement (TDD).
    │
    ├── ADR decision was wrong? → Propose ADR amendment or new ADR superseding old one.
    │   Then adjust implementation (TDD). Then re-run BDD.
    │
    └── Scenario itself is wrong (testing wrong thing)?
        → ONLY fix scenario if it genuinely misinterprets the PRD.
        → NEVER fix scenario to match broken code.
```

**NEVER "fix" BDD by changing the scenario to match broken behavior.**

### BDD Gate Checklist

- [ ] Every PRD acceptance criterion has at least one BDD scenario
- [ ] Every scenario ID maps to exactly one PRD acceptance criterion
- [ ] Every scenario uses Given/When/Then format
- [ ] Every scenario tests ONE behavior
- [ ] BDD scenarios were written BEFORE TDD implementation
- [ ] All BDD scenarios pass against the running system
- [ ] BDD failures during development triggered TDD fixes, not scenario changes
- [ ] Scenarios cover happy path AND error/edge cases
- [ ] Non-functional requirements have measurable BDD assertions

**Cannot check all boxes? Feature is not DONE.**

### BDD Rationalizations

| Excuse | Reality |
|--------|---------|
| "Unit tests already cover this" | Unit tests prove code correctness. BDD proves business alignment. Different things. |
| "We don't have time for BDD" | You don't have time to skip it. Users finding bugs is the most expensive QA. |
| "We'll manually test the acceptance criteria" | Manual testing doesn't scale. It doesn't repeat. It doesn't prevent regression. |
| "It's the same as TDD but slower" | TDD is developer-facing. BDD is stakeholder-facing. Both are necessary. |
| "We'll write BDD after we ship" | You're shipping without verifying business requirements. That's experimenting on users. |

### BDD Red Flags

- Feature marked "done" but BDD scenarios don't exist
- BDD scenarios written after implementation completes
- Failing BDD is "fixed" by changing the scenario to match broken code
- Scenario names with "and" (testing multiple behaviors)
- Scenarios without traceable PRD acceptance criterion
- No error/edge case scenarios (only happy path)

---

## The Five Pipeline Rules

### Rule 1: No Phase Skipping

```
Requirement → PRD → ADR → TDD → BDD → DONE
     ✗          ✗     ✗     ✗     ✗
  Skip PRD?   Skip ADR?  Skip TDD?  Skip BDD?
  Building    No record  Untested   Unverified
  blind       of why     code       product
```

### Rule 2: No Phase Reordering

PRD before ADR before TDD before BDD. Always.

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

Failures flow backward through the chain to the correct root cause. Never fix a downstream failure by patching the wrong level.

### Rule 5: No Silent Changes

- Don't change code to make BDD pass if the scenario is correct
- Don't change ADR without updating the PRD reference
- Don't add features not in the PRD (YAGNI enforced by the pipeline)
- Don't skip TDD because "BDD covers it" (different scope, different purpose)

---

## Unified Artifact ID System

```
PRD:    US-{category}-{number}          Example: US-AUTH-001
ADR:    ADR-{YYYYMMDD}-{sequence}       Example: ADR-20260703-001
BDD:    SC-{US-ID}-{sequence}           Example: SC-US-AUTH-001-01
TDD:    {module}/{function}.test.{ext}  Example: auth/recovery.test.ts
                                        (references ADR in file header)
```

---

## Project File Structure

```
project/
├── docs/
│   ├── prd/
│   │   └── PRD-001-account-recovery.md
│   └── adr/
│       ├── README.md
│       ├── ADR-20260703-001-use-postgresql.md
│       └── ADR-20260703-002-rest-api.md
├── src/
│   └── features/
│       └── account-recovery/
│           ├── recovery.service.ts
│           └── recovery.service.test.ts
├── tests/
│   └── bdd/
│       └── account-recovery.feature
└── CLAUDE.md
```

---

## Agent Compliance Protocol

When asked to implement a feature, you MUST execute these steps in order:

```
STEP 1: CHECK FOR PRD
├── ACCEPTED PRD exists? → Continue to Step 2
├── DRAFT PRD exists? → Get it reviewed and accepted first
└── No PRD exists? → Write one. Get it accepted. Do not write code.

STEP 2: CHECK FOR ADR
├── ACCEPTED ADRs cover all technical decisions? → Continue to Step 3
├── ADRs exist but are insufficient? → Write additional ADRs. Get them accepted.
└── No ADRs exist? → Write them. Get them accepted. Do not write code.

STEP 3: WRITE BDD SCENARIOS
├── For every PRD acceptance criterion → write at least one BDD scenario
├── See scenarios FAIL (feature doesn't exist)
└── Scenarios reference PRD ACs → Continue to Step 4

STEP 4: EXECUTE TDD
├── RED: Write failing unit test
├── Verify RED: Watch it fail for the right reason
├── GREEN: Write minimal code to pass
├── Verify GREEN: Watch it pass, all other tests still pass
├── REFACTOR: Clean up, keep green
└── Repeat for each unit → All tests pass → Continue to Step 5

STEP 5: EXECUTE BDD
├── Run BDD scenarios against running system
├── All pass? → Continue to Step 6
└── Any fail? → Diagnose root cause → Fix at correct level → Re-run

STEP 6: VERIFY TRACEABILITY
├── Every BDD scenario → traces to a PRD acceptance criterion
├── Every TDD test file → references its ADR
├── Every ADR → references PRD user stories
└── All artifacts present and linked → DONE
```

**An agent that writes code before completing Steps 1-4 is violating the methodology.**

---

## Agent Self-Check (Must Complete Before Claiming "Done")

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
□ No code exists without a traceable reason for existing
```

**Cannot check all boxes? The work is not done.**

---

## Methodology Red Flags — System-Level Violations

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
| "We need to move fast" | Moving fast without direction is running in circles. |
| "The requirements are obvious" | If they're obvious, writing them down takes 5 minutes. |

---

## Common Rationalizations — And Why They're Wrong

| Excuse | Reality |
|--------|---------|
| "This is too small for a PRD" | Every change serves a user. Define who and why. A 5-minute PRD saves hours. |
| "We'll document the architecture later" | By "later" you've forgotten why you chose it. Write ADR during the decision. |
| "I'll write tests after" | Tests passing immediately prove nothing. You never saw them catch a bug. |
| "BDD is just for big features" | Every feature has acceptance criteria. Verify them. |
| "We need to move fast" | 15-minute PRD + 15-minute ADR + TDD + BDD = faster than debugging in production. |
| "The stakeholder explained it to me" | Verbal requirements decay. Write them down and get confirmation. |
| "It's just a small change" | Small changes cause big bugs. The pipeline scales down — a one-paragraph PRD is still a PRD. |
| "We'll add BDD later" | You're shipping without verifying business requirements. |
| "TDD is dogmatic, I'm being pragmatic" | TDD IS pragmatic: finds bugs before commit, prevents regressions, documents behavior, enables refactoring. |

---

## When Stuck — Quick Reference

| Phase | Problem | Solution |
|-------|---------|----------|
| PRD | Can't define the problem | Talk to users. Don't assume. |
| PRD | Stakeholders disagree | Facilitate, don't arbitrate. Get them in a room. |
| PRD | Can't write testable AC | The requirement is too vague. Push back. |
| PRD | PRD keeps growing | Split into MVP PRD + future PRDs. |
| ADR | Can't think of alternatives | You haven't researched enough. |
| ADR | All alternatives seem equal | Your criteria aren't specific enough. Revisit PRD constraints. |
| ADR | Decision feels premature | It's not. Decide now, supersede later if wrong. |
| TDD | Don't know how to test | Write wished-for API first. Write assertion first. |
| TDD | Test too complicated | Design too complicated. Simplify interface. |
| TDD | Must mock everything | Code too coupled. Use dependency injection. |
| BDD | Can't write Given/When/Then | The requirement isn't clear. Go back to PRD. |
| BDD | Scenario keeps growing | You're testing multiple behaviors. Split it. |
| BDD | Too many scenarios needed | PRD acceptance criteria might be too granular. Review. |
| BDD | BDD scenarios slow to run | Prefer API-level integration. Reserve E2E for critical paths. |

---

## Individual Skills Reference

For deep dives into each phase, the individual skills are available:

| Phase | Skill |
|-------|-------|
| Define what to build | **@product-requirements-document** |
| Record architecture decisions | **@architecture-decision-records** |
| Ensure code correctness | **@test-driven-development** |
| Verify business alignment | **@behavior-driven-development** |

When in doubt about a phase-specific rule, consult the individual skill. They contain additional examples, anti-patterns, and detailed decision trees.

---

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

## Quick Start — The Shortest Valid Path

For the smallest feature, here's the minimum:

1. **PRD** (5 min): One paragraph problem statement. One user story. One acceptance criterion. One NFR. Scope: MVP only.
2. **ADR** (10 min): One decision. Two alternatives. Honest consequences.
3. **BDD scenarios** (10 min): One scenario per AC. Given/When/Then. See them fail.
4. **TDD** (20 min): RED → GREEN → REFACTOR for each unit.
5. **BDD execution** (5 min): Run scenarios. All pass? Done.

**Minimum time: ~50 minutes. Saved rework: hours to days.**

The pipeline scales. Small feature = small artifacts. But no phase is ever zero.

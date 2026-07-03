---
name: behavior-driven-development
description: Use when verifying that implemented features meet business expectations — before claiming work is complete, before PR merge, before release
---

# Behavior-Driven Development (BDD)

## Overview

BDD verifies that the system behaves as the business expects. It's the final gate: PRD defines what to build, ADR defines how to build it, TDD ensures the code is correct — BDD proves the product is RIGHT.

**Core principle:** Unit tests prove the code works. Behavior tests prove the product works. Both are required. Neither is optional.

**Code that passes TDD but fails BDD is broken code, no matter how clean the implementation.**

## When to Use

**Always:**
- For every PRD acceptance criterion — write at least one BDD scenario
- Before claiming a feature is "done"
- Before merging a PR that changes user-visible behavior
- Before release/deploy
- When a bug is found in production (write BDD first, then TDD fix)

**Exceptions (ask your human partner):**
- Internal refactoring with zero behavior change (existing BDD covers it)
- Infrastructure changes with no user-facing impact
- Changes covered exhaustively by existing BDD scenarios

Thinking "the unit tests cover this"? Unit tests prove the code does what you programmed it to do. BDD proves the code does what the USER needs. These are different things.

## The Iron Law

```
NO FEATURE IS COMPLETE UNTIL BDD SCENARIOS PASS AGAINST THE RUNNING SYSTEM
```

TDD green? Necessary but not sufficient. BDD green? Feature is done.

**No exceptions:**
- Don't merge without BDD passing
- Don't release without BDD passing
- Don't claim "done" without BDD passing
- BDD failures are bugs, regardless of TDD test status

## BDD Scenario Structure

Every scenario follows Given/When/Then. This is non-negotiable.

### The Template

```gherkin
Feature: {PRD user story summary}

  As a {user type}
  I want {goal}
  So that {benefit}

  Scenario: {SC-ID}: {specific situation}
    Given {precondition — the world is in this state}
    When {action — the user does something}
    Then {outcome — the system responds correctly}
```

### Scenario ID Format

`SC-{US-ID}-{sequence}` — e.g., `SC-US-RECOVERY-001-01`

Every scenario MUST trace back to exactly one PRD acceptance criterion.

<Good>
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

  Scenario: SC-US-RECOVERY-001-03: Incorrect code shows error
    Given a recovery session is active for "+15551234567"
      And the valid verification code is "482916"
    When the user enters the code "000000"
    Then the user sees "Incorrect verification code"
      And the code input field is cleared
      And the remaining attempts counter shows "2"

  Scenario: SC-US-RECOVERY-001-04: Three failures lock session
    Given a recovery session is active for "+15551234567"
      And the user has already failed 2 attempts
    When the user enters an incorrect code a 3rd time
    Then the session is locked for 30 minutes
      And the user sees "Too many attempts. Try again in 30 minutes."
      And no further SMS codes are sent for this session

  Scenario: SC-US-RECOVERY-001-05: Expired code rejected
    Given a recovery session has an unexpired code "482916"
    When 10 minutes and 1 second have elapsed
      And the user enters the code "482916"
    Then the user sees "Code has expired. Request a new one."
```

Each scenario: ONE behavior, traceable to a specific AC, independently executable.

</Good>

<Bad>
```gherkin
Feature: Recovery

  Scenario: Recovery works
    Given the user exists
    When they recover
    Then it should work

  Scenario: Test all error cases
    Given various states
    When errors happen
    Then appropriate messages are shown
```
Vague, not traceable, not testable, multiple behaviors per scenario
</Bad>

## BDD vs TDD: The Division of Labor

| Aspect | TDD | BDD |
|--------|-----|-----|
| **Scope** | Unit/component level | Feature/acceptance level |
| **Who writes** | Developer (during implementation) | Developer + QA + Product |
| **Tests** | Functions, methods, modules | User journeys, API contracts, UI behavior |
| **Speed** | Milliseconds | Seconds to minutes |
| **Fail means** | Code has a bug | Product doesn't meet requirements |
| **Format** | Test framework (Jest, pytest, etc.) | Gherkin (Cucumber, SpecFlow, Behave, etc.) |
| **Traces to** | ADR (architecture decisions) | PRD (acceptance criteria) |

**TDD ensures the code is correct. BDD ensures the correct code was built.**

## The BDD Development Flow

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

**Critical rule:** Write BDD scenarios BEFORE TDD implementation. Not after. BDD scenarios define the target. TDD is how you reach it.

### Why BDD Before TDD?

If you write BDD after implementation:
- You write scenarios that match what you built, not what was required
- You never see BDD fail for the right reason (feature missing)
- Your scenarios are biased by your implementation choices
- You verify what you built, not what was needed

**BDD-first proves the scenarios actually test the requirements.**

## Implementation Patterns

### Pattern 1: Integration BDD (API level)

Test through the API. Fast. Reliable. Preferred.

```typescript
// BDD scenario implemented as integration test
describe('Feature: SMS Account Recovery', () => {
  describe('Scenario: SC-US-RECOVERY-001-01: Successful SMS recovery', () => {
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
      expect(smsProvider.sentMessages).toHaveLength(1);
      expect(smsProvider.sentMessages[0].to).toBe('+15551234567');
      expect(smsProvider.sentMessages[0].body).toMatch(/\d{6}/);
    });
  });
});
```

### Pattern 2: End-to-End BDD (UI level)

Test through the real UI. Slower. Use sparingly — only for critical user journeys.

```gherkin
# Using Playwright + Cucumber
Scenario: SC-US-RECOVERY-001-E2E: Full recovery journey
  Given the browser is at "/login"
  When the user clicks "Forgot Password"
    And the user enters phone "+15551234567"
    And the user clicks "Send Code"
  Then the code entry page is displayed
  When the user enters the code from the SMS
  Then the new password page is displayed
  When the user enters "NewP@ssword123!"
    And the user clicks "Reset Password"
  Then the user is redirected to "/login"
    And the user sees "Password reset successful"
```

### Which Pattern When?

| Situation | Pattern |
|-----------|---------|
| API feature | Integration BDD (API level) |
| UI-only feature (no API) | E2E BDD (UI level) |
| Critical user journey | Both (API + E2E) |
| Non-functional requirement | Integration (API level) with assertions on timing/size |
| Third-party integration | Contract BDD (mock the third party, test your side of the contract) |

## The BDD Gate System

```
┌──────────────────────────────────────────────────┐
│                    BDD GATE                       │
│                                                   │
│  All scenarios pass? ──► MERGE / RELEASE          │
│  Any scenario fails? ──► BLOCKED                  │
│                                                   │
│  BDD failures require:                            │
│    1. Identify: Is it a code bug or PRD gap?     │
│    2. Code bug → TDD fix → re-run BDD             │
│    3. PRD gap → PRD amendment → ADR (if needed)  │
│       → TDD → re-run BDD                          │
│                                                   │
│  NEVER "fix" BDD by changing the scenario         │
│  to match broken behavior.                        │
└──────────────────────────────────────────────────┘
```

### When BDD Fails

**Step 1: Diagnose**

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

**Step 2: Fix with discipline**

```
BDD failure → root cause → fix at correct level → re-run BDD
                                ↑
                      NEVER skip levels
```

## BDD Review Gate

Before claiming feature complete:

- [ ] Every PRD acceptance criterion has at least one BDD scenario
- [ ] Every scenario ID maps to exactly one PRD acceptance criterion
- [ ] Every scenario uses Given/When/Then format
- [ ] Every scenario tests ONE behavior ("and" in scenario name is a red flag)
- [ ] BDD scenarios were written BEFORE TDD implementation
- [ ] All BDD scenarios pass against the running system
- [ ] BDD failures during development triggered TDD fixes, not scenario changes
- [ ] Scenarios cover happy path AND error/edge cases
- [ ] Non-functional requirements have measurable BDD assertions
- [ ] No scenario duplicates a TDD unit test (different scope)

Can't check all boxes? Feature is not DONE.

## Common Rationalizations

| Excuse | Reality |
|--------|---------|
| "Unit tests already cover this" | Unit tests prove code correctness. BDD proves business alignment. Different things. |
| "We don't have time for BDD" | You don't have time to skip it. BDD catches the bugs users would find. Users finding bugs is the most expensive QA. |
| "We'll manually test the acceptance criteria" | Manual testing doesn't scale. It doesn't repeat. It doesn't prevent regression. BDD automates it. |
| "BDD scenarios are just integration tests" | BDD scenarios are in business language. Integration tests are in code language. BDD bridges the gap. |
| "It's the same as TDD but slower" | TDD is developer-facing. BDD is stakeholder-facing. Both are necessary. Neither replaces the other. |
| "We'll write BDD after we ship" | You're shipping without verifying business requirements. That's not shipping — that's experimenting on users. |
| "The scenarios will change anyway" | Yes. And when PRD changes, BDD changes first. That's the point. BDD is change-friendly, not change-avoidant. |

## Red Flags — STOP and Fix

- Feature marked "done" but BDD scenarios don't exist
- BDD scenarios written after implementation completes
- Scenarios pass but acceptance criteria are unmet (scenarios are wrong)
- Failing BDD is "fixed" by changing the scenario to match broken code
- Scenario names with "and" (testing multiple behaviors)
- Scenarios that describe implementation ("Given the Redux store has...")
- Scenarios without traceable PRD acceptance criterion
- No error/edge case scenarios (only happy path)
- Skipping BDD because "this feature is small"
- "BDD is just for the big features"

**All of these mean: You're shipping on hope. Fix it.**

## When Stuck

| Problem | Solution |
|---------|----------|
| Can't write Given/When/Then | The requirement isn't clear. Go back to PRD. |
| Scenario keeps growing | You're testing multiple behaviors. Split it. |
| Too many scenarios needed | PRD acceptance criteria might be too granular. Review with product. |
| BDD scenarios slow to run | Prefer API-level integration. Reserve full E2E for critical paths. |
| Can't automate a scenario | Question whether it's testable. If manual-only, document the manual process AND track how often it catches bugs. |
| Stakeholders don't read Gherkin | It's still valuable. The structure forces clarity. But consider generating readable reports. |

## Relationship to Other Skills

```
PRD ──► ADR ──► TDD ──► BDD (this)
  │                        │
  │                        ├── validates PRD acceptance criteria
  │                        ├── verifies TDD output meets business needs
  │                        ├── closes the loop: is the product right?
  │                        └── failures feed back to PRD/ADR/TDD
  └──────────────────────────── BDD scenarios trace to PRD acceptance criteria
```

- **BDD depends on PRD** — every scenario traces back to an acceptance criterion; no PRD, no BDD
- **BDD validates TDD output** — TDD proves the code works; BDD proves the right code was written
- **BDD closes the loop** — BDD failures can trigger PRD amendments, ADR revisions, or TDD fixes
- **@product-requirements-document** — BDD scenarios are executable acceptance criteria from the PRD
- **@test-driven-development** — TDD builds the code; BDD verifies the product; both are required
- **@architecture-decision-records** — ADR decisions constrain how BDD scenarios are implemented (e.g., API-level vs E2E)

## The Bottom Line

```
TDD PASS + BDD PASS = Feature DONE
TDD PASS + BDD FAIL = Wrong thing built correctly
TDD FAIL + BDD PASS = Right thing built wrong (rare — BDD usually catches this too)
TDD FAIL + BDD FAIL = Nothing works, back to TDD
```

**BDD is the proof that engineering delivered what the business asked for.**

Without BDD, you have clean code and no idea if it's the right code.

Without BDD-traceable-to-PRD, you have passing tests and no idea if they test the right behavior.

BDD is not optional. It's the difference between "the code works" and "the product is ready."

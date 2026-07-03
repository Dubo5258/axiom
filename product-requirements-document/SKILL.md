---
name: product-requirements-document
description: Use when starting any new feature, product, or significant change — before any architecture or implementation work begins
---

# Product Requirements Document (PRD)

## Overview

Define what to build, for whom, and why — before anyone writes a single line of code.

**Core principle:** If you can't articulate what success looks like, you can't build it. PRD is the anchor that every downstream artifact (ADR, TDD tests, BDD scenarios) traces back to.

**Code without a PRD is guessing. Guessing is not engineering.**

## When to Use

**Always:**
- New features (any size — a one-line change still serves a user need)
- Product changes that affect user behavior
- Breaking changes to APIs or interfaces
- Any work that will take more than 1 hour

**Exceptions (ask your human partner):**
- Pure refactoring (behavior unchanged, covered by existing PRD)
- Emergency hotfixes (write a retroactive one-sentence PRD after)
- Configuration/deployment-only changes

Thinking "this is too small for a PRD"? Stop. Every change serves someone. Define who and why.

## The Iron Law

```
NO IMPLEMENTATION WITHOUT A WRITTEN, REVIEWED, ACCEPTED PRD
```

Code written without a PRD has no definition of "done". You're building blind.

**No exceptions:**
- Don't "rough out" code while the PRD is in progress
- Don't skip PRD because the stakeholder "told you verbally"
- Don't write a PRD that just rubber-stamps what you already want to build
- Verbal requirements don't count. Write it down.

PRD first. Always.

## PRD Structure

Every PRD must contain these sections. No section is optional.

### 1. Problem Statement
What user pain are we solving? What's the current state, and why is it unacceptable?

<Good>
```markdown
## Problem Statement
Users who sign up with email/password cannot recover their account
if they lose access to their email. 12% of support tickets are
"can't log in" requests. Average resolution time: 3 days.

Current state: account recovery requires email access only.
Target state: users can set up SMS or TOTP backup recovery methods.
```
Concrete, quantified, user-centric
</Good>

<Bad>
```markdown
## Problem
Add 2FA because security is important.
```
Vague, no quantification, no user story
</Bad>

### 2. User Stories

Each story: who, what, why. Use the standard template.

Format: `As a <user type>, I want <goal> so that <reason>`

<Good>
```markdown
## User Stories

### US-RECOVERY-001
**As a** user who lost email access,
**I want** to recover my account using a pre-configured SMS number
**so that** I can regain access without waiting for support.

**Priority:** P0 (blocks 12% of support tickets)
**Scope:** MVP

### US-RECOVERY-002
**As a** security-conscious user,
**I want** to set up TOTP as a recovery method
**so that** I can use an authenticator app instead of SMS.

**Priority:** P1
**Scope:** V2
```
Every story has ID, priority, and scope
</Bad>

<Bad>
```markdown
## User Stories
- Add account recovery
- Add 2FA
- Make login better
```
No structure, no priority, not testable
</Bad>

### 3. Acceptance Criteria

Per user story: concrete, testable conditions. These directly become BDD scenarios.

<Good>
```markdown
## Acceptance Criteria

### AC-US-RECOVERY-001: SMS Recovery

1. Given a user with SMS recovery configured,
   When they click "Forgot Password" and enter their phone number,
   Then they receive a 6-digit verification code via SMS.

2. Given a user has received a verification code,
   When they enter the correct code within 10 minutes,
   Then they are prompted to set a new password.

3. Given a user enters an incorrect code 3 times,
   When they attempt a 4th time,
   Then the recovery session is locked for 30 minutes.

4. Given a user without SMS recovery configured,
   When they attempt SMS recovery,
   Then they are directed to email-based recovery.
```
Concrete, testable, Given/When/Then format
</Bad>

<Bad>
```markdown
## Acceptance Criteria
- SMS recovery works
- Code verification is secure
- Handle errors gracefully
```
Not testable. "works", "secure", "gracefully" are opinions.
</Bad>

### 4. Non-Functional Requirements (NFRs)

Performance, security, accessibility, scalability. Quantify everything.

<Good>
```markdown
## Non-Functional Requirements

- SMS delivery: p95 < 10 seconds
- Code entry page: load time < 2 seconds on 3G
- Rate limiting: max 5 SMS per phone number per hour
- Accessibility: WCAG 2.1 AA compliant
- Session lock duration: 30 minutes after 3 failed attempts
```
Every NFR has a number
</Good>

<Bad>
```markdown
## Non-Functional Requirements
- Should be fast
- Must be secure
- Accessible to everyone
```
Unmeasurable. "Fast" means nothing.
</Bad>

### 5. Scope & Boundaries

What's IN scope (MVP), what's OUT (future), and explicit non-goals.

<Good>
```markdown
## Scope

**MVP (this PRD):**
- SMS recovery setup during onboarding
- SMS recovery flow on login
- Rate limiting and lockout

**Out of scope (future PRD):**
- TOTP authenticator app recovery
- Security key (WebAuthn) recovery
- Admin-initiated account recovery

**Explicit non-goals:**
- Replacing email-based recovery (augmenting, not replacing)
- Changing the login flow for users who don't opt in
```
</Good>

### 6. Success Metrics

How will we know this worked? Define before building.

```markdown
## Success Metrics
- Support tickets for "can't log in": reduce from 12% to <5% within 30 days
- SMS recovery success rate: >95%
- Average recovery time: reduce from 3 days to <5 minutes
- User satisfaction with recovery flow: CSAT >4.0/5
```

## The PRD Lifecycle

```
DRAFT → REVIEW → ACCEPTED → (ADR + TDD + BDD) → DONE
  ↑                                      ↓
  └──────── FEEDBACK LOOP ──────────────┘
```

### DRAFT
Write the PRD. Start with the problem, not the solution. Don't think about implementation.

### REVIEW
Stakeholder review. Product, engineering, design. Challenge every user story: "Is this really the problem?" Challenge every acceptance criterion: "How would we test this?"

**A PRD that hasn't been reviewed by at least one other person is DRAFT, not ACCEPTED.**

### ACCEPTED
PRD is locked. No more changes without a new version. Now — and only now — can ADR and implementation begin.

### FEEDBACK LOOP
During implementation (TDD) or acceptance testing (BDD), if you discover:
- Missing requirements → Propose PRD amendment, don't just add code
- Impossible requirements → Raise to PRD author, don't silently descope
- Contradictory requirements → Flag and resolve before continuing

**PRD changes during implementation require explicit re-acceptance.**

## Handoff to Downstream Skills

When PRD status is ACCEPTED, hand off to:

| Artifact | Consumed By | Mapping |
|----------|-------------|---------|
| User Story IDs | ADR, BDD | ADR references which stories it serves; BDD scenarios trace back to story IDs |
| Acceptance Criteria | BDD | Each AC becomes one or more BDD scenarios (Given/When/Then) |
| NFRs | ADR | Architecture decisions must satisfy performance/security/etc. constraints |
| Scope boundaries | ADR | ADR decisions respect MVP scope; don't over-engineer for "future" |

**Protocol rule:** Every BDD scenario MUST trace to a PRD acceptance criterion. Every ADR MUST reference the user stories it serves. If you can't trace an artifact back to the PRD, either the artifact is unnecessary or the PRD is incomplete.

## Common Rationalizations

| Excuse | Reality |
|--------|---------|
| "This is too small for a PRD" | Every change serves a user. Define who and why. A one-paragraph PRD is still a PRD. |
| "The stakeholder explained it to me" | Verbal requirements decay. Write them down and get confirmation. |
| "I'll write the PRD after I prototype" | You're building before defining success. Prototype = throwaway, not the start of implementation. |
| "We need to move fast" | Moving fast without direction is running in circles. A 15-minute PRD saves hours of rework. |
| "The requirements are obvious" | If they're obvious, writing them down takes 5 minutes. If they're not, you need the PRD. |
| "PRD will change anyway" | Yes. That's why we version. But starting without one means you don't know what you're deviating from. |
| "I'm the only developer" | You're still not the user. Write down what you're building for them. |

## Red Flags — STOP and Rewrite

- User stories without acceptance criteria
- Acceptance criteria without measurable outcomes
- "Should," "could," "maybe" in requirements
- No priority labels (P0/P1/P2)
- NFRs without numbers
- "Fast," "secure," "intuitive," "robust" without quantification
- Scope section missing or "everything is in scope"
- No success metrics
- PRD written to justify a decision already made
- "The user wants..." without evidence
- Solution described in PRD (that's ADR's job)
- Skipping review because "everyone agrees"

**All of these mean: Fix the PRD before proceeding.**

## PRD Review Gate

Before marking PRD as ACCEPTED:

- [ ] Problem statement is concrete and quantified
- [ ] Every user story has: who, what, why, priority, scope
- [ ] Every acceptance criterion is testable (can become a BDD scenario)
- [ ] Every NFR has a number
- [ ] Scope boundaries are explicit (what's IN, what's OUT)
- [ ] Success metrics are defined and measurable
- [ ] At least one other person has reviewed
- [ ] No implementation details (frameworks, databases, APIs — that's ADR's job)
- [ ] User story IDs follow format: US-{category}-{number}
- [ ] Every requirement is traced to a user need (no orphan features)

Can't check all boxes? PRD is not ACCEPTED. Don't proceed to ADR or implementation.

## When Stuck

| Problem | Solution |
|---------|----------|
| Can't define the problem | Talk to users. Don't assume. |
| Stakeholders disagree | Facilitate, don't arbitrate. Get them in a room. |
| Can't write testable AC | The requirement is too vague. Push back. |
| PRD keeps growing | Split into MVP PRD + future PRDs. Scope discipline. |
| "Everything is P0" | Nothing is P0. Force ranking. |

## Relationship to Other Skills

```
PRD (this) ──► ADR ──► TDD ──► BDD
  │              │               │
  │              │               └── validates PRD acceptance criteria
  │              └── records architecture decisions for PRD requirements
  └── defines "what to build" and "how to measure success"
```

- **PRD defines the target** — without it, ADR has nothing to design for, TDD has nothing to test against, BDD has nothing to verify
- **PRD does NOT define the solution** — that's ADR's job. PRD stays in problem space.
- **PRD is the source of truth for BDD** — every BDD scenario traces back to a PRD acceptance criterion
- **@test-driven-development** — TDD ensures code correctness; PRD ensures we're building the right thing
- **@behavior-driven-development** — BDD verifies we met the PRD; if BDD fails, revisit the PRD or fix the code

## The Bottom Line

```
PRD → defines success before anyone builds
No PRD → no definition of done → building blind
```

Every feature starts with a PRD. Every PRD must be ACCEPTED before ADR, TDD, or BDD begin.

If someone says "just build it," ask: "How will we know when it's right?" If they can't answer, they need a PRD.

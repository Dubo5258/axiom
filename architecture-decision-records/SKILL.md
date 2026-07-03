---
name: architecture-decision-records
description: Use when making any significant technical decision — technology choice, pattern selection, architectural trade-off — before writing implementation code
---

# Architecture Decision Records (ADR)

## Overview

Record why you chose this architecture, not just what you chose.

**Core principle:** Code tells you what the system does. ADRs tell you why it does it that way. Without ADRs, every future developer must reverse-engineer your intent from the code — and they'll get it wrong.

**An undocumented decision is a decision that will be second-guessed and re-litigated forever.**

## When to Use

**Always, for decisions that are:**
- Technology choices (database, framework, language, library)
- Architecture patterns (microservices vs monolith, event-driven vs synchronous)
- Integration approaches (REST vs GraphQL vs gRPC)
- Data modeling strategies (normalization level, indexing strategy)
- Security/auth patterns
- Any decision where you considered multiple options

**Exceptions (ask your human partner):**
- Trivial choices with no real alternative (e.g., "use the team's existing CI pipeline")
- Decisions already recorded in an existing ADR
- Decisions dictated by an external constraint with no room for judgment

Thinking "we'll remember why we chose this"? In 6 months, you won't. The person who made the decision might not even be here.

## The Iron Law

```
NO SIGNIFICANT TECHNICAL DECISION WITHOUT A WRITTEN ADR
```

Commit a technology choice without an ADR? You've created architectural debt. Someone will pay for it later.

**No exceptions:**
- Don't "document later" — by then you've forgotten the alternatives you considered
- Don't assume "everyone knows why we use X" — new team members don't
- Don't skip ADR because "the decision is obvious" — obvious to you isn't obvious to the person who joins next year

## ADR Structure

Every ADR must contain these sections. No section is optional.

### 1. Title

Format: `ADR-{YYYYMMDD}-{sequence}: {decision summary}`

Example: `ADR-20260703-001: Use PostgreSQL for primary data store`

### 2. Status

One of: `Proposed | Accepted | Deprecated | Superseded by ADR-XXX`

Accepted = the decision is active. Deprecated = we changed our mind. Superseded = replaced by a newer ADR.

### 3. Context

What's the situation? What problem are we solving? What constraints exist?

Reference the PRD user stories this decision serves.

<Good>
```markdown
## Context

We need a primary data store for the account recovery feature
(PRD: US-RECOVERY-001, US-RECOVERY-002).

Requirements:
- Store user phone numbers and TOTP secrets securely
- Support high read volume (recovery codes verified on every login attempt)
- Team expertise is primarily in relational databases
- Must comply with SOC 2 data residency requirements
- Budget: included in existing infrastructure costs

Constraints:
- Recovery codes have a 10-minute TTL (AC-US-RECOVERY-001)
- Must handle 10,000 verification attempts/minute at peak
- No dedicated DBA on the team
```
Concrete context, linked to PRD, quantified constraints
</Good>

<Bad>
```markdown
## Context
We need a database. Team likes SQL.
```
No quantification, no PRD link, no constraints
</Bad>

### 4. Decision

What did we decide? Be specific. Name versions. Be so precise that someone could implement it without asking.

<Good>
```markdown
## Decision

Use PostgreSQL 16.x on AWS RDS, single-AZ, db.t4g.medium.

- Encryption at rest via AWS KMS
- Encryption in transit via TLS 1.3
- Connection pooling via PgBouncer (sidecar)
- Migrations managed via Prisma Migrate
- Backup: automated daily snapshots with 30-day retention
```
Specific. Versioned. Deployable without questions.
</Good>

<Bad>
```markdown
## Decision
Use Postgres.
```
Which version? Where? How configured? Useless.
</Bad>

### 5. Alternatives Considered

This is the heart of the ADR. List the options you evaluated and why you didn't choose them.

<Good>
```markdown
## Alternatives Considered

### Option A: PostgreSQL (selected)
- **Pros:** Team expertise, ACID compliance, strong security features,
  mature ecosystem, RDS managed service, SOC 2 compliant
- **Cons:** Vertical scaling limits, no native TTL (must implement in app layer)
- **Risk:** Low

### Option B: DynamoDB
- **Pros:** Fully managed, auto-scaling, native TTL feature, pay-per-request
- **Cons:** No team experience, eventual consistency model complicates
  verification flow, vendor lock-in, harder to query ad-hoc for support
- **Risk:** Medium — team learning curve would delay delivery by 2-3 sprints

### Option C: Redis (as primary store)
- **Pros:** Native TTL support, extremely fast, team has some experience
- **Cons:** Not designed as primary durable store, persistence configuration
  is complex, data loss risk during failover, SOC 2 compliance harder
- **Risk:** High — durability concerns conflict with account security requirements
```
Real alternatives with real trade-offs. Shows you thought about it.
</Good>

<Bad>
```markdown
## Alternatives
We just went with Postgres because it's what we know.
```
No alternatives explored. This isn't a decision — it's a habit.
</Bad>

### 6. Consequences

What becomes easier? What becomes harder? What do we need to do because of this decision?

<Good>
```markdown
## Consequences

**Positive:**
- Team can start immediately with existing expertise
- ACID guarantees simplify recovery code verification logic
- RDS handles backups, patching, encryption automatically

**Negative:**
- Must implement TTL cleanup in application layer (cron job)
- Vertical scaling ceiling: may need read replicas if traffic exceeds 50K/min
- Schema changes require migration planning for zero-downtime deploys

**Action items:**
- [ ] Set up RDS instance with encryption (Ops, Sprint 1)
- [ ] Implement TTL cleanup job (Backend, Sprint 2)
- [ ] Configure PgBouncer sidecar (Platform, Sprint 1)
- [ ] Write runbook for RDS failover scenarios (Ops, Sprint 3)
```
Honest about downsides. Concrete action items. Dates accountability.
</Bad>

<Bad>
```markdown
## Consequences
We use Postgres now.
```
Consequences aren't optional. Every choice has downsides. Name them.
</Bad>

## The ADR Lifecycle

```
PROPOSED → ACCEPTED → ACTIVE → DEPRECATED or SUPERSEDED
                ↓
            (guides TDD)
```

### PROPOSED
You've identified a decision point. Write the ADR with all alternatives. Circulate for review.

### ACCEPTED
Team has reviewed. Decision is made. ADR becomes the source of truth.

### ACTIVE → DEPRECATED
When a decision is reversed or replaced:
- Don't delete the old ADR
- Change status to `Deprecated` or `Superseded by ADR-XXX`
- The old ADR is still valuable — it shows what we thought and why we changed

**Never delete an ADR.** It's a historical record, not a todo item.

## ADR Review Gate

Before marking ADR as ACCEPTED:

- [ ] Title follows format: ADR-{date}-{sequence}: {summary}
- [ ] Context references specific PRD user stories
- [ ] Constraints are quantified (numbers, not adjectives)
- [ ] Decision is specific enough to implement without asking
- [ ] At least 2 alternatives were seriously considered
- [ ] Each alternative has honest pros AND cons
- [ ] Consequences section is not empty and not exclusively positive
- [ ] Action items have owners and deadlines
- [ ] At least one other engineer has reviewed
- [ ] ADR is stored in the project repository (docs/adr/ or similar)

Can't check all boxes? ADR is not ACCEPTED. Don't proceed to TDD.

## Handoff to TDD

An ACCEPTED ADR enables TDD by:

| ADR Element | TDD Impact |
|-------------|------------|
| Technology choice (e.g., PostgreSQL 16) | Determines test infrastructure (testcontainers, in-memory DB, mocks) |
| Pattern selection (e.g., Repository pattern) | Determines test scope (unit test repository, integration test with real DB) |
| Integration approach (e.g., REST API) | Determines test strategy (contract tests, API integration tests) |
| Security decisions (e.g., TLS 1.3, KMS encryption) | Determines security test requirements |

**Protocol rule:** TDD test files SHOULD reference the ADR they implement. When a TDD test fails because an architecture assumption is wrong, revisit the ADR — don't silently change the implementation in a way that violates the ADR.

## Common Rationalizations

| Excuse | Reality |
|--------|---------|
| "It's just a library" | Every dependency is a decision. Version, license, maintenance burden, security surface. |
| "We'll document it later" | By "later" you've forgotten why you chose it. Write the ADR during the decision, not after. |
| "The choice is obvious" | Obvious to you now. Not obvious to the next person. Not obvious to you in 6 months. |
| "ADR is bureaucratic" | 15 minutes to write, infinite hours saved in future re-litigation. Bureaucracy is process without value. ADRs have value. |
| "We can change it later" | Yes — and when you do, supersede the ADR. That's the point. The record shows the evolution. |
| "Everyone was in the meeting" | Meetings aren't searchable. New team members weren't there. Memory degrades. |
| "Too many decisions to document" | ADRs are for SIGNIFICANT decisions. If everything feels significant, your architecture is too coupled. |

## Red Flags — STOP and Rewrite

- Decision section is one sentence ("Use X")
- No alternatives listed ("X was the obvious choice")
- Only listing the selected option's strengths and alternatives' weaknesses
- Skipping the consequences section
- No PRD reference (decision not traceable to a user need)
- "We'll figure out the details during implementation"
- ADR written after implementation (justifying, not deciding)
- Status is "Accepted" but no one else reviewed it
- Using ADR to document what you already built (that's documentation, not a decision record)

**All of these mean: This is not a real ADR. Fix it.**

## ADR Storage

ADRs live in the project repository: `docs/adr/`

```
docs/adr/
├── ADR-20260703-001-use-postgresql.md
├── ADR-20260703-002-rest-api-design.md
├── ADR-20260710-001-introduce-redis-cache.md
└── README.md (index of all ADRs)
```

**ADRs are code.** They go through the same PR process. They're versioned in git alongside the code they govern.

## Relationship to Other Skills

```
PRD ──► ADR (this) ──► TDD ──► BDD
  │       │
  │       ├── records architecture decisions for PRD requirements
  │       ├── defines the technical landscape TDD operates within
  │       └── constrains implementation to reviewed, reasoned choices
  └─────── provides the "what" and "why" that ADR translates into "how"
```

- **ADR depends on PRD** — no architectural decision without a user need to serve
- **ADR enables TDD** — defines the components, interfaces, and technologies TDD tests exercise
- **ADR prevents architecture drift** — when a new pattern appears in code without an ADR, it's a red flag
- **@product-requirements-document** — read before writing any ADR; every ADR must reference PRD stories
- **@test-driven-development** — TDD implements within the boundaries ADR defines; ADR violations in TDD code require ADR amendment

## The Bottom Line

```
Code = what. ADR = why.
Without ADR → why is lost → future changes are guesses.
```

Every significant technical choice gets an ADR. Every ADR references the PRD it serves. Every ADR constrains the TDD implementation that follows.

Code without an ADR is a decision without a reason. Reasons matter.

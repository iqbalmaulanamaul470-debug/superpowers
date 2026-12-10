---
name: threat-modeling
description: Use when designing or reviewing a feature, service, or architecture and you need to know how an attacker would use it before code is written
---

# Threat Modeling

## Overview

**Core principle:** Assume an attacker is in the room. Map what they can reach, what it costs them, and what would make the attempt not worth it.

**Violating the letter of this rule is violating the spirit of the work.** A threat model that lists tools instead of paths is a checklist, not a model.

## The Iron Law

```
NO DESIGN IS "SECURE" WITHOUT A NAMED ADVERSARY AND A CONCRETE ATTACK PATH
```

If you cannot name who would attack and how they would get from an entry point to something valuable, you have a vibe, not a threat model.

## When to Use

- A new feature, service, API, or integration touches authentication, permissions, payments, or personal data.
- An architecture or cloud/identity design is being reviewed.
- You are choosing what an engagement should test.
- An incident happened and you need to see what was not considered.
- A "quick" change alters authorization, data flow, or trust boundaries.

**Don't use when:** the change is cosmetic with no new data, permission, or trust boundary. Note it and move on. The skill is for decisions, not paperwork.

## Process

### 1. Scope and assets

- What does this component do, what data or functions cross it, who uses it, and what breaks if it is wrong?
- Classify data: public, internal, confidential, personal, regulated. The classification drives everything else.
- Name the valuable things: accounts, money, data, availability, reputation, and the ability to act as someone else.

### 2. Draw the paths and boundaries

- Happy path first, then the boundaries: user to service, service to database, service to third party, environment to environment.
- Mark trust boundaries, entry points, identity sources, and tenancy boundaries.
- Show where data is stored, transformed, logged, and deleted. Logs are a store too.

### 3. Adversaries, not "hackers"

Pick two or three that are plausible, for example:

- External opportunistic attacker using automated tools.
- Targeted outsider after a specific gain.
- Malicious or careless insider with legitimate access.
- Someone who stole credentials or a token.
- A compromised third party or dependency.
- A normal user abusing features they are allowed to use.

The last one is the most often forgotten and the most common in real products.

### 4. Find the paths

For each adversary, ask:

- What must be true for this to work?
- What is the cheapest path from a realistic starting point?
- What does it touch, and what would the attacker need to steal or do?
- Which step assumes a control that might be missing, misconfigured, or exhausted?

Write paths as preconditions, actions, impact. "Unauthenticated user can request a link for any invoice id, then read it" is a path. "IDOR" is a label.

### 5. Rate honestly

Use a simple scale for impact, likelihood, and detectability. Do not fake precision. A path that is easy, high impact, and invisible is worse than a "high CVSS" issue nobody can reach.

### 6. Controls and their failure modes

For each control, ask: what happens if it is bypassed, misconfigured, disabled, or overloaded?

- Prefer controls that fail closed and are testable.
- Prefer checks at the object level, not only the route level.
- Assume client-side checks are suggestions.
- Consider what happens when a token leaks, a dependency is compromised, or an admin account is phished.

### 7. Turn paths into acceptance criteria

- Every material path gets an abuse-case or negative test, not just a happy path.
- Test authorization per object and per tenant, with two accounts that should not see each other.
- Test abuse: bulk actions, repeated requests, workflow skipping, parameter manipulation, expired or swapped links.
- Test logging: enough to detect the path, nothing sensitive in the logs.

### 8. Revisit on change

A threat model is a living note. Update it when data, integrations, permissions, or the threat landscape change. A model written after the code and never revisited is decoration.

## Common gaps

- Authorization checked at the route, not the object; one user can read another's records.
- Tenant isolation assumed rather than tested.
- Trust placed in the client, in a hidden field, or in a shared secret in a mobile app.
- Business logic abuse: bulk actions, price or quantity manipulation, skipping a workflow step.
- Third parties and data sharing not traced end to end.
- Sensitive data in logs, error messages, or support tools.
- No detection story: what would this look like in logs, and would anyone notice?

## Red Flags - STOP

- No data classification.
- "We are behind a WAF or a VPN" as the whole answer.
- No trust boundaries drawn.
- Only happy paths tested.
- The only adversary is a random person on the internet.
- The model is written after the code and treated as documentation.
- Controls listed without failure modes.

## Rationalization Prevention

| Excuse | Reality |
|---|---|
| "It is only an internal tool" | Internal tools still hold data and get reached through a laptop |
| "The framework does authorization" | Frameworks give primitives, not your business rules |
| "We will test it in the engagement" | Then the model should tell the engagement what to test |
| "The checklist is done" | A completed checklist is not a mapped path |
| "Threat models are slow" | A one-page model beats a surprise in production |

## Example

A feature lets a user share an invoice with a link.

Path: an unauthenticated request to a guessable or sequential link id returns invoice data, including someone else's.

Controls that matter: signed, scoped, expiring links; object-level authorization even for signed links; rate limiting; access logs; a clear revocation path.

Tests: link from account A opens invoice A only; a swapped id fails; an expired link fails; revocation stops access; logs show access without exposing the invoice content.

The model is useful because it tells the developer exactly what to build and what to test, not just that "security matters".
---
name: red-team-engagement
description: Use when starting, scoping, or accepting any authorized offensive security work - a penetration test, red team exercise, breach simulation, or external assessment - before any testing begins
---

# Red Team Engagement

## Overview

**Core principle:** No authorization, no testing. The deliverable is a decision the organization can act on, not a list of hacks.

**Violating the letter of this rule is violating the spirit of the engagement.** A finding without scope, authority, and a stop condition is an incident waiting for a victim.

## The Iron Law

```
NO TESTING WITHOUT WRITTEN SCOPE, NAMED AUTHORITY, AND A STOP CONDITION
```

If any of the three is missing, you are not doing a penetration test. You are doing something unauthorized, and possibly criminal.

## When to Use

- Someone asks you to test their application, network, cloud account, or staff.
- A client sends a "quick check" with no written scope.
- You inherit an engagement whose authorization you cannot find.
- Scope is "everything we have" or "the internet".
- Social engineering or physical access is on the table.
- A bug bounty window looks broader than the program rules.

**Don't use when:** you are reviewing your own code in a development environment with no real user data and no external exposure. A lighter self-review is fine, but production systems, customer data, or shared infrastructure still need the same discipline.

## The first three questions

1. Who can legally authorize this, in writing, and do they own the asset?
2. What exactly is in scope, by identifier, and what is explicitly out?
3. What makes you stop immediately, and who do you call?

If you cannot answer all three in one sentence each, do not start.

## Process

### 1. Authority and legal basis

- A named person or body with authority over the asset, not just enthusiasm.
- Written agreement covering scope, window, allowed methods, liability and indemnity, confidentiality, data handling, and breach notification.
- Jurisdiction matters: unauthorized access is criminal in many places. In Indonesia, the ITE Law; elsewhere, similar statutes and terms of service.
- Cloud and SaaS: the provider may own part of the stack. Confirm you are not attacking managed infrastructure or breaking a provider's terms.

### 2. Scope, by identifier

- In scope: domains, IP ranges or CIDRs, cloud accounts and tenants, applications, APIs, features, physical locations, and only if agreed, people for social engineering.
- Out of scope: an explicit list, including third-party services, provider-managed systems, load that resembles denial of service, and any data you must not touch.
- Access: test accounts, credentials, and their custody. Who holds them and how they are rotated.
- Limits: request ceilings, time window, allowed source addresses, and hours that avoid business disruption if agreed.
- Ambiguity is out of scope by default. Ask, write the answer, then move on.

### 3. Rules of engagement

- Prohibited: destructive changes, denial of service, modifying production data, installing persistence you cannot remove, exfiltrating real personal data, attacking third parties, and any social engineering not explicitly approved.
- Stop conditions: critical personal data encountered, production instability, discovery of assets outside scope, signs of a real ongoing incident, or any instruction from the asset owner.
- Contacts: a technical and a decision-maker contact, with expectations and a direct channel that works at 3am.
- Evidence: where it is stored, who can see it, retention and destruction dates, encryption at rest.
- Cadence: scheduled check-ins and an easy pause signal. Silence is not consent.

### 4. Objectives and success criteria

Define the decision the work feeds: architecture change, budget, detection investment, vendor risk, or training. Then define success per objective as a provable outcome, for example "demonstrated access to synthetic invoices belonging to another tenant", not "got a shell".

Include a retest plan from the start: what gets re-verified and when.

### 5. Safety and data handling

- Prefer synthetic or canary data. If real data is unavoidable, define the minimum and the stop point.
- Know what you do if you find something critical: stop, preserve evidence, notify, and do not browse further.
- Assume anything you touch may later be explained to legal, auditors, or an insurer.

### 6. People and logistics

- Roles: lead, testers, someone empowered to say stop, and a liaison who can talk to the business.
- Tooling approved in advance. No unapproved attack infrastructure.
- Secrets: dedicated credentials, a rotation plan, no reuse of personal accounts.
- Comms: one channel, one owner, one log.

### 7. Closeout

- Cleanup verified, not assumed: artefacts, accounts, files, and cloud resources removed per agreement.
- Evidence handed over securely, indexed.
- Report, debrief, retest, and a written closure statement.
- If something broke: use the incident process, not a quiet fix.

## Red Flags - STOP

- "Just try it" or verbal approval only.
- Scope as a single word: "everything", "the app".
- No named authority or no written agreement.
- Production data in scope by accident.
- No stop condition or no contact who can act.
- Pressure to start before the meeting ends.
- A discovery outside scope that is tempting to follow.
- Social engineering planned without explicit, individual-level approval.

## Rationalization Prevention

| Excuse | Reality |
|---|---|
| "It's a small test" | Small scope is a scope decision, not a legal one |
| "The owner said it's fine" | Fine in what channel, in what words, over what asset? |
| "We'll be careful" | Careful is a plan with stop conditions, not a mood |
| "Findings are more valuable than permission" | Permission is the precondition for the finding counting |
| "It's just a proof of concept" | Proof of concept still has to be minimal and reversible |

## Example

✅ A written scope names two staging domains, one test tenant, a six-hour window, three prohibited actions, and a named on-call. Success is proving a low-privilege account can reach another tenant's synthetic invoices. The engagement stops if production data appears.

❌ "Can you try to hack our site this week?" No authority, no identifiers, no window, no stop condition. The correct next step is a message asking for the four things above, not a scan.
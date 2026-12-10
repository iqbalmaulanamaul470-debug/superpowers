---
name: adversary-emulation
description: Use when executing an authorized offensive engagement and you need to plan and run it against objectives without drifting into unnecessary damage or scope
---

# Adversary Emulation

## Overview

**Core principle:** The goal is a proven outcome, not maximum access. Choose the least destructive path that still proves the objective, and leave evidence that survives scrutiny.

**Violating the letter of this rule is turning an exercise into an incident.**

## The Iron Law

```
NO STEP WITHOUT AN OBJECTIVE, AN EVIDENCE PLAN, AND A CLEANUP PLAN
```

If you cannot say what the step proves, what you record, and how you undo it, do not take the step.

## When to Use

- An authorized engagement is underway and you need to choose the next move.
- You are deciding whether a finding is worth exploiting at all.
- You are planning post-exploitation, privilege change, or access to data.
- You are about to test something that could affect availability or real data.
- You need to clean up and prove you did.

**Don't use when:** there is no written authorization, or the actual goal is only to list known vulnerabilities. In that case a scoped scan and audit is the right tool, not an emulation.

## Process

### 1. Re-read the objective and the scope

- What exact outcome proves success? Write it as an observable claim.
- What is explicitly out, and what is the damage ceiling?
- What evidence must exist at the end: timestamps, request/response, screenshots, logs, a short reproducible narrative?
- Who needs to see the evidence, and in what format?

### 2. Build a hypothesis map

- Start from a plausible adversary: who they are, what they want, what they would try first.
- Sketch the path: initial access, foothold, credential or permission change, movement, access to the objective.
- Use a framework such as ATT&CK for language and coverage, not as a completion checklist. A technique is a way to talk about behavior, not a box to tick.
- Mark which steps you are confident about, which are guesses, and which are probably unnecessary.

### 3. Choose the least invasive path that still proves the claim

- Prefer logic, configuration, and identity weaknesses over exploiting a service, if both prove the same thing.
- Avoid actions that change data, delete, consume resources, or affect other users unless the objective requires it.
- If the only path to proof is disruptive, escalate to the engagement owner before acting. That is a scope decision, not a test decision.

### 4. Plan each step before taking it

For every step, write down:

- Preconditions: what must be true, and how you know.
- Evidence: exactly what you capture, where it goes, and how it stays readable later.
- Side effects: what could break, who might notice, and whether that is allowed.
- Rollback: how to undo it, or why it does not need undoing.
- Notification: whether anyone must be told before or after.

### 5. Execute in small increments

- One step at a time, then re-check scope and state.
- Log as you go: time, action, result, and any anomaly. A timeline written from memory later is weaker evidence.
- Re-read the rules of engagement after anything unexpected.
- Stop on the agreed conditions, even if the current step is going well.

### 6. Post-exploitation, only as far as needed

- Go only to the level needed to demonstrate the objective: access, permission, or impact.
- Use synthetic or canary data. Never retain real personal data you did not need.
- Do not keep credentials, shells, or access after the proof unless the agreement explicitly requires it and someone owns them.
- Document what you touched, what you changed, and what you reverted.

### 7. Cleanup and verification

- Remove artefacts, accounts, files, scheduled tasks, cloud resources, and any persistence per the agreement.
- Verify removal by checking, not by intention.
- Return credentials or rotate them if the agreement says so.
- Produce a cleanup record with what was removed and how it was verified.

### 8. Handoff

- A timeline: what was attempted, what worked, what did not, and what remained unproven.
- False leads, dead ends, and near misses are useful data, not failures to hide.
- What was observed by detection, if anything, and at what point.
- Open questions for the report and the retest.

## Red Flags - STOP

- Escalating beyond the objective because "it is already open".
- Testing on real customer data to make the finding stronger.
- No evidence capture, then a conclusion written later.
- Forgetting cleanup, or assuming "I will remember".
- Scope creep because something interesting was found.
- Ignoring detection because "they should not see this".
- Treating a working exploit as the goal rather than as proof of one claim.
- Continuing after a stop signal, even a vague one.

## Rationalization Prevention

| Excuse | Reality |
|---|---|
| "Just to be sure, I will try the next step" | The next step needs its own objective and approval |
| "It is a lab, nothing matters" | If it has real data or shared infrastructure, that is false |
| "Evidence can be reconstructed later" | Some states cannot be recreated after the fact |
| "Cleanup is the client's problem" | Cleanup is part of the deliverable |
| "A bigger impact looks better" | A precise, smaller proof is usually more convincing |

## Example

Objective: show that a support account can read another team's tickets.

Path: use a support account, identify an object reference that is not scoped to the team, request one other team's ticket, capture the response, stop.

Not the path: pivoting to other systems, escalating to an administrator, or exporting a directory. None of that proves the claim and all of it adds risk.

Evidence: account used, timestamp, exact request, response status and the fact that the ticket belonged to another team, with a note that data was synthetic or minimized.

Cleanup: nothing persistent was created; if a test record was created, it is deleted and verified. Handoff: one paragraph, one evidence index, one open question about where the missing scope check lives.
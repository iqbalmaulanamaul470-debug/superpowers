---
name: purple-team-validation
description: Use when measuring whether detections and response actually work, or converting offensive findings into detection engineering and a retest plan
---

# Purple Team Validation

## Overview

**Core principle:** The value of an offensive exercise is what the defense learns. Measure detection and response, not just whether access was possible.

**Violating the letter of this rule** is running a test that produces a breach narrative and no operational improvement.

## The Iron Law

```
NO TEST WITHOUT A BASELINE, A TIMELINE, AND A NAMED OWNER FOR WHAT CHANGES NEXT
```

If you cannot say what should have detected it, who owns the fix, and how you will know it worked, you are not validating anything.

## When to Use

- After an engagement, to turn findings into detection and response work.
- Before an engagement, to agree what "good" looks like.
- A SOC asks "would we have caught this?".
- Detection coverage feels unknown or untested.
- A fix was deployed and someone wants it re-verified.

**Don't use when:** the question is only "does this CVE exist". That is a scan or advisory question. Use it when the question is "would we know, and would we respond".

## Process

### 1. Define what good means

Break the response into phases: prepare, detect, correlate, triage, decide, escalate, contain, eradicate, recover, learn.

For each phase, ask: what should happen, who owns it, and what does success look like in time and quality? Agree target times with the people who will do the work, not for them.

### 2. Choose realistic scenarios

- Build from real adversary behavior or from the engagement's objectives, not only from a vulnerability list.
- Each scenario needs: starting point, actions, observable telemetry expected (authentication logs, endpoint telemetry, cloud audit, application logs), and the detection you hope exists.
- Prefer a few high-value scenarios over a long list of trivial ones.

### 3. Establish a baseline

- What detects today, with what rule, data source, and maturity?
- What is known to be noisy or blind?
- Run the test under the agreed authorization and safety limits, with synthetic or canary data where possible.
- Record the timeline: action, telemetry, alert, ticket, human action, containment, recovery.

### 4. Classify the gap precisely

For each scenario, the gap could be:

- No data source or telemetry at all.
- Data exists but nothing detects the behavior.
- Detection exists but is low severity, late, or easy to miss.
- Alert is correct but triage does not know what to do.
- Response is not empowered, or containment is too slow or too disruptive.
- The response works, but the same path remains available.

Distinguishing these matters. "We missed it" is not a fix.

### 5. Convert gaps into work

For each gap, produce:

- The data source needed and whether it is collected reliably.
- The detection logic or rule, with tuning notes and false-positive expectations.
- The enrichment needed (context, asset criticality, identity).
- The runbook or playbook step, and who decides what.
- An owner, a due date, and a way to test the fix.
- A note on what to keep tuned so the rule does not go stale or silent.

### 6. Retest and track

- Retest the same scenario after the fix, and a variant to check for easy bypass.
- Track coverage by scenario, time to detect and time to respond, false-positive impact, and repeat gaps.
- Keep a versioned scenario and rule library so the next exercise reuses and challenges them.
- Feed results back into the offensive plan so the next test targets what defense is still weak at.

## Red Flags - STOP

- Measuring "we got in" as the only success.
- No baseline, so every improvement is imagined.
- Testing only injection payloads and ignoring identity, configuration, and process.
- No response side: detection without a runbook is a notification, not a defense.
- Silently tuning away an alert to make the numbers look good.
- No retest after a claimed fix.
- A purple team that does not know the offensive objectives.

## Rationalization Prevention

| Excuse | Reality |
|---|---|
| "The scan found it, that is enough" | A scan says the weakness exists, not that you would notice |
| "The alert fired, so it works" | Did a human act, and was the right thing contained? |
| "We will tune later" | Tuning without a baseline hides real gaps |
| "One test is enough" | One scenario proves one path, not coverage |
| "The fix is deployed" | Deployment is not verification |

## Example

Scenario: an account uses a stolen credential to log in from a new location and reads a small set of records.

Baseline: logs exist, but there is no impossible-travel or new-device rule, and the on-call has no triage step for suspicious logins.

Gap: telemetry present, detection absent, response not defined.

Work: add a rule with context (asset, identity, usual behavior), write a five-minute triage step, name the decision-maker, set a target response time, and define containment that does not lock out the legitimate user.

Retest: same scenario, plus a variant that looks like a normal login from a new device. Measure time to alert and time to decision, and record the false-positive cost for real users.

Result: the next exercise can test whether the improvement holds, and the report can say what changed operationally, not just what was found.
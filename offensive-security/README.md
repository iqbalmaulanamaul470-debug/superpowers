# Offensive Security

A standalone plugin of four skills for authorized offensive security work: scoping an engagement, modeling threats before code, emulating an adversary against a defined objective, and validating whether detection and response actually work.

This is a process and governance plugin. It intentionally contains no exploit commands, payloads, or intrusion playbooks. The skills are written to make an authorized exercise bounded, evidenced, and reversible.

## Skills

| Skill | Use when | What it enforces |
|---|---|---|
| `red-team-engagement` | Before any testing starts | Written scope, named authority, rules of engagement, stop conditions, verified cleanup |
| `threat-modeling` | Designing or reviewing a feature or architecture | Named adversaries, concrete attack paths, abuse-case tests, control failure modes |
| `adversary-emulation` | Executing an authorized engagement | Objective per step, evidence plan, least invasive path, cleanup record |
| `purple-team-validation` | Measuring detection and response, or retesting a fix | Baseline, timeline, gap classification, named owner, retest |

## Install

Hermes, from this repository:

```bash
hermes plugins install https://github.com/iqbalmaulanamaul470-debug/offensive-security.git --enable
```

Then make sure the skills are visible to the runtime. Hermes lists skills from its own skills directory, so if the four do not appear after installing the plugin, copy them:

```bash
mkdir -p ~/.hermes/skills/offensive-security
cp -r skills/* ~/.hermes/skills/offensive-security/
```

Check with `hermes skills list`; each should show source `offensive-security` and status `enabled`.

Other runtimes can point at `skills/` directly, since each skill is a self-contained `SKILL.md` with frontmatter.

## Guardrails

- No testing without written scope, a named authority, and a stop condition.
- Prefer synthetic or canary data; do not exfiltrate real personal data.
- Prefer logic, configuration, and identity weaknesses over disruptive exploits when both prove the same objective.
- Cleanup is part of the deliverable, and it must be verified rather than assumed.
- Legal and contractual rules vary by jurisdiction; confirm them for your situation.

## Scope limits

These skills do not replace legal review, a rules-of-engagement document, or a provider's terms. They do not scan systems you do not own or have permission to test. For a pure vulnerability inventory, a scoped scan or audit is the right tool; adversary emulation is for proven outcomes and detection learning.

## License

MIT, same as the upstream Superpowers project.
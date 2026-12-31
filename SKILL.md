---
name: validate-input
description: "Validate and sanitise every input at the boundary. Use when building forms, APIs, uploads, webhooks or anything accepting user or third-party data. Covers validate type, length, range and format server-side; allowlist over blocklist; parameterise queries always; uploads. For anyone doing validate input with an AI agent who wants it right first time."
license: MIT
metadata:
  author: Arun Dharavath
  version: "1.7.0"
---

# Input Validation

All input is hostile until proven otherwise, including from your own frontend.

## The method

1. Validate type, length, range and format server-side; client checks are UX, not security.
2. Allowlist over blocklist: define what is valid, reject everything else.
3. Parameterise queries always; never build SQL, shell or HTML by string mixing.
4. Uploads: check type by content, cap size, rename files, serve from isolated storage.
5. Encode output for its context: HTML, URL, JSON each have different rules.
6. Fail closed with a plain error; never partially process invalid input.

## Rules

- The frontend is a suggestion; the server is the law.
- Injection bugs are validation bugs wearing a costume.
- Teach the reflex: allowlist at the boundary, encode on output.

## Security reflex

Trust nothing at the boundary. Allowlist type, length, range and format server-side, parameterise queries, encode on output.

## When to use this

Use validate-input when building forms, APIs, uploads, webhooks or anything accepting user or third-party data. Do not use it as a substitute for the specialist skill that owns the actual task; this skill governs how the work is approached, checked and finished.


## What, why, who, how

**What:** Validate and sanitise every input at the boundary.

**Why:** All input is hostile until proven otherwise, including from your own frontend. Without this skill, the work usually fails in the predictable ways listed under anti-patterns, and the failure is discovered late, when fixing it costs the most.

**Who:** Anyone doing this work with an AI agent, especially when building forms, APIs, uploads, webhooks or anything accepting user or third-party data, plus the agent itself, which needs the guardrails written down. If you already do this well, use it as the checklist that catches the skipped step.

**How:** Work the 6 method steps below in order, starting with: Validate type, length, range and format server-side; client checks are UX, not security. Keep the evidence each step produces; the next step depends on it.

**When:** Use it when building forms, APIs, uploads, webhooks or anything accepting user or third-party data. Earlier is cheaper: corrections get harder and more expensive after launch, sending, merging or publishing.

**Where:** Enforce it at the server boundary for forms, APIs, webhooks and uploads, in parameterised queries, in isolated file storage with renamed uploads, and in output encoded for HTML, URL or JSON as the context demands. Client-side checks are user experience, never the proof.

**Why yes:** Because the frontend is a suggestion; the server is the law, and this method is built to catch exactly that before it reaches a user, customer or teammate.

**Why not:** Static content that accepts no user or third-party data has little to validate. Relying on the frontend, a blocklist or string-built queries anywhere real input arrives invites injection and partial processing of invalid data, which is a security bug, not a shortcut.

## Diagram

```mermaid
flowchart TD
    S0["Validate type length range and format serv"] --> S1["Allowlist over blocklist"] --> S2["Parameterise queries always"] --> S3["Uploads"] --> S4["Encode output for its context"] --> S5["Fail closed with a plain error"]
```

Read it top to bottom. Each box in validate input must leave evidence the next box can trust. Stuck on a box means stop and name the gap, not skip it.

## Worked example

Scenario: you are building forms, APIs, uploads, webhooks or anything accepting user or third-party data. A careful run:

1. Validate type, length, range and format server-side; client checks are UX, not security..
2. Allowlist over blocklist: define what is valid, reject everything else..
3. Parameterise queries always; never build SQL, shell or HTML by string mixing..
4. Uploads: check type by content, cap size, rename files, serve from isolated storage..
5. Encode output for its context: HTML, URL, JSON each have different rules..
6. Fail closed with a plain error; never partially process invalid input..

The output is the validate-input result plus its evidence trail: checked, changed, still uncertain, and what happens next.

## Anti-patterns this prevents

- Ignoring this rule: the frontend is a suggestion; the server is the law.
- Ignoring this rule: injection bugs are validation bugs wearing a costume.
- Ignoring this rule: teach the reflex: allowlist at the boundary, encode on output.

## Finish checklist

- [ ] Validate type, length, range and format server-side; client checks are UX, not security
- [ ] Allowlist over blocklist: define what is valid, reject everything else
- [ ] Parameterise queries always; never build SQL, shell or HTML by string mixing
- [ ] Uploads: check type by content, cap size, rename files, serve from isolated storage
- [ ] Encode output for its context: HTML, URL, JSON each have different rules
- [ ] Fail closed with a plain error; never partially process invalid input
- [ ] Result verified against the original request, not against effort spent
- [ ] Uncertainties and skipped checks named plainly
- [ ] Next step and owner clear

## Numbers, honestly

Real numbers for this skill, no invented statistics:

- Method steps: 6. Skipping one is a named decision, not a shortcut.
- Kit size: 99 skills, locked. This is one of them, with its own repo and evals.
- Cost of doing it: minutes of structure before the work starts.
- Cost of skipping it: rework after the work looks finished, which is where trust and money actually leak.
- Pass bar: every checklist item done, or the skipped item named with a reason.

Checklist items to pass: 9. Description length: 351 characters, written to trigger this skill and not its neighbours.

Plain rule for validate input: pay the small cost early and in the open. Late fixes are rushed, private and expensive.

## Quick start

In one line: Validate and sanitise every input at the boundary.

Start here: Validate type, length, range and format server-side; client checks are UX, not security.

You need before starting: the actual validate input request in writing, who it affects, access to the system or document involved, and permission for anything that sends, publishes, pays or deletes.

You get at the end: the validate input work finished, proof it was checked live, open risks named in plain words, and one clear next step.

## Do and do not

| Do | Do not |
| --- | --- |
| Start with: Validate type, length, range and format server-side; client checks are UX, not security | Jump straight to the visible output |
| Name uncertainty plainly | Invent facts, numbers or history |
| Verify the live result | Trust a success screen or a memory |
| Finish with: Fail closed with a plain error; never partially process invalid input | Call it done on a success screen |

## Common mistakes

- Rushing past step 1 (validate type, length, range and format server-side; client checks are UX, not security.) because the output already looks finished.
- Rushing past step 2 (allowlist over blocklist: define what is valid, reject everything else.) because the output already looks finished.
- Rushing past step 3 (parameterise queries always; never build SQL, shell or HTML by string mixing.) because the output already looks finished.

## If it goes wrong

Stop before the damage spreads. For validate-input, first protect what cannot be recreated: data, money, trust, or the other person's time. Then state plainly what happened, fix the smallest cause, redo the failed step (validate type, length, range and format server-side; client checks are UX, not security), and verify the live result again before saying it is fixed.

## Questions people ask

**Is this overkill for small work?** If the work touches validate input and anyone else sees the result, no. For a private draft nobody will act on, do step one (validate type, length, range and format server-side; client checks are UX, not security) and the final check only.

**What if a step cannot be done?** Say which step, why, and what risk remains. For validate-input, the risky gap is usually: the frontend is a suggestion; the server is the law.

**How do I know it worked?** The last step is done and evidenced: fail closed with a plain error; never partially process invalid input. If you cannot point to that evidence, it is not done yet.

## Trigger phrases

Use validate-input when the request sounds like: "this work comes up", "help me with validate input", or any task where skipping validate type, length, range and format server-side; client checks are UX, not security would cause rework. If none of those match, another skill probably owns it.

## Output format

Report in this order: what was done, evidence checked, what is still uncertain, next step and owner. For validate-input, the evidence must cover the final step: fail closed with a plain error; never partially process invalid input.

## Before and after

Before: validate type, length, range and format server-side; client checks are UX, not security skipped, output looks finished, mistakes surface late.
After validate-input: fail closed with a plain error; never partially process invalid input is evidenced, uncertainty named early, anyone can check it in minutes.

## Related skills

Pair validate-input with brief-first when the request is vague, think-first before you act, and verify-first before you claim it is done.

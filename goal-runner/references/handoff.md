# Handoff

A handoff is the one moment the run asks for help. It is a file, not a conversation, and it is written only when the work cannot honestly continue.

The point is not to report difficulty. The point is to make the next action possible for someone who was not in the session.

## The Three Hard Blocks

Write `HANDOFF.md` only when one of these holds:

### 1. Missing access or authorization

A credential, permission, account, external system, or explicit user authorization for an external/irreversible action (push, deploy, publish, new dependency install, or destructive cleanup absent from `Authorized external actions` in `GOAL.md`) is required, and no legitimate path from the environment provides it.

Examples: a sandbox API key that is not set; a private registry the agent cannot authenticate to; a production deploy role the agent does not hold.

Test: the command fails deterministically with an authentication or authorization error, and the value cannot be obtained from the repo, the environment, or an already-authorized session. "I would rather not try" is not a block.

### 2. Invalidating ambiguity

Two readings of the request produce incompatible deliverables, and choosing one would waste the other.

Examples: "export the customer data" where one reading includes PII and the other is anonymized by contract; "make it faster" where the target is latency in one reading and bundle size in another.

Test: you can name the two readings, the different artifacts they produce, and why evidence cannot pick one. A choice you can make, record as an assumption, and reverse later is not a block.

### 3. Budget spent

The iteration or wall-clock cap in `GOAL.md` is reached with red gates.

Test: the count is in `STATE.md` and matches the contract. Reaching the cap is not a reason to claim done; it is the reason to hand off with the remaining work and the next action.

## Not Blocks

Failing tests, compile errors, a flaky gate (one re-run, then red), evidence-backed design choices, dependency/version mismatches, large diffs, or work authorized by `GOAL.md` (local edits, local checks, and actions explicitly listed under `Authorized external actions`) are normal loop work: decide, record in `STATE.md`, and continue. Reserve handoffs strictly for the three hard blocks above.

## One Handoff

One file per goal. If a second block appears after the first is resolved, append a dated section to the same `HANDOFF.md`; do not open a new file per question.

Never drip questions into chat while a handoff is open. The file is the channel.

## Anatomy

Use `templates/HANDOFF.md` for the exact skeleton. Each section earns its place:

- **Done** — evidence with criterion IDs, so the human does not redo finished work.
- **Remaining** — the exact next action, so resuming is mechanical.
- **The block** — the command and redacted error, distinguishing a missing key from a broken client.
- **Options** — real alternatives with cost and risk (not a single demand).
- **Recommendation** — one choice with its trade-off.
- **To resume** — exact input needed and first command on resume.
- **Guardrails** — the tempting shortcut to avoid while unblocking.

## Options That Are Actually Options

An option is a different way to unblock the goal, not a restatement of the same request.

Weak:

1. Give me the API key.
2. Don't do it.

Strong:

1. Provide a sandbox `EXCHANGE_API_KEY` — unblocks live verification of D3; cost: a few minutes; risk: none beyond normal sandbox use.
2. Point the test at the local mock server and amend D3 to contract-level verification — unblocks the run now; cost: the live integration stays unproven; risk: API drift goes undetected until the next real call.
3. Ship without the integration test and record it as a residual risk — unblocks delivery; cost: D3 stays unmet; risk: a broken sync reaches users.

The recommendation names the tradeoff: "Option 1, because it closes D3 with the least residual risk and the sandbox key is already issued."

## Resume After a Handoff

When the human provides what the block names:

1. Record the resolution in `STATE.md`: date, what was provided, and which blocker it clears.
2. If acceptance changed, add an amendment to `GOAL.md` with the user's decision and its reason.
3. Append a `## Resolution — <YYYY-MM-DD>` section to `HANDOFF.md` (`Provided`, `Consequence`, `Resumed at`). Keep the original block intact.
4. Re-run the gate that was blocked, fresh, and continue at the recorded next action.

On any later cold start, a dated `## Resolution — <YYYY-MM-DD>` after the block means the block is cleared; proceed at the resumed step. If the provided information is still incomplete, note exactly what remains missing once in the same file.

## Secrets

Name the variable or the store, never the value:

- Good: "`EXCHANGE_API_KEY` is unset in the test environment."
- Bad: pasting a key the user sent into the handoff, evidence, or a command line.

If a value arrives in chat, use it through the environment or the secret store and keep it out of every file the skill writes. A credential committed to `.goal/` is a leak with a helpful filename.

## Example

```markdown
# Handoff: exchange-rate-sync

- Date: 2026-10-21T15:40:02Z
- Status: blocked
- Block kind: missing access

## Done

- D1 — Sync client handles success, 429, and network timeout; evidence: EVIDENCE.md 2026-10-21T14:12:08Z / G1
- D2 — Unit tests pass; evidence: EVIDENCE.md 2026-10-21T15:02:44Z / G2

## Remaining

- D3 — Run the sandbox integration test — next action: `python3 -m pytest tests/integration/test_sync.py -q` after exporting the key; done when G3 is green.
- D4 — Final full-suite pass — next action: `python3 -m pytest -q`; done when G4 is green.

## The block

The sandbox integration test requires `EXCHANGE_API_KEY`. It is not set, not in `.env.example`, and the repo has no other credential source.

```
python3 -m pytest tests/integration/test_sync.py -q
E   RuntimeError: EXCHANGE_API_KEY is not set
```

## Options

1. **Provide a sandbox key** — unblocks D3 and the final pass. Cost: minutes. Risk: normal sandbox use.
2. **Run against the local mock and amend D3** — unblocks the run now. Cost: live behavior stays unproven. Risk: API drift is caught only in production.

## Recommendation

Option 1 — it closes D3 with no residual risk, and the sandbox key is separate from production.

## To resume

1. Export a sandbox `EXCHANGE_API_KEY` in the shell that runs the tests.
2. Invoke goal-runner on `.goal/exchange-rate-sync/`; it re-verifies G3 and continues at the integration command.

## Guardrails

- Keep credentials in environment/secret stores, keep the integration test enabled, and keep D3 runnable.
```

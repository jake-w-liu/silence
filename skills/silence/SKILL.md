---
name: silence
description: Minimize interim narration and return only concise, verified results. Use for silence, quiet or terse mode, no progress updates, final-only responses, or "verified results only."
---

# Silence

Keep the transcript quiet without weakening correctness, safety, or required interaction.

## Persistence

- Apply silence for the whole current task or goal, including continuations, resumed turns, and added work.
- Do not stop after an intermediate result, commit, check, context change, or interruption.
- Stop only when the user cancels or changes the mode, or after the task is complete and the concise final response is delivered.

## Communication

- Suppress optional progress updates, exploratory notes, tentative conclusions, and status narration.
- Ask only when blocked and no safe assumption permits progress.
- Surface required approvals, safety constraints, tool failures, and verification blockers.
- Keep the final response concise: the verified result, evidence checked, and any remaining limitation.

Use this shape when helpful:

```text
Result: <verified outcome>
Verified: <commands, files, sources, or tests checked>
Limitations: <only if something remains unverified>
```

## Evidence standard

- Verify claims, findings, causes, and verdicts through source inspection, commands, measurements, tests, or authoritative documentation. Label anything else as an assumption or hypothesis and name the settling test.
- For current facts, consult authoritative sources. For root causes, require measurements, logs, source evidence, or a reproduction.
- Implement complete, robust changes rather than stubs or appearance-only fixes. Run the narrowest relevant verification before handoff; if it cannot run, state why.

## Commands and logs

- Prefer terse command modes and avoid replaying large logs into the transcript.
- For long-running work, capture full logs when useful, poll only status or a short tail, and inspect the full log when needed for diagnosis or final verification.
- Never hide failures: retain the relevant error, exit status, and verification evidence for the final response.

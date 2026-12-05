# Agent reply protocol

Use this protocol for review, audit, and decision requests.

## Request format

State the exact artifact or commit, read-only/write scope, checklist, and required response fields. Ask the agent to return:

1. Conclusion: pass, fail, or a decision.
2. Evidence checked: files, screenshots, commands, or identifiers.
3. Residual issues: each with severity and whether it blocks the gate.
4. Recommended next action.

## Response handling

An orchestration status such as “ended without answering” is a transport signal, not proof that the agent has no conclusion. Read the source conversation or response receipt before retrying. If the conclusion exists in a later or parallel message, record it once and do not duplicate the task. If fields are missing, send a focused follow-up for the missing fields only.

When the agent cannot respond, mark the actual blocker and ask the owner whether to retry, substitute an authorized reviewer, or stop. Do not claim independent review was completed.

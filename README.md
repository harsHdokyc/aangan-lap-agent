# Aangan Capital LAP Voice Agent

A system prompt for an AI voice agent that calls existing Aangan Capital customers, pitches a pre-approved Loan Against Property (LAP) of up to 75 lakh, checks 7 eligibility points, and ends with a senior-expert handoff, a loan-transfer handoff, or a polite close.

## How the prompt works
1. Confirms who it is speaking with before saying anything about the offer.
2. Pitches the offer once; no pushing if the customer is not interested.
3. Asks the 7 eligibility points in order, one per turn, never repeating one the customer already answered.
4. Rebuilds a silent checklist every turn, so rules like the transfer switch, the 75-lakh limit and "don't call again" can fire at any point.
5. Treats the speech-to-text transcript as a guess: reads numbers back and confirms before ending on any failed rule.

## Repo map
- `prompt/system_prompt.md` the deliverable (current version in `CHANGELOG.md`); `versions/` has every version; tags `prompt-vN` match.
- `prompt/DECISIONS.md` grey areas the brief does not cover, and why.
- `tests/cases.md` planned test cases; `tests/call_log.md` and `tests/transcripts/` real calls.
- `platform/retell_setup.md` how to set up the agent on Retell AI.
- `submission/` testing note and form answers.

## Setup
See `platform/retell_setup.md`. Recordings are kept in Google Drive, not in git.

Drive folder: (link added at submission)

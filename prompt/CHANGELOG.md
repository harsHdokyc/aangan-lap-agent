# Prompt changelog

Versions match git tags `prompt-vN`. Copies live in `versions/`.

## v1 — 2026-12-09
- First full prompt from the 12-section blueprint.
- Variable change: Retell has no `current_date` / `current_day`, only `current_time` variants, so the prompt uses `{{current_time_Asia/Kolkata}}` and derives day and date from it (see DECISIONS.md D1).

## v2 — 2026-12-09
Source: judge paper review of v1 (not a real test).
- Busy customer now handled at any stage, not only in Stage 1 (before: mid-checklist "abhi busy hoon" would end the call with no callback).
- Every failed rule is confirmed once before ending, with either/or questions instead of yes/no (before: "salary cash mein aati hai, bank mein nahi?" could be answered with an ambiguous "haan").
- Item 5 asked in two turns, one question each.

## v3 — 2026-12-09
Source: judge paper review of v1, remaining items.
- Rates: removed contradiction. Agent may repeat only figures present in the product facts; otherwise defers to the expert.
- Customer corrections: latest answer wins and rules re-run.
- Transfer switch: closed loans and "low EMI on the new loan" do not trigger transfer.
- Multiple properties: agent pins down which property at item 1.
- Added: WhatsApp/SMS/other-number requests, tenure ranges, fractional amounts like dedh crore.

## v4 — 2026-12-09
Source: hindi-reviewer paper review of v1.
- Digits and English number words removed from Hindi example lines ("Thursday chhe baje", "Ek sau bees mahine").
- Number rule now says Hindi numbers in Hindi, English in English.
- "aamdani" added to words to avoid; pitch example shortened.

## v5 — 2026-12-09
Source: original company brief pasted into the workspace; check against section 4 (variables).
- Prompt now names every variable from the brief (current_date, current_day, current_time, conversation_history, customer_utterance) and says how each is supplied on Retell. No rule changed.

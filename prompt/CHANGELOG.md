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

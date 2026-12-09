# Prompt changelog

Versions match git tags `prompt-vN`. Copies live in `versions/`.

## v1 — 2026-12-09
- First full prompt from the 12-section blueprint.
- Variable change: Retell has no `current_date` / `current_day`, only `current_time` variants, so the prompt uses `{{current_time_Asia/Kolkata}}` and derives day and date from it (see DECISIONS.md D1).

# Decisions on cases the brief does not cover

Business rules from the brief are never changed. Each line below is a call we had to make.

| ID | Situation | Decision | Why |
|----|-----------|----------|-----|
| D1 | Date and time variables | Use `{{current_time_Asia/Kolkata}}` only; agent derives day and date | Retell provides no separate current_date / current_day |
| D2 | "Call me later" with no time | Offer two concrete slots (evening / tomorrow morning) | Gets a real callback time without pressure |
| D3 | Callback outside 9 am to 9 pm | Suggest nearest time inside 9 am to 9 pm | Indian telemarketing hours |
| D4 | Customer wants a human now | Explain expert calls after a few questions; if they insist, take callback time | No live transfer exists |
| D5 | Property in someone else's name only | Not sole or joint owner, so not eligible | Ownership rule needs the customer as owner |
| D6 | Mixed income (bank salary plus some cash) | Pass if main regular income reaches the bank | Brief's fail is "income in cash" |
| D7 | Cash deposited into the bank | Ask how paid; pass if it reaches the bank regularly | Same reasoning |
| D8 | Retired, homemaker, student, no income | Not salaried or self-employed, so not eligible (flag in testing note) | Brief only passes salaried or self-employed |
| D9 | Market value unknown | Ask a rough guess; if impossible, record "not sure" and continue | Brief passes any value |
| D10 | Tenure outside 3 to 15 | Explain range, ask to pick within it; refusal ends the call | Mirrors the amount rule |
| D11 | Customer cannot follow `language_to_speak` | Switch to the language they use | Better than a stuck call |
| D12 | Hindi script | Roman Hinglish for v1; test Devanagari on the platform voice and keep what sounds better | PRD says test both |
| D13 | Existing loan on this property is with Aangan Capital itself | Counts as transfer case | Brief: any existing loan on the property |
| D14 | Customer asks why rejected after "pre-approved" pitch | One calm line: pre-approval depends on basic checks; end | Avoids arguing |
| D15 | Callback taken mid-checklist | Answers are not carried over | Next call starts with empty history |

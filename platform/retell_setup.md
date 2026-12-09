# Retell setup (checked against docs.retellai.com on 2026-12-09)

Status: recommended settings. The candidate fills the "Actual" column after building the agent.

| Setting | Recommended | Actual |
|---------|-------------|--------|
| Agent type | Single Prompt agent | |
| Prompt | Paste `prompt/system_prompt.md` | |
| Model | Strongest offered, low temperature (about 0.2) | |
| Voice | Professional Indian-accent female voice (agent is Priya); compare 2-3 in Hindi and English | |
| First line | Agent speaks first: the identity line from Stage 1 | |
| End call | Add the built-in End Call tool; the prompt (section 12) says when to use it | |
| Interruption sensitivity | Medium | |
| Backchannel | Light | |
| Timezone | Asia/Kolkata (also pass `system_timezone` = Asia/Kolkata) | |

## Dynamic variables
Set under Security & fallback settings > Default Dynamic Variables. Values must be strings.

| Variable | Default for tests |
|----------|-------------------|
| company_name | Aangan Capital |
| customer_name | Rajesh Sharma |
| agent_name | Priya |
| agent_gender | female |
| language_to_speak | Hindi (make a second agent copy with English) |
| additional_context_from_rag | Leave as empty string for now |

`{{current_time_Asia/Kolkata}}` is a Retell system variable; no default needed.

`conversation_history` and `customer_utterance` are not injected: Retell passes the conversation to the model itself, and the prompt refers to "the conversation so far".

## Steps
1. Create the agent, paste the prompt, set the variables above.
2. Add End Call, pick the voice, set the first line.
3. Create simulation test cases from `tests/cases.md` (Import dialog gives the exact JSON template; reshape `tests/retell_cases.json`).
4. Run web calls and phone calls; follow `tests/call_log.md`.

Backup: Bolna (see `bolna_setup.md`) if the Hindi voice sounds unnatural.

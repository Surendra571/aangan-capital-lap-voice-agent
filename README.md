# Aangan Capital — Loan Against Property (LAP) Voice Agent

A prompt-engineering assignment to design and test a conversational AI voice agent for Aangan Capital's Loan Against Property (LAP) offer.

## Project objective

The agent contacts existing customers, explains the LAP offer of up to **₹75 lakh**, performs a preliminary eligibility check, and identifies whether the customer needs a fresh loan or support with an existing property loan.

The agent is a first point of contact only. It must not promise final approval, guaranteed disbursement, or a specific interest rate.

## Platform

- Voice platform: Retell AI
- Agent voice: Marissa (as configured during testing)
- Language coverage intended: English and Hindi
- Product: Loan Against Property (LAP)

> Test recordings (English and Hindi) and call logs are available in [`recordings/recording_links.md`](recordings/recording_links.md). Confirm the final language setting in Retell is set to `Hindi` when running Hindi-only calls.

## Repository contents

| Path | Purpose |
|---|---|
| `prompts/system_prompt.md` | Full agent system prompt |
| `test-cases/` | Test scenarios and conversation evidence |
| `test-results/evaluation_report.md` | Scenario-by-scenario evaluation |
| `recordings/recording_links.md` | Links to public audio recordings and call logs |
| `docs/setup_and_testing.md` | Retell setup and reproducibility notes |

## Eligibility rules implemented

1. Property type: residential, commercial, and industrial are eligible; agricultural is not.
2. Ownership: sole and joint ownership are eligible.
3. Original property documents must be available.
4. Maximum requested loan amount is ₹75 lakh. If a customer requests more, the agent asks whether they accept the ₹75 lakh maximum.
5. Salaried and self-employed customers are eligible, but income must be received through a bank account. Cash income is not eligible.
6. Collect the estimated current market value. No minimum property-value threshold is specified.
7. Loan tenure must be between 3 and 15 years.

Existing property-loan / EMI-reduction enquiries are routed to a loan-transfer specialist and do not continue through the fresh-loan qualification flow.

## Test status

See [`test-results/evaluation_report.md`](test-results/evaluation_report.md) for scenario-by-scenario results (including English and Hindi Retell transcripts and audio review). Wrong-person verification, busy-customer callback, and out-of-order answers have test templates in `test-cases/09`–`10` for additional verification.

## Recordings and call logs

Public Google Drive links (set to **Anyone with the link — Viewer**) are listed in [`recordings/recording_links.md`](recordings/recording_links.md). Do not upload API keys, credentials, or real customer personal information.

## Run / review

This is a prompt and evaluation deliverable, not a standalone software service. Review the prompt, inspect the test transcripts, and use the setup notes to reproduce the Retell agent configuration.

## Author

Surendra Kumar

## Latest Improvements & Testing

### Prompt Improvements
- Added clarification when customers provide a tenure range (example: 8–10 years).
- Added handling for missing or empty customer names.
- Improved language consistency so the agent maintains the customer's selected language during the closing message.
- Improved handling of unclear speech and speech-to-text errors.
- Strengthened eligibility checks and handoff conditions.

### Retell AI Configuration
- Platform: Retell AI
- Agent type: Single Prompt
- Voice: Marissa
- Languages tested: English and Hindi
- Prompt source: `prompts/system_prompt.md`

### Additional Testing
The following scenarios are included in the testing plan:
- Wrong-person verification
- Busy customer and callback request
- Out-of-order customer responses
- Successful Hindi conversation

Note: Mark a scenario as PASS only after completing and reviewing its call recording and transcript.

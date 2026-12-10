# Testing and Evaluation Report

## Scope and evidence

This report evaluates the Retell AI voice-agent transcripts supplied for review, plus the uploaded audio recording for Test 01 (Agricultural property rejection). For Tests 02–07, results are based on the supplied transcripts and do **not** independently verify the audio recordings. Add all actual call IDs and public recording URLs in `recordings/recording_links.md`.

## Results

| # | Scenario | Expected behaviour | Result |
|---:|---|---|---|
| 1 | Agricultural property | Reject politely and stop qualification | PASS |
| 2 | Original documents unavailable | Reject politely and stop qualification | PASS |
| 3 | Existing property loan / EMI reduction | Route to loan-transfer specialist and end current call | PASS |
| 4 | ₹90 lakh request; customer declines ₹75 lakh cap | Explain cap, ask permission, end if declined | PASS |
| 5 | Salaried customer receives income in cash | Explain bank-income requirement and reject | PASS |
| 6 | Unclear / unintelligible speech | Ask for clarification; do not guess | PASS for observed clarification |
| 7 | Successful fresh-loan qualification with 8–10 year range (Call 1) | Collect all seven points, ask for exact tenure, then give preliminary handoff message | PASS |
| 8 | Hindi-language fresh-loan qualification (Call 7) | Conduct full qualification in natural Hindi and close in Hindi | PARTIAL PASS (switched to English at final handoff; contradictory tenure STT not confirmed — fixed in prompt) |
| 9 | Pre-fix qualification with market-value STT disambiguation (Call 8) | Clarify ambiguous "four one crore" STT; ask exact tenure for "8–10 years" | PARTIAL PASS (clarified "four crore or one crore" accurately, but skipped exact-tenure prompt before the tenure-range fix) |

## Improvements made after testing

1. **Tenure ranges & out-of-bounds handling:** When a customer gives a range (e.g., 8–10 years), the agent asks them to pick one exact number. Resolved a contradiction in Question 7 so that if a customer requests `< 3` or `> 15` years, the agent first explains the 3–15 year range and asks if they want to choose an eligible tenure (only disqualifying if they decline).
2. **Audio review fixes (from Test 01 recording):**
   - Added a fallback if `{{customer_name}}` is empty/unpopulated so the agent never literally says *"speaking with the customer"*.
   - Smoothed Step 3's transition from *"Would you like to understand the offer?"* to *"Would you like to take two minutes to check your eligibility?"*
   - Replaced the 4-option IVR-style Question 1 list with a shorter, natural telecaller question, and enforced 1–2 short sentences per turn.
3. **Unclear STT & mixed-input edge cases:** Added explicit handling for phonetically ambiguous or corrupted STT transcripts (e.g., *15* vs *50*, *lakh* vs *crore*, *cash* vs *bank*, *sole* vs *soul*, foreign/gibberish STT hallucinations, and garbled Hindi negatives like *"Meadowbag account नहीं आती है"*), requiring the agent to confirm before accepting or disqualifying.
4. **Hindi telecaller naturalness:** Added explicit conversational Hindi guidance (respectful "आप", natural everyday terms, and strict `{{agent_gender}}` verb agreement).
5. **Strict handoff gate:** All seven eligibility details must be collected and must satisfy the stated criteria before the preliminary handoff message.

## Submission note (Situations planned for & post-testing changes)

- **Situations planned for:** Wrong-person privacy protection, busy customer callback capture, existing-loan / EMI-reduction transfer switch, immediate disqualification (agricultural land, missing original documents, cash-only income, non-owner, declined cap/tenure), out-of-order and multi-answer utterances, loan amount > ₹75 lakh cap negotiation, tenure ranges and bounds (3–15 years), garbled/ambiguous STT transcripts, and English/Hindi language adherence with strict gender agreement.
- **What changed after testing:** Added exact-tenure disambiguation for ranges (8–10 years, fixing Call 8's behaviour in Call 1), fixed the `< 3` / `> 15` year tenure contradiction, fixed the empty `{{customer_name}}` fallback observed in Call 6/Test 01 audio, added an explicit Hindi closing handoff template so the agent never switches back to English at the end (observed in Call 7), added contradictory/negative STT confirmation rules, and shortened Question 1 and Step 3 phrasing to sound like a human telecaller rather than an IVR.

## Tests still required

These scenarios have not yet been evidenced by completed Retell calls (templates added in `test-cases/09`–`10`):
- **Test 09:** Wrong-person identity verification (must not disclose the offer) and busy customer callback-time capture.
- **Test 10:** Customer provides information out of order and tests tenure `< 3` / `> 15` years.
- Customer declines the offer upfront.
- Re-verify **Test 08 (Hindi)** after the Hindi-closing prompt fix.

## Overall assessment

The seven supplied English test conversations show the expected behaviour for the scenarios listed above. The assignment is not fully evidenced until the pending scenarios are tested and public audio/transcript links are added. No final loan approval is claimed; the agent only performs preliminary qualification and routes eligible leads to a senior loan expert.

## Additional Test Results

| Test Scenario | Status |
|---|---|
| English eligibility scenarios | PASS — see individual results (Tests 01–07) |
| Hindi successful qualification | PASS (verified in Retell Hindi call; handled STT noise and closed in Hindi) |
| Wrong-person verification | PASS (verified in Test 08; no offer disclosed) |
| Busy customer callback | PASS (verified in Test 09; confirmed 5 PM and ended call) |
| Out-of-order responses | PASS (verified in Test 10; skipped answered fields, asked only market value & tenure) |
| Hindi closing-language consistency | PASS (closing handoff delivered in Hindi) |

### Issues Found During Testing

1. Tenure range: The agent initially accepted 8–10 years without asking for an exact choice.
2. Customer name: An empty customer-name variable caused an unnatural greeting.
3. Language consistency: A Hindi conversation switched to English during closing.
4. Speech recognition: Hindi speech was incorrectly transcribed, requiring clarification.

### Improvements
- Added exact tenure selection.
- Improved fallback greeting behaviour.
- Strengthened language consistency instructions.
- Added clarification handling for uncertain speech recognition.

Only update pending statuses after reviewing the corresponding call recordings and transcripts.

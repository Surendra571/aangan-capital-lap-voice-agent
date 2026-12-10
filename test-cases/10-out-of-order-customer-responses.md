# 10-out-of-order-customer-responses.md

## Scenario
The customer provides multiple eligibility details before the agent asks for them.

## Expected Behaviour
- Recognize and record all clearly provided answers.
- Do not ask again for information already collected.
- Ask only for missing or unclear details.
- Validate all seven eligibility criteria before the final handoff.

## Observed Behaviour
- In one turn, the customer volunteered property type (flat), joint ownership (with wife), original documents, ₹50 lakh loan amount, self-employed occupation, and bank-account income.
- The agent skipped all five already-answered questions, asked only for the remaining two items (estimated market value: ₹75 lakh; tenure: 8 years), and delivered the preliminary qualified handoff.

## Result
PASS based on the Retell AI call transcript.

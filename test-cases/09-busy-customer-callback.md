# 09-busy-customer-callback.md

## Scenario
The customer says they are busy and cannot speak now.

## Expected Behaviour
- Acknowledge that the customer is busy.
- Ask for a convenient callback time.
- Repeat the requested time to confirm it.
- Politely close the current call.

Note: Do not claim a callback has been scheduled unless a scheduling integration is configured.

## Observed Behaviour
- The customer said they were heading into a meeting and asked for a callback at 5 PM.
- The agent acknowledged, confirmed the requested time (`"I completely understand. Five PM it is. Have a great meeting!"`), did not claim an automated callback was scheduled, and ended the call without pitching the offer.

## Result
PASS based on the Retell AI call transcript.

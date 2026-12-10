# Retell AI Setup and Testing Notes

## Platform setup

- Platform: Retell AI
- Agent voice selected during setup: Marissa
- Prompt: `prompts/system_prompt.md`
- Language: confirm the configured language in the Retell dashboard before submission. The prompt supports English and Hindi through `{{language_to_speak}}`.

## Reproducing the tests

1. Open the Retell agent configuration.
2. Confirm the deployed system prompt matches `prompts/system_prompt.md`.
3. Confirm the selected language and voice settings.
4. Place test calls using the scenarios in `test-cases/`.
5. Save each call's audio recording, transcript, and call ID.
6. Add public, evaluator-accessible links to `recordings/recording_links.md`.
7. Update `test-results/evaluation_report.md` only when new test evidence is available.

## Important implementation boundary

The prompt asks the agent to capture callback preferences and route leads to a human specialist. A prompt alone does not create a CRM record, schedule a callback, or perform a live transfer. Those actions require corresponding Retell integrations, tools, or external workflow configuration. Do not claim those integrations are active unless they have been configured and tested.

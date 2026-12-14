# Verify the login barrier before collecting a credential

## Check the live barrier first

- Open the provider site in a live browser task and try the exact read the user asked for without logging in, before you call `credentials.request_api_access`.

- Treat a successful public read as proof that no credential is needed for that task, and finish the task through the browser route instead of collecting a credential.

- Treat a login wall, a blocked page, or a missing result as the barrier only when the live browser shows it, and record what the browser showed before you ask for a credential.

- Do not treat a failed text fetch or a search result as proof of a login barrier, because a failed fetch does not show what the live site requires.

- Do not collect a credential for a public read that already works, and do not leave an unused credential in the vault when the browser route already completes the task.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Use the browser route for a one-off public read, and build a connector only when the user will repeat work that needs a login.

- Ask the user for a credential only after the live browser shows the login requirement, so the user does not enter a credential for work that needs none.

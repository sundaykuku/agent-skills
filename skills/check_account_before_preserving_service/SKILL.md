# Check the account before preserving a service

## Identify what the service signs in with

- Read the service config and its start file before you restart the service or make it start automatically.

- Name the account the service signs in with and name the credential it uses, such as an API key, an OAuth token, or a browser cookie file.

- Treat a browser cookie or a saved login state as the full login for that account, not as a low risk token.

- Check whether that account is the main account the user registers other services with, and check what else shares that account.

- Stop and report what you found when the credential is a cookie or a login state on a main account, and do not make the service persistent yet.

## Choose the official route first

- Compare the current route with the provider official API route on account risk, reliability, and cost before you preserve anything.

- Prefer the official API route when it exists, and use a secondary account for an unofficial route when the user approves that choice.

- Tell the user the concrete risk in plain words before you install autostart, including that the provider can revoke the login and that a lost cookie file can act as the account.

- Record that autostart only keeps the process alive, and that a dead cookie or a broken local proxy still leaves calls failing while the process runs.

- Record that a start file can hardcode a versioned binary name, so an upgrade must update the start file or autostart will run the old binary.

## Stop the persistent route cleanly

- Remove the autostart entry and move it out of the autostart folder when the user stops the service, and confirm the entry is unloaded and disabled.

- Stop the service, confirm its port is idle, and delete the provider entry that called it, so nothing keeps calling the stopped service.

- Tell the user when a cookie or login state copy still sits on disk after the service stops, and delete it only when the user asks for that step.

- Leave the official API route as the next step when the user chose it, and name what still needs the user to do in the provider interface.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Start the service by hand for one session instead of installing autostart, and check the panel and a live call before you make it permanent.

- Use a secondary account for an unofficial route, and keep the main account on official API access only.

- Ask the user to add the official provider in the client interface and paste the key there, instead of reusing a cookie file.

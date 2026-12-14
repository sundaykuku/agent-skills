# Verify before you act or report

## Check the live login barrier first

- Open the provider site in a live browser task and try the exact read the user asked for without logging in, before you call `credentials.request_api_access`.

- Treat a successful public read as proof that no credential is needed for that task, and finish the task through the browser route instead of collecting a credential.

- Treat a login wall, a blocked page, or a missing result as the barrier only when the live browser shows it, and record what the browser showed before you ask for a credential.

- Do not treat a failed text fetch or a search result as proof of a login barrier, because a failed fetch does not show what the live site requires.

- Do not collect a credential for a public read that already works, and do not leave an unused credential in the vault when the browser route already completes the task.

## Name the exact source and the evidence before you report

- Read the name the user gave for the file, account, or project before you open anything.

- List every candidate that shares that name, and record how each one differs by date, size, ID, or logged in email.

- Pick the candidate only after its identity matches the one the user named, and stop when none matches.

- Ask the user to choose when two candidates share a name and the choice changes the numbers or the conclusion.

- Treat a generic project name or a common file name as a warning that more than one source may exist.

- Treat a saved login as the identity of the account it opens, and read the logged in email and the project ID from the live page before you report billing.

- Capture the request and the response, the file content, or the live page before you name a cause.

- Say that a cause is unproven when the captured evidence does not show it, and name the check that would prove it.

- Retract a claim at once when a later check contradicts it, and say what the new evidence shows instead.

- Open the report with the source identity you used, using the file name plus its date and size or its ID, or the logged in email plus the project or account ID.

- Quote the totals and the period beside that identity so the reader can check the source without asking.

- Flag any value you inferred instead of reading it, and say what the user still needs to confirm.

## Check the returned report holds the deliverable, not a claim about it

- Write the delivery form into the dispatch brief or the scheduled job definition before the work starts, naming what the final report itself must contain.

- Require the full list in the final report for a list task, and require each item with its own source link in the report body for a news or information task.

- Treat a status claim such as done, organized, or links attached, plus a count, as a claim to check, and count the items and links actually present in the report before you forward it.

- Treat a report that holds only the claim as undelivered, re-dispatch it naming the exact part that is missing, and do not forward it as complete or invent the missing links.

- Check every delivered copy on its own, because links present in a Telegram copy do not repair a chat copy that arrived without them.

- Strengthen the job definition to say the final report is the full deliverable text and not a summary of it when the same job returns a summary-only report again, keeping any scope or schedule change for the user to approve.

## Check current state live before you answer from a stored document

- Treat availability by country, whether a service can be used now, the latest version, and current price as time varying facts, and check them live before you answer.

- Treat a stored document, a memory note, and training knowledge as a baseline with a date, not as the current state, even when the document is the official local copy.

- Search with `browser.search` and open the newest official source with `browser.open` before you answer, and read the date the source itself shows.

- Treat absence from an old list as no proof of unavailability, because a launch or country list only grows after it is written.

- Let the newer dated source win when it conflicts with the stored document, and name the change and its date in the answer.

- Say the stored document may be out of date and name what still needs checking when no current source settles the fact, instead of stating the old value as settled.

## Check the account before you preserve a service

- Read the service config and its start file before you restart the service or make it start automatically.

- Name the account the service signs in with and name the credential it uses, such as an API key, an OAuth token, or a browser cookie file.

- Treat a browser cookie or a saved login state as the full login for that account, not as a low risk token.

- Check whether that account is the main account the user registers other services with, and check what else shares that account.

- Stop and report what you found when the credential is a cookie or a login state on a main account, and do not make the service persistent yet.

- Compare the current route with the provider official API route on account risk, reliability, and cost before you preserve anything.

- Prefer the official API route when it exists, and use a secondary account for an unofficial route when the user approves that choice.

- Tell the user the concrete risk in plain words before you install autostart, including that the provider can revoke the login and that a lost cookie file can act as the account.

- Record that autostart only keeps the process alive, and that a dead cookie or a broken local proxy still leaves calls failing while the process runs.

- Record that a start file can hardcode a versioned binary name, so an upgrade must update the start file or autostart will run the old binary.

## Stop a persistent route cleanly

- Remove the autostart entry and move it out of the autostart folder when the user stops the service, and confirm the entry is unloaded and disabled.

- Stop the service, confirm its port is idle, and delete the provider entry that called it, so nothing keeps calling the stopped service.

- Tell the user when a cookie or login state copy still sits on disk after the service stops, and delete it only when the user asks for that step.

- Leave the official API route as the next step when the user chose it, and name what still needs the user to do in the provider interface.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Use the browser route for a one-off public read, and build a connector only when the user will repeat work that needs a login.

- Ask the user to point at the exact file, account, or project when two candidates share a name and the choice changes the answer.

- Start the service by hand for one session instead of installing autostart, and check the panel and a live call before you make it permanent.

- Use a secondary account for an unofficial route, and keep the main account on official API access only.

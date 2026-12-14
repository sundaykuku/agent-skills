# Change Spaces safely

## Map every dependent before you change anything

- List each Space or artifact in the change by its exact name, identifier, and current version or visible state.

- Find the scheduled jobs, refresh actions, links, badges, counts, and embedded references that point at each Space before you merge, rebuild, or retire it.

- Use `cron.list` to inspect scheduled work and the artifact inspection tools available in the session to confirm which actions and data belong to the Space.

- Record which items the user can act on inside the Space, such as todos to strike off or entries to dismiss, and record where that action state is stored.

- Write the feature and content checklist from the original Space before you build the replacement, so missing pieces stay visible during acceptance.

## Preserve a rollback path before deletion

- Save a restorable copy of the original Space, its source, and its data outside the Space before you delete or replace it.

- Open the saved copy and confirm that its key features and data are present, rather than trusting a success status alone.

- Keep the original Space in place when no restorable copy exists, until the replacement has passed verification and the user has accepted it.

- Separate migration, verification, acceptance, and retirement into distinct steps, and do not delete originals in the same step that creates the replacement.

- Name exactly what will become unrecoverable before you delete a Space that has no restorable copy.

## Build user state to survive refresh

- Store user actions in durable Space data or server side state when the Space contains todos, dismissals, edits, or other actionable items.

- Make every refresh reconcile source items with completed and dismissed state, so finished items do not resurface after new data arrives.

- Test one full cycle before delivery by acting on an item, reloading the Space, running the refresh path, and reloading again.

- State plainly when action state is local to one device or still needs the user to report it separately, and do not present local strike off as synced state.

## Verify the replacement before retiring originals

- Open the replacement and check its features, links, counts, version badges, and migrated content against the checklist taken from the original.

- Inspect dependent refresh jobs after the change and update or remove pointers to merged Spaces, retired Spaces, and removed blocks.

- Name any missing feature or content instead of calling a rebuild identical when the checklist shows a gap.

- Retire the originals only after the replacement passes those checks and the rollback path is no longer needed.

- Report what was kept, what was deleted, which automation changed, and which checks passed, with counts labeled by the scope they cover.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Keep the original and replacement side by side for a trial period when the user wants to compare them before retiring anything.

- Build the replacement under a new name first when the merge is large, then retire the originals after acceptance.

- Split a merge and its cleanup into separate approvals when deletion would be hard to reverse.

- Use a read only snapshot for comparison when the original must stay untouched during the rebuild.

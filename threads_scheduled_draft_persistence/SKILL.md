# Keep a scheduled Threads draft intact

## Save the exact copy before the run ends

- Find the routine workspace folder from the schedule definition before writing the file.

- Write the full draft text to a dated file in that folder before the scheduled run ends.

- Include every source link and every candidate post link in that file exactly as it will be shown to the user.

- Record the status of each item in the file, such as draft ready for approval, provisional wording, or deliberately skipped for a thin day.

- Mark any provisional wording as provisional in the file, so it is never presented as final wording.

- Save the file even when the run ends without a publishable draft, so the next run can see that the skip was deliberate.

- Never write a credential, token, or password into a draft file.

## Protect the saved copy from concurrent writes

- Save the draft in a file used only for that routine and that run, and never use a shared daily log as the only copy of the draft.

- Write the draft file before any other memo or log write for the same run, and do not write the draft and a memo to the same file at the same time.

- Read the draft file back with `muse.read` before the run ends, and confirm the full text and every link are present in the file.

- Rewrite the full draft from its sources and read it back again when the read back shows only headlines or missing links, and do not end the run until the read back is complete.

- Keep files for different routines and different runs separate by routine name and date, and do not overwrite an existing file for a different run.

## Present the saved copy without rebuilding it

- Read the latest saved file with `muse.read` at the start of the next run for that routine.

- Present the saved text and links verbatim when approval is requested.

- Replace a provisional line only with wording the user supplies, and use that wording verbatim.

- Ask for fresh approval whenever the text, media, destination, or links change after the saved copy was shown.

- Publish only the version the user approved, and save that approved version back to the same file.

- If the saved file is missing, say so plainly and rebuild the draft from its sources instead of presenting a summary as if it were the exact copy.

## Keep the record usable

- Name each file with the routine name and the date, and keep one file per run.

- Check that each link in the saved copy appears once across the post text and its source list before asking for approval.

- Archive superseded drafts after the approved version is saved, so an old draft cannot be presented by mistake.

## Available connectors

- [Threads](/opt/hatch/connectors/threads/CONNECTOR.md) for text and media posts, carousels and replies.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Use the platform scheduling that the connector supports when the user has already approved the exact post, instead of holding the copy only in chat.

- Keep the morning news draft and the evening reply candidates in separate files, so one routine cannot overwrite the other.

- Present fewer candidates or none on a thin day, and record the reason in the file, rather than padding the list to reach a count.

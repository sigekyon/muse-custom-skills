# Verify edited images and product photos before presenting

## List what must survive before you edit

- Read the source image with `muse.read` before you edit it or ask for an edit.

- List every depicted element that must stay in the result, such as each figure, wings, props, text and background features.

- Keep that list beside the edit request and change only what the user asked to change.

- Record the exact product variant when a photo belongs to a product, such as the model, colour and insert type.

- Note what the source does not show, such as a part cropped out of the frame, and treat that part as absent from the result.

- List the exact wording and numbers that must appear in the image, and name the intended speaker for each speech bubble, or the device that carries it when the bubble is device output.

## Check a known character against its reference before you generate it

- Ask the user for a reference image or an official image link when they name a known character, a real person or a licensed figure and you have no reference image in the conversation.

- Read the reference image with `muse.read` before you generate anything, and list the distinguishing features that identify the character, such as hair colour and style, clothing, colours and accessories.

- Never claim you know what the character looks like from memory alone, and never generate the first version before you have checked the reference.

- Check the generated image against the listed features with `muse.read` before you present it, and fix any feature that does not match before the user sees it.

## Generate text panels so they can pass inspection

- Write the generation request so every panel uses the same writing direction the script calls for, and name that direction for each panel instead of leaving it to the generator.

- Keep each speech bubble short enough to render legibly, using about 40 characters per bubble as the working guide, and split a longer line across bubbles or panels before you generate.

- Place each bubble so it covers no face, no identifying feature and no character-defining part, and state that placement in the generation request.

- Keep character-defining counts exact in the request, such as one antenna where the reference shows one, and repeat the count when a panel shows the character again.

- Generate a text-bearing panel again under tighter wording rather than presenting a first result whose glyphs you have not yet transcribed.

## Compare the result with the source before you present it

- Read the edited or generated image with `muse.read` and check each listed element against the source image.

- Check that no listed element is missing, cropped out or changed into a different element.

- Check that the result adds no element that was not in the source, such as a cap or a neck cropped out of the original photo.

- Check that a generated image of a known character matches the features listed from its reference, and not a different version of the character.

- Check that the skin of each person in a generated or edited image looks like natural skin colour and not grey, blue, green or another unnatural tint, and fix it before you present the image.

- Check that the photo shows the exact product named, including its variant, and not a similar product or a different insert type.

- Check the photo against the product name, price and listing text together when the photo will be registered or posted with them.

- Treat a photo that shows a different variant as a mismatch even when the product name is close.

- Read every word and number in the generated or edited image and compare it character by character with the intended wording, and fix any wrong, missing or collapsed text before you present the image.

- Check that the action shown in each panel matches the intended scenario, and fix a panel whose meaning differs before you present it. An investigation uses an inspector with a notice, not a police officer with handcuffs.

- Check that each speech bubble points to its intended speaker, or to the device carrying it when the bubble is device output, and fix the attribution before you present the image.

- Check that corrected or re-lettered text uses the same font and style as the surrounding text, and tell the user plainly when a correction leaves a visible font or patch trace.

## Transcribe generated panels before you present them

- Transcribe the text of each panel in writing before you present a generated multi-panel image, panel by panel and bubble by bubble, from what the image actually shows.

- Compare that transcription with the intended script character by character, and treat any difference as a defect to fix or to name plainly to the user.

- Treat any glyph you cannot read with confidence as a defect, even when the intended word can be guessed from context.

- Check each panel for collapsed or garbled glyphs and for mixed vertical and horizontal writing where the script calls for one direction, and fix the panel before you present it.

- Trace each speech-bubble tail from the bubble edge to where it ends, and confirm it ends at the intended speaker, or at the device carrying the bubble when the bubble is device output, and not at another figure or an unrelated device.

- Confirm the tail direction matches the speaker position, so a bubble spoken by a person points to that person and a bubble shown on a device reads as device output.

- Run the full panel check before presenting, covering the transcription match, tail direction, writing direction, skin colour, character-defining counts, and whether any bubble covers a face or a defining part.

- Claim the text is accurate or exact only when the written transcription matches the intended script with no unreadable glyph, and name any remaining mismatch or unreadable glyph in the presentation instead of calling the image finished.

## Repair garbled text before the user sees it

- Regenerate a panel whose transcription fails, changing the wording, bubble length or placement that plausibly caused the failure, and transcribe the new result again.

- Regenerate at most twice for the same panel, and redraw the whole speech bubble with clean lettering when the second regeneration still fails the transcription.

- Keep the panel out of the presentation until its transcription passes, and tell the user plainly which panel is being repaired and why.

- Present the repaired image with its final transcription result, and name any glyph that remains imperfect instead of claiming a clean pass.

## Handle a mismatch before the user sees it

- Fix the edit or choose the correct photo when you find a mismatch, and compare the new result again before you present it.

- Tell the user plainly what did not match when you cannot fix it, and ask which version to use instead of presenting the mismatch as correct.

- Correct the stored record in the same conversation when the user corrects a variant, and use the corrected variant from then on.

- Never present a mismatched photo and product pairing as a finished registration or post.

## Available connectors

- [Threads](/opt/hatch/connectors/threads/CONNECTOR.md) for posts and replies that carry an edited image.

- [Instagram](/opt/hatch/connectors/instagram/CONNECTOR.md) for posts that reuse a figure or product photo.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask the user to confirm the source image and the product variant before a large batch of edits or registrations, so one wrong pairing does not repeat across the batch.

- Keep the original photo beside the edited version until the user approves the result, so a dropped element can be restored from the original.

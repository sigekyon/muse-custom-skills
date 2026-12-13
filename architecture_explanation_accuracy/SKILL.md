# Architecture explanation with verified names and layers

## Verify each name and owner before you explain

- Read the source for each part before you label it, such as connector docs with `muse.connector_search`, skills with `muse.skill_search`, and workspace files with `muse.read`.

- Write each part by its exact product, model, service or data store name from its source, and never substitute a similar name from another provider.

- Separate the product that hosts the work from the model that reasons, the connections registered with the product, and the workspace or data store that holds records. Muse is the product, Muse Spark is the model inside it, and Anthropic Claude is a different company's model.

- Name the owner of each connection and record store, and name who merely uses it. Draw containment only for verified ownership and draw use as an arrow.

- Mark any name or layer you cannot verify as unverified in the explanation instead of guessing it.

## Draw one flow and placement diagram first

- Draw one diagram that shows both the flow of requests and records and the place where each part lives.

- Keep parts that sit side by side under the same owner side by side in the diagram, and never chain them in series only because one uses another.

- Label each arrow with what passes along it, such as a request, a written record or a verification read.

- Add a second diagram only when the user asks for more detail or one diagram cannot show a decision the user must make.

- Cut any part of the diagram that does not change the user's understanding of the flow or the placement. Correct content the user does not need is noise.

## Check the finished diagram against its sources

- Read every label in the finished diagram and compare it with the source name character by character.

- Check every containment box against the ownership you verified and every arrow against the real direction of the flow.

- Present the diagram with a short list that names the owner, the executor, the record location and the verifier for the flow.

- Fix a wrong label or layer everywhere it appears in the artifact before you present it, and say plainly what you changed.

- Answer a user's question about a name or layer from the verified sources, and redraw the diagram when the correction changes a layer.

## Available connectors

- [Zapier](/opt/hatch/connectors/zapier/CONNECTOR.md) for trigger, action and workflow placement in automation diagrams.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Explain a new part through a system the user already knows before you draw it, then return to the exact names in the diagram.

- Show the real record or run history beside the diagram when the user needs to verify the flow after the fact.

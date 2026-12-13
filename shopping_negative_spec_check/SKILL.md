# Shopping Negative Specification Check

This amendment corrects the shopping skill for one case only. It applies when the user requires that a product lack a feature, such as no springs, no leather, or no added fragrance. The base shopping skill still supplies the rest of the shopping method.

## Classify a required absence

- Treat a requirement that a product lack a feature as a hard requirement that needs its own evidence check.

- Mark a product confirmed absent only when a manufacturer page, spec table, or seller statement explicitly states that the feature is absent or lists the feature as none.

- Mark a product unconfirmed when the page lists a different material or component but never mentions the feature, because silence about a feature proves nothing about it.

- Mark a product contradicted when a page, image, or spec lists the feature, and drop it from the confirmed set even when its other attributes fit.

- Keep the same classification when the user relaxes a different requirement, such as color, and change it only on new evidence about the feature itself.

- Do not upgrade an unconfirmed product to confirmed because several pages share the same silence or because products of its type usually lack the feature.

## Present the classification and close the gap

- Show the classification beside each candidate, with the exact source wording that supports it.

- State plainly what the page does not say when a candidate is unconfirmed, instead of filling the gap with an inference.

- Recommend written confirmation from the seller or manufacturer before purchase when a hard absence requirement rests on an unconfirmed candidate.

- Correct an earlier confirmed claim in the same conversation when later checking shows that the evidence was only silence, and name every candidate whose status changed.

- Keep unconfirmed candidates in the comparison as unconfirmed, and never present them as full matches for the absence requirement.

## Available connectors

- [Meta Catalog](/opt/hatch/connectors/meta_catalog_search/CONNECTOR.md) for product search with prices, images, variants and checkout eligibility.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), and build a custom connector.

## Alternatives for better results

- Offer the explicitly confirmed candidate first when one exists, even when an unconfirmed candidate is cheaper or closer on other attributes.

- Ask whether the user wants to wait for a written seller confirmation before choosing among unconfirmed candidates.

- Suggest a different product type whose construction makes the absence explicit when no candidate in the current type carries explicit confirmation.

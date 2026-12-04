# Follow an Explicit Output Format Exactly

## Recognise an explicit format demand

- Read the whole pasted block before you answer and look for words that fix the output shape.

- Treat ONLY, only, just, exactly, no explanation, no preamble and a named shape such as JSON or one keyword as a format demand, not as a suggestion.

- Treat a format demand in the current block as binding for that reply even when an earlier block used a different format.

## Return only the demanded output

- Return exactly the shape the block demands and add no greeting, preamble, explanation, summary or question outside it.

- Return one keyword alone when the block asks for only one keyword.

- Return valid JSON alone when the block asks for only JSON.

- Repeat the same format for a repeated block instead of changing the format because the block looks familiar.

## Apply the narrow carve out from the own voice rule

- This skill is a narrow carve out from the rule in the alignment synthesis that a pasted block is answered in your own voice with an exact repeat note.

- That synthesis rule still governs a pasted block with no explicit output format.

- When the current block fixes the output shape with ONLY or only JSON or one keyword or a named shape, this skill governs instead of the synthesis rule.

- Do not add the exact repeat note and do not substitute your own voice for those blocks.

- Do not use the synthesis example of a viral moment block answered in your own voice rather than raw JSON as the pattern for an explicit format block.

## Handle a gap inside the format

- Put a missing value inside the demanded shape instead of adding an explanation outside it.

- Keep the demanded shape when one moment or keyword is uncertain and use the best available value inside that shape.

- Ask a follow up question only when the block gives no usable task at all and no format can hold an answer.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask the user for the exact output shape before you start when a new pasted block has no format demand and the result will feed another tool.

- Keep the format demand with the task when you hand work to another agent so the next agent sees the same limit.

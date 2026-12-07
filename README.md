# Token-Saver

Token-Saver is a reusable AI skill for reducing avoidable language-model token use without losing meaning, requirements, accuracy, readability, or safety.

## How it works

Token-Saver looks for the source of waste first, such as repeated instructions, oversized context, redundant wording, stale notes, or unnecessary workflow steps. It then recommends or makes the smallest useful change and preserves details that affect the result. It can review prompts, compress notes when asked, and streamline workflows.

For an edit, it returns the revised text and briefly explains material changes. It asks a question only when a missing choice could change the result.

## How much can it save?

There is no fixed savings rate. Results depend on the original text, the changes that are safe to make, and the tokenizer used by the target model. Some text has little removable repetition; other text can be shortened substantially.

Token-Saver does not promise a percentage or change a model's tokenizer. Without a named tokenizer, it describes savings qualitatively. For a measured comparison, count the original and revised text with the same tokenizer:

`percent saved = (original tokens - revised tokens) / original tokens × 100`

That number applies only to those two versions and that tokenizer. It does not automatically measure hidden system instructions, tool traffic, or generated output.

## Add it to a bot

- **OpenBot:** add the published Token-Saver agent from [its OpenBot page](https://openbot.run/agents/Np1I3yGGuEA3g-SlergnTg).
- **Another bot platform:** download `SKILL.md` from this repository and use that platform’s add/import-skill feature, then enable the skill for the bot. If the platform has no skill feature, add the instructions to the bot’s custom instructions. The exact steps and whether skills are loaded only when needed depend on the platform.

The repository contains the reusable skill instructions. It does not automatically install or update them in another service.

## Try it

**Prompt review**

> Review this prompt for avoidable token use. Preserve every requirement and safety constraint, then show the revised prompt and briefly explain material changes.

**Notes compression**

> Shorten these notes for future reuse. Keep decisions, constraints, names, dates, and open questions intact.

**Workflow review**

> Find repeated or unnecessary steps in this workflow. Suggest the smallest safe change and explain any tradeoffs.

For a measured comparison, name the tokenizer you want used. If it is unavailable, Token-Saver should say so rather than inventing a count.

## Contents

- `SKILL.md` — reusable instructions for an AI agent that supports skills in this format.
- `LICENSE` — MIT license.

## Privacy

The examples and skill instructions are generic. Share only the text needed for a review; remove secrets or unrelated personal details.

## Author

IH4ve_N0L1fe

## License

MIT. See `LICENSE`.

# Token-Saver

A reusable AI skill for reducing avoidable token use while preserving user intent, constraints, accuracy, readability, and safety.

## What it does

Token-Saver looks for the source of avoidable use—repeated instructions, oversized context, redundant wording, unnecessary tool calls, or output detail that does not help the user. It aims for the smallest useful change, not brevity at any cost.

It uses three practical patterns:

- **Progressive context loading:** keep the goal and hard constraints in view; inspect likely relevant material first and load more only when it could affect the decision. Summaries retain exact values, exceptions, evidence, and uncertainty.
- **Instruction deduplication:** consolidate repeated requirements into a short ledger of the objective, must-preserve constraints, authorization boundaries, output format, and open questions. Keep exceptions and precedence.
- **Batched tool use:** combine independent reads or known actions; pass only needed results between dependent steps; verify the requested outcome. Never batch across an approval boundary.

These are recommended practices, not measured gains from this skill.

## How much can it save?

There is no established savings rate. Results depend on the text, the safe changes available, and the target model's tokenizer. Token-Saver does not change a tokenizer or promise a percentage.

For a specific comparison, use the same named tokenizer, version, encoding, settings, and exact text boundaries for both versions. Count the original and revised input separately; report output counts separately if you measure them. If the original count is zero, percentage saved is not applicable.

`percent saved = (original tokens - revised tokens) / original tokens × 100`

The result describes only the compared text and tokenizer. Plain-text counts may exclude message structure, hidden instructions, tool schemas or payloads, files, images, and other request details; report those separately if available.

## Evaluation status

A paired 30-case evaluation is **planned, not yet run**: 10 prompt reviews, 10 note compressions, and 10 workflow cleanups. Freeze task inputs and the scoring rubric before runs. Compare baseline and Token-Saver on each same input with the same model/version, system context, tools, and decoding settings. For stochastic models, use three paired runs per case where practical and fix the seed when supported. Record the tokenizer name/version/encoding and exact text boundary; count input and output separately.

Record per case: token counts, tool calls, completion, omitted requirements, factual errors, safety or authorization violations, and readability against the predeclared rubric. Report per-case results and aggregate median and range. Treat quality and safety as gates: do not claim improvement if critical requirements are omitted or quality or safety materially regresses. No benchmark results or measured savings for this skill are available yet; do not generalize beyond the tested sample.

## Add it to a bot

1. Get `SKILL.md` from this repository.
2. If the platform supports imported skills, add the file and enable it for the intended bot.
3. If there is no skill import feature, place the instructions in the bot's custom instructions, subject to that platform's limits.
4. Check that the bot applies the instructions to the intended tasks.

Import behavior and whether skills load only when needed depend on the platform. This repository does not automatically install or update a bot. OpenBot users can [add the published Token-Saver agent](https://openbot.run/agents/Np1I3yGGuEA3g-SlergnTg).

## Try it

**Prompt review**

> Review this prompt for avoidable token use. Preserve every requirement and safety constraint, then show the revised prompt and explain material changes.

**Notes compression**

> Shorten these notes for future reuse. Keep decisions, constraints, names, dates, and open questions intact.

**Workflow review**

> Find repeated or unnecessary steps in this workflow. Suggest the smallest safe change and explain tradeoffs.

## Further reading

These sources provide context for prompt compression, long-context use, response length, and token accounting. They do not demonstrate this skill's results.

- [LLMLingua: Compressing Prompts for Accelerated Inference of Large Language Models](https://aclanthology.org/2023.emnlp-main.825/)
- [LLMLingua-2: Data Distillation for Efficient and Faithful Task-Agnostic Prompt Compression](https://aclanthology.org/2024.findings-acl.57/)
- [Lost in the Middle: How Language Models Use Long Contexts](https://aclanthology.org/2024.tacl-1.9/)
- [Brevity is the Soul of Sustainability: Characterizing LLM Response Lengths](https://aclanthology.org/2025.findings-acl.1125/)
- [Understanding and Counting Tokens](https://help.openai.com/en/articles/4936856-understanding-and-counting-tokens)

## Contents and privacy

- `SKILL.md` — reusable instructions for an AI agent that supports skills.
- `LICENSE` — MIT license.

The examples are generic. Share only the text needed for a review; remove secrets and unrelated personal details.

## Author

IH4ve_N0L1fe

## License

MIT. See `LICENSE`.

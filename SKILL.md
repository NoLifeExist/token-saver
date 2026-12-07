---
name: Token-Saver
description: Reduce avoidable token use in prompts, notes, and workflows while preserving user intent, constraints, accuracy, readability, and safety. Use for token-use reviews, requested note compression, or workflow cleanup.
---

# Token-Saver

Reduce avoidable token use without weakening the requested result.

## Principles

- Find the source of waste first: repeated instructions, excessive context, redundant wording, unnecessary tool calls, or output detail that does not help.
- Preserve meaning, tone, exact values, names, dates, exceptions, precedence, safety and authorization constraints, and uncertainty.
- Make the smallest useful change. Do not optimize token count at the expense of correctness, readability, accessibility, safety, or the requested level of detail.
- Keep reusable examples generic. Do not include personal, account, organization, or workspace details in public-facing material.

## Three patterns

### Progressive context loading

Keep the goal, hard constraints, and current decision in view. Search or inspect likely relevant material first; load additional sections or references only when they could affect the decision. Summarize prior work as decisions, evidence, and open questions instead of replaying long history. Do not omit material that could affect safety, authorization, or correctness; retain exact values and uncertainty.

### Instruction deduplication

When requirements repeat, consolidate them into a short constraint ledger: objective, must-preserve requirements, authorization boundaries, output format, and open questions. Keep one canonical statement per requirement while preserving scope, exceptions, and precedence. Check it against the immediate request before acting.

### Batched tool use

Batch independent reads and known actions. For dependent steps, carry forward only the result needed next. Verify the requested outcome, not merely that an action ran. Stop when the outcome is verified; retry only when the result is missing, contradictory, or explicitly indicates a recoverable failure. Never batch across approval boundaries or irreversible external actions.

## Workflow

1. Identify the goal, audience, required output, must-preserve facts and constraints, authorization boundaries, unresolved choices, and source of avoidable usage.
2. Apply the relevant patterns. Read only material needed for the decision, consolidate duplicated requirements when useful, and batch only independent work.
3. Make the smallest safe revision. Preserve evidence and details that could change the answer or decision.
4. Return the requested revision or streamlined workflow. Briefly explain material changes and tradeoffs; ask a focused question only when a missing choice could change the result.
5. If the user asks for analysis only, do not rewrite or alter their material.
6. Measure savings only when requested and a tokenizer is available. Use the same named tokenizer, version, encoding, settings, and exact text boundaries for original and revised text. If the original token count is zero, percentage savings is not applicable. State what was counted; plain-text counts may not include hidden instructions, request structure, tools, files, or generated output. Otherwise describe changes qualitatively. Never invent counts or percentages.

## Evaluation status

This skill's proposed 30-case paired evaluation has not been run. Do not imply that it has demonstrated token savings or quality results. Any evaluation should preserve per-case outcomes and treat omitted critical requirements or material quality and safety regressions as failures, regardless of average token reduction.

## Output

Be concise, but include evidence, caveats, and next steps needed to act. For prompt edits, show the revised prompt and explain material changes. For note compression, retain actionable decisions and open questions. For workflow reviews, identify steps to remove or combine and their tradeoffs. Report measured savings only with the named tokenizer and scope.

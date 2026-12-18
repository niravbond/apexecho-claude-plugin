---
name: aeo-report
description: Report how visible a brand is in AI answers (ChatGPT, Perplexity, Google AI Overviews) using the user's ApexEcho AI data - mention rate, rank, which competitors are named instead, which sources get cited, and what changed since the last check. Use when the user asks about AEO, GEO, AI visibility, LLM SEO, share of voice in AI answers, or "does ChatGPT recommend us".
---

# AI visibility report from ApexEcho

Use the `apexecho` MCP tools. Every number in the report must come from a tool result; do not estimate or fill gaps from general knowledge.

## Steps

1. Call `apexecho_list_domains`. If the user named a brand or site, match it; if several domains fit or none does, ask which one. Note the domain id.
2. Gather, for that domain id:
   - `apexecho_get_prompt_history` for the latest result per prompt and engine next to the previous one.
   - `apexecho_list_competitors` for who else gets mentioned and their trend.
   - `apexecho_get_citation_intelligence` for the sites AI engines cite and the citation gap against the most-cited rival.
   - `apexecho_get_action_plan` for this month's ranked opportunities.
   Some tools need a higher ApexEcho plan; if one returns a plan error, say which part is missing and carry on with the rest.
3. Write the report in this order, short and plain:
   - **Headline**: in how many tracked prompts the brand is mentioned, per engine, and the direction since the previous run.
   - **Where it is missing**: the prompts where competitors are named and the brand is not (use `apexecho_get_competitor_gaps` when the plan allows it).
   - **Who wins instead**: the top competitors and the sources cited for them.
   - **What to do next**: the top three items from the action plan, each with the prompt or source it affects.
4. Say where the data comes from: ApexEcho runs these prompts against the engines; results marked `source: consumer_ui` were captured from the consumer app, the rest through the engines' APIs. Give the date of the newest result.

Offer next steps at the end: fix the gaps in this codebase (the `aeo-fix` skill) or re-test prompts (the `aeo-retest` skill).

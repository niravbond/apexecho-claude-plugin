---
name: aeo-fix
description: Turn the user's ApexEcho AI findings into changes in the website codebase that is open in Claude Code - pages, FAQ and comparison content, structured data, llms.txt and robots.txt rules for AI crawlers - aimed at the prompts where AI engines skip the brand. Use when the user asks to improve AI visibility, fix AEO gaps, or act on an ApexEcho action plan in their site's code.
---

# Fix AI visibility gaps in the site's code

This skill works on the website repository open in the current session, using ApexEcho data to decide what to change.

## Steps

1. Get the evidence from ApexEcho first:
   - `apexecho_list_domains`, then confirm with the user that the open repository is the site for that domain.
   - `apexecho_get_competitor_gaps` (or `apexecho_get_prompt_history` when gaps need a higher plan) for prompts where the brand is not mentioned.
   - `apexecho_get_prompt_test` on two or three of those prompts to read the AI answer, the citations and ApexEcho's recommendations.
   - `apexecho_get_citation_intelligence` for the sources engines trust in this category.
2. Look at how the site is built before proposing anything: framework, where pages and content live, how metadata and structured data are set, and whether `robots.txt` and `llms.txt` exist.
3. Propose a short plan, one line per change, each tied to the prompt or recommendation it answers. Typical changes:
   - A page or section that answers the missed prompt directly, in the words people use, with facts a model can quote (pricing, integrations, who it is for).
   - FAQ content with `FAQPage` JSON-LD, and `Organization` and `Product` or `SoftwareApplication` JSON-LD with accurate details.
   - Comparison or alternatives pages where competitors win the prompt.
   - `robots.txt` rules that let AI crawlers (GPTBot, OAI-SearchBot, PerplexityBot, Google-Extended, ClaudeBot) read public pages, if the user wants that.
   - An `llms.txt` that lists the key pages.
   Off-site work (getting listed on the review sites and directories that engines cite) cannot be done in code; list it separately.
4. Make the changes only after the user agrees with the plan. Follow the codebase's own conventions and keep claims factual; never invent customers, numbers or reviews.
5. After the user ships the changes, suggest re-testing the same prompts with the `aeo-retest` skill.

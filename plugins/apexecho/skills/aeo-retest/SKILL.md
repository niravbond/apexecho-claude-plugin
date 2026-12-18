---
name: aeo-retest
description: Re-run ApexEcho AI prompt tests after site or content changes and compare the new AI answers with the earlier ones (mentioned or not, rank, citations). Use when the user asks to re-test, re-check or measure whether AEO changes worked, or to run a new prompt against ChatGPT, Perplexity or Google AI Overviews.
---

# Re-test prompts with ApexEcho

Running or re-testing prompts spends the user's ApexEcho credits (one per test) and needs a paid ApexEcho plan; free-plan keys can only read.

## Steps

1. Find what to re-test:
   - `apexecho_list_domains` for the domain id.
   - `apexecho_get_prompt_history` for the latest test of each prompt and engine. If the user just shipped changes with the `aeo-fix` skill, pick the prompts those changes targeted.
2. Before running anything, tell the user how many tests will run and that each spends one credit, and wait for their yes.
3. Run:
   - One test: `apexecho_retest_prompt` with the test id, and `appliedRecommendations` listing what was changed.
   - Many: `apexecho_bulk_retest` with the test ids (at most 100), then poll `apexecho_get_bulk_retest_status` until it finishes.
   - A brand-new prompt: `apexecho_run_prompt_test` with the domain id, the prompt as a person would ask it, and the engine.
4. Report per prompt and engine: before and after for mentioned and rank, and new or lost citations. Say plainly when nothing changed; AI answers vary between runs and new pages can take weeks to be picked up, so one run is a signal, not proof.

If a run fails because the key is read-only, credits ran out or the plan is too small, say so plainly; upgrading is done in the ApexEcho app.

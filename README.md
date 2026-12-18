# ApexEcho AI plugins for Claude Code

See how ChatGPT, Perplexity and Google AI Overviews talk about your brand, without leaving Claude Code. This plugin connects Claude Code to your [ApexEcho AI](https://apexechoai.com) account: which prompts mention you, your rank, which competitors get named instead, which sources the engines cite, and your monthly action plan. Claude can then fix the gaps in your site's code and re-test the same prompts after you ship.

## What you get

- **MCP server `apexecho`** (remote, `https://app.apexechoai.com/mcp/v1`) with 20 tools: domains, scans, mentions, prompt test results and before/after history, tracked prompts, competitors and competitor gaps, citation intelligence, action plans, AEO score history, AI assistant traffic from GA4, and running or re-testing prompts.
- **Skills**
  - `/apexecho:aeo-report`: an AI visibility report for one of your domains.
  - `/apexecho:aeo-fix`: turns the gaps into changes in the website repository you have open (answer pages, FAQ and JSON-LD, comparison pages, `robots.txt` and `llms.txt`).
  - `/apexecho:aeo-retest`: re-tests prompts after you ship and compares before and after. Asks before it spends credits.
  - `/apexecho:setup`: checks the connection and explains how to get a key.

## Requirements

- Claude Code with plugin support.
- An ApexEcho AI account with an API key (Settings > Enterprise > API keys). API keys are part of the Business plan. A `read` key shows data; add `write` to run and re-test prompts, which spend ApexEcho credits.

## Install

```bash
claude plugin marketplace add niravbond/apexecho-claude-plugin
claude plugin install apexecho@apexecho
```

Claude Code asks for your API key when the plugin is enabled and keeps it in its credential store. Then try:

```
/apexecho:aeo-report acme.com
```

## Data and privacy

The plugin talks only to `app.apexechoai.com`. It sends your API key and the requests Claude makes through the tools; it stores nothing itself. See the [privacy policy](https://app.apexechoai.com/privacy) and [terms](https://app.apexechoai.com/terms).

## Support

Questions or problems: open an issue in this repository or use the contact options at https://apexechoai.com.

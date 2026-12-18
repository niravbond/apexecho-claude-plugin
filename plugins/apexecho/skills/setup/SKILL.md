---
name: setup
description: Connect the ApexEcho AI plugin to an ApexEcho account and check that the connection works. Use when the user asks how to set up ApexEcho, when an apexecho tool says no API key was sent or the key is invalid, or when the apexecho MCP server shows as failed.
---

# Set up ApexEcho AI

ApexEcho AI tracks how AI answer engines (ChatGPT, Perplexity, Google AI Overviews) mention and cite a brand. This plugin reads that data through the `apexecho` MCP server, which needs an ApexEcho API key.

## Check the connection

Call `apexecho_list_domains`.

- If it returns a list, the plugin is connected. Show the domains by name and stop.
- If it says no key was sent, or the key is invalid, expired or revoked, walk the user through the steps below.
- If the tool is not available at all, ask the user to run `/mcp` and look at the `apexecho` server's status.

## Get a key

1. Sign in at https://app.apexechoai.com. New users can start on the free plan.
2. Open Team & settings > API keys (https://app.apexechoai.com/settings/enterprise#api-keys) and create a key. Every plan can create keys.
3. On the free plan the key can read results. On a paid plan it can also run and re-test prompts from Claude Code; those runs use the plan's credits.
4. Copy the key. It starts with `apk_` and is shown once.

## Save the key in Claude Code

The key is a plugin option, stored in Claude Code's credential store rather than in a settings file. Ask the user to run `/plugin`, open the ApexEcho AI plugin, and set "ApexEcho API key", or to disable and enable the plugin again so Claude Code asks for it. Then run `/reload-plugins` and check the connection again.

Never ask the user to paste the key into the chat, and never write it into a file in the project.

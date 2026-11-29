# CustomerGPT for Claude

![CustomerGPT](assets/logo.png)

Turn your website into a 24/7 AI customer-support agent without leaving Claude. Give Claude your site's address and it creates a CustomerGPT chatbot, trains it on your pages, tests its answers and hands you the one-line snippet that puts the chat widget on your site. Later, ask it what visitors asked, which leads came in and which conversations wait for a person.

## What's inside

- **MCP server** `customergpt`: the hosted CustomerGPT server at `https://api.customergpt.ai/api/mcp` (33 tools: chatbots, knowledge sources, custom responses, conversations, analytics, plan usage, team and API keys).
- **Skills**
  - `create-support-bot`: website URL → trained bot → tested answers → install snippet.
  - `support-inbox`: leads, human escalations, summaries, replies to visitors, closing and tagging conversations.
  - `improve-bot-answers`: find why an answer is wrong, retrain or add a fixed answer, retest.

No hooks, scripts, commands or local code run on your machine.

## Requirements

- A CustomerGPT account on a plan with API access (Growth, Scale or Enterprise). Sign up at [customergpt.ai](https://customergpt.ai).
- Claude Code, or Claude on the web or desktop with plugins.

## Install

From the Claude plugin directory, or from this repository's marketplace in Claude Code:

```text
/plugin marketplace add Xursand7777/customergpt-claude-plugin
/plugin install customergpt@customergpt
```

Then run `/mcp`, pick **customergpt** and sign in. Your browser opens the CustomerGPT consent page, which shows the permissions requested: `agents:read` (read your chatbots, knowledge and conversations) and `agents:write` (change them). You can approve or cancel, and revoke access later from the CustomerGPT dashboard.

## Try it

- "Create a support chatbot for https://example.com and give me the install code."
- "Show the leads my bot captured this week."
- "My bot gives the wrong opening hours. Fix it."

## Data and network

The plugin connects to one server only: `https://api.customergpt.ai` (MCP endpoint and OAuth sign-in). Requests carry what you ask Claude to do: chatbot settings, website URLs to train on, text you paste, and test questions. Responses can contain your chatbots' knowledge and your visitors' conversations, including contact details of captured leads. CustomerGPT stores this data as described in its [privacy policy](https://customergpt.ai/privacy). Claude keeps the OAuth token in its own credential store; the plugin itself stores no files and sends nothing to any other host.

Every tool that changes data supports a dry run, and the skills tell Claude to show you each change and wait for your approval before running it. Deleting a chatbot or a knowledge source cannot be undone, and a reply to a visitor is delivered immediately, so review those carefully.

## Support

- Documentation: [customergpt.ai/docs/developers/mcp](https://customergpt.ai/docs/developers/mcp)
- Contact: [customergpt.ai/contact](https://customergpt.ai/contact) or support@customergpt.ai
- [Terms](https://customergpt.ai/terms) · [Privacy](https://customergpt.ai/privacy)

## License

MIT, see [LICENSE](LICENSE).

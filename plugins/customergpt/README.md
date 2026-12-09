# CustomerGPT for Claude

![CustomerGPT](.claude-plugin/icon.png)

Turn your website into a 24/7 AI customer-support agent without leaving Claude. Give Claude your site's address and it creates a CustomerGPT chatbot, trains it on your pages, tests its answers and hands you the one-line snippet that puts the chat widget on your site. Later, ask it what visitors asked, which leads came in and which conversations wait for a person.

## What's inside

- **MCP server** `customergpt`: the hosted CustomerGPT server at `https://api.customergpt.ai/api/mcp`, with tools for chatbots, knowledge sources, fixed answers, conversations, analytics, plan usage, team and API keys. The next section lists what each tool can do.
- **Skills**
  - `create-support-bot`: website URL → trained bot → tested answers → install snippet.
  - `support-inbox`: leads, human escalations, summaries, replies to visitors, closing and tagging conversations.
  - `improve-bot-answers`: find why an answer is wrong, retrain or add a fixed answer, retest.

No hooks, scripts, commands or local code run on your machine.

## What the server's tools can do

The `customergpt` MCP server can read your data, change it, send messages, delete data and change who has access to your workspace. It cannot make payments. The tools are grouped below by what they can do.

**Send messages**

- `messages_reply` sends a message to a real visitor of your website, in a conversation that you handed to a human. The visitor sees it in the chat widget at once, and it cannot be taken back.
- `messages_send` sends one test question to your own chatbot and returns its answer. It counts toward your monthly message quota. No visitor sees it.
- `onboarding_preview` sends a test question to a temporary demo bot (at most 20 per demo). No visitor sees it.

**Delete data (permanent, cannot be undone)**

- `chatbots_delete` deletes a chatbot together with its knowledge, conversations, captured leads and integrations.
- `sources_delete` deletes a knowledge source and everything the bot learned from it.
- `responses_delete` deletes a fixed answer, so the bot answers that question from its knowledge again.

**Change access to your workspace (workspace owner only)**

- `tokens_create` creates an API key with full read and write access to your workspace. The key is shown once and does not expire until you revoke it.
- `tokens_revoke` revokes an API key. Anything that uses it stops working at once, including this connection if it is the key in use.
- `members_remove` deletes a team member's account. Their sessions and API keys stop working.

**Create and change data**

- `chatbots_create` creates a chatbot. `chatbots_update` changes its name, greeting, colour, website, conversation starters, booking link and behaviour.
- `sources_add` trains a chatbot from a website, a list of pages, a sitemap, an uploaded file or pasted text. `sources_sync` retrains an existing website source.
- `responses_create` and `responses_update` add or change a fixed answer to a question.
- `conversations_update` opens or closes a conversation and hands it to a human or back to the bot. `conversations_tag` adds or removes tags. `conversations_bulk_update` applies the same change to up to 100 conversations at once.
- `onboarding_start` creates a temporary demo bot from a website address. `onboarding_claim` moves a demo bot into your account.

If a chatbot is already installed on your website, changes to its greeting, starters, behaviour, knowledge or fixed answers reach your visitors right away. The tools publish nothing anywhere else.

**Read only**

`chatbots_list`, `chatbots_get`, `installation_snippet`, `sources_list`, `responses_list`, `jobs_get`, `training_status`, `conversations_list`, `conversations_get`, `analytics_get`, `account_usage`, `account_limits`, `tokens_list` and `members_list` only read data. `tokens_list` never returns key secrets.

**Payments**

No tool pays, buys, upgrades your plan or changes billing. Some tools use your plan's quota: `messages_send` uses messages, and `sources_add` and `sources_sync` use knowledge characters.

**Safeguards**

A tool that sends, deletes, creates or changes data runs only when the call says `confirm=true`. With `dryRun=true` it checks the request and shows what would happen, without changing anything. The skills tell Claude to show you each change and wait for your approval before it runs.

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

Deleting a chatbot, a knowledge source or a team member cannot be undone, and a reply to a visitor is delivered at once, so review those carefully. See [What the server's tools can do](#what-the-servers-tools-can-do) for the full list.

## Support

- Documentation: [customergpt.ai/docs/developers/mcp](https://customergpt.ai/docs/developers/mcp)
- Contact: [customergpt.ai/contact](https://customergpt.ai/contact) or support@customergpt.ai
- [Terms](https://customergpt.ai/terms) · [Privacy](https://customergpt.ai/privacy)

## License

MIT, see [LICENSE](LICENSE).

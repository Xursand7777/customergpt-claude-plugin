# CustomerGPT plugins for Claude

This repository is a Claude Code plugin marketplace with one plugin, [`customergpt`](plugins/customergpt), which lets Claude create, train, test and install AI customer-support chatbots built from your website, and review their conversations, leads and analytics through the hosted CustomerGPT MCP server.

## Install in Claude Code

```text
/plugin marketplace add Xursand7777/customergpt-claude-plugin
/plugin install customergpt@customergpt
```

Then run `/mcp`, choose **customergpt** and sign in with your CustomerGPT account (Growth, Scale or Enterprise plan). Details, data handling and examples are in the [plugin README](plugins/customergpt/README.md).

## Layout

```text
.claude-plugin/marketplace.json    marketplace catalog
plugins/customergpt/
  .claude-plugin/plugin.json       plugin manifest
  .mcp.json                        remote MCP server https://api.customergpt.ai/api/mcp (OAuth)
  skills/                          create-support-bot, support-inbox, improve-bot-answers
```

## Links

[customergpt.ai](https://customergpt.ai) · [MCP docs](https://customergpt.ai/docs/developers/mcp) · [Privacy](https://customergpt.ai/privacy) · [Terms](https://customergpt.ai/terms) · [Contact](https://customergpt.ai/contact)

MIT licensed, see [LICENSE](LICENSE).

# Microcommerce plugin

**Your brand's AI visibility, worked on from the assistant you already use.** Shoppers now ask AI assistants what to buy. Microcommerce tracks the questions that matter to your brand, how each AI engine answers them, and what to change so your products are the ones recommended. This plugin brings that work into Claude, ChatGPT and Codex: ask in plain words and the assistant reads your Microcommerce data and does the routine work, as you, with your own login and roles.

It never acts behind your back. Anything that reaches your store or your published content is shown to you first and happens only when you say so.

## What you can ask for

### Weekly review
What changed since your last cycle and what to do next, each recommendation tied to the evidence behind it. It reads only and changes nothing.

> "How are we doing in AI answers this week?" · "Give me our weekly update before the planning meeting."

### Triage recommendations
Goes through your open recommendations one by one and suggests whether to accept, reject or move each, with the reason. Only the decisions you agree to are recorded. Recording needs the Content editor, AI admin or Full admin role.

> "Triage the recommendations." · "Which suggested guides are worth doing this cycle?"

### Reading the reports
Explains every status, trend and coverage term in the reports in plain language, with examples from your own data. Good for anyone new to them.

> "What does decaying mean?" · "What's the difference between mentioned and cited?"

### Catalog attributes
AI shopping answers and shopping channels read your products' brand, category and category attributes (colour, material, size...) from your store, and most stores leave many of them empty. This proposes values only where your own product data states them, quoting the passage, and asks you about the rest. It gives you a spreadsheet to review and publishes to your store only when you say so. Proposing needs editing rights, approving needs approver rights and publishing needs publishing rights.

> "Do the catalog attributes for our store." · "Why aren't our products getting shopping cards?"

### Widget styles
Changes how the Microcommerce widgets look on your Shopify store: the GEO summary, guide pages, the related products carousel, the guide product popup, product and category answers and the smart summary. Describe the change or send a screenshot. The assistant writes CSS for that one widget, tries it on a store page where it can open pages, and saves only when you say so. Saving needs the Full admin role.

> "Make the GEO summary match our fonts." · "The carousel buttons are the wrong colour." (with a screenshot)

### And more, without a skill
The connector also answers direct requests: list or read your prompts, guides, cycles and change sets; create prompts, clusters and guides; scan prompts; generate a guide; review and submit a change set. Actions that cost money (scans, prompt suggestions, guide generation) need the AI admin or Full admin role and count against a daily allowance. Starting a cycle, publishing a product description and managing access stay in the Microcommerce admin, and the assistant says so.

## Before you start

You sign in with your Microcommerce admin login. MCP access must be turned on for your membership; ask your Microcommerce contact. What you can do through the assistant follows the roles you already hold in Microcommerce.

## Install

**Claude** (chat, desktop app, Cowork): Customize > Plugins > Add marketplace, enter `microcasting/microcommerce-plugin`, then install Microcommerce. On Team and Enterprise plans an owner adds it for the organization in the organization's plugin settings.

**Claude Code**:

```
/plugin marketplace add microcasting/microcommerce-plugin
/plugin install microcommerce@microcommerce
```

Then run `/mcp`, choose `microcommerce` and sign in.

**Codex**: `codex plugin marketplace add microcasting/microcommerce-plugin`, then open `/plugins` and install Microcommerce. Before you sign in, add this line to the `[mcp_servers.microcommerce.oauth]` section of `~/.codex/config.toml`, so Codex signs in on the port Microcommerce accepts:

```toml
callback_port = 29352
```

**ChatGPT** (Business, Enterprise and Edu): installing this plugin in ChatGPT brings the skills, but ChatGPT does not yet offer a sign-in for its connector. Add the connector yourself on chatgpt.com (web, not the desktop app): **Plugins**, **+**, **Add custom MCP server**, with the server URL `https://admin.microcommerce.ai/api/mcp`, OAuth with client ID `1srvumubr8lv09iovr6it6s69e` and no secret, PKCE (S256) on, and scopes `openid geo/read geo/write`. Your Microcommerce contact can confirm the callback URL the form shows.

## Layout

This folder is both the plugin and a one-plugin marketplace.

| File | For |
|---|---|
| `.claude-plugin/plugin.json`, `.mcp.json` | Claude |
| `plugin.json`, `mcp.json` | ChatGPT and Codex |
| `.claude-plugin/marketplace.json`, `.agents/plugins/marketplace.json` | adding this repository as a marketplace |
| `skills/` | the skills, shared by all |

The source lives in the Microcommerce platform repository under `plugins/microcommerce/`; change it there.

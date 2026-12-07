# Zomato MCP Server

An mcp server for your food ordering needs.

## Supported Features

- 🔎 **Restaurant Discovery** - Find nearby restaurants based on your location and preferences.
- 📒 **Menu Browsing** - Browse through detailed menus with prices, descriptions, and ratings.
- 🛒 **Cart Creation** - Add items to your cart and customize orders with ease.
- 🥗 **Food Ordering** - Place orders seamlessly with order tracking support.
- 💳 **QR code payment** - Complete secure payments using QR code integration.

## MCP Developer Access
Your space to build AI agents, integrations, and personal-use apps on top of Zomato MCP. To request access (for personal use only), fill out the [form](https://forms.eternal.com/form/ja8hap2tpm), and we'll review your request.

## Installation Guide

> ⚠️ **OAuth Redirect URI Warning**: Currently, we have only whitelisted the following redirect URIs for OAuth authentication. Please reach out to us to enable your client:
> - `claude://claude.ai/settings/connectors`
> - `https://chatgpt.com/connector_platform_oauth_redirect`
> - `https://claude.ai/api/mcp/auth_callback`
> - `https://insiders.vscode.dev/redirect`
> - `https://oauth.pstmn.io/v1/callback`
> - `https://vscode.dev/redirect`

### Install on Claude

<b> Using Connectors (Requires claude subscription) </b>
1. Open Claude
2. Go to Settings -> Connectors -> Add custom connector
3. Use the URL: `https://mcp-server.zomato.com/mcp`
4. Save and Restart Claude


<b> Using Manual Configuration (Available on free plan) </b>
1. Open Claude
2. Go to Settings -> Developer -> Edit Config
3. Open `claude_desktop_config.json` in a text editor.
4. Add the following configuration:
	```json
	{
		"mcpServers": {
			"zomato-mcp": {
			"command": "npx",
				"args": [
					"mcp-remote",
					"https://mcp-server.zomato.com/mcp"
				]
			}
		}
	}
	```

### Install in VsCode

<b>One Click Installation</b>

[![Install MCP](https://img.shields.io/badge/Install-ZomatoMCP-E23744)](https://insiders.vscode.dev/redirect?url=vscode:mcp/install?%7B%22type%22%3A%22http%22%2C%22name%22%3A%22zomato-mcp%22%2C%22version%22%3A%220.0.1%22%2C%22description%22%3A%22MCP%20server%20to%20interact%20with%20Zomato%20services%22%2C%22url%22%3A%22https%3A%2F%2Fmcp-server.zomato.com%2Fmcp%22%2C%22author%22%3A%22Zomato%22%2C%22tags%22%3A%5B%22zomato-mcp%22%2C%22mcp%22%2C%22server%22%5D%2C%22categories%22%3A%5B%22mcp%22%5D%7D)

<b>Manual Installation</b>

Add this to your `mcp.json` file.

```json
{
	"servers": {
		"zomato-mcp-server": {
			"url": "https://mcp-server.zomato.com/mcp",
			"type": "http"
		}
	},
}
```

### Authentication troubleshooting

Adding the server configuration does not complete authentication. Finish your client's browser-based OAuth login before using Zomato MCP tools.

- **`401` / `Authentication required` from the MCP endpoint:** The request is unauthenticated. Complete the client's OAuth login first. This is different from an error returned while verifying an OTP on the consent page.
- **`failed to valid OTP` / `invalid request data` on the consent page:** These exact OTP verification errors are reported in [issue #64](https://github.com/Zomato/mcp-server-manifest/issues/64). The report does not establish a confirmed cause or workaround. Check the issue for updates; the message alone does not establish that the entered OTP was incorrect.
- **OAuth callback fails or times out:** Check your client's redirect URI against the whitelist in the Installation Guide above. Localhost redirect URIs are not on that list; see the [restriction discussed in issue #33](https://github.com/Zomato/mcp-server-manifest/issues/33#issuecomment-3548165443). Use an approved redirect URI through its intended client, or contact the Zomato team to request support for your client. A timeout means the client did not receive the callback; it does not identify the cause of an earlier OTP error.

For personal developer-access requests, use the form in [MCP Developer Access](#mcp-developer-access). Access approval and redirect URI support are separate from diagnosing an OTP verification error.

When reporting a persistent authentication failure, include the client name and version, exact error text, and the step that failed (OTP verification or OAuth callback). Do not include OTPs, tokens, phone numbers, or full authorization URLs.

## Example Prompts

Get started with these example prompts to explore what the Zomato MCP server can do:

- "Show me the best rated restaurants near me"
- "Find pizza places within 3km"
- "Show me vegan restaurants in my area"
- "Add 2 margherita pizzas from dominoz to my cart"
- "Order my usual coffee"
- "Reorder from my last order"
- "Order butter chicken with naan from a nearby restaurant"


## Disclaimer
- We are not allowing any third party apps to be built on top of Zomato MCP right now due to security and legal considerations. Please reach out to us for any integration discussions.

- This is only for testing purposes and Zomato disclaims any and all liabilities that may arise due to erroneous / non-functionality of the MCP integration.

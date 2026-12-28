# Configure an AI client

[Home](../../README.en.md) · [简体中文](../zh-CN/clients.md)

## Choose a setup method

Using an **Enterprise static token**? Follow the [administrator instructions](authentication.md#token) instead. For [OAuth](authentication.md#oauth), choose one method below, then [verify the connection](#verify).

| What you want to do | Start here |
| --- | --- |
| Install a marketplace connector | [Qoder](#qoder) · [WorkBuddy](#workbuddy) · [QwenWork](#qwenwork) |
| Add a remote MCP server | [General setup](#manual) · [Cursor](#cursor) · [VS Code](#vs-code) |
| Use the terminal | [Codex CLI](#codex-cli) · [Claude Code](#claude-code) |

## Connector marketplaces

The [Personal Edition guide](https://help.aliyun.com/zh/edsp/alibaba-cloud-workspace-individual-edition-mcp-service-access) lists all three marketplaces below. The [Enterprise Edition quick start](https://help.aliyun.com/zh/wuying-workspace/developer-reference/ai-connect-quick-start) names only Qoder. A client can support MCP without listing **无影云电脑** (Wuying Cloud Computer) in its marketplace.

### Qoder

1. Open **Extensions → Connectors** in the sidebar. If you don't see **Extensions**, open **More** first. Search for **无影云电脑** and select **Install**.
2. In your browser, [choose your edition and cloud computers and authorize access](authentication.md#oauth). Return to the connector list and check that Wuying is connected.

[Qoder connectors](https://docs.qoder.com/qoder/connectors)

### WorkBuddy

1. Open **Experts · Skills · Connectors → Connectors** in the sidebar, search for **无影云电脑**, and select **+** on the card. If your version groups connectors under Plugins, use **+ → Plugins** in chat instead.
2. [Authorize access](authentication.md#oauth) in your browser. Return to the current chat and check that Wuying is available. If the chat menu includes **+ → Connectors**, select Wuying there as needed.

[WorkBuddy connectors](https://www.workbuddy.ai/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Connector)

### QwenWork

1. In the desktop app, open **Extensions → Connectors → Market**, search for **无影云电脑**, and add it from the connector card.
2. [Authorize access](authentication.md#oauth) in your browser. Return to the app and check that the connector is enabled. After enabling or disabling a connector, **start a new chat task** for the change to take effect.

[QwenWork connectors](https://www.alibabacloud.com/help/en/qwenwork/qw-connectors)

### After installation

[Check the authorized list](#verify) in a chat with Wuying enabled. There's no need to add the server manually. If you can't find the connector, check your client version and your organization's policies. If both allow custom remote MCP servers, use [manual setup](#manual) instead.

<a name="manual"></a>
<a name="add-a-server-manually-or-ask-your-agent"></a>

## Manual setup and IDEs

For **OAuth**, add a remote server named `wuying` in your client's MCP settings. Select `Streamable HTTP` and enter this URL. Don't add an `Authorization` header yourself:

```text
https://mcp.wuying.aliyun.com/mcp
```

Save and enable the server. When prompted, [sign in and select your cloud computers](authentication.md#oauth) in your browser. Return to the client and check that Wuying tools appear in the tool list.

If your agent can manage settings, you can send this prompt instead:

> Add a remote MCP server named `wuying` to my personal settings. Use Streamable HTTP and OAuth at `https://mcp.wuying.aliyun.com/mcp`. Keep other servers, reuse any matching configuration, and ask me about conflicts. Guide me through browser authorization without asking for credentials.

If you edit a file directly and the top-level key already exists, add only the `wuying` entry under it. Keep your other servers.

### Cursor

Edit either `~/.cursor/mcp.json` for all projects or `.cursor/mcp.json` in the project root for just that project. For OAuth, set only `url`:

```json
{
  "mcpServers": {
    "wuying": {
      "url": "https://mcp.wuying.aliyun.com/mcp"
    }
  }
}
```

Save the file and enable `wuying` in Cursor's MCP settings. [Authorize access](authentication.md#oauth) in your browser when prompted. Return to settings and check that tools appear under `wuying`.

[Cursor MCP configuration guide](https://cursor.com/guides/coding-agent-mcp)

### VS Code

**For a new Copilot configuration**, select the **Copilot** harness in chat. Run `Chat: Open Customizations` from the Command Palette and select **MCP Servers → Add Server**. Choose HTTP, enter the [Wuying URL](#manual), and name the server `wuying`. For personal use, select **Global → Copilot Global**.

Alternatively, edit `$COPILOT_HOME/mcp-config.json` where Copilot runs. If `COPILOT_HOME` is unset, use `~/.copilot/mcp-config.json`:

```json
{
  "mcpServers": {
    "wuying": {
      "type": "http",
      "url": "https://mcp.wuying.aliyun.com/mcp",
      "tools": ["*"]
    }
  }
}
```

**Only if you're maintaining a legacy Local configuration**, run `MCP: Open User Configuration` to open the editor-managed profile `mcp.json`, or edit `.vscode/mcp.json` in your workspace. These files use `servers`. Copilot doesn't read them directly, but the editor can forward eligible definitions.

```json
{
  "servers": {
    "wuying": {
      "type": "http",
      "url": "https://mcp.wuying.aliyun.com/mcp"
    }
  }
}
```

Save the configuration, start the server, and review any trust prompts. If the session's server menu offers **Authenticate**, select it. [Authorize access](authentication.md#oauth) in your browser when prompted, then look for Wuying tools in that session's tool picker.

[VS Code MCP configuration reference](https://code.visualstudio.com/docs/agents/reference/mcp-configuration)

## Command line

Skip the `add` command if you've already registered the server. If you used a different name, replace `wuying` in subsequent commands with that name.

### Codex CLI

Add the server in your terminal:

```bash
codex mcp add wuying --url https://mcp.wuying.aliyun.com/mcp
```

If the browser doesn't open automatically, run `codex mcp login wuying`. After you [authorize access](authentication.md#oauth) in your browser, enter `/mcp` in a Codex session and check that `wuying` and its tools are listed.

[Codex MCP documentation](https://developers.openai.com/codex/mcp/)

### Claude Code

Run these commands in the project directory. The default `local` scope makes the server available only to you in this project. To use it across all your projects, insert `--scope user` after `--transport http` in the first command.

```bash
claude mcp add --transport http wuying https://mcp.wuying.aliyun.com/mcp
claude mcp get wuying
```

The second command shows the registered URL. In a Claude Code session for that project, enter `/mcp`, select `wuying`, and [authorize access](authentication.md#oauth) in your browser when prompted. Open `/mcp` again to confirm the server is connected.

[Claude Code MCP documentation](https://code.claude.com/docs/en/mcp)

<a name="verify"></a>

## Verify the connection

Send this prompt in the connected session:

> Use Wuying to list the cloud computers I've authorized. Only retrieve the list. Don't power on any computers or interact with any desktops.

Check that the assistant called a Wuying tool and that the results include the computer you expected. This confirms the session can list that computer, not that its desktop tools are ready.

[Empty list](troubleshooting.md#empty) · [Missing tools](troubleshooting.md#missing-tools) · [Desktop unavailable](troubleshooting.md#desktop) · [Other issues](troubleshooting.md)

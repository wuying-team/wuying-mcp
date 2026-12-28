# 配置 AI 客户端

[返回首页](../../README.md) · [English](../en/clients.md)

## 选择接入方式

使用**企业版静态 Token**？请直接按[管理员配置说明](authentication.md#token)操作。使用 [OAuth](authentication.md#oauth) 时，任选一种方式，完成后[核对授权清单](#verify)。

| 使用场景 | 从这里开始 |
| --- | --- |
| 在市场安装连接器 | [Qoder](#qoder) · [WorkBuddy](#workbuddy) · [千问办公](#千问办公) |
| 手动添加远程 MCP 服务 | [通用设置](#manual) · [Cursor](#cursor) · [VS Code](#vs-code) |
| 在终端配置 | [Codex CLI](#codex-cli) · [Claude Code](#claude-code) |

## 连接器市场

[个人版接入指南](https://help.aliyun.com/zh/edsp/alibaba-cloud-workspace-individual-edition-mcp-service-access)列出以下三家市场；[企业版快速开始](https://help.aliyun.com/zh/wuying-workspace/developer-reference/ai-connect-quick-start)只明确列出 Qoder。客户端支持 MCP，不代表其市场已上架「无影云电脑」。

### Qoder

1. 在侧栏打开「扩展 → 连接器」。看不到「扩展」时，先点「更多」。搜索「无影云电脑」，点击「安装」。
2. 在浏览器[选择版本和云电脑并授权](authentication.md#oauth)。回到连接器列表，确认无影已连接。

[Qoder 连接器文档](https://docs.qoder.cn/qoder/connectors)

### WorkBuddy

1. 在侧栏打开「专家·技能·连接器 → 连接器」，搜索「无影云电脑」，点击卡片右上角的「+」。如果你的版本已将连接器归入「插件」，改从会话输入框的「+ → 插件」添加。
2. 在浏览器[完成授权](authentication.md#oauth)，回到当前会话确认无影可用。如果有「+ → 连接器」菜单，可按需勾选无影。

[WorkBuddy 连接器文档](https://www.workbuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Connector)

### 千问办公

1. 在桌面端打开「扩展 → 连接器 → 市场」，搜索「无影云电脑」，打开卡片并添加。
2. 在浏览器[完成授权](authentication.md#oauth)，回到桌面端确认连接器已启用。刚启用或停用连接器后，须**新建对话任务**，更改才会在新任务中生效。

[千问办公连接器文档](https://docs.qwenwork.cn/features/connectors)

### 安装后

在已启用无影的会话中[核对授权清单](#verify)，无需再手动添加。若市场搜不到无影，请检查客户端版本和组织策略。客户端和组织均允许自定义远程 MCP 服务时，可改用[手动配置](#manual)。

<a name="manual"></a>
<a name="手动添加或让-agent-配置"></a>

## 手动配置与 IDE

以下以 **OAuth** 为例。在客户端的 MCP 设置中添加远程服务，名称填 `wuying`，传输方式选 `Streamable HTTP`，不手动填写 `Authorization`。服务地址：

```text
https://mcp.wuying.aliyun.com/mcp
```

保存并启用服务，按提示在浏览器[登录并选择云电脑](authentication.md#oauth)。回到客户端，确认工具列表中出现无影工具。

如果助手能管理设置，也可以直接发送：

> 请在个人设置中添加远程 MCP 服务 `wuying`，地址为 `https://mcp.wuying.aliyun.com/mcp`，使用 Streamable HTTP 和 OAuth。保留其他服务，复用相同配置，遇到冲突先问我。引导我在浏览器授权，不要索取凭证。

如果直接编辑配置文件，已有同名顶层字段时，只合并其中的 `wuying` 条目，不要覆盖其他服务。

### Cursor

编辑 `~/.cursor/mcp.json`（所有项目）或项目根目录下的 `.cursor/mcp.json`（仅当前项目）。选一个位置即可。OAuth 配置只填 `url`：

```json
{
  "mcpServers": {
    "wuying": {
      "url": "https://mcp.wuying.aliyun.com/mcp"
    }
  }
}
```

保存后，在 Cursor 的 MCP 设置中启用 `wuying`。按提示在浏览器[完成授权](authentication.md#oauth)，回到设置页，确认 `wuying` 下列出了工具。

[Cursor MCP 配置指南](https://cursor.com/guides/coding-agent-mcp)

### VS Code

**新建 Copilot 配置**：在聊天会话中选择 **Copilot**，从命令面板运行 `Chat: Open Customizations`，打开 **MCP Servers → Add Server**。选择 HTTP，填入[无影服务地址](#manual)，命名为 `wuying`，个人配置选 **Global → Copilot Global**。

也可直接编辑 Copilot 运行环境中的 `$COPILOT_HOME/mcp-config.json`（未设置 `COPILOT_HOME` 时为 `~/.copilot/mcp-config.json`）：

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

**仅维护旧版 Local 配置时**：用 `MCP: Open User Configuration` 打开编辑器管理的用户 `mcp.json`，或编辑工作区的 `.vscode/mcp.json`。这类文件使用 `servers`。Copilot 不直接读取它们，但编辑器可转发符合条件的配置。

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

保存后，按提示启动服务并确认信任。若会话的服务菜单中有 **Authenticate**，选择它并在浏览器[完成授权](authentication.md#oauth)。回到该会话，在工具列表中查找无影工具。

[VS Code MCP 配置参考](https://code.visualstudio.com/docs/agents/reference/mcp-configuration)

## 命令行

已添加服务时，跳过添加命令。若连接名称不同，请将后续命令中的 `wuying` 换成实际名称。

### Codex CLI

在终端添加服务：

```bash
codex mcp add wuying --url https://mcp.wuying.aliyun.com/mcp
```

若未自动打开浏览器，运行 `codex mcp login wuying`。在浏览器[完成授权](authentication.md#oauth)后，在 Codex 会话中输入 `/mcp`，确认 `wuying` 及其工具已列出。

[Codex MCP 文档](https://developers.openai.com/codex/mcp/)

### Claude Code

在目标项目目录执行以下命令。默认范围为 `local`，仅你能在当前项目使用。若要在自己的所有项目中使用，添加时在 `--transport http` 后加 `--scope user`。

```bash
claude mcp add --transport http wuying https://mcp.wuying.aliyun.com/mcp
claude mcp get wuying
```

第二条命令可查看已登记的服务地址。在该项目的 Claude Code 会话中输入 `/mcp`，选择 `wuying`，按提示在浏览器[完成授权](authentication.md#oauth)。再次打开 `/mcp`，确认服务已连接。

[Claude Code MCP 文档](https://code.claude.com/docs/en/mcp)

<a name="verify"></a>

## 如何判断连接成功

在已连接的会话中发送：

> 请用无影列出我已授权的云电脑。只查清单，不开机，不操作桌面。

确认助手实际调用了无影工具，并在返回的清单中找到目标云电脑。这说明当前会话可以查询该资源，不代表桌面工具已就绪。

[清单为空](troubleshooting.md#empty) · [找不到工具](troubleshooting.md#missing-tools) · [桌面不可用](troubleshooting.md#desktop) · [其他问题](troubleshooting.md)

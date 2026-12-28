# Tool reference

[Home](../../README.en.md) · [简体中文](../zh-CN/tools.md)

[Which resources can I access?](#catalog) · [Is my cloud computer on?](#control) · [How do I open Calculator?](#desktop) · [How do I see the live screen?](#live)

```text
What does the user need?
├─ Access list  → list_authorised_resources → return the list and stop
├─ Power state  → list_control_tools → pick a read-only query → call_control_tool
├─ Calculator   → list_resource_tools → pick a tool on the target → call_resource_tool
└─ Live view    → check account and resource support → open_resource_stream
```

These are separate paths. Look up the resource list only when you need to identify a target. **Do not connect to the desktop just to check power state.** For a single screenshot, use a [desktop tool](#desktop) instead of opening a stream.

<a name="tool-entry-points"></a>
<a name="catalog"></a>
## Gateway tools at a glance

The production `/mcp` endpoint offers **five basic tools, two cloud management tools that require an end-user identity, and one streaming tool that requires both account enablement and resource support**. Use the definitions returned for the current connection. Seeing a tool does not guarantee permission to use it on a target or support for it on that resource. See [permissions](authentication.md#permissions).

| Tool | Access | Input | Purpose and output |
| --- | --- | --- | --- |
| `common_ping` | Basic | `{}` | Check connectivity. Returns the service version, account identifier, resource count, protocol mode and other details. |
| `list_authorised_resources` | Basic | `{}` | List authorized `resources` only. Does not return power state or start instances. |
| `list_resource_tools` | Basic | `resource_id` | List tool names, descriptions, `inputSchema` and annotations for one resource. |
| `search_resource_tools` | Basic | `keyword` | Search tool names and descriptions across authorized resources. Returns `matches` and sometimes `unavailable_resources`. |
| `call_resource_tool` | Basic | `resource_id`, `tool`, `args`; `confirm_token` when requested | Run a discovered tool on the target resource. Returns the result or a confirmation summary. |
| `list_control_tools` | End-user identity | `{}` | List the cloud management tools this user can discover and their input definitions. |
| `call_control_tool` | End-user identity | `tool`, `args`; `confirm_token` when requested | Submit a cloud query or management request. The selected tool defines how to specify the target. |
| `open_resource_stream` | End-user identity, eligible account and resource | `resource_id` | Open a live view of an authorized resource. May start a new session. |

Each entry in `resources` has a `resource_id` and may include `name`, `region_id` and `type`. An entry indicates authorization, not whether the resource is running.

## Guidance for agents

- **Stay on the requested target.** Reuse a confirmed ID and current tool definitions under the same authorization. If the name is ambiguous or the target is missing, ask the user. Never guess an ID or substitute another resource.
- **Explain possible startup before proceeding.** Allocating an instance from a desktop group requires an end-user identity and a verified site. Listing resource tools, searching across resources, calling a resource tool or opening a stream can trigger allocation and startup. Explain the impact and obtain consent first. If the user rules out startup, skip these actions, including any search that could reach the group.
- **Share only what the task requires.** Keep access credentials, confirmation tokens and viewing links out of chat.

<a name="operate-inside-a-resource"></a>
<a name="desktop"></a>
## Desktop actions and tool discovery

To open Calculator, use `call_resource_tool` to invoke a tool on the desktop. It is not itself an app launcher. **Desktop tools are discovered dynamically on each resource. Never guess a tool name.**

1. If you know the target, use `list_resource_tools` to find a suitable operation there. Use `search_resource_tools` only when you need to search across resources.
2. Check the description, `inputSchema` and annotations for arguments and possible effects. Repeat discovery if the target or authorization changes or the definitions become stale. If no suitable tool is available, explain the limitation.
3. Call `call_resource_tool`. Replace the placeholders below with the target ID and a tool name discovered on that target. Populate `args` from the definition. Keep `{}` only if no arguments are required.

```json
{
  "resource_id": "<resource_id>",
  "tool": "<tool-name>",
  "args": {}
}
```

**How to interpret search results:**

- **Some resources failed:** `matches` covers only the resources searched successfully. If the target appears in `unavailable_resources`, an empty `matches` list does not rule out a match there. If the target timed out, let the current request finish before checking that target separately if needed.
- **All resources failed:** The search returns an error, not a successful search with no matches. Resolve the error before drawing conclusions about tool availability.

A **standalone cloud browser** is a separate resource, not a browser app running on a cloud computer. It requires a verified end-user identity. Use its own `resource_id` and tool definitions. Do not reuse tool names or arguments from a cloud computer.

<a name="cloud-management-and-live-view"></a>
<a name="control"></a>
## Cloud management: check power state

Use `list_control_tools` to find a read-only status query available to the current user. Specify the target in `args` as defined by that query, then invoke it through `call_control_tool`. Both steps require an end-user identity. Execution also requires permission on the target.

Cloud status may still be available when desktop tools do not respond. If no read-only query is available, report that you cannot verify the state. Never start, stop or restart an instance to check its power state.

<a name="live"></a>
## Live view: open a stream

The connection requires an end-user identity and an account with streaming enabled. Check that the authorized target supports streaming and has a region (`region_id`). To display the stream in chat, the client must support MCP Apps. Pass the target’s `resource_id` to `open_resource_stream`. Opening the view may start a new session. For a desktop group, it can also allocate and start an instance. If the viewing link expires, reopen the view from the conversation. Do not forward the link.

## Confirmation and results

**Obtain consent before acting. The system may not prompt for a second confirmation.** Before a restart, deletion or other action that could disrupt work or cause data loss, explain the target and impact and obtain explicit consent. Do not wait for a system prompt to ask.

- `confirmation_required`: Show the user the `summary` and wait for confirmation. Only then repeat the call with the same target, tool and arguments plus the returned `confirm_token`. Discard the token if the user cancels or changes the request.
- `accepted`: The service has accepted the cloud write request, not necessarily completed it. Verify the target state before reporting completion.
- `unknown` or execution timeout: Do not retry automatically. Verify the outcome first. If you cannot verify it, tell the user what remains uncertain.

See [examples](examples.md) and [troubleshooting](troubleshooting.md).

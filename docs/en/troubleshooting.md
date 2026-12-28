# Troubleshooting

[Home](../../README.en.md) · [简体中文](../zh-CN/troubleshooting.md)

Start where you got stuck. If you only need to know which computers you can access, [check the authorized list](#empty) without opening a desktop.

[Add a connection](#market) · [Authorize](#auth) · [Missing tools](#missing-tools) · [Empty list](#empty) · [Desktop](#desktop) · [Advanced features](#advanced) · [Error codes](#errors) · [Report an issue](#report)

## <a name="market"></a><a name="wuying-is-missing-from-the-marketplace"></a>Add a connection: Wuying is missing from the marketplace

1. Update your client and check that your organization allows connectors. Search for **无影云电脑**. In the QwenWork desktop app, go to **Extensions → Connectors → Market**. In Qoder, go to **Extensions → Connectors**.
2. In WorkBuddy, go to **Experts · Skills · Connectors → Connectors**. If the **+** menu in the chat box includes **Plugins**, you can also add Wuying there.
3. Still missing? If your client supports custom remote MCP servers and your organization allows them, [add the server manually](clients.md#manual). Select `Streamable HTTP` and enter `https://mcp.wuying.aliyun.com/mcp`.

Check that the Wuying connection appears in client settings and is enabled, then authorize it.

## <a name="auth"></a>Authorize: sign-in doesn't complete the connection

Use one method per connection. Personal Edition uses [OAuth](authentication.md#oauth). Enterprise Edition also supports an administrator-issued [static token](authentication.md#token).

### <a name="authorization-did-not-return-to-the-client"></a>The browser says you're signed in, but the client is still waiting

1. Finish OAuth on the same device where you started the connection. For manual OAuth setup, leave custom headers blank.
2. After signing in, check the account, select the computer and choose **Authorize selected resources**. If the browser asks to open an app, verify its name before allowing it.
3. If canceling or switching accounts ended the flow, restart authorization from the original client. Check that the client shows a connected status, then [check the list](#empty).

### <a name="organization-cannot-be-identified"></a>Sign-in can't identify your organization

For a computer you purchased with Personal Edition, choose **China site → Personal Edition**. For one assigned by an administrator, select the right site and **Enterprise Edition**. If you use a convenience account, ask your administrator to confirm that the organization ID and account belong together. Sign in again and verify the account on the resource selection screen.

### Why am I asked to sign in with a static token?

**Static tokens skip OAuth and resource selection.** In the trusted client's private settings, check that this connection sends `Authorization: Bearer <static-token>` with one space after `Bearer`. If the token has expired, ask your administrator to generate a new configuration and replace the old one. Save, enable and [check the list](#empty) directly. The designated computer should appear.

## <a name="list"></a>Check the list: which computers can the assistant see?

### <a name="missing-tools"></a>The assistant can't find Wuying tools

Check that the connection is enabled and authorization is complete. Then refresh the tools for your client:

- **QwenWork**: After enabling or disabling a connector, **start a new task** to see the change. Make sure Wuying is enabled if you want to use it.
- **WorkBuddy**: Enable Wuying in the current chat as needed. In older versions, use **+ → Connectors** in the chat box. You don't need a new task every time.
- **Other clients**: Refresh the tool list or start a new chat.

Ask the assistant to call only `common_ping` and report only success or failure and the resource count, without account identifiers. A successful call confirms connectivity. If only one capability is missing, check the [target desktop](#desktop) or [permissions for advanced features](#advanced).

### <a name="empty"></a><a name="connected-but-no-resources"></a>The connection works, but the list is empty or a computer is missing

Send this request to the assistant:

> Call only `list_authorised_resources`. List the names and regions of my authorized computers. Don't check power state, search for desktop tools or open a live view.

**The authorized list does not check power state.** A listed computer is within scope, but it may be off or its desktop tools may not be ready.

- **OAuth**: Verify the site, edition and account. When authorizing again, clear the search field on the [resource selection screen](authentication.md#oauth), refresh, select the computer and confirm. If it's missing from that screen, check that the Personal Edition image includes MindCenter. For Enterprise Edition, ask your administrator to check the user assignment and the policy that enables MCP access.
- **Enterprise static token**: Ask your administrator to verify the computer selected when generating the configuration, the expiration date and the MCP policy. If the wrong computer was selected, use a configuration generated for the intended one.

After making changes, [check the list again](clients.md#verify). If names overlap, verify the resource ID locally rather than letting the assistant pick another computer.

## <a name="desktop"></a><a name="502-or-desktop-tools-unavailable"></a>Desktop: the computer is listed, but screenshots or file operations fail (502)

**Checking tools for a desktop group can start an instance.** Listing tools for the first time, searching across resources or opening a live view can allocate and start an instance. To avoid startup, skip these actions and check only the authorized list.

1. In the Wuying client, check that the target is running. Allow a few minutes after startup, then check that MindCenter is running and MCP access is enabled.
2. If a capability is missing on just one computer, check which service groups are enabled there. For Enterprise Edition, ask your administrator to verify that the policy is attached and in effect.
3. If possible startup is acceptable, ask the assistant to call `list_resource_tools` only for the target and check whether the required tool appears. If a desktop group query times out, wait for the pending request to finish. Don't restart automatically or send repeated queries.

### A search across resources returns no matches

Check `unavailable_resources` in the `search_resource_tools` result. If the target didn't respond, an empty `matches` list doesn't rule out the tool. Wait for the current request to finish before checking the target individually as described above. See the [tool reference](tools.md).

## <a name="advanced"></a>Advanced features: cloud operations, live view and website sign-in

Cloud operations and cloud browsers require an end user with the right permissions. **Static tokens don't support cloud operations, cloud browsers or live view.** To use these features, [authorize with OAuth](authentication.md#oauth) using an eligible account.

### <a name="operation-accepted-but-state-unchanged"></a>A start request was accepted, but the state hasn't changed

`accepted` means only that the service received the request. Ask the assistant to check the target's actual state with an available read-only cloud operation. If a write times out or returns `unknown`, verify the target and recent activity first. While the outcome is unclear, leave the state unchanged. Don't resubmit or toggle power to test it. Once the computer is running, [check its desktop tools](#desktop).

### <a name="live-view-unavailable"></a>Live view won't open or the viewing link no longer works

Check that your account has live view enabled, the resource has region information and supports streaming, and the client supports MCP Apps. For a desktop group, confirm that starting an instance is acceptable. If the link was used or expired, open a fresh view from the original chat and verify that it shows the intended desktop. Don't forward viewing links.

### <a name="website-asks-for-sign-in"></a>A website still asks you to sign in after Wuying authorization

MCP authorization and website sessions are independent. Check which cloud computer or cloud browser session the assistant is using. Sign in yourself in that session and reload the page. Don't send passwords or verification codes to the assistant. See [examples](examples.md) for more workflows.

## <a name="errors"></a>Troubleshoot by error code

### <a name="401-during-initial-setup"></a>401: first sign-in or repeated requests?

An OAuth client can use the first `401` to discover the authorization service. If a sign-in prompt follows, complete it. For repeated errors, [authorize again](#auth) from the original client. For a static token, check the header and expiration date instead. Verify the connection with `common_ping`.

### <a name="403-or-access-denied"></a>403: access to the target is denied

Check the target ID against the [authorized list](#empty). If the target is missing, correct the authorization scope. If it's listed but a cloud operation is denied, ask your administrator to check your permissions for that operation on the target. Once access is updated, start with a read-only check.

### 502: desktop tools aren't ready

Follow the [desktop checks](#desktop) for power state, MindCenter and service groups. Verify that the target returns the required tool, not just that the connection works.

### <a name="503-during-authentication"></a>503: authentication is temporarily unavailable

If the response includes `Retry-After`, wait as directed before reconnecting. Otherwise, try again later. A `503` alone doesn't indicate an expired credential. Verify the connection with `common_ping` after reconnecting.

## <a name="report"></a>Still stuck? Report an issue

Use GitHub Issues for documentation, example or client compatibility problems. Search existing issues before choosing **New issue**. If Issues is unavailable or the problem concerns an account, billing or a specific resource, [contact support for your edition](../../README.en.md#support).

**Redact before posting.** Omit credentials, full configurations, account details, organization or resource IDs, viewing links and desktop screenshots. Include only the authentication method and the relevant error code, not raw error output.

```text
Section or example:
Client, version and operating system:
Edition: Personal / Enterprise
Authentication method: OAuth / Static token
Time and time zone:
Steps to reproduce:
Expected result:
Actual result and redacted error code:
```

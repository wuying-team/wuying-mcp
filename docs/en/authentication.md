# Prepare your cloud computer and authorize access

[Home](../../README.en.md) · [简体中文](../zh-CN/authentication.md)

<a name="authentication-and-access"></a><a name="before-you-connect"></a>

## Choose an access method for your role

| Your role and goal | Access method | Where to start |
| --- | --- | --- |
| You bought your own cloud computer | Personal Edition supports OAuth only | [Prepare your computer](#personal) → [Sign in and choose resources](#oauth) |
| Your organization assigned you a computer | OAuth lets you choose which resources to share | [Check your account and assignment](#enterprise) → [Sign in and choose resources](#oauth) |
| You administer computers for users or a fixed environment | Use OAuth for individual users or a static token for one computer in a fixed environment | [Set up Enterprise Edition](#enterprise) → [OAuth](#oauth) or [static token](#token) |

Use one method per connection. For manual setup, both methods use Streamable HTTP at `https://mcp.wuying.aliyun.com/mcp`.

> [!WARNING]
> Authorize only apps you trust. An agent may be able to read and write files as the current operating system user and use existing website and app sessions. Grant access only to the resources you need. Review actions such as deleting files or submitting forms before approving them.

[Compare permissions](#permissions) · [Manage or revoke access](#manage)

<a name="personal"></a>

## Personal Edition

Use the **China site account** that purchased the computer. Desktop operations require an image that includes MindCenter.

- **Already have a computer?** In the Wuying client, select **Manage → Image** on the computer card and check the image details. If you see the MindCenter label, [continue to OAuth](#oauth).
- **Need a computer?** Buy one through the [Personal Edition web client](https://wuying-personal.aliyun.com/platform#/timepackageBuy?from=webClient) or sign in to **Personal Edition** (个人版) in the Wuying Cloud Computer app and open the **Wuying store** (无影商城). Check that the image includes MindCenter when you create the computer.

> [!WARNING]
> **Replacing the image permanently erases software and personal data on the affected system or data disks.** If the image lacks MindCenter, back up your files before following the [Personal Edition instructions](https://help.aliyun.com/en/edsp/alibaba-cloud-workspace-individual-edition-mcp-service-access) to replace it.

<a name="enterprise"></a>

## Enterprise Edition

### Administrators: Prepare the computer and choose how to connect

1. Open the [Enterprise console](https://eds.console.aliyun.com/clouddesktop/cn-hangzhou). **This link opens the Hangzhou region. If the computer is elsewhere, switch to its region first.** Select an existing AI cloud computer or enable **AI Capabilities** when creating one.
2. Under **O&M Management → Policies**, create a policy and enable **Open MCP Service** under **AI Accelerator**. In the computer list, select **More → Change Policy** for the target computer and apply the policy. **A restart interrupts work.** Schedule it with the user and ask them to save their work before restarting the computer for the policy to take effect.
3. For the target computer, open **More → AI Capabilities → MCP Configuration** and choose an option:
   - **OAuth Access**: First assign the computer to the user's convenience account and provide the organization ID and sign-in instructions. For manual setup, copy the **credential-free** MCP configuration and give it to the user. Users who install the marketplace connector don't need to import it.
   - **Static Credential Access**: You don't need to assign the computer to a user first. The configuration contains a credential for this computer only. Follow the [static token instructions](#token) to generate and store it securely.

See [Enterprise Edition MCP service access](https://help.aliyun.com/en/wuying-workspace/mcp-service-access) for the console procedure.

### Enterprise users: Check your account and authorize the app

Ask your administrator to confirm that the computer is assigned to your convenience account and the policy is in effect. Have your organization ID and account details ready, then start authorization in your AI client as shown below. **Signing in to the Wuying client doesn't authorize MCP access.**

<a name="oauth"></a>

## OAuth sign-in and resource selection

Choose one option in your [AI client](clients.md), then select **Authorize**. The screenshots show the Chinese interface.

- **Connector marketplace**: Install or open the Wuying Cloud Computer (无影云电脑) connector. Don't add the same server manually.
- **Manual setup**: Import the OAuth configuration from your administrator or add a remote MCP server using the URL above. Leave custom headers blank, including `Authorization`.

### Step 1. Choose the site and edition

Choose the site for your account, **China** (中国站) or **International** (国际站). Select your edition, then **Sign in and authorize** (登录并授权).

![OAuth sign-in page with a site selector, Personal and Enterprise options, and a sign-in button](https://img.alicdn.com/imgextra/i4/O1CN01hS5I0VeIOuJ3ZYPc_!!6000000007149-0-tps-1760-1012.jpg)

- **Personal Edition** (个人版): China site only. Sign in by QR code or SMS using the account that purchased the computer.
- **Enterprise Edition** (企业版): Follow your organization's sign-in instructions. For a convenience account, enter your organization ID and account details when prompted.

### Step 2. Choose which resources the agent can access

Check the account at the top. If it's incorrect, select **Switch account** (更换账号). If that ends the request, restart authorization from the original client.

> [!WARNING]
> **Allow access to all computers** (允许连接全部云电脑) includes all current computers and future purchases. If you only need one, select it individually.

![Resource picker showing one selected computer at the lower left and the option to connect all computers unchecked](https://img.alicdn.com/imgextra/i1/O1CN01zKkN6in29UB3ZYPA_!!6000000004014-0-tps-1760-984.jpg)

1. Search by name or ID and select the computer you need. The lower left of the screenshot shows one selection (已选 1 项).
2. Check the requesting app, review the permissions on the right, and confirm the selection count. Select **Authorize selected resources** (授权所选资源) and follow the prompt back to your client.
3. [Check the authorized resource list](clients.md#verify). If it's empty, [check your account and permissions](troubleshooting.md#empty).

<a name="token"></a>

## Enterprise static token

Use a static token for one specific computer in a fixed environment. This method skips browser sign-in and resource selection.

> [!WARNING]
> Anyone with the static configuration may be able to operate the computer. Store it only in a trusted client's **private settings**. Keep it out of chats, shared workspaces, code repositories, and support requests.

1. After [preparing the computer](#enterprise), the administrator opens **More → AI Capabilities → MCP Configuration** for that computer and selects **Static Credential Access**.
2. Select **Generate MCP Configuration**. Check the computer and expiration time, then select **Copy MCP Configuration**.
3. Add the server in a trusted client's **private settings**:
   - **Import**: Use the configuration copied from the console in step 2. It already includes the credential.
   - **Manual setup**: If your client supports `mcpServers` and `"type": "http"`, use the full JSON example below. If your client uses a form, select **Streamable HTTP**, enter the example `url`, and add an `Authorization` header with the value `Bearer <STATIC_TOKEN>`.

```json
{
  "mcpServers": {
    "wuying": {
      "type": "http",
      "url": "https://mcp.wuying.aliyun.com/mcp",
      "headers": {
        "Authorization": "Bearer <STATIC_TOKEN>"
      }
    }
  }
}
```

For manual setup, replace the entire `<STATIC_TOKEN>` placeholder, including the angle brackets, with your credential. Keep one space after `Bearer`. If your client already has MCP servers configured, add only the new server entry instead of replacing the entire configuration.

Save and enable the server, then [check the authorized resource list](clients.md#verify). Only the intended computer should appear. If you're prompted to sign in, check that the client sends the header for this connection and that the token hasn't expired.

<a name="permissions"></a>

## Compare access by sign-in method

**A listed computer isn't necessarily ready for desktop operations.** `list_authorised_resources` only shows what this connection is authorized to access. The computer must also be running, MindCenter must be active, and the policy must allow the required [tools](tools.md). For a read-only check, ask the agent to report the target computer's window state without clicking or typing.

| Capability | OAuth (Personal or Enterprise Edition) | Enterprise static token |
| --- | --- | --- |
| List authorized resources | Resources the user authorized for this connection | The one computer selected when the token was issued |
| Operate the desktop or a browser running on it | Tools enabled on authorized computers | Tools enabled on the specified computer only |
| Allocate a computer from a desktop group | Requires an authorized group and an end user eligible for allocation | Not supported |
| Use a standalone cloud browser | Requires an authorized cloud browser and a verified end-user identity | Not supported |
| Manage resources in the cloud, including checking power state | Requires an end-user identity, permission for the operation, and an available tool | Not supported |
| Open a live view | Also requires an eligible account, a resource with region information and streaming support, and a client that supports MCP Apps | Not supported |

A static token doesn't provide an end-user identity. OAuth doesn't automatically enable every feature. Listing tools or opening a live view for a desktop group may allocate and start a computer. To check access alone, just list authorized resources.

<a name="manage"></a>

## Manage an existing connection

- **Reuse OAuth access**: Your AI client stores the credential. If you're still connected in a new chat, you can list resources directly. To change the selection, renew expired access, or switch clients, authorize again in the target client. Don't copy credentials manually.
- **Revoke OAuth access**: Remove the connection from the AI client and revoke the app's grant in the authorization settings. Closing a chat doesn't revoke access.
- **Replace an expired static token**: Ask the administrator to generate a new configuration and replace the old value in the client's private settings.
- **Retire a static token or report suspected exposure**: Disable the connection, remove the stored credential, and ask the administrator to address the old token and verify that access has stopped. Don't assume deleting the local configuration or generating a new one invalidates the old token.

Third-party websites have separate sessions. If a site requires sign-in, complete it on the target cloud computer or in the cloud browser. Keep passwords out of chat.

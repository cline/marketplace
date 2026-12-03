# Antom MCP for Cline

Antom MCP connects Cline to Antom's hosted developer tools for merchant and payment inquiries and integration troubleshooting.

- Service endpoint: `https://mcp.antom.com`
- Transport: Streamable HTTP
- Authentication: OAuth using your own Antom merchant account
- Project: [Antom AI Tools](https://github.com/ant-intl/antom-ai-tools)
- Service documentation: [Antom MCP](https://docs.antom.com/ac/ref/mcp)

## Account and access

[Create an Antom merchant account](https://s.antom.com/joinCline) through the Cline registration entry if you do not already have one.

Antom MCP currently has an allowlist requirement. Follow the access application instructions in the service documentation. Creating a merchant account or installing this entry does not automatically grant MCP access.

An administrator enables MCP access in Antom Dashboard under **Settings → Team → MCP Access**. Test and Live access are managed separately. Start verification in Test mode.

## Connect in the Cline IDE extension

1. Complete Cline's initial setup and configure a model.
2. In Cline 4.1.28, open **Customize → MCP → Installed → Add Remote Server**. In versions with a separate **MCP Servers** toolbar icon, open it and select **Remote Servers**.
3. Set **Server Name** to `antom`.
4. Set **Server URL** to `https://mcp.antom.com`.
5. Select **Streamable HTTP** and choose **Add Server**.
6. Complete the Antom OAuth authorization in your browser with the intended merchant account. If authorization is not offered or fails, check the client version and the account's MCP access, then retry authorization through Cline's MCP management interface.
7. Confirm that Cline displays the connected service and its available tools.

For manual configuration, use **Customize → MCP → Installed → Edit Configuration** (or **MCP Servers → Configure → Configure MCP Servers** in older layouts) and merge the `antom` entry from [mcp-settings.example.json](mcp-settings.example.json) into your existing `mcpServers` object. Preserve other configured servers.

The endpoint is the root URL above; do not append `/mcp`. Do not put merchant private keys, OAuth tokens, or authorization codes in the configuration.

## Cline CLI installation

To add the hosted server directly using the current [Cline CLI instructions](https://docs.cline.bot/mcp/mcp-overview):

```sh
cline mcp add antom https://mcp.antom.com --transport http --yes
```

Run `cline mcp` and select **Authorize OAuth** for `antom` to authorize or reauthorize the connection.

The marketplace metadata separately follows the repository's `install.args` convention, which generates:

```sh
cline mcp install antom --transport http https://mcp.antom.com
```

Complete the OAuth authorization in the client. The marketplace registration and the Antom account authorization are separate steps. The IDE configuration instructions above are also available for extension users.

## Verify the connection

After authorizing an account with Test access, ask Cline:

> Use the connected Antom MCP in the authorized Test environment. Call only `get_antom_merchant_profile` once to check onboarding status. Do not call other tools, modify files, run commands, or change merchant data. Summarize the status without displaying identifiers or contact details.

Review and approve the intended inquiry. Confirm that it returns information for the account you authorized. A connected status alone does not demonstrate that a tool call succeeds.

This entry advertises merchant and payment inquiries, integration diagnostics, and report-link retrieval. Tool availability and inputs come from the live service. Keep tool approvals enabled, and explicitly confirm any offered action that changes merchant or subscription data. Do not assume every exposed tool is read-only.

## Troubleshooting and session management

- If account authorization is denied, confirm merchant allowlist access and the intended Test/Live permission in Antom Dashboard.
- If OAuth rejects the callback address, share the exact `redirect_uri` and Cline version with Antom support. Never include authorization codes, OAuth state, or tokens. Callback acceptance and merchant MCP access are separate requirements.
- If tools do not load, verify the root endpoint and Streamable HTTP transport, then reconnect.
- If authorization expires, use Cline's MCP management interface to authorize again.
- To revoke the session, use **Antom Dashboard → Settings → Session management → OAuth Sessions**.
- When seeking support, share redacted error details, not credentials, full transaction data, or report download links.

The remote service is maintained by Antom. This directory provides Cline installation metadata and documentation. Consult the service documentation for current capabilities and changes.

## Sources and assets

- [Cline MCP configuration](https://docs.cline.bot/mcp/mcp-overview)
- [Cline 4.1.28 MCP management interface](https://github.com/cline/cline/blob/cbc7d1419a74464c622117a740fdfe87a5e0a7b2/apps/vscode/webview-ui/src/components/marketplace/MarketplaceView.tsx)
- [Cline marketplace submission format](https://github.com/cline/marketplace/blob/main/CONTRIBUTING.md)
- [Antom MCP documentation](https://docs.antom.com/ac/ref/mcp)
- [Antom AI Tools MCP declaration](https://github.com/ant-intl/antom-ai-tools/blob/main/mcp.json)

The unmodified Antom SVG is reused from `ant-intl/antom-ai-tools`, commit `ff41bad45dc7a32c9f3debadbaf918cd3c794fc6`, path `providers/cursor/plugin/assets/logo_antom.svg`. The upstream MIT license is included in [LICENSE](LICENSE). This source license does not describe the hosted service's commercial terms.

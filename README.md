# Causal Agent private pilot

Investigate the effect of an intervention, check the design and review uncertainty in Claude Code or Codex.

## Before you start

Anyone can install this public plugin. [Request private MCP access](https://www.scurvedata.com/causal-agent/#pilot) with the Google account you’ll use to sign in. Wait for approval before connecting. Use synthetic test data only.

## Claude Code

```text
/plugin marketplace add sophiachen2019/causal-mcp-plugin
/plugin install causal@s-curve-causal
/reload-plugins
```

Open `/mcp`, select **causal**, choose **Authenticate** and sign in with your invited Google account.

## Codex

Already installed from the public repository? Run `codex plugin marketplace upgrade s-curve-causal` and then `codex plugin add causal@s-curve-causal`.

If Codex says this marketplace already uses a different source, check your configured source first. Only if it is the old private `sophiachen2019/causal-plugin` marketplace, run `codex plugin marketplace remove s-curve-causal` before the commands below. This leaves the separate MCP connection in place.

For a new installation or migration, run

```sh
codex plugin marketplace add https://github.com/sophiachen2019/causal-mcp-plugin.git
codex plugin add causal@s-curve-causal
```

Register the hosted service once. If `codex mcp get causal` already shows the URL below, keep your existing configuration. For a new connection, run

```sh
codex mcp add causal --url https://causal-mcp-oauth-154742125932.us-central1.run.app/mcp/
```

Complete Google sign-in if prompted. Check the connection with `codex mcp list`. If the server is listed but needs authorization, run `codex mcp login causal`. For slow runs, the [optional server settings](plugins/causal/clients/private-pilot/codex.toml) include longer timeouts. Keep only one entry for this server.

Open a fresh chat and ask “Check my causal connection, list the demos and verify that CSV preview is available. Do not upload anything.”

- Missing server? Check `codex mcp get causal` before adding it.
- OAuth discovery error or HTTP 500? Wait a moment and retry `codex mcp login causal` once. An invitation error means you should check the approved Google email.
- Signed in but CSV preview is missing? Refresh the MCP connection and open a new chat. Verify `preview_csv_import` is listed before reinstalling.

## First check

Ask “Which causal demos are available? Guide me through my first analysis.”

Choose a synthetic demo, describe the intervention and outcome, and review the proposed design. Confirm variables, data changes and the causal graph when the workflow requires them. Review assumptions before interpreting an estimate. Failed assumptions cannot be overridden through MCP.

## Troubleshooting

If installation fails, check the marketplace URL and your connection to GitHub. If Google sign-in fails, check the invited email and reconnect from your client. Keep credentials out of chat.

## CSV testing and feedback

Use a synthetic CSV of up to 1 MB and 5,000 rows. The plugin previews columns, rows and blank cells before asking you to approve the import. A preview expires after 15 minutes.

To report an issue, ask “Preview feedback for the Causal Agent team.” Review the exact message and confirm before submitting it.

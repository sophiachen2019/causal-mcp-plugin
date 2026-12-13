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

```sh
codex plugin marketplace add https://github.com/sophiachen2019/causal-mcp-plugin.git
codex plugin add causal@s-curve-causal
```

Merge the [server settings](plugins/causal/clients/private-pilot/codex.toml) into `~/.codex/config.toml` once. Keep existing entries for other agents. Run `codex mcp login causal`, complete Google sign-in and open a new chat.

## First check

Ask “Which causal demos are available? Guide me through my first analysis.”

Choose a synthetic demo, describe the intervention and outcome, and review the proposed design. Confirm variables, data changes and the causal graph when the workflow requires them. Review assumptions before interpreting an estimate. Failed assumptions cannot be overridden through MCP.

## Troubleshooting

If installation fails, check the marketplace URL and your connection to GitHub. If Google sign-in fails, check the invited email and reconnect from your client. Keep credentials out of chat.

## CSV testing and feedback

Use a synthetic CSV of up to 1 MB and 5,000 rows. The plugin previews columns, rows and blank cells before asking you to approve the import. A preview expires after 15 minutes.

To report an issue, ask “Preview feedback for the Causal Agent team.” Review the exact message and confirm before submitting it.

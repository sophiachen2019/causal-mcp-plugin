---
name: causal
description: Use for first-time causal pilot onboarding, account and connection checks, guided analysis setup, feedback, and requests to explain what the Causal Inference Agent can do.
---

# Start a causal analysis

For a Codex connection check, distinguish a missing MCP server (`codex mcp get causal`) from an expired login (`codex mcp login causal`). Retry a discovery error once before reconfiguring. If signed in but preview_csv_import is missing, refresh tools and open a new chat before reinstalling. Check availability without staging data. Never show internal workspace identifiers.

For an ADT project, work through the autonomous-data-team plugin. For standalone analysis, use the connected causal tools. On the private pilot call whoami and `list_demo_datasets`. Explain the verified account, separate workspace, synthetic-only policy, and how to send feedback. If sign-in fails, use Authenticate in Claude Code's /mcp menu or run codex mcp login causal and open a fresh chat. Never request credentials in chat.

Offer one relevant demo. Ask which change the user is evaluating and what outcome matters. Use causal-data-prep for the dataset and quality checks, causal-design for assignment, population, treatment, outcome and assumptions, causal-analysis for estimation and robustness, then causal-readout for the decision and caveats. Carry choices forward and ask one question at a time. Follow the workflow returned by the server. Show the actual pending proposal and wait for the user to confirm it. Stop when a blocking assumption fails. Label simulated results and explain uncertainty.

For feedback use preview_feedback with the person's exact message and category. Show the recipient and text and end the turn. Only after explicit approval call send_feedback with the preview_hash and confirm set to true. Preview edits again. Report only the returned receipt. Never attach data or conversation history automatically.

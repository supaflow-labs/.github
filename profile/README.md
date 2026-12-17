[![Build data pipelines with AI. Run them securely on your infrastructure.](./supaflow-data.png)](https://www.supa-flow.io)

**Where do your records go during a sync?** For a Salesforce-to-Snowflake pipeline, your private agent reads records from Salesforce and writes them to Snowflake. Those records don’t pass through Supaflow Cloud.

You run the agent in Docker on your infrastructure or inside your Snowflake account. It initiates outbound HTTPS connections and holds the key that decrypts your connection credentials. Supaflow Cloud coordinates runs and stores configuration and operational metadata. [See how the architecture works](https://www.supa-flow.io/security).

## Plan a pipeline with AI

[ChatGPT](https://www.supa-flow.io/agentic-data-pipelines/chatgpt-plugin) and [Claude](https://www.supa-flow.io/agentic-data-pipelines/claude-plugin) can use your existing Supaflow connections. For the same Salesforce-to-Snowflake pipeline, try this prompt.

> Plan an hourly sync of Salesforce Accounts and Opportunities to Snowflake. Which fields would you use to identify records and detect changes? Show me the plan before creating anything.

**Access is off by default.** An organization admin or personal account owner can [enable API access](https://www.supa-flow.io/docs/settings/api-keys#enable-api-access-first) in **Settings → Admin → API Access**. Under **OAuth applications**, select the client you want to use (ChatGPT, Claude, or Supaflow CLI) and save the changes.

## Start from the terminal

With Node.js 18 or later and Supaflow CLI access enabled, install the CLI, sign in through your browser, and list your workspaces.

```sh
npm install -g @getsupaflow/cli
supaflow auth login
supaflow workspaces list
```

The [CLI includes an MCP server](https://github.com/supaflow-labs/supaflow-cli#ai-assistants-mcp). To use it with a local AI client, set the command to `supaflow` and the argument to `mcp`.

## Build and explore

- [Explore the AI plugins](https://github.com/supaflow-labs/supaflow-ai-plugins) or [install a Claude plugin](https://github.com/supaflow-labs/supaflow-claude-plugin) for hosted or local workflows.
- [Build a Python connector](https://github.com/supaflow-labs/supaflow-connector-dev-skills) with Claude Code or Codex and test it locally.
- [Run a Snowflake dbt demo](https://github.com/supaflow-labs/supaflow-dbt-demo) that combines sample sales, billing, and engagement data to spot expansion opportunities.
- [Export Salesforce records to S3](https://github.com/supaflow-labs/supaflow-salesforce-to-s3) with a standalone AWS Lambda and Step Functions example.

[Quickstart](https://www.supa-flow.io/docs/getting-started) · [Documentation](https://www.supa-flow.io/docs) · [Video tutorials](https://www.youtube.com/@GetSupaflow) · [Community](https://www.reddit.com/r/Supaflow/)

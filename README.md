# AgentOps Enterprise Showcase

AgentOps Enterprise is a dashboard for GitHub engineering activity. It helps engineering teams review stale pull requests and issues, inspect failed workflows, and see how a query ran.

## Dashboard workflow

1. Open **Workspace** and choose a suggested question about repository activity.
2. Select **Run query** to see a summarized result. **Execution details** shows the tool calls and timing behind it.
3. Open **Benchmark** to compare traditional MCP with Cloudflare Code Mode. The dashboard displays authenticated results with repository identities redacted and keeps fixture measurements separate.
4. Open **Approvals** to review a proposed issue before any write is made.

![Workspace showing suggested questions and an empty execution history](assets/dashboard-workspace.png)

![Fixture benchmark showing matched results with zero GitHub or model calls](assets/dashboard-fixture-benchmark.png)

Both screenshots use built-in fixture data.

## How it works

The dashboard sends a question to a Python API. The agent chooses a bounded set of MCP tools and the Code Mode runtime executes the query through a controlled tool interface. The API returns summary data and execution details to the dashboard.

This public showcase describes the product. The application source is in a separate private repository.

# Hirebase for AI agents

Live job postings, hiring companies and job-market numbers from [Hirebase](https://www.hirebase.org), as a plugin for AI agents. It connects your agent to the Hirebase MCP server at `https://mcp.hirebase.org/mcp` and adds a short skill that teaches it which tool to use when.

Ask things like:

- "Find remote senior data engineer jobs posted this week that pay over $180k."
- "Which companies in Berlin are hiring product designers right now?"
- "What do machine learning engineers earn in New York, by experience level?"
- "Show me Stripe's open sales roles."

## Tools

| Tool | What it does |
| --- | --- |
| `search_jobs` | Find job postings by filters, a plain-language query, or similarity to another job |
| `get_job` | Read one posting in full |
| `job_market_insights` | Salary percentiles, pay by experience, top hiring companies and trends in one call |
| `find_companies` | Find companies by industry, size, headquarters or funding stage, or match names and domains |
| `get_company` | Read one company's profile |
| `find_hiring_contacts` | Likely hiring manager and recruiters for a posting (API key connections only; paid per successful search) |
| `get_account` | Your plan and remaining allowance |
| `report_problem` | Tell the Hirebase team about a data problem |
| `search` / `fetch` | Deep-research style search and read |

Full reference: [www.hirebase.org/docs/mcp-server](https://www.hirebase.org/docs/mcp-server)

## Sign in

You need a Hirebase account. Sign-up is free at [app.hirebase.org](https://app.hirebase.org), and usage counts against your plan ([pricing](https://www.hirebase.org/pricing)).

- **Sign in with Hirebase (recommended):** the first time your agent uses the server it opens a Hirebase sign-in page. Approve access and you are done.
- **API key:** for agents that cannot open a sign-in page, and for `find_hiring_contacts`. Copy your key from **Settings → API Access** in the [Hirebase app](https://app.hirebase.org/user/settings?section=api) and send it as a bearer token (`Authorization: Bearer <your key>`).

Never commit your API key to a repository.

## Install

### Rakazo

Open **Integrations** → **+** → **From GitHub**, paste `https://github.com/HireBase-1/hirebase-agent-plugin`, choose **Preview**, then **Connect** and **Add skills**. Choose **Sign in** on the Hirebase server, then **Use in this bot**.

To use an API key instead, open **Integrations** → **+** → **Manage MCP servers**, edit the Hirebase server, expand **Advanced** and paste the key into **Access token**.

### Gemini CLI

```bash
gemini extensions install https://github.com/HireBase-1/hirebase-agent-plugin
```

Then run `/mcp auth hirebase` inside Gemini CLI to sign in.

To use an API key instead, add the server to `~/.gemini/settings.json` with an `Authorization: Bearer <your key>` header, as shown in the [MCP server docs](https://www.hirebase.org/docs/mcp-server).

### Any other MCP client

Add a remote (streamable HTTP) server with the URL `https://mcp.hirebase.org/mcp`. Claude, ChatGPT, Cursor and VS Code setup steps are in the [MCP server docs](https://www.hirebase.org/docs/mcp-server).

## Support

Questions or problems: [spencer@hirebase.org](mailto:spencer@hirebase.org), or ask your agent to use the `report_problem` tool.

## License

MIT

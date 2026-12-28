<!-- mcp-name: io.github.leoqingyu/jobfishing -->
# jobfishing MCP server

Job search tools for your own AI agent, from [jobfishing](https://jobfish.ing). It runs on your computer (stdio).

- **Without an account:** crawl job ads for any market into a local database, have your agent score them against your CV, and read the ranking on a local dashboard.
- **With a free [jobfishing](https://app.jobfish.ing) account:** search the jobs jobfishing collects in Switzerland, Luxembourg, Frankfurt, Munich, Stuttgart, Amsterdam and Rotterdam, follow employers, and keep your profile, resumes and applications in one place.

## Run it

```
uvx jobfishing-agent
```

In an MCP client configuration:

```json
{"mcpServers": {"jobfishing": {"command": "uvx", "args": ["jobfishing-agent"]}}}
```

For Claude Code and Codex, the one-line install also adds the skills: see [jobfish.ing/ai-agents](https://jobfish.ing/ai-agents).

## What leaves your computer

The job searches, and whatever your agent sends to its AI provider (job texts, your CV). With an account, the tools read and write your own jobfishing data. Please read [Disclaimer and data](https://github.com/leoqingyu/jobfishing-ai#disclaimer-and-data).

Job market figures with dates: [jobfish.ing/answers](https://jobfish.ing/answers/). Source and full documentation: [github.com/leoqingyu/jobfishing-ai](https://github.com/leoqingyu/jobfishing-ai). MIT licence.

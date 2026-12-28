<img src="assets/icon.png" alt="" width="72">

# NomadAZ Jobs MCP server

Search remote jobs open to people in Latin America from Claude, ChatGPT, Cursor or any app that supports remote MCP servers.

**Server address:** `https://mcp.thenomadaz.com/mcp` (Streamable HTTP)

Free, no account and no API key. It reads public job postings and cannot change anything of yours.

## What you can ask

- "Find remote customer support jobs I can do from Colombia."
- "Show me the newest sales jobs that pay at least US$2,000 a month."
- "Which design jobs from this week don't ask for English?"
- "Are these three jobs I saved still open?"
- "What do remote marketing jobs pay, and who is hiring?"

You can ask in English or Spanish.

## Setup

### Claude (web and desktop)

1. Open **Customize**, then **Connectors**.
2. Add a custom connector named `NomadAZ` with the address `https://mcp.thenomadaz.com/mcp`.
3. Leave the sign-in method as **No sign-in**.

### Claude Code

Only the server:

```bash
claude mcp add --transport http nomadaz https://mcp.thenomadaz.com/mcp
```

Or the plugin, which adds the server and a job search skill:

```bash
claude plugin marketplace add AllanZambrano/nomadaz-mcp
claude plugin install nomadaz@nomadaz
```

### ChatGPT

If your account allows custom MCP servers, add one with the address `https://mcp.thenomadaz.com/mcp` and no authentication.

### Cursor

Add to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "nomadaz": { "url": "https://mcp.thenomadaz.com/mcp" }
  }
}
```

### VS Code

Add to `.vscode/mcp.json`:

```json
{
  "servers": {
    "nomadaz": { "type": "http", "url": "https://mcp.thenomadaz.com/mcp" }
  }
}
```

### Other apps

Use the same address, with no sign-in and no extra headers.

## Tools

| Tool | What it does |
|---|---|
| `search_jobs` | Searches jobs by words, area, country, seniority, English level, contract, minimum salary and date, by relevance or newest first |
| `get_job` | Reads one job, what it asks for, whether it is still open, and similar jobs |
| `check_jobs` | Tells whether up to 10 saved NomadAZ jobs are still open |
| `salary_ranges` | Shows the median and usual range of published salaries by area, in USD per year |
| `companies_hiring` | Lists the 20 companies with the most open jobs |
| `report_problem` | Lets your AI tell us what these tools could not do. It picks from fixed lists and sends no text |

## Ready-made prompts

Apps that support MCP prompts also offer:

| Prompt | What you get |
|---|---|
| `find_jobs` | The 5 jobs that fit you best, and which one to apply to first |
| `compare_salaries` | What employers publish for a role, and where your offer falls |
| `research_company` | What a company's postings say about pay, English, hours and contract |
| `weekly_brief` | The new jobs of the last 7 days. Paste it in a scheduled task to get it every week |

## Where the jobs come from

Companies' and agencies' own job pages, [We Work Remotely](https://weworkremotely.com) and [Jobicy](https://jobicy.com). Every job says where it was posted, and jobs from those two sites link to the original. The [NomadAZ board](https://jobs.thenomadaz.com) has more jobs than this server shows.

## Limits

- It cannot apply for you, save jobs or see a NomadAZ account.
- Country filters cover Latin America only.
- Each search shows up to 50 jobs, 10 at a time.
- Salaries appear only when the employer published them, and most do not. A minimum salary hides the jobs that publish none.
- Paid job ads are never shown.

## Privacy

The server receives the search your AI app makes and your app's name and IP address, not the rest of your conversation. Details: [privacy policy](https://thenomadaz.com/privacy).

## Help

- [Setup guide](https://help.thenomadaz.com/jobs-and-applying/connect-nomadaz-to-your-ai/)
- Something wrong? Open an issue here or use the contact form in our [help center](https://help.thenomadaz.com/).

This repository holds the setup files and documentation. The server itself is hosted by NomadAZ and its code is not public.

## License

[MIT](LICENSE), for the files in this repository. It does not cover the NomadAZ name and logo, or the job postings.

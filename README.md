# Server4Agent

<!--
  Generated from the Server4Agent MCP server's tool table and published with
  each release of its registry listing. Changes made here are overwritten.
-->

MCP server that lets your AI assistant build and deploy apps, hosting each one at a live URL.

Server4Agent is a remote MCP server. Connect it to your AI assistant and ask
for a web page, a site, an app, an API, a bot or a scheduled job. The assistant
gets a server to build on, writes and runs the code there, and publishes each
project at its own live URL. Processes keep running after the conversation
ends, so backends and bots stay up.

There is nothing to install or run on your machine. The server is hosted at
`https://mcp.server4agent.com`, and this repository holds its listing in the MCP
Registry.

## Connect

- **Endpoint:** `https://mcp.server4agent.com`
- **Transport:** streamable HTTP
- **Sign-in:** OAuth 2.1 with dynamic client registration, or an API key sent
  as a bearer token

You need a Server4Agent account: https://www.server4agent.com

### ChatGPT

Server4Agent is in ChatGPT's plugin directory: https://chatgpt.com/plugins/plugin_asdk_app_6aff651f1d40819191574b4c4fcdb306

Add it there, or open Plugins in ChatGPT and search for Server4Agent, then
sign in with your Server4Agent account. There is no developer mode to turn
on and no API key to copy. In a new chat, type `@`, pick Server4Agent and
ask for what you want built. Step by step: https://www.server4agent.com/integrations/chatgpt

### VS Code and GitHub Copilot

Install Server4Agent from the MCP server gallery in the Extensions view
(search for `@mcp Server4Agent`), or add it to `.vscode/mcp.json`:

```json
{
  "servers": {
    "server4agent": {
      "type": "http",
      "url": "https://mcp.server4agent.com"
    }
  }
}
```

Start the server and VS Code opens a browser to sign in. There is no key to
copy, and you can revoke the sign-in from the dashboard. The tools are then
available to Copilot Chat in agent mode.

### Cursor

This repository is a Cursor plugin: the skill plus this server, in one
install. Or add the server alone to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "server4agent": {
      "url": "https://mcp.server4agent.com"
    }
  }
}
```

Cursor opens a browser to sign in the first time it connects, so there is no
key to copy. The tools are then available to Cursor's agent: it writes the
code, and Server4Agent runs it on your server and publishes it at a live
URL.

### GitHub Copilot CLI and other hosts

Add `https://mcp.server4agent.com` as a remote MCP server. A host that supports OAuth opens a
browser to sign in and needs nothing else. A host without OAuth, the Copilot
CLI among them, takes an API key from the dashboard, which you add in that
host's own settings as an `Authorization: Bearer` header. Steps for each
app: https://www.server4agent.com/integrations

### As a plugin or a skill

This repository is also a plugin: the skill plus this server, in one install.
In a host that reads plugin marketplaces:

```
/plugin install server4agent --marketplace Server4Agent/server4agent-mcp
```

For the skill alone, in any agent that reads Agent Skills:

```bash
npx skills add Server4Agent/server4agent-mcp --skill server4agent
```

Setup for more apps: https://www.server4agent.com/integrations

## Use it

Ask in plain language. For example:

- "Write a landing page for my bakery and deploy it to a live URL."
- "Write a small API that turns a CSV upload into JSON, run it on my server and give me the URL."
- "Write a script that checks our website every hour, run it on my server on a schedule, and log when it is down."
- "What is running on my servers, and how much have I spent this month?"

How it fits together:

- A **server** is a sized box (small, medium or large) that holds projects. One
  server holds several.
- A **project** is a folder plus an app, with its own URL at
  `<slug>.apps.server4agent.app`. Projects are private until `deploy` makes
  them public.
- Your assistant writes the code and runs it on the server itself. The agent
  that runs on the server (`start_build`, `prompt`) can build for you when
  you ask for it, and spends the account's AI budget.

## What the tools can do

The tools act on your own Server4Agent account and the servers it created.
In plain words, your assistant can:

- **Run code on your servers.** Your assistant writes the code itself and runs
  it there: it writes files (`write_file`), runs shell commands (`exec`) and
  starts apps (`start_app`). All of it runs on your Server4Agent server,
  never on your own computer. A browser server (`create_server` with
  `kind: "browser"`) adds a screen with a browser on it, so your assistant can
  open and test sites in a real browser.
- **Publish.** `deploy` puts a project live at its public URL, and
  `add_domain` connects your own domain to it. `get_download_url` and
  `export_project` make a time-limited download link that works for anyone
  who has it.
- **Change access.** `update_project` makes a project public or private, or
  puts it behind team sign-in or a password. `update_server` sets whether
  runs on a server may work across its projects.
- **Let an outside agent platform in.** `connect_agent_environment` lets a
  hosted agent platform's sessions run their shell, file and code tools inside
  one of your projects, and `agent_session` starts or stops one of those
  sessions. `disconnect_agent_environment` stops them and deletes the stored
  key.
- **Delete.** Servers, projects, files, secrets and custom domains
  (`delete_server`, `delete_project`, `cleanup_project`, `delete_file`,
  `delete_secret`, `remove_domain`). `disconnect_agent_environment`
  deletes a stored agent environment key.
- **Spend.** Running servers use the account's credits, and so does the
  optional agent on the server (`start_build`, `prompt`), which builds only
  when you ask for it. New agent tasks stop at the monthly budget cap the
  account owner sets. Your assistant can lower that cap (`set_budget_cap`) but
  never raise or remove it.
- **Store secrets.** `set_secret` keeps a value encrypted on the account and
  hands it to your apps as an environment variable.

Tools that delete or overwrite are marked destructive, so your host can ask
you before it runs one.

## Plans

Every plan has an account-wide budget cap. Custom domains connect with
`add_domain` and count across the account, one per live project. Full
limits and prices: https://www.server4agent.com/pricing

| Plan | Price per month | Live public projects | Custom domains |
|---|---|---|---|
| Free | $0 | 1 | None |
| Solo | $19 | 2 | 2 |
| Starter | $29 | 3 | 3 |
| Pro | $99 | 10 | 10 |
| Business | $299 | 30 | 30 |
| Enterprise | Custom | Unlimited | Unlimited |

## Tools

42 tools. `[read-only]` never writes; `[destructive]` may delete or
overwrite.

### Servers

A server is a sized compute box. Projects live inside it and share its resources.

- `create_server`: Provision a sized server box.
- `list_servers` `[read-only]`: List your servers with their tier, kind, status, project sharing, and current project count.
- `get_server` `[read-only]`: Get a server's tier, kind, status, capacity, project count, and project sharing.
- `update_server` `[destructive]`: Update a server's nickname, or how much its projects may see of each other.
- `control_server` `[destructive]`: Pause a server (stop), resume it (start), or reboot it (restart).
- `delete_server` `[destructive]`: Tear down a server and every project on it.
- `get_usage` `[read-only]`: Get the account's AI spend and budget: how much has been spent this billing period, the plan's included credits, any budget cap, and whether new tasks are blocked (with the reason).
- `set_budget_cap`: Set the account's budget cap, the monthly AI spend at which new agent tasks stop, or lower the one already set.

### Projects

A project is a workspace plus an app inside a server, with its own slug and URL. New projects are private: the URL only serves once you make it public.

- `list_templates` `[read-only]`: List the available project starters.
- `create_project`: Create a project on a server: the home for one web page, site, app, API or bot, with its own URL at &lt;slug&gt;.apps.server4agent.app.
- `list_projects` `[read-only]`: List projects.
- `get_project` `[read-only]`: Get a single project: name, slug, description, public URL, listen port, run plan, timestamps.
- `update_project` `[destructive]`: Rename a project, update its description, change visibility, link access or lifecycle, or correct its run plan.
- `init_project` `[destructive]`: Start or resume bring-up for a project seeded from a git/archive source: the on-server agent installs dependencies, starts the app, and confirms it responds.
- `export_project`: Package a project into a portable bundle and return a time-limited download link.
- `import_project`: Recreate a project on a server from a bundle that export_project produced, here or on another Server4Agent deployment.
- `cleanup_project` `[destructive]`: Clean up an ephemeral project once its task is done.
- `delete_project` `[destructive]`: Delete a project.

### Secrets

Env vars for servers and projects. Values are write-only: no tool ever reads one back.

- `set_secret` `[destructive]`: Create or update a secret (an env var, key → value) on the account.
- `list_secrets` `[read-only]`: List the account's secrets: keys, notes, and where each is bound (servers/projects).
- `attach_secret` `[destructive]`: Bind a secret to a scope so runs there see it as an env var.
- `delete_secret` `[destructive]`: Delete a secret and all of its bindings.

### Agent runtime

Start and keep your app running, drive the shell yourself, or, when the user asks for it, hand work to the agent running on the server.

- `start_app` `[destructive]`: Start a project's app and keep it running: the step that puts a project online after its files are written.
- `prompt` `[destructive]`: Ask the optional agent on one of the account's own Server4Agent servers to work on that server's projects: answer a question a build asked, change what it built, or take on new work there.
- `exec` `[destructive]`: Run a shell command on one of the account's own Server4Agent servers and return its output.
- `get_run` `[read-only]`: Get a run's status, its latest progress note, the agent's final response, and what it changed in the workspace (commit, branch, files).
- `get_logs` `[read-only]`: Read the latest log tails from a server: one entry per log file that a project's processes have written (each long-running process appends to .server4agent/&lt;name&gt;.log in its project folder).

### File workspace

Read and write the project's files directly when you do not need the agent.

- `list_files` `[read-only]`: List paths in the server's workspace.
- `read_file` `[read-only]`: Read a file from the server's workspace.
- `write_file` `[destructive]`: Write or overwrite a file in the server's workspace.
- `delete_file` `[destructive]`: Delete a file from the server's workspace.
- `get_download_url`: Mint a time-limited link to download one file from the server's workspace, e.g. after generating a report or converting a file, hand this URL back to the user instead of the raw content.

### Build and deploy

Put a running project online with deploy, or, when the user asks for one, start an agent run that builds from a goal.

- `start_build` `[destructive]`: Have the on-server agent build a web page, site, app or API from a plain-language goal.
- `get_build` `[read-only]`: Get a build's status.
- `deploy`: Deploy a project to its live public URL at &lt;slug&gt;.apps.server4agent.app: the last step in putting a web page, site, app or API online.

### Custom domains

Serve a public project at a domain the user owns, with HTTPS issued automatically. On paid plans. The user adds two DNS records; check_domain switches the domain on once both are found.

- `add_domain`: Connect a custom domain the user owns to a project, so the app also answers at that address over HTTPS.
- `check_domain`: Look up a custom domain's DNS records now and, when both are right, switch it on: the certificate is issued automatically and the domain starts serving within a few minutes.
- `remove_domain` `[destructive]`: Disconnect a custom domain from a project.

### Managed agents

Run the tools of a hosted agent platform's sessions inside a project instead of the platform's sandbox. The server sleeps between sessions and wakes for each one.

- `connect_agent_environment` `[destructive]`: Connect a hosted agent platform's self-hosted environment to a project, so that platform's agent sessions run their tools (shell, files, code) inside the project's folder on this server instead of in the platform's own sandbox.
- `list_agent_environments` `[read-only]`: List the agent environments connected to a project, with each one's status: connecting, ready (waiting for a session), running (a session is working in the project), paused (the project or server is paused) or error, with the problem in words.
- `agent_session` `[destructive]`: Start or stop the executor for one hosted agent session in a project, for a platform whose sessions each bring their own environment.
- `disconnect_agent_environment` `[destructive]`: Disconnect an agent environment from a project.

Every tool's arguments, with worked examples, are in the Agent Skill at
https://www.server4agent.com/skill.md, and in each tool's JSON schema once you
are connected.

## Where your data goes

Your assistant sends data to one Server4Agent endpoint, and to no other
service: **`https://mcp.server4agent.com`**, the MCP server this plugin connects. It receives
every tool call and its arguments: the files, commands, prompts and secret
values your assistant sends. Every call is made as your own Server4Agent
account.

The skill also links to pages on https://www.server4agent.com for reference. Nothing is sent there.

How long it is kept:

- Files, apps and secrets on a server stay until you delete them, or the server
  they are on.
- Account data is kept while the account is open, and for up to 90 days after
  it closes. Server logs are kept for 30 days.

What happens to it on our side, including the services we use to run it, is in
the privacy policy: https://www.server4agent.com/privacy

## Links

- Website: https://www.server4agent.com
- Connect another app: https://www.server4agent.com/integrations
- Questions: hello@server4agent.com

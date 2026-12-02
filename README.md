# Frontend Orchestrator

A master frontend skill that coordinates specialist design skills, accessibility guidance, design engineering, and UI inspiration tools to help AI coding agents build better interfaces.

Instead of relying on one generic frontend instruction, Frontend Orchestrator determines which resources are useful for each task and coordinates them when needed.

## What it coordinates

| Resource | Purpose |
|---|---|
| Frontend Design | General frontend design and implementation |
| Emil Design Engineering | Interaction quality and design craftsmanship |
| Accessibility | Accessible implementation and auditing |
| Impeccable | Delight, polish, and final UI refinement |
| Inspo MCP | Real-world product interfaces and UI references |
| Godly MCP | Creative websites and visual inspiration |

Resources are selected based on the task. They are not all invoked for every request.

---

# Installation

## 1. Requirements

Install these first:

- [Node.js](https://nodejs.org/)
- [VS Code](https://code.visualstudio.com/)
- [Git](https://git-scm.com/)

You should also have GitHub Copilot enabled in VS Code.

## 2. Install the skills globally

Use the Skills CLI to install the orchestrator and its dependencies into your agent's personal skill directory.

This means you install them once, rather than adding them to every project.

### VS Code Copilot

Run these commands:

```bash
npx skills add Charmingdc/frontend-orchestrator -g -a github-copilot

npx skills add anthropics/skills --skill frontend-design -g -a github-copilot

npx skills add emilkowalski/skills --skill emil-design-eng -g -a github-copilot

npx skills add addyosmani/web-quality-skills --skill accessibility -g -a github-copilot

npx skills add pbakaus/impeccable -g -a github-copilot
```

The `-g` flag installs globally.

The `-a github-copilot` flag targets GitHub Copilot.

Your skills will be available across your projects.

### Other supported agents

If you also use Claude Code or Codex, install the same skills for those agents.

**Claude Code:**

```bash
npx skills add Charmingdc/frontend-orchestrator -g -a claude-code

npx skills add anthropics/skills --skill frontend-design -g -a claude-code

npx skills add emilkowalski/skills --skill emil-design-eng -g -a claude-code

npx skills add addyosmani/web-quality-skills --skill accessibility -g -a claude-code

npx skills add pbakaus/impeccable -g -a claude-code
```

**Codex:**

```bash
npx skills add Charmingdc/frontend-orchestrator -g -a codex

npx skills add anthropics/skills --skill frontend-design -g -a codex

npx skills add emilkowalski/skills --skill emil-design-eng -g -a codex

npx skills add addyosmani/web-quality-skills --skill accessibility -g -a codex

npx skills add pbakaus/impeccable -g -a codex
```

You only need to run the commands for the agents you actually use.

---

# MCP Setup

Frontend Orchestrator uses two MCP servers:

- Inspo
- Godly

These provide external design references. They are separate from the Agent Skills installed above.

MCP servers should also be configured globally so they remain available across projects.

## 3. Set up Inspo MCP

Inspo provides real-world product UI references, including dashboards, application screens, components, and design patterns.

The hosted server requires no local installation.

### VS Code Copilot

Open the VS Code Command Palette:

`Ctrl + Shift + P`

Search for:

`Chat: Open Customizations`

Select **MCP Servers**, then:

1. Click Add Server.
2. Select HTTP.
3. Enter the endpoint:

```text
https://inspomcp.dev/api/mcp
```

4. Set the server ID to `inspo`.
5. Select **Global → Copilot Global**.

This makes Inspo available across your workspaces.

## 4. Set up Godly MCP

Godly provides creative website inspiration, landing pages, visual layouts, and website screenshots.

Unlike Inspo, Godly runs locally.

### Clone the repository

Run:

```bash
git clone https://github.com/noahchalifour/godly-mcp-server.git

cd godly-mcp-server

npm install
```

This installs the dependencies and builds the server.

Keep the cloned repository somewhere permanent. You do not need to clone or install it again for individual projects.

### Connect it to VS Code Copilot

Open your Copilot global MCP configuration:

```text
%USERPROFILE%\.copilot\mcp-config.json
```

Add the following:

```json
{
  "mcpServers": {
    "inspo": {
      "type": "http",
      "url": "https://inspomcp.dev/api/mcp"
    },
    "godly": {
      "type": "stdio",
      "command": "node",
      "args": [
        "C:/absolute/path/to/godly-mcp-server/dist/index.js"
      ]
    }
  }
}
```

Replace the Godly path with the actual absolute path on your computer.

If the file already contains other MCP servers, add these entries inside the existing `mcpServers` object. Do not overwrite your existing configuration.

---

# Using Other Agents

The skills are installed globally, but MCP configurations are maintained separately by each agent.

If you use more than one agent, configure the MCP servers for each one.

## Claude Code

Add Inspo:

```bash
claude mcp add --scope user --transport http inspo https://inspomcp.dev/api/mcp
```

Add Godly:

```bash
claude mcp add --scope user godly -- node "C:/absolute/path/to/godly-mcp-server/dist/index.js"
```

## Codex

Open your global Codex configuration:

```text
~/.codex/config.toml
```

Add:

```toml
[mcp_servers.inspo]
url = "https://inspomcp.dev/api/mcp"

[mcp_servers.godly]
command = "node"
args = [
  "C:/absolute/path/to/godly-mcp-server/dist/index.js"
]
```

Restart the relevant agent after configuration.

---

# Verify Your Installation

After installation:

1. Restart VS Code.
2. Open a new Copilot chat.
3. Check that `frontend-orchestrator` appears in the available skills.
4. Check that the specialist skills are available.
5. Open MCP Servers and confirm Inspo and Godly are connected.
6. Test the setup with a frontend task.

Try:

```text
/frontend-orchestrator

Build a modern SaaS dashboard.

Use the routing instructions to determine which specialist skills and MCP resources are relevant.

Research suitable UI references, implement the interface, and review accessibility and interaction quality.
```

The orchestrator should read its routing reference and select the appropriate resources rather than invoking everything indiscriminately.

---

# Updating

You do not need to reinstall everything whenever a skill changes.

Update globally installed skills with:

```bash
npx skills update -g
```

To update only Frontend Orchestrator:

```bash
npx skills add Charmingdc/frontend-orchestrator -g -a github-copilot
```

To update Godly, pull the latest repository changes:

```bash
cd /path/to/godly-mcp-server

git pull

npm install
```

Inspo is hosted, so there is no local installation to update.

---

# Important Notes

- Global installation makes skills available across projects on the same machine.
- MCP configuration is also global when you choose the appropriate user-level configuration.
- Each agent maintains its own MCP configuration.
- You do not need to add Frontend Orchestrator to every project.
- Project-level installation is optional when a team needs to share the skill through a repository.
- The orchestrator does not replace specialist skills. It coordinates their use.
- An agent must support native Agent Skills and MCP functionality to use the complete workflow.

## License

MIT
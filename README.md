# Frontend Orchestrator

A frontend design orchestrator for AI coding agents that coordinates specialist skills and UI inspiration MCPs to build distinctive, accessible, and production-quality interfaces.

Rather than duplicating existing expertise, it delegates to specialised skills and uses real-world design references to guide implementation.

## Features

- **Design orchestration:** Coordinates specialist frontend design skills.
- **UI inspiration:** Uses Inspo MCP for real-world product interfaces and design systems.
- **Creative inspiration:** Uses Godly MCP for distinctive websites and visual direction.
- **Design engineering:** Applies thoughtful interaction and implementation principles.
- **Accessibility:** Integrates accessibility throughout development.
- **Micro-interactions:** Introduces meaningful interactions where appropriate.
- **Final polish:** Coordinates visual and functional quality assessments.

## How It Works

Frontend Orchestrator follows a flexible workflow:

1. **Understand:** Inspect the task, product, and existing codebase.
2. **Research:** Gather relevant visual references using Inspo and/or Godly.
3. **Implement:** Apply frontend design and design engineering guidance.
4. **Accessibility:** Integrate accessibility throughout implementation and conduct a dedicated audit.
5. **Delight:** Introduce meaningful micro-interactions where appropriate.
6. **Polish:** Perform a final visual and functional assessment.

Not every task requires every specialist skill or MCP.

---

# Requirements

- Node.js (required for the MCP servers).
- Git.
- A compatible AI coding agent.
- Specialist skills installed separately.
- Inspo and Godly MCP servers configured separately.

# Installation

## 1. Install Frontend Orchestrator

Using the Skills CLI:

```bash
npx skills add Charmingdc/frontend-orchestrator
```

Alternatively, clone the repository:

```bash
git clone https://github.com/Charmingdc/frontend-orchestrator.git
```

The complete skill directory must be installed, including:

- `SKILL.md`
- `references/routing.md`

Installing the orchestrator does not automatically install its specialist dependencies.

## 2. Install Specialist Skills

Frontend Orchestrator delegates to existing specialist skills rather than duplicating their instructions.

Install the following:

### Frontend Design

General frontend design direction and implementation.

```bash
npx skills add anthropics/skills --skill frontend-design
```

### Emil Design Engineering

Design engineering, interaction craftsmanship, and implementation quality.

```bash
npx skills add emilkowalski/skills --skill emil-design-eng
```

### Accessibility

Accessibility implementation and auditing.

```bash
npx skills add addyosmani/web-quality-skills --skill accessibility
```

### Impeccable

Design refinement, micro-interactions, and final polish.

```bash
npx skills add pbakaus/impeccable
```

The Impeccable collection includes its parent skill, Delight, and Polish.

These dependencies must be installed separately and made discoverable by your coding agent.

---

# MCP Configuration

Frontend Orchestrator uses two design inspiration MCP servers.

## 1. Inspo MCP

**Purpose:** Real-world product UI research.

Use Inspo for:

- SaaS dashboards.
- Application interfaces.
- Forms and settings.
- Navigation patterns.
- Component references.
- Design systems.
- Typography and colour references.

### Installation

Inspo provides a hosted MCP server.

Preview its installer:

```bash
npx -y inspo-mcp install --dry-run
```

Install:

```bash
npx -y inspo-mcp install
```

Alternatively, configure the hosted endpoint manually:

```text
https://inspomcp.dev/api/mcp
```

No API key is required.

Official setup: https://inspomcp.dev/mcp

## 2. Godly MCP

**Purpose:** Creative visual inspiration.

Use Godly for:

- Marketing websites.
- Landing pages.
- Creative layouts.
- Hero sections.
- Typography treatments.
- Visual storytelling.
- Distinctive compositions.

### Installation

Clone the repository:

```bash
git clone https://github.com/noahchalifour/godly-mcp-server.git
```

Enter the directory:

```bash
cd godly-mcp-server
```

Install dependencies:

```bash
npm install
```

The installation builds the distribution files.

The server entry point is:

```text
dist/index.js
```

Keep the cloned repository on your machine because your MCP client will launch the server from this location.

Repository: https://github.com/noahchalifour/godly-mcp-server

---

# Agent-Specific Setup

## A. Visual Studio Code — GitHub Copilot

GitHub Copilot is a primary supported environment for Frontend Orchestrator.

VS Code supports the Agent Skills standard natively.

### Step 1. Install Frontend Orchestrator

For personal use, install the skill into:

**Windows:**

```text
%USERPROFILE%\.copilot\skills\frontend-orchestrator\
```

**macOS/Linux:**

```text
~/.copilot/skills/frontend-orchestrator/
```

For project-level installation, use:

```text
your-project/
└── .github/
    └── skills/
        └── frontend-orchestrator/
            ├── SKILL.md
            └── references/
                └── routing.md
```

The complete skill directory must be preserved.

You can also use the VS Code Agent Customizations interface:

1. Open VS Code.
2. Press `Ctrl + Shift + P`.
3. Search for `Chat: Open Customizations`.
4. Open Skills.
5. Create or install the skill in the appropriate location.

### Step 2. Install Specialist Skills

Install the specialist skills using the Skills CLI.

Make sure they are available to Copilot.

For personal installations, the native location is:

```text
%USERPROFILE%\.copilot\skills\
```

A typical structure:

```text
.copilot/
└── skills/
    ├── frontend-orchestrator/
    ├── frontend-design/
    ├── emil-design-eng/
    ├── accessibility/
    └── impeccable/
```

Verify that Impeccable exposes its parent skill, Delight, and Polish.

### Step 3. Configure Inspo MCP

Open the VS Code Command Palette:

```text
Ctrl + Shift + P
```

Run:

```text
Chat: Open Customizations
```

Select **MCP Servers**.

Choose Add Server and configure Inspo as a remote HTTP server.

Endpoint:

```text
https://inspomcp.dev/api/mcp
```

Alternatively, use the Inspo installer and verify that it configured the native Copilot MCP connection.

### Step 4. Configure Godly MCP

Open your personal Copilot MCP configuration:

```text
%USERPROFILE%\.copilot\mcp-config.json
```

Create the file if it doesn't exist.

Add:

```json
{
  "mcpServers": {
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

Replace the example path with the actual location of your cloned Godly repository.

If the file already contains other MCP servers, merge the Godly entry without deleting existing configurations.

You can alternatively add the server through the VS Code Agent Customizations interface.

### Step 5. Verify Installation

1. Start a new Copilot Agent session.
2. Type `/` to discover available skills.
3. Confirm that `frontend-orchestrator` appears.
4. Confirm that the specialist skills are discoverable.
5. Open MCP Servers and verify that Inspo and Godly are connected.

Invoke the orchestrator:

```text
/frontend-orchestrator
```

Official documentation:

- https://code.visualstudio.com/docs/agent-customization/agent-skills
- https://code.visualstudio.com/docs/agents/reference/agent-skills-reference
- https://code.visualstudio.com/docs/agents/reference/mcp-configuration

---

## B. Claude Code

### Step 1. Install Frontend Orchestrator

```bash
npx skills add Charmingdc/frontend-orchestrator
```

Alternatively, install manually into:

```text
.claude/skills/frontend-orchestrator/
```

For personal use:

```text
~/.claude/skills/frontend-orchestrator/
```

### Step 2. Install Specialist Skills

```bash
npx skills add anthropics/skills --skill frontend-design

npx skills add emilkowalski/skills --skill emil-design-eng

npx skills add addyosmani/web-quality-skills --skill accessibility

npx skills add pbakaus/impeccable
```

### Step 3. Configure Inspo MCP

```bash
claude mcp add --transport http inspo https://inspomcp.dev/api/mcp
```

### Step 4. Configure Godly MCP

```bash
claude mcp add godly -- node "/absolute/path/to/godly-mcp-server/dist/index.js"
```

### Step 5. Verify

```bash
claude mcp list
```

Start Claude Code and invoke:

```text
/frontend-orchestrator
```

---

## C. OpenAI Codex

### Step 1. Install Frontend Orchestrator

For project-level installation:

```text
.agents/skills/frontend-orchestrator/
```

For personal installation:

```text
~/.agents/skills/frontend-orchestrator/
```

Alternatively:

```bash
npx skills add Charmingdc/frontend-orchestrator
```

### Step 2. Install Specialist Skills

```bash
npx skills add anthropics/skills --skill frontend-design

npx skills add emilkowalski/skills --skill emil-design-eng

npx skills add addyosmani/web-quality-skills --skill accessibility

npx skills add pbakaus/impeccable
```

### Step 3. Configure Inspo MCP

Add to your Codex configuration:

```toml
[mcp_servers.inspo]
url = "https://inspomcp.dev/api/mcp"
```

### Step 4. Configure Godly MCP

```toml
[mcp_servers.godly]
command = "node"
args = [
  "/absolute/path/to/godly-mcp-server/dist/index.js"
]
```

Merge these entries with your existing configuration.

### Step 5. Verify

Restart Codex if necessary.

Invoke:

```text
$frontend-orchestrator
```

---

## D. Other Compatible Agents

Agent Skills follows an open standard, but individual agents have different supported directories and MCP configuration formats.

For other clients:

1. Install the skill using the Skills CLI if supported.
2. Otherwise, copy the complete skill directory into the agent's native skill location.
3. Install specialist dependencies separately.
4. Configure Inspo and Godly using the agent's MCP documentation.
5. Verify that the agent can discover the skill and read its supporting references.

Do not assume MCP configuration files are interchangeable between agents.

---

# Testing the Orchestrator

After installation, test it with a substantial frontend task.

Example:

```text
/frontend-orchestrator

Build a modern SaaS dashboard for a project management application.

Follow your orchestration workflow.

Research relevant dashboard references using Inspo MCP.
Use Godly MCP only if additional visual inspiration would be useful.

Use your specialist frontend design and design engineering skills.

Consider accessibility throughout implementation.

Introduce meaningful micro-interactions where appropriate.

Perform a dedicated accessibility audit and use Impeccable Polish for the final assessment.

Verify the implementation rather than just describing what should be built.
```

### Expected Behaviour

| Stage | Expected Behaviour |
|---|---|
| Initialisation | Reads references/routing.md |
| Planning | Invokes Frontend Design |
| Research | Uses relevant inspiration MCPs |
| Implementation | Applies design engineering guidance |
| Accessibility | Consults accessibility skill |
| Interactions | Evaluates whether Delight is appropriate |
| Final assessment | Uses Impeccable Polish |

The orchestrator should not invoke every resource unnecessarily. Its job is to select the appropriate resources based on the task.

---

# Troubleshooting

### The orchestrator doesn't appear

- Verify the skill directory.
- Check that the file is named `SKILL.md`.
- Check the YAML frontmatter.
- Restart the agent session.
- Confirm that Agent Skills support is enabled.

### The routing reference isn't being loaded

- Confirm that `references/routing.md` exists.
- Check the explicit file-reading instruction in `SKILL.md`.
- Ensure the complete skill directory was copied.

### Specialist skills aren't being invoked

- Confirm that the specialist skills are installed.
- Verify that the agent can discover them.
- Check that the orchestration instructions use the agent's native skill-loading mechanism.

### MCP servers aren't available

- Check the MCP configuration.
- Verify the Godly server path.
- Ensure Node.js is installed.
- Restart the agent session.
- Inspect MCP connection logs.

### Godly doesn't start

Verify that the repository was cloned and dependencies installed successfully.

Check that:

```text
dist/index.js
```

exists.

---

# Philosophy

Good frontend development goes beyond making interfaces functional.

It requires intentional design, thoughtful engineering, accessibility, and attention to detail.

Frontend Orchestrator brings these disciplines together without duplicating the expertise of existing specialist skills.

## License

MIT
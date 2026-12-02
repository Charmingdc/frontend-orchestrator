# Frontend Orchestrator

A frontend design and implementation orchestrator for AI coding agents.

Frontend Orchestrator coordinates specialist agent skills and design inspiration MCPs to help build distinctive, accessible, responsive, and production-quality interfaces.

Instead of duplicating specialist knowledge, it delegates to established frontend design, accessibility, design engineering, and interaction skills.

## Features

- **Design orchestration:** Coordinates specialist frontend design skills.
- **UI inspiration:** Uses Inspo MCP for real-world product interfaces.
- **Creative inspiration:** Uses Godly MCP for distinctive website designs.
- **Design engineering:** Applies thoughtful interaction and implementation principles.
- **Accessibility:** Integrates accessibility throughout development.
- **Micro-interactions:** Introduces meaningful interactions where appropriate.
- **Final polish:** Coordinates final visual and functional quality assessments.

## Installation

Install using the Skills CLI:

```bash
npx skills add YOUR_GITHUB_USERNAME/frontend-orchestrator --skill frontend-orchestrator
```

## Specialist Dependencies

The orchestrator works alongside these specialist skills:

| Skill | Purpose |
|---|---|
| [Frontend Design](https://www.skills.sh/anthropics/skills/frontend-design) | General frontend design and implementation |
| [Emil Design Engineering](https://www.skills.sh/emilkowalski/skills/emil-design-eng) | Design engineering and interaction craftsmanship |
| [Accessibility](https://www.skills.sh/addyosmani/web-quality-skills/accessibility) | Accessibility implementation and auditing |
| [Impeccable](https://www.skills.sh/pbakaus/impeccable) | Design refinement, delight, and polish |

Install these separately for the intended orchestration workflow.

## MCP Dependencies

Configure these MCP servers separately in your AI coding environment:

- [Inspo MCP](https://inspomcp.dev/) — Production UI references, components, and design systems.
- [Godly MCP](https://github.com/noahchalifour/godly-mcp-server) — Creative websites, layouts, and visual inspiration.

## How It Works

Frontend Orchestrator determines which specialist skills and inspiration resources are relevant to each task.

It follows a flexible workflow:

1. Understand the task and existing codebase.
2. Establish the design direction.
3. Research relevant visual references.
4. Implement using specialist design guidance.
5. Apply accessibility requirements.
6. Introduce meaningful micro-interactions where appropriate.
7. Conduct final quality assessment.

Not every task requires every specialist or MCP.

## Project Structure

```text
frontend-orchestrator/
└── skills/
    └── frontend-orchestrator/
        ├── SKILL.md
        └── references/
            └── routing.md
```

## Philosophy

Good frontend development is more than making interfaces functional.

It requires intentional design, thoughtful engineering, accessibility, and attention to detail.

Frontend Orchestrator brings these disciplines together without duplicating the expertise of existing specialist skills.

## License

MIT
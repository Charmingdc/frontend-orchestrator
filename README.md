# Frontend Orchestrator

A frontend design orchestrator for AI coding agents that coordinates specialist skills and UI inspiration MCPs to build distinctive, accessible, and production-quality interfaces.

Rather than duplicating existing expertise, it delegates to specialised skills and uses design references to guide implementation.

## Features

- **Design orchestration:** Coordinates specialist frontend design skills.
- **UI inspiration:** Uses Inspo MCP for real-world product interfaces and design systems.
- **Creative inspiration:** Uses Godly MCP for distinctive websites and visual direction.
- **Design engineering:** Applies thoughtful interaction and implementation principles.
- **Accessibility:** Integrates accessibility throughout development.
- **Micro-interactions:** Introduces meaningful interactions where appropriate.
- **Final polish:** Coordinates visual and functional quality assessments.

## Installation

Install using the Skills CLI:

\`\`\`bash
npx skills add charmingdc/frontend-orchestrator
\`\`\`

## Specialist Dependencies

Install these skills separately to enable the complete orchestration workflow.

| Skill | Purpose |
|---|---|
| [Frontend Design](https://www.skills.sh/anthropics/skills/frontend-design) | General frontend design and implementation |
| [Emil Design Engineering](https://www.skills.sh/emilkowalski/skills/emil-design-eng) | Design engineering and interaction craftsmanship |
| [Accessibility](https://www.skills.sh/addyosmani/web-quality-skills/accessibility) | Accessibility implementation and auditing |
| [Impeccable](https://www.skills.sh/pbakaus/impeccable) | Design refinement, delight, and polish |

## MCP Dependencies

Configure these MCP servers separately in your AI coding environment.

| MCP | Purpose |
|---|---|
| [Inspo MCP](https://inspomcp.dev/) | Production UI references, components, layouts, and design systems |
| [Godly MCP](https://github.com/noahchalifour/godly-mcp-server) | Creative websites, landing pages, and visual inspiration |

The orchestrator determines when each MCP is relevant rather than invoking both for every task.

## How It Works

Frontend Orchestrator follows a flexible workflow:

1. **Understand:** Inspect the task, product, and existing codebase.
2. **Research:** Gather relevant visual references using Inspo and/or Godly.
3. **Implement:** Apply frontend design and design engineering guidance.
4. **Accessibility:** Integrate accessibility throughout implementation and conduct a dedicated audit.
5. **Delight:** Introduce meaningful micro-interactions where appropriate.
6. **Polish:** Perform a final visual and functional assessment.

Not every task requires every specialist skill or MCP.

## Project Structure

\`\`\`text
frontend-orchestrator/
├── SKILL.md
├── README.md
├── LICENSE
└── references/
    └── routing.md
\`\`\`

## Philosophy

Good frontend development goes beyond making interfaces functional.

It requires intentional design, thoughtful engineering, accessibility, and attention to detail.

Frontend Orchestrator brings these disciplines together without duplicating the expertise of existing specialist skills.

## License

MIT
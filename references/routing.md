# Frontend Resource Routing

This document defines how the Frontend Orchestrator selects and coordinates specialist skills and UI inspiration MCPs.

The goal is to use the right resource for the right task without loading everything unnecessarily.

## 1. Specialist Skills

Install these skills separately. Referencing a skill here does not automatically install it or make it available to an agent.

| Skill | Responsibility | Reference |
|---|---|---|
| Frontend Design | Overall interface design, visual direction, layout, and frontend quality | https://www.skills.sh/anthropics/skills/frontend-design |
| Emil Design Engineering | Interaction design, animation, transitions, and design engineering | https://www.skills.sh/emilkowalski/skills/emil-design-eng |
| Accessibility | Accessibility principles, implementation, and auditing | https://www.skills.sh/addyosmani/web-quality-skills/accessibility |
| Impeccable | Interface improvement workflows, including Delight and Polish | https://github.com/pbakaus/impeccable |

### Frontend Design

Use for:
- New frontend pages and interfaces.
- Major redesigns.
- Establishing visual direction.
- Layout and component decisions.
- Improving overall interface quality.

This is the primary design resource for substantial frontend work.

### Emil Design Engineering

Use for:
- Micro-interactions.
- Animation and transitions.
- Interaction feedback.
- Motion quality.
- Refining the details that make interfaces feel responsive and intentional.

Use alongside Frontend Design when the task benefits from interaction or motion refinement.

### Accessibility

Use throughout implementation, not only at the end.

Pay attention to:
- Semantic HTML.
- Keyboard navigation.
- Focus visibility and management.
- Accessible forms and labels.
- Color contrast.
- Screen reader behavior.
- Reduced-motion preferences.
- Appropriate ARIA usage.

Perform a dedicated accessibility review for substantial interfaces.

### Impeccable

Use selectively.

- **Delight:** Consider when meaningful micro-interactions or thoughtful details would improve the experience.
- **Polish:** Use during final review to identify and address visual and interaction inconsistencies.

Follow Impeccable's own instructions for loading its parent skill and using its workflows.

Do not introduce unnecessary decoration or redesigns simply to use these resources.

---

## 2. UI Inspiration MCPs

MCPs provide external design references. They do not replace the specialist skills responsible for design and implementation.

### Inspo MCP

Reference: https://inspomcp.dev/mcp

Use for product-oriented interfaces, including:

- SaaS dashboards.
- Settings pages.
- Forms and onboarding.
- Data-heavy interfaces.
- Product components.
- Design systems.
- Existing product UI patterns.

Choose Inspo when the task needs practical product interface references, layout patterns, or component inspiration.

### Godly MCP

Reference: https://github.com/noahchalifour/godly-mcp-server

Use for creative and visually distinctive websites, including:

- Landing pages.
- Marketing websites.
- Typography inspiration.
- Creative layouts.
- Visual storytelling.
- Experimental design directions.

Choose Godly when the task benefits from creative website references or a distinctive visual direction.

### MCP Selection Rules

| Task | Preferred MCP |
|---|---|
| SaaS dashboard | Inspo |
| Settings or account pages | Inspo |
| Onboarding flow | Inspo |
| Product forms and tables | Inspo |
| Marketing landing page | Godly |
| Creative portfolio | Godly |
| Experimental visual direction | Godly |
| Product with a creative marketing page | Both, when useful |

Do not call both MCPs by default. Use the one that best matches the task.

Discover the actual available MCP tools and their schemas before using them. Never assume tool names, parameters, or capabilities.

---

## 3. Task-Based Resource Routing

Use this table as a quick guide.

| Task | Required resources |
|---|---|
| New SaaS dashboard | Frontend Design, Inspo, Emil, Accessibility |
| New landing page | Frontend Design, Godly, Emil, Accessibility |
| Creative portfolio | Frontend Design, Godly, Accessibility |
| Settings or profile page | Frontend Design, Inspo, Accessibility |
| Form or onboarding flow | Frontend Design, Inspo, Accessibility |
| Animation or interaction improvement | Emil, Accessibility where relevant |
| Accessibility audit | Accessibility |
| Visual quality review | Polish |
| Meaningful micro-interaction enhancement | Delight, Emil |
| Small CSS or layout fix | Relevant specialist only, if needed |
| Existing component refinement | Frontend Design or Emil, depending on the task |

This is guidance, not a requirement to load every listed resource regardless of availability or relevance.

---

## 4. Execution Order

For substantial frontend tasks, follow this general sequence:

### Step 1: Understand the project

- Inspect the existing codebase.
- Identify the framework and styling approach.
- Understand existing components and design conventions.
- Identify functional requirements and constraints.

### Step 2: Research references

- Select Inspo, Godly, or both based on the interface.
- Search for relevant references.
- Inspect useful results rather than collecting references indiscriminately.
- Extract patterns and ideas, not entire designs to copy.

### Step 3: Establish the design direction

- Load and follow Frontend Design.
- Define layout, hierarchy, typography, spacing, and visual direction.
- Respect existing product conventions unless the task calls for changing them.

### Step 4: Implement and refine

- Build the interface using the project's existing stack.
- Apply Emil Design Engineering when interactions or motion need refinement.
- Keep accessibility in mind throughout implementation.

### Step 5: Validate accessibility

- Load the Accessibility skill when available.
- Review semantics, keyboard access, focus behavior, contrast, and form accessibility.
- Fix issues rather than merely listing them.

### Step 6: Optional enhancement

- Use Delight only when it adds meaningful value.
- Avoid unnecessary animation, decoration, or complexity.

### Step 7: Final polish

- Use Polish for a bounded final quality review.
- Fix meaningful visual inconsistencies and interaction defects.
- Verify the implementation.

---

## 5. Conflict Resolution

When recommendations or instructions conflict, use this priority:

1. User requirements and functional correctness.
2. Accessibility and usability.
3. Existing product conventions and design system.
4. Frontend Design direction.
5. Emil implementation refinements.
6. Optional Delight enhancements.

Polish should identify and help resolve genuine quality issues. It should not trigger unnecessary redesigns.

---

## 6. Skill Loading and Availability

Use the coding agent's native skill discovery and loading mechanism whenever available.

Important rules:

- A URL in this document is a reference, not proof that a skill is installed.
- Do not claim to have invoked a specialist skill unless its instructions were actually accessed.
- Do not assume one agent's skill-loading mechanism works in another agent.
- If a required skill is unavailable, use the instructions and capabilities that are actually accessible.
- If an MCP is unavailable, do not pretend to have retrieved external references.
- Never invent MCP tool names or parameters. Discover their actual schemas first.

The orchestrator coordinates available resources; it does not guarantee that every resource is installed or connected.

---

## 7. Final Quality Standard

A successful result should be:

- Functional.
- Visually coherent.
- Responsive where relevant.
- Accessible.
- Consistent with the product.
- Maintainable.
- Free from unnecessary complexity.

The objective is not to use the most resources. It is to produce the best result with the resources the task actually needs.
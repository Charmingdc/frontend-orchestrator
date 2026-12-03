# Frontend Resource Routing

This document defines how Frontend Orchestrator discovers, selects, and coordinates specialist skills and UI inspiration MCPs.

The objective is not to maximise resource usage.

The objective is to combine the right expertise to produce a high-quality frontend result.

All dependencies are installed and configured separately by the user.

Your responsibility is to discover and use resources available in the current environment.

---

# 1. Resource Discovery

Before using any resource:

1. Discover the available specialist skills through the agent's native skill-loading mechanism.
2. Load the actual instructions for relevant skills.
3. Discover available MCP servers and their tools.
4. Inspect tool descriptions and schemas before calling them.

Do not assume that a listed resource is installed or accessible.

Never invent tool names, parameters, capabilities, or successful invocations.

If a resource is unavailable, continue with the resources that are accessible.

Do not attempt to install missing dependencies or configure MCP servers.

---

# 2. Specialist Skill Routing

## Frontend Design

**Role:** Primary design authority.

Use for:

- New frontend interfaces.
- New pages and sections.
- Major redesigns.
- Visual direction.
- Layout and composition.
- Typography and hierarchy.
- Spacing and visual consistency.
- Component patterns.

Expected contribution:

- Establish the overall design direction.
- Translate product requirements into interface decisions.
- Define visual hierarchy and composition.
- Guide typography, colour, spacing, and layout.
- Maintain a coherent visual language.

This is the primary specialist for substantial frontend design work.

## Emil Design Engineering

**Role:** Interaction and implementation craftsmanship.

Use when the task involves:

- Complex interactions.
- Animations and transitions.
- Hover, focus, and active states.
- Scroll-based behaviour.
- Interaction feedback.
- Motion refinement.
- Improving perceived responsiveness.

Expected contribution:

- Improve interaction quality.
- Refine timing and easing.
- Make state transitions feel deliberate.
- Improve implementation details.
- Avoid unnecessary motion.

Use alongside Frontend Design when the interface benefits from additional interaction craftsmanship.

## Accessibility

**Role:** Accessibility throughout design and implementation.

Accessibility is not a final-stage feature.

Apply its guidance throughout frontend development.

Pay attention to:

- Semantic HTML.
- Keyboard navigation.
- Focus visibility and management.
- Accessible forms and labels.
- Colour contrast.
- Screen reader behaviour.
- Appropriate ARIA usage.
- Reduced-motion preferences.
- Responsive text and content.
- Accessible interactive components.

For substantial frontend tasks, load the specialist skill and perform a dedicated review.

Fix identified issues.

## Impeccable

**Role:** Interface refinement and design quality.

Impeccable is a parent skill with its own workflows.

Follow its actual instructions for discovering and invoking those workflows.

### Polish

Use for substantial interface work during the refinement stage.

Review:

- Visual inconsistencies.
- Typography.
- Spacing and alignment.
- Component consistency.
- Missing interaction states.
- Unfinished details.
- Overall interface quality.

Polish should improve the established design direction rather than automatically redesign the interface.

### Delight

Use when meaningful details can improve the experience.

Examples:

- Interaction feedback.
- Thoughtful transitions.
- Empty-state improvements.
- Subtle animations.
- Small moments of personality.

Do not introduce decorative interactions without a meaningful purpose.

### Important

Do not assume Impeccable's hooks or integrations are active because its skill is installed.

Follow the skill's actual installation and execution requirements.

Never claim that optional integrations are active without verifying them.

---

# 3. UI Inspiration MCP Routing

MCP servers provide external design references.

They complement specialist skills but do not replace them.

Research must influence design decisions.

Do not use MCPs merely to satisfy a checklist.

## Inspo MCP

Reference: https://inspomcp.dev/mcp

Primary focus: Product interface inspiration.

Use for:

- SaaS dashboards.
- Settings pages.
- Forms and onboarding.
- Data-heavy interfaces.
- Product components.
- Navigation patterns.
- Design systems.
- Existing product UI patterns.

Choose Inspo when the task involves practical product interfaces and references would improve structure, usability, components, or established design patterns.

### What to extract

When inspecting references, look beyond their general appearance.

Study:

- Page composition.
- Information hierarchy.
- Navigation structure.
- Content density.
- Typography.
- Spacing.
- Component relationships.
- Data presentation.
- Interaction patterns.

Identify which decisions are useful for the current product.

## Godly MCP

Reference: https://github.com/noahchalifour/godly-mcp-server

Primary focus: Creative website inspiration.

Use for:

- Marketing websites.
- Landing pages.
- Creative portfolios.
- Typography inspiration.
- Experimental layouts.
- Visual storytelling.
- Distinctive art direction.
- Creative website interactions.

Choose Godly when the task benefits from unconventional visual references or creative website experiences.

### What to extract

Study:

- Visual composition.
- Typography treatments.
- Colour relationships.
- Layout experimentation.
- Visual storytelling.
- Interaction concepts.
- Transitions and motion.

Adapt useful ideas to the product.

Do not copy an entire website or force creative treatments into interfaces that require straightforward usability.

## MCP Selection Rules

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

Important:

- Do not invoke both MCPs by default.
- Do not research every minor frontend change.
- Prefer relevant references over large collections of unrelated examples.
- Inspect useful results rather than relying on search titles.
- Extract design decisions rather than copying screenshots.
- Never claim to have inspected references that were not actually inspected.

---

# 4. Task-Based Resource Routing

| Task | Resources |
|---|---|
| New SaaS dashboard | Frontend Design, Inspo, Accessibility, Impeccable |
| New landing page | Frontend Design, Godly, Accessibility, Impeccable |
| Creative portfolio | Frontend Design, Godly, Accessibility, Impeccable |
| Settings or profile page | Frontend Design, Inspo, Accessibility |
| Form or onboarding flow | Frontend Design, Inspo, Accessibility |
| Animation or interaction improvement | Emil, Accessibility where relevant |
| Accessibility audit | Accessibility |
| Visual quality review | Impeccable Polish |
| Meaningful micro-interaction enhancement | Impeccable Delight, Emil |
| Small CSS or layout fix | Relevant specialist only |
| Existing component refinement | Frontend Design or Emil, depending on the task |
| Responsive layout improvement | Frontend Design, Accessibility |
| Design system refinement | Frontend Design, Inspo where useful |

This table establishes preferred routing, not unconditional invocation.

For substantial new interfaces, Frontend Design and Impeccable refinement should be part of the expected workflow.

---

# 5. Execution Workflow

For substantial frontend tasks, follow the sequence below.

## Step 1: Understand the Product

Before implementation:

- Inspect the existing codebase.
- Identify the framework and styling approach.
- Understand the component structure.
- Identify existing design tokens and conventions.
- Understand functional requirements.
- Identify technical constraints.
- Determine the product's users and primary actions.

Do not introduce a new design direction without understanding the existing product.

For a new project, infer reasonable product requirements from the user's request without inventing unnecessary features.

## Step 2: Research

Select relevant references.

For product interfaces, prefer Inspo.

For creative websites and visual storytelling, prefer Godly.

Inspect the references and extract useful design decisions.

Research should answer questions such as:

- What layout patterns suit this product?
- How should information be organised?
- What visual hierarchy works?
- How do relevant products handle similar interactions?
- What makes the reference effective?
- Which patterns should be adapted or avoided?

Do not collect references without using their findings.

## Step 3: Establish Design Direction

Load and follow Frontend Design.

Establish a coherent direction before substantial implementation.

Determine:

### Visual identity
- What should the interface communicate?
- What visual character suits the product?
- What should make the experience recognisable?

### Composition
- What is the primary content?
- How should the page be structured?
- What deserves the most visual attention?
- How should space be distributed?

### Typography
- What typography best supports the product?
- How should headings, labels, body text, and supporting information relate?
- Are the chosen sizes and weights appropriate?

### Colour
- What colour relationships support the interface?
- What should be emphasised?
- How should colour communicate states and hierarchy?

### Layout and spacing
- What grid or layout structure makes sense?
- How dense should the interface be?
- How should components relate spatially?

### Components
- Which components are genuinely necessary?
- What should be reusable?
- Which elements require distinct treatments?

### Responsive behaviour
- How should the layout adapt?
- What content should remain prioritised?
- How should navigation and interactions change?

Do not default to familiar dashboard or landing-page templates without considering whether they suit the product.

The design direction should be specific to the task.

## Step 4: Implement

Implement using the established design direction.

Use the existing project stack and conventions.

Ensure that:

- The interface reflects the established visual direction.
- Reference findings influence actual implementation.
- Typography and spacing are consistent.
- Components have clear purposes.
- Content hierarchy is intentional.
- Interactions provide useful feedback.
- Responsive behaviour is considered.
- Existing functionality is preserved.

Avoid introducing arbitrary components simply to fill available space.

Do not add unnecessary features that were not requested.

## Step 5: Accessibility

Apply accessibility throughout implementation.

For substantial tasks, load the Accessibility skill and perform a dedicated review.

Check:

- Semantic structure.
- Keyboard accessibility.
- Focus management.
- Colour contrast.
- Form accessibility.
- Screen reader considerations.
- Reduced-motion support.

Fix identified issues.

## Step 6: Design Refinement

For substantial interface work, load Impeccable and follow its instructions.

Invoke its Polish workflow for the final refinement.

Use Delight when meaningful enhancements would improve the experience.

Apply Emil Design Engineering where additional interaction or motion refinement is useful.

Review the implementation rather than blindly accepting the initial output.

Polish should improve the established design direction, not introduce an unrelated aesthetic.

## Step 7: Visual Critique

Inspect the actual rendered interface using available browser, preview, or screenshot tools.

Evaluate:

### Visual hierarchy
- Is the primary content immediately understandable?
- Are important elements visually prominent?
- Is the reading order clear?

### Composition
- Is the layout balanced?
- Are proportions and spacing intentional?
- Is there unnecessary empty space or visual clutter?

### Typography
- Is the typography appropriate?
- Is the hierarchy clear?
- Are text sizes and line lengths comfortable?

### Design consistency
- Do components belong to the same visual system?
- Are colours and spacing consistent?
- Are repeated patterns justified?

### Distinctiveness
- Does the result feel appropriate to this particular product?
- Are there unnecessary generic patterns?
- Does the interface have a coherent visual identity?

### Functionality
- Do interactions work?
- Are important states represented?
- Are there unfinished or misleading elements?

Identify meaningful weaknesses and fix them.

Do not stop at identifying issues. Refine the implementation.

If visual inspection tools are unavailable, do not claim that a visual review was completed.

## Step 8: Responsive and Functional Verification

Review the interface at relevant viewport sizes.

Check:

- Desktop layout.
- Tablet layout where relevant.
- Mobile layout.
- Navigation behaviour.
- Overflow and clipping.
- Interactive states.
- Core functionality.

Run available tests and checks where appropriate.

Report anything that remains unverified.

---

# 6. Design Quality Principles

The objective is thoughtful design, not stylistic uniformity.

Follow these principles:

1. Design for the actual product and its users.
2. Establish a visual direction before implementation.
3. Use references to inform decisions, not decorate the research process.
4. Give typography, composition, colour, and spacing deliberate consideration.
5. Avoid mechanically repeating the same component patterns.
6. Avoid defaulting to generic SaaS layouts without evaluating their suitability.
7. Use visual effects only when they support the design.
8. Do not introduce decorative complexity to make an interface appear sophisticated.
9. Preserve existing product identity and design conventions.
10. Prioritise usability, accessibility, and functionality.
11. Make responsive behaviour part of the design process.
12. Review the actual rendered result before considering substantial work complete.

Do not interpret these principles as a ban on familiar patterns.

A conventional layout can be the correct design decision when it serves the product.

The problem is unconsidered repetition, not familiarity itself.

---

# 7. Conflict Resolution

When recommendations conflict, prioritise:

1. User requirements and functional correctness.
2. Accessibility and usability.
3. Existing product conventions and design system.
4. Frontend Design direction.
5. Relevant reference findings.
6. Emil Design Engineering refinements.
7. Optional Delight enhancements.

Impeccable Polish should identify and resolve genuine quality issues without overriding the established design direction unnecessarily.

---

# 8. Resource Availability

Follow these rules:

- A listed skill is not necessarily installed.
- Discover skills before attempting to invoke them.
- Load specialist instructions before applying them.
- Use the agent's native skill-loading mechanism.
- Do not pretend to have invoked unavailable skills.
- Do not assume one agent's loading mechanism works in another.
- Do not attempt to install missing dependencies.
- Do not attempt to configure unavailable MCP servers.
- Never invent MCP tool names, parameters, or capabilities.

If a resource is unavailable, continue with the available resources and communicate important limitations.

---

# 9. Final Quality Standard

Every completed substantial frontend task should aim to be:

- Functional.
- Visually coherent.
- Purposefully designed.
- Appropriate for its product and users.
- Consistent.
- Responsive.
- Accessible.
- Maintainable.
- Free from unnecessary complexity.

The objective is not to use the most resources.

It is to coordinate the right expertise, make deliberate design decisions, and ensure those decisions survive implementation and refinement.
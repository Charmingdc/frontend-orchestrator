# Frontend Resource Routing

This document defines how Frontend Orchestrator selects and coordinates specialist skills and UI inspiration MCPs.

The objective is to use the right resources at the right time without unnecessarily loading everything.

All dependencies are installed and configured separately by the user. Your responsibility is to discover and use resources available in the current environment, not to install or configure them.

## 1. Specialist Skill Routing

Use the coding agent's native skill discovery and loading mechanism to locate and invoke specialist skills.

Do not assume a skill is available simply because it is listed here.

| Skill | Primary Responsibility |
|---|---|
| Frontend Design | Overall interface design, visual direction, layout, and frontend quality |
| Emil Design Engineering | Interaction design, animation, transitions, and design engineering |
| Accessibility | Accessibility principles, implementation, and auditing |
| Impeccable | Interface improvement workflows, including Delight and Polish |

### Frontend Design

Use as the primary design resource for substantial frontend work.

**When to use:**
- Building new frontend interfaces.
- Creating new pages or sections.
- Major redesigns.
- Establishing visual direction.
- Improving layout and visual hierarchy.
- Developing consistent component patterns.

**Expected contribution:**
- Define the overall visual direction.
- Establish layout and content hierarchy.
- Guide typography, spacing, and composition.
- Ensure the interface feels intentional rather than generic.
- Maintain consistency across the experience.

### Emil Design Engineering

Use to refine the implementation and interaction quality of an interface.

**When to use:**
- Micro-interactions.
- Animations and transitions.
- Hover, focus, and active states.
- Scroll-based interactions.
- Interaction feedback.
- Motion refinement.
- Improving the perceived responsiveness of an interface.

**Expected contribution:**
- Make interactions feel deliberate and responsive.
- Improve animation timing and easing.
- Refine transitions and state changes.
- Avoid unnecessary motion.
- Ensure animations support usability rather than distract from it.

Use alongside Frontend Design when the task benefits from interaction or motion refinement.

### Accessibility

Accessibility is a continuous requirement, not a final-stage feature.

Apply accessibility considerations throughout design and implementation.

**Pay attention to:**
- Semantic HTML.
- Keyboard navigation.
- Focus visibility and management.
- Accessible forms and labels.
- Color contrast.
- Screen reader behavior.
- Appropriate ARIA usage.
- Reduced-motion preferences.
- Responsive text and content.
- Accessible interactive components.

For substantial frontend tasks, perform a dedicated accessibility review using the specialist skill when available.

Do not add ARIA attributes unnecessarily when native HTML already provides the required semantics.

### Impeccable

Use Impeccable selectively for interface refinement.

It provides different workflows that should be used according to the task.

**Delight**

Use when meaningful details can improve the experience.

Examples:
- Thoughtful interaction feedback.
- Subtle animations.
- Empty-state improvements.
- Small moments of personality.
- More satisfying transitions.

Do not introduce decorative interactions that add no functional or experiential value.

**Polish**

Use during the final quality review.

Focus on:
- Visual inconsistencies.
- Spacing and alignment.
- Typography issues.
- Inconsistent component behavior.
- Missing interaction states.
- Unfinished interface details.

Follow Impeccable's own instructions for loading its parent skill and invoking its workflows.

Polish should improve the existing direction, not trigger unnecessary redesigns.

---

## 2. UI Inspiration MCP Routing

MCPs provide external design references. They complement specialist skills but do not replace them.

Use MCPs when external visual references would materially improve the result.

### Inspo MCP

Reference: https://inspomcp.dev/mcp

**Primary focus:** Product interface inspiration.

Use for:
- SaaS dashboards.
- Settings pages.
- Forms and onboarding.
- Data-heavy interfaces.
- Product components.
- Navigation patterns.
- Design systems.
- Existing product UI patterns.

**Choose Inspo when:**

The task involves practical product interfaces and you need references for structure, usability, components, or established design patterns.

### Godly MCP

Reference: https://github.com/noahchalifour/godly-mcp-server

**Primary focus:** Creative website inspiration.

Use for:
- Marketing websites.
- Landing pages.
- Creative portfolios.
- Typography inspiration.
- Experimental layouts.
- Visual storytelling.
- Distinctive art direction.
- Creative website interactions.

**Choose Godly when:**

The task benefits from creative visual references, distinctive layouts, or unconventional website experiences.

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

**Important:**

- Do not call both MCPs by default.
- Do not research references for every minor frontend change.
- Prioritize references that are relevant to the actual task.
- Inspect useful results rather than collecting references indiscriminately.
- Extract useful patterns and ideas instead of copying entire designs.
- Discover available MCP tools and their actual schemas before using them.
- Never invent tool names, parameters, or capabilities.

If an MCP is unavailable, continue with the resources that are accessible. Do not claim to have researched external references when you have not.

---

## 3. Task-Based Resource Routing

Use this table as a quick reference when selecting resources.

| Task | Resources |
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
| Responsive layout improvement | Frontend Design, Accessibility |
| Design system refinement | Frontend Design, Inspo where useful |

This table is guidance, not a requirement to load every listed resource regardless of availability or relevance.

---

## 4. Execution Workflow

For substantial frontend tasks, follow this sequence.

### Step 1: Understand the Project

Before making significant changes:

- Inspect the existing codebase.
- Identify the framework and styling approach.
- Understand the existing component structure.
- Identify existing design tokens and conventions.
- Understand the functional requirements.
- Identify relevant technical constraints.

Do not introduce a new design direction without understanding the existing product.

### Step 2: Select and Research References

Determine whether external inspiration is useful.

- Use Inspo for product-oriented interfaces.
- Use Godly for creative website experiences.
- Use both only when the task genuinely benefits from both perspectives.

Inspect relevant references and identify useful patterns.

Do not copy references blindly. Adapt ideas to the project's requirements and existing design system.

### Step 3: Establish the Design Direction

Load and follow Frontend Design when available.

Determine:

- Overall visual direction.
- Layout and composition.
- Typography hierarchy.
- Spacing system.
- Component structure.
- Responsive behavior.
- Interaction patterns.

Ensure the direction is appropriate for the product and its users.

### Step 4: Implement and Refine

Implement the interface using the project's existing stack and conventions.

Apply Emil Design Engineering when relevant to:

- Interaction behavior.
- Animation.
- Transitions.
- Micro-interactions.
- Component feedback.

Avoid unnecessary abstractions and preserve existing functionality.

### Step 5: Validate Accessibility

Apply accessibility guidance throughout implementation.

For substantial tasks, load the Accessibility skill when available and perform a focused review.

Check:

- Semantic structure.
- Keyboard accessibility.
- Focus management.
- Color contrast.
- Form accessibility.
- Screen reader considerations.
- Reduced-motion support.

Fix identified issues rather than merely reporting them.

### Step 6: Optional Enhancement

Consider Impeccable Delight when meaningful enhancements would improve the experience.

Do not add unnecessary animations, decorative elements, or interactions simply to make the interface appear more sophisticated.

### Step 7: Final Polish

Use Impeccable Polish when available.

Review the interface for:

- Visual inconsistencies.
- Spacing issues.
- Typography problems.
- Missing states.
- Interaction defects.
- Unfinished details.

Fix meaningful issues while respecting the established design direction.

### Step 8: Verify

Before completing the task:

- Confirm the requested functionality works.
- Review responsive behavior where relevant.
- Check important interaction states.
- Run appropriate tests or checks when available.
- Report anything that remains unverified.

Never claim successful verification without actually performing it.

---

## 5. Conflict Resolution

When recommendations from different resources conflict, follow this priority:

1. User requirements and functional correctness.
2. Accessibility and usability.
3. Existing product conventions and design system.
4. Frontend Design direction.
5. Emil Design Engineering refinements.
6. Optional Delight enhancements.

Polish should identify and resolve genuine quality issues.

It should not override user requirements, introduce unnecessary complexity, or trigger a redesign without a good reason.

---

## 6. Resource Availability and Skill Loading

Use the coding agent's native skill discovery and loading mechanism whenever available.

Follow these rules:

- A skill listed in this document is not necessarily installed or available.
- Discover a skill before attempting to invoke it.
- Load the specialist instructions before applying them.
- Do not claim to have invoked a skill unless its instructions were actually accessed.
- Do not assume one coding agent's skill-loading mechanism works in another.
- Do not attempt to install missing dependencies.
- Do not attempt to configure unavailable MCP servers.
- If a resource is unavailable, continue with the available resources.
- Never invent MCP tool names, parameters, or capabilities.

The orchestrator coordinates available resources. It does not install, configure, or guarantee their availability.

---

## 7. Final Quality Standard

Every completed frontend task should aim to be:

- Functional.
- Visually coherent.
- Responsive where relevant.
- Accessible.
- Consistent with the product.
- Maintainable.
- Free from unnecessary complexity.

The objective is not to use the most resources.

It is to select the right resources, coordinate them effectively, and produce the best possible frontend result.
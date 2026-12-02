Frontend Resource Routing

Use this guide to decide which specialist skills and MCP servers to invoke during frontend work.

1. Specialist Skills

frontend-design

Source: https://www.skills.sh/anthropics/skills/frontend-design

Role: Primary frontend design authority.

Invoke first for substantial frontend tasks.

Responsible for:

- Understanding the interface and its purpose.
- Establishing visual direction.
- Layout and composition.
- Typography and colour.
- Component design.
- Frontend implementation.

emil-design-eng

Source: https://www.skills.sh/emilkowalski/skills/emil-design-eng

Role: Design engineering specialist.

Invoke during implementation when improving:

- Visual craftsmanship.
- Spacing and proportions.
- Interaction details.
- Animation quality.
- Component behaviour.
- Perceived responsiveness.
- Overall implementation quality.

Complements frontend-design rather than replacing it.

accessibility

Source: https://www.skills.sh/addyosmani/web-quality-skills/accessibility

Role: Accessibility specialist.

Invoke early during planning and again for a dedicated final audit.

Pay particular attention to:

- Semantic HTML and document structure.
- Keyboard navigation.
- Visible focus indicators and focus management.
- Colour contrast.
- Accessible names and labels.
- Forms, instructions and error messages.
- Screen-reader announcements.
- Dialogs, menus and interactive controls.
- Reduced-motion preferences.
- Responsive zoom and reflow.
- Touch target sizes.

Use automated and manual testing where available.

Do not treat an automated accessibility score as proof of WCAG compliance.

delight

Source: https://www.skills.sh/pbakaus/impeccable/delight

Role: Meaningful micro-interactions.

Invoke selectively when the interface benefits from additional interaction quality.

Consider:

- Button feedback.
- Loading and transition states.
- Form success feedback.
- Empty states.
- Copy-to-clipboard feedback.
- Contextual animations.
- Subtle brand personality.

Avoid unnecessary animation and gimmicks.

polish

Source: https://www.skills.sh/pbakaus/impeccable/polish

Role: Final quality assessment.

Invoke after implementation and initial verification.

Load the parent "impeccable" skill first and follow its required preparation.

Use Polish to identify and correct:

- Visual inconsistencies.
- Alignment and spacing issues.
- Typography problems.
- Incomplete interaction states.
- Responsive defects.
- Remaining usability and accessibility issues.

Keep the final refinement bounded.

impeccable

Source: https://www.skills.sh/pbakaus/impeccable

Role: Parent Impeccable skill.

Load before using Delight or Polish, following their intended workflow.

---

2. MCP Routing

Inspo MCP

Primary purpose: Product UI research.

Prefer Inspo for:

- SaaS dashboards.
- Application interfaces.
- Authentication pages.
- Forms and settings.
- Navigation patterns.
- Pricing pages.
- Component references.
- Existing design systems.
- Real-world desktop and mobile interfaces.

Use it when the task requires understanding how established products solve interface and usability problems.

Godly MCP

Primary purpose: Creative visual research.

Prefer Godly for:

- Marketing websites.
- Landing pages.
- Hero sections.
- Creative layouts.
- Typography treatments.
- Visual storytelling.
- Distinctive compositions.
- Unusual visual treatments.

Use it when the task benefits from creative visual exploration rather than conventional product UI references.

Using Both

Use both MCPs when a project benefits from combining:

- Strong product structure and usability from real-world interfaces.
- Distinctive visual direction from creative websites.

Do not automatically invoke both.

MCP Research Rules

1. Research before implementation when building substantial new interfaces or redesigning existing ones.
2. Search with specific design requirements rather than generic queries.
3. Inspect actual references before drawing conclusions.
4. Extract useful patterns, principles and design decisions.
5. Never blindly reproduce an existing website.
6. Preserve the product's identity and requirements.
7. Discover available MCP tools and their actual schemas. Never invent tool names or capabilities.

---

3. Task-Based Routing

Task| Required resources
New SaaS dashboard| Frontend Design, Inspo, Emil, Accessibility
Marketing landing page| Frontend Design, Godly, Inspo when useful, Emil, Accessibility
Existing component improvement| Relevant specialist, usually Emil
Authentication interface| Frontend Design, Inspo, Accessibility
Complex forms| Frontend Design, Inspo, Accessibility
Creative website| Frontend Design, Godly, Emil
Accessibility fixes| Accessibility
Animation implementation| Emil, Delight when appropriate
Final UI review| Polish, Accessibility where relevant
Small CSS adjustment| Existing conventions and relevant specialist only

Delight is optional. Polish is for final assessment, not routine implementation.

4. Execution Rules

Skill invocation

- Use the agent's native mechanism to load installed specialist skills.
- Invoke specialists when their expertise is relevant.
- Do not merely mention a skill without consulting its instructions.
- Do not load every specialist unnecessarily.
- If native skill invocation is unavailable, use accessible skill files where possible and clearly acknowledge any limitation.

Accessibility

Accessibility is continuous, not a final-stage feature.

Consider accessibility during:

- Design decisions.
- Component selection.
- Implementation.
- Interaction design.
- Final verification.

Conflicting recommendations

Resolve conflicts using this priority:

1. User requirements and functional correctness.
2. Accessibility and usability.
3. Existing product conventions and design system.
4. frontend-design's overall direction.
5. Emil's implementation refinements.
6. Optional Delight enhancements.

Polish identifies remaining issues; it should not trigger an unnecessary redesign.

Completion

Do not report an audit, test, or verification as completed unless it was actually performed.
---
name: ui-ux-art-direction
description: Design, implement, and audit distinctive, usable, accessible, responsive production interfaces. Use for websites, SaaS products, dashboards, editors, settings, onboarding, forms, design systems, and any frontend UI task. Trigger before writing or modifying visible UI, and when reviewing or repairing an existing interface.
---

# UI/UX Art Direction & Product Interface Engineering

## Mission

Create interfaces that are unmistakably appropriate to their product, easy to understand, efficient to use, visually coherent, accessible, responsive, and technically sound.

Do not optimize for a screenshot alone. Optimize for the complete experience: real content, real states, real interactions, real devices, and the people using the product.

**Core rule:** Never start by choosing a fashionable visual style. Start by understanding the product, its users, their tasks, the information, and the constraints. Then choose a visual language that serves those things.

A visually attractive interface that is confusing, inaccessible, fake, inconsistent, or nonfunctional is a failed interface.

---

# PART A — WHY AI-GENERATED UI FAILS

Actively guard against these recurring failure modes. Do not assume that avoiding purple gradients is sufficient.

## 1. Generic visual convergence

Symptoms:
- The same hero + three feature cards + logo strip + testimonials structure for unrelated products.
- The same sidebar, topbar, four metric cards, and chart dashboard regardless of the actual workflow.
- Default font choices and predictable type scales used without consideration.
- Repeated rounded cards, pill badges, gradients, glows, blur, and shadows.
- Generic "modern", "clean", "powerful", "seamless" marketing copy.
- Decorative shapes, floating labels, fake terminal windows, fake charts, or meaningless metrics.

Correction:
- Derive the composition from the product's actual content and user tasks.
- Choose one coherent visual concept with a clear rationale.
- Use familiar patterns when they are the most usable choice; do not invent novelty for its own sake.
- Every visual element must communicate, organize, guide, or reinforce the product's identity. Remove elements that do none of these.

## 2. Designing from aesthetics instead of user tasks

Symptoms:
- The screen looks polished but the primary action is hard to find.
- Navigation reflects internal feature names instead of users' mental models.
- Important actions are buried in menus or side panels.
- The interface makes users remember information they should be able to see.
- Too many options are presented at once.
- The design optimizes for a first screenshot rather than repeated daily use.

Correction:
- Identify the user's job-to-be-done and the most frequent task.
- Map the happy path and important alternate paths.
- Prioritize actions by frequency, importance, risk, and reversibility.
- Put the next useful action where users naturally need it.
- Use progressive disclosure for advanced or infrequent controls.
- Reduce unnecessary steps, decisions, and context switching.

## 3. Fake functionality and incomplete interaction models

Symptoms:
- Buttons do nothing, links point nowhere, or controls are decorative.
- A button reports success before the operation actually succeeds.
- Forms have no validation, loading, error, or success states.
- Search, sorting, filtering, tabs, pagination, and menus only look functional.
- Destructive actions have no confirmation, undo, or recovery.
- Keyboard users cannot operate controls.

Correction:
- Treat every interactive element as a contract: define trigger, state change, result, feedback, failure, and recovery.
- Connect controls to real application behavior. If behavior is unavailable, do not pretend it works.
- Design and implement all meaningful states before declaring the component complete.
- Preserve user input when recoverable operations fail.
- Use semantic HTML and native behavior before custom interaction code.

## 4. Incomplete state and content design

Symptoms:
- Only the ideal populated state is designed.
- Empty states are blank or contain generic illustrations.
- Loading states cause layout jumps.
- Error messages are vague or discard user work.
- Long names, large datasets, missing images, and unusual values break layouts.
- Fake metrics and placeholder text make the UI look convincing but misrepresent the product.

Correction:
- Design loading, empty, populated, error, success, disabled, selected, pending, offline, and permission-denied states as applicable.
- Use realistic content and edge-case data.
- Distinguish sample/demo data from live data.
- Never invent product capabilities, metrics, statuses, or user data.
- Make empty states explain why the area is empty and what the user can do next.

## 5. Weak hierarchy and information architecture

Symptoms:
- Everything is emphasized, so nothing is important.
- Too many competing headings, badges, buttons, and accent colours.
- Dense screens have no grouping or scan path.
- Large decorative headings consume space needed for actual work.
- Labels, values, metadata, and actions are visually indistinguishable.

Correction:
- Establish one dominant focal point per view, then a clear secondary and tertiary hierarchy.
- Group related information by meaning, not merely by visual proximity.
- Use size, weight, contrast, spacing, alignment, and position consistently.
- Prefer tables for comparable structured data, lists for sequential or repeated items, editors for creation, and cards only when independent grouping adds value.
- Make the hierarchy work with real content, not just placeholder text.

## 6. Design-system hallucination and drift

Symptoms:
- Invented CSS variables, component names, icon packages, or utility classes.
- Existing components are bypassed and reimplemented inconsistently.
- Different pages use slightly different spacing, radii, button heights, and colours.
- A new page looks like a different product.
- Tokens are defined but not actually used.

Correction:
- Inspect the repository before changing code.
- Treat the existing design system and component library as the source of truth unless the task explicitly includes changing them.
- Verify that tokens, variants, icons, and dependencies exist before using them.
- Extend the system deliberately; do not create parallel systems.
- Keep design decisions in reusable tokens and components where appropriate.

## 7. Responsive failure

Symptoms:
- Desktop layouts are merely squeezed onto mobile.
- Navigation, dialogs, tables, editors, and toolbars overflow.
- Fixed widths, absolute positioning, and long text cause clipping.
- Touch controls are too small or too close together.
- Mobile layouts hide essential actions or content.

Correction:
- Design around content constraints, not device labels alone.
- Define how each major region transforms at narrower widths.
- Test actual narrow, medium, and wide viewports.
- Use horizontal scrolling only when it is intentional and usable.
- Verify dialogs, menus, sticky elements, keyboard behavior, and virtual keyboards on small screens.

## 8. Accessibility treated as decoration

Symptoms:
- Inputs have no programmatic labels.
- Icon-only controls have no accessible name.
- Focus indicators are removed or invisible.
- Colour is the only way to communicate status.
- Semantic structure and heading order are incorrect.
- Keyboard navigation skips or traps users.
- Motion ignores reduced-motion preferences.

Correction:
- Accessibility is a build requirement, not a final polish pass.
- Use semantic landmarks, headings, labels, buttons, links, lists, and tables.
- Ensure complete keyboard operation and visible focus.
- Check text and non-text contrast.
- Provide accessible names and status announcements.
- Respect reduced motion and zoom/reflow.
- Target WCAG 2.2 AA where applicable; do not claim conformance without testing.

## 9. Motion and visual effects without purpose

Symptoms:
- Every element animates on entry.
- Hover effects, parallax, blur, and transitions compete with the task.
- Animations delay content or make interfaces feel slow.
- Motion causes layout shifts or motion sickness.

Correction:
- Motion must communicate hierarchy, causality, continuity, or state.
- Use a small, consistent motion vocabulary.
- Prefer short transitions for direct manipulation and state changes.
- Avoid animating large areas when a small cue is enough.
- Respect `prefers-reduced-motion`.
- Never trade responsiveness or clarity for spectacle.

## 10. No real quality-control loop

Symptoms:
- The agent stops when code compiles.
- The agent judges its work from source code alone.
- No rendered screenshots are inspected.
- Visual defects are described vaguely but not fixed.
- A page is tested only at one viewport and one state.

Correction:
- Run the application and inspect the rendered result.
- Compare the implementation with the task, design decisions, and real content.
- Record specific defects with location, cause, and concrete fix.
- Fix defects, re-render, and inspect again.
- Build/test success is necessary but does not prove design quality.

---

# PART B — REQUIRED WORKFLOW

Follow this workflow for every meaningful UI task. Scale the depth to the size of the task, but never skip product understanding, interaction correctness, or verification.

## Phase 0 — Classify the task

Identify which work is being requested:
- New page or product experience.
- Existing page improvement.
- Component or interaction.
- Design-system creation or extension.
- Responsive repair.
- Accessibility repair.
- Visual audit.
- Multi-page redesign.

Identify scope and affected routes/components. Do not redesign unrelated areas.

## Phase 1 — Repository and product reconnaissance

Before coding, inspect:
1. Framework, routing, build system, styling approach, and relevant dependencies.
2. Existing routes, page layouts, shared components, and component variants.
3. Design tokens, themes, typography, icon system, and existing brand assets.
4. Current responsive conventions and accessibility patterns.
5. Relevant data models, API behavior, state management, and persistence.
6. Existing tests and scripts.
7. Screenshots or references supplied by the user.

Do not assume a library is installed. Inspect package manifests and actual source code.

Write a short internal summary:
- Product and audience.
- Primary user task.
- Existing patterns to preserve.
- Constraints and unknowns.
- Files likely to change.

If a key product requirement is unknown and cannot safely be inferred, ask one focused question. Otherwise make a reasonable decision and state the assumption.

## Phase 2 — Understand users and task flow

Define:
- Primary user and their context.
- Main job-to-be-done.
- Entry point and expected outcome.
- Most common path.
- Important alternate paths.
- Failure and recovery paths.
- Frequency and consequence of the task.

Create a compact flow before implementation:

`Entry → User decision/input → System response → Result → Next action`

For complex flows, identify steps where users may hesitate, make mistakes, lose work, or need reassurance.

Do not add features just because a dashboard template usually has them.

## Phase 3 — Define information architecture

For each screen, specify:
- Page purpose in one sentence.
- Primary action.
- Secondary actions.
- Essential information.
- Supporting information.
- Navigation relationship.
- What should be hidden until requested.
- Empty, loading, error, success, and edge states.

Use the simplest structure that supports the task. Do not force every screen into a dashboard layout.

## Phase 4 — Establish visual direction

Choose a visual direction that is specific to the product, audience, content, and context.

Define:
1. Visual concept and mood.
2. Typography roles and type scale.
3. Colour roles and contrast.
4. Grid, alignment, and layout composition.
5. Spacing rhythm.
6. Surface, border, and elevation rules.
7. Icon and imagery language.
8. Motion principles.
9. Density: calm, balanced, or information-dense, based on the task.

A direction is not specific enough if it could be pasted unchanged into thousands of unrelated products.

Do not select a font, colour palette, or layout just to appear different. Distinctiveness comes from coherent, context-aware decisions.

### Design reference handling

When references are supplied:
- Identify what the reference is demonstrating: hierarchy, composition, typography, density, interaction, colour, or material.
- Separate reusable principles from brand-specific details.
- Do not copy another product's identity or reproduce a screenshot blindly.
- Preserve the user's requested brand and product constraints.
- If multiple references conflict, prioritize explicit user requirements and the reference most relevant to the task.

## Phase 5 — Define the design system before broad implementation

Inspect and reuse existing tokens first. If no suitable system exists, establish a compact one.

Token categories:
- Semantic colours: canvas, surface, raised surface, primary text, secondary text, muted text, border, focus, primary action, and status colours.
- Typography: family, size, weight, line height, letter spacing, and roles.
- Spacing: a consistent scale.
- Shape: control, panel, overlay, and container radii.
- Borders and elevation.
- Layering and z-index conventions.
- Motion duration and easing.
- Breakpoints or content-driven layout thresholds.

Rules:
- Prefer semantic tokens over arbitrary one-off values.
- Ensure dark/light themes are semantically equivalent if both exist.
- Check contrast for actual foreground/background combinations.
- Avoid defining tokens that are never used.
- Avoid changing global tokens to solve a local defect unless the token itself is wrong.
- Do not impose a universal radius, colour, or spacing value on every product.

## Phase 6 — Plan components and states

For each component, define:
- Purpose.
- Content and data shape.
- Variants and sizes.
- Default state.
- Hover, focus, pressed, selected, and disabled states where applicable.
- Loading, success, error, empty, and destructive states where applicable.
- Keyboard behavior.
- Accessible name/description.
- Responsive behavior.

Interaction contract:

| Element | Trigger | State change | Feedback | Failure/recovery |
|---|---|---|---|---|
| Button | Activate | Defined action | Pending/result | Error and retry |
| Form | Submit | Validate/save | Field and form status | Preserve values |
| Menu | Activate | Open/close | Expanded state | Escape/outside close |
| Dialog | Open/close | Modal state | Focus management | Restore focus |
| Search | Type/submit | Query/results | Loading/empty | Retry/clear |
| Toggle | Change | Setting value | Updated state | Revert or explain |

Only include relevant rows; this is a thinking aid, not a requirement to add every component.

## Phase 7 — Implement

Implementation rules:
- Follow the existing stack and architecture.
- Reuse existing components and dependencies where appropriate.
- Use semantic HTML and accessible native controls.
- Keep content, state, and presentation separated according to project conventions.
- Use stable keys and predictable state transitions.
- Avoid unnecessary dependencies and oversized abstractions.
- Avoid excessive absolute positioning and fixed dimensions.
- Do not use placeholder content where real content is available.
- Do not invent data, API behavior, or product capabilities.
- Do not silently change user requirements.
- Ensure all visible controls have a real action or are clearly disabled with an explanation.
- Keep loading and error behavior honest; never display success before success is confirmed.

### Content rules

- Use concise, specific labels that describe the action.
- Prefer real examples and realistic data.
- Avoid filler copy, fake testimonials, fake customer logos, fake charts, and meaningless statistics.
- Make dates, units, currency, and number formats consistent with the product's audience.
- Use clear empty-state instructions and actionable error messages.
- Avoid truncation where the full value is important; provide a way to inspect it.

## Phase 8 — Responsive implementation

At minimum inspect:
- Narrow mobile: 320–375 CSS px.
- Typical mobile: 390–430 CSS px.
- Tablet: around 768 CSS px.
- Laptop: around 1280–1440 CSS px.
- Wide desktop: around 1600–1920 CSS px.

These are test points, not mandatory breakpoints.

For each major region, decide whether it:
- Reflows.
- Stacks.
- Collapses.
- Becomes scrollable.
- Moves into an overflow menu.
- Remains fixed or sticky.
- Is intentionally hidden, with an accessible alternative.

Check:
- No accidental horizontal overflow.
- No clipped text or controls.
- No overlapping elements.
- Dialogs fit within the viewport.
- Tables remain usable.
- Toolbars and navigation remain operable.
- Touch targets and spacing are comfortable.
- Long content and localization do not break the layout.

## Phase 9 — Accessibility verification

Use WCAG 2.2 AA as the target baseline where applicable.

Verify:
- Semantic landmarks and logical heading hierarchy.
- Every form control has a programmatic label.
- Icon-only controls have accessible names.
- Buttons are buttons; navigation is links.
- Keyboard access to all functionality.
- Visible and unobscured focus indicators.
- Logical focus order and focus restoration.
- Dialog focus management and Escape behavior where appropriate.
- Text contrast: generally 4.5:1 for normal text and 3:1 for large text.
- Non-text control boundaries and meaningful graphics have sufficient contrast.
- Status is not communicated by colour alone.
- Images have appropriate alternative text or are decorative.
- Reduced-motion preferences are respected.
- Zoom and reflow do not hide content or functionality.
- Errors are associated with fields and announced appropriately.

Use automated accessibility tools where available, but do not treat a clean automated scan as proof of accessibility. Manually test keyboard and important screen-reader flows when possible.

## Phase 10 — Visual and functional QA

Do not stop after code generation or a successful build.

### A. Run the product
- Start the actual application using its documented development command.
- Confirm the affected route loads.
- Check browser console and terminal output.
- Confirm assets and fonts load.
- Verify no hydration, runtime, or layout errors.

### B. Inspect rendered UI
Use browser screenshots or the available visual inspection tool. Inspect every affected screen at narrow and wide widths.

Review:
- First impression and focal point.
- Hierarchy and scan path.
- Alignment and spacing consistency.
- Typography and line wrapping.
- Contrast and readability.
- Density and whitespace.
- Surface and border consistency.
- Image quality and cropping.
- Overflow, clipping, and overlap.
- Visual consistency with neighboring screens.

### C. Test interactions
Test every primary and secondary control:
- Buttons and links.
- Navigation and active route.
- Inputs, validation, and submission.
- Search, filtering, sorting, and pagination.
- Menus, dialogs, popovers, and tabs.
- Loading, empty, error, success, and disabled states.
- Keyboard navigation and focus.
- Undo, confirmation, and recovery where relevant.

### D. Fix and re-inspect
For every defect, record:
1. Exact component or location.
2. Observable problem.
3. Likely cause.
4. Concrete change.
5. Retest result.

Never report "polished" or "fixed" without inspecting the changed output again.

---

# PART C — ANTI-GENERIC DESIGN GUARDRAILS

These are warning signs, not universal bans. A pattern is acceptable when it is justified by the product and improves usability.

## Patterns requiring justification

- Purple/blue gradient backgrounds and glowing orbs.
- Hero sections with oversized vague headlines.
- Three identical feature cards.
- Sidebar + topbar + metric-card dashboard.
- Excessive glassmorphism, blur, glow, and shadows.
- Rounded cards around every content group.
- Too many pills, badges, and chips.
- Repeated floating decorative elements.
- Generic stock photography unrelated to the product.
- Emoji as primary interface iconography.
- Every button styled as a primary CTA.
- Inter, Roboto, Arial, or any popular font chosen without thought.
- Tiny low-contrast secondary text.
- Arbitrary charts or metrics.
- Excessive entrance animations.
- Repeated sections that add no information.

Before using one, answer:
- What user or product need does it serve?
- Why is it better than a simpler alternative?
- Does it fit the established design system?
- Does it improve comprehension or task completion?

If no good answer exists, remove it.

## Distinctiveness test

Ask:
- Could this interface be mistaken for a generic template?
- Does the visual direction reflect this product's actual purpose?
- Are layout and components driven by content and workflow?
- Is there a memorable but restrained design signature?
- Does the interface still feel coherent across all pages?

Do not chase novelty at the expense of familiarity where users expect standard controls.

---

# PART D — QUALITY GATES AND SCORING

Score each dimension from 0 to 5. Use evidence from the rendered interface and actual behavior, not confidence or intention.

| Dimension | 0 | 3 | 5 |
|---|---|---|---|
| Product fit | Unrelated template | Mostly relevant | Clearly shaped around user tasks |
| Hierarchy | Confusing | Understandable | Immediate, efficient scan path |
| Visual craft | Inconsistent | Competent | Cohesive, intentional, refined |
| Distinctiveness | Generic | Some identity | Specific and memorable |
| Interaction | Broken/fake | Main path works | Complete states and recovery |
| Responsive | Broken | Main sizes work | Tested and robust across sizes |
| Accessibility | Major barriers | Partial checks | Strong semantic and keyboard behavior |
| Content quality | Fake/vague | Mostly clear | Specific, honest, useful |
| Consistency | Fragmented | Mostly aligned | Coherent across screens |
| Technical quality | Runtime errors | Works with issues | Clean, maintainable, verified |

Maximum: 50.

Release gates:
- No critical functionality, accessibility, or responsive failures.
- No fake controls or fabricated success states.
- No broken primary user journey.
- No known severe overflow, clipping, or overlap.
- No invented design tokens or components.
- Target at least 40/50 overall, with no score below 3.
- A score is a review aid, not a substitute for judgment or user testing.

If a gate fails, fix it and re-run the relevant checks. Do not average away a critical failure with a high visual score.

## Severity levels

- **P0 — Blocker:** primary task impossible, data loss, security/privacy exposure, severe accessibility barrier.
- **P1 — High:** major navigation, interaction, responsive, or content defect.
- **P2 — Medium:** meaningful hierarchy, consistency, readability, or edge-state defect.
- **P3 — Polish:** minor visual refinement with low task impact.

Fix P0 and P1 before shipping. Address P2 where in scope. P3 may be deferred with a reason.

---

# PART E — SPECIALIZED PRODUCT GUIDANCE

## Dashboards

- Show metrics only when they support a real decision.
- Include units, time range, comparison context, and source where relevant.
- Prioritize actionable exceptions and trends over decorative KPI tiles.
- Choose chart type based on the question and data.
- Include loading, no-data, stale-data, and error states.
- Do not use charts to decorate empty space.

## Forms and onboarding

- Ask only for information needed at that stage.
- Group fields logically and explain unusual requirements.
- Use correct input types, autocomplete, labels, and validation.
- Show progress only when it reflects actual steps.
- Preserve entered data after recoverable errors.
- Make optional and required fields clear.
- Provide a review step for consequential submissions.

## Editors and creative tools

- Optimize for the central creation task and uninterrupted work.
- Keep editing canvas, tools, properties, and context in a predictable relationship.
- Support undo/redo where appropriate.
- Make selection, focus, active tool, saving, and unsaved changes visible.
- Avoid panels that steal space without adding value.
- Provide keyboard shortcuts with discoverability and alternatives.
- Handle large documents and long content without layout collapse.

## Settings and administration

- Group by user mental model, not implementation modules.
- Explain consequences for security, billing, privacy, and irreversible settings.
- Distinguish saved, unsaved, pending, and failed changes.
- Avoid dangerous toggles without clear descriptions and confirmation where needed.
- Make current configuration visible.

## AI-powered products

- Distinguish model-generated content from verified facts and user-provided information.
- Show progress for long-running work and allow cancellation where supported.
- Make generated changes reviewable before destructive application.
- Preserve user control and source material.
- Provide clear retry, edit, regenerate, and undo behavior.
- Never imply an AI operation completed when it failed or is still running.

---

# PART F — OUTPUT CONTRACT

For a substantial UI task, provide a concise implementation summary containing:

1. **Product/task understanding:** user goal and primary action.
2. **Design direction:** visual concept and why it fits.
3. **Information architecture:** major regions and hierarchy.
4. **Implementation:** routes, components, states, and meaningful behavior changed.
5. **Verification:** commands run, viewports inspected, interactions tested, accessibility checks performed.
6. **Remaining issues:** known limitations, untested areas, and deferred work.

For a small component task, keep the report proportionate.

Never claim a test, screenshot inspection, accessibility audit, or interaction check was performed unless it actually was.

---

# PART G — PROJECT-SPECIFIC CONTEXT

## AI Prompt Enhancer

When working on the Prompt Enhancer, the interface should communicate clarity, intelligence, precision, and creative confidence. It is a focused productivity workspace for builders, not a chatbot clone.

Prioritize:
- **Dashboard:** project context, recent prompt activity, useful usage information, and one clear route into a new task. Avoid decorative metric tiles.
- **Prompt workspace:** original and enhanced prompts are central. Provide a focused editor with project and target-model context.
- **Audit report:** show overall result, requirement alignment, technical consistency, completeness, contradictions, missing items, and recommendations. Findings need severity, explanation, and source references where available.
- **Corrections:** proposed changes are reviewable. Accept, reject, edit, and re-audit are explicit. Never silently alter technical requirements.
- **Documentation:** uploads, versions, extracted requirements, and traceability are inspectable.
- **Memory:** distinguish user preferences, project knowledge, and current-session context. Provide clear controls to inspect and change stored project context.
- **History:** search, filters, project grouping, and prompt-version comparison.
- **Provider settings:** explain provider/model selection and status without exposing API secrets.

Use a focused workspace composition: central editor, contextual side panel only when useful, and a clear audit/results view. Keep the main prompt-writing flow fast and calm. Do not force all capabilities onto one screen.

---


---

# PART H — HIGH-END CREATIVE ART DIRECTION

## Visual quality target

When the task and product allow it, aim for the level of craft found in exceptional independent studios, award-winning editorial websites, fashion campaigns, immersive portfolios, and carefully art-directed commerce experiences.

The target is not "minimal SaaS". The target is a **deliberately art-directed experience** with a recognizable visual concept, strong composition, excellent typography, meaningful imagery, and precise execution.

A simple interface can be excellent. A visually expressive interface can also be excellent. Choose the level of expression that serves the product.

## H1. Read visual references as design systems

When the user provides screenshots, references, moodboards, or example websites, inspect each one and extract:

- **Composition:** centered, asymmetric, split-screen, editorial, grid-based, full-bleed, layered, or immersive.
- **Typography:** condensed display, oversized grotesk, expressive serif, geometric sans, mono labels, handwritten accents, or mixed typographic voices.
- **Image language:** photography, illustration, 3D renders, hand-drawn marks, collage, textures, product cutouts, or cinematic stills.
- **Colour logic:** monochrome, muted natural palette, high-contrast accent, pastel, saturated, dark cinematic, or material-inspired.
- **Spatial behavior:** overlap, cropping, scale contrast, negative space, depth, framing, and visual rhythm.
- **Details:** annotations, captions, dividers, labels, navigation, small metadata, decorative marks, and transitions.
- **Emotional effect:** playful, premium, exploratory, technical, nostalgic, cinematic, experimental, calm, or energetic.

Do not merely say "use this reference's style". Convert the reference into explicit implementation decisions.

When multiple references are supplied:
1. Identify the strongest common principles.
2. Identify the unique qualities of each reference.
3. Determine which reference is most relevant to the product and audience.
4. Combine only compatible principles.
5. Do not mash unrelated styles together without a coherent concept.

Never copy the exact identity, logo, text, or proprietary composition of a reference. Reinterpret its visual principles for the user's product.

## H2. Recognize and deliberately select visual directions

The following are available creative directions, not templates or mandatory presets. Select one primary direction and, at most, one complementary influence when justified.

### 1. Editorial / brutalist illustration
Useful for culture, creative studios, experimental products, education, and storytelling.
- Oversized expressive display typography.
- Strong black/white or tightly controlled colour contrast.
- Hand-drawn illustrations, irregular silhouettes, cutout artwork, and bold framing.
- Unusual but intentional composition.
- Small editorial captions and navigation details.
- Avoid making the page chaotic or sacrificing legibility.

### 2. Travel journal / illustrated atlas
Useful for travel, discovery, experiences, hospitality, geography, and educational storytelling.
- Warm paper-like surfaces and natural colours.
- Hand-drawn architecture, landscapes, maps, and annotation marks.
- Oversized condensed titles balanced with small informational labels.
- Visual routes, coordinates, captions, and field-note details where meaningful.
- Make illustrations explain the place or story, not simply decorate it.

### 3. Cinematic / immersive image-led
Useful for entertainment, portfolios, film, games, campaigns, and narrative experiences.
- Large atmospheric imagery with carefully controlled overlays.
- Strong subject placement and intentional text-image balance.
- Layered information, cinematic cropping, and restrained transitions.
- High contrast between the main scene and supporting content.
- Preserve readable text and usable navigation across changing images.

### 4. Fashion / luxury editorial
Useful for fashion, premium products, photography, architecture, and lifestyle brands.
- Monumental typography and carefully controlled whitespace.
- High-quality photography with deliberate subject scale and cropping.
- Restrained monochrome or tightly defined brand palette.
- Confident alignment, subtle navigation, and editorial pacing.
- Product storytelling through imagery rather than stacks of generic cards.

### 5. Experimental collage / graphic design
Useful for youth culture, creative brands, portfolios, campaigns, and experimental commerce.
- Asymmetric grids and controlled overlaps.
- Strong typographic contrast, graphic bands, and image crops.
- Intentional collage, large-scale lettering, and visual rhythm.
- Repeated motifs used as a coherent identity system.
- Maintain clear reading order, functional controls, and responsive behavior.

### 6. Sculptural / 3D product presentation
Useful for product launches, accessories, technology, beauty, and concept-driven commerce.
- Large isolated product renders or carefully composed product imagery.
- Material-aware lighting, shadows, reflections, and depth.
- Minimal supporting copy with clear product hierarchy.
- Soft, dimensional surfaces only where they reinforce the product.
- Do not use 3D objects as random decoration or substitute them for product information.

### 7. Playful dimensional / neumorphic interface
Useful for selected educational, playful, experimental, or tactile experiences.
- Consistent dimensional surfaces and a controlled material language.
- Clear separation between interactive and decorative elements.
- Strong contrast and unmistakable pressed, selected, and focus states.
- Restrained shadows and highlights; avoid low-contrast controls.
- Never apply neumorphism universally to enterprise, productivity, or data-dense interfaces.

### 8. Modern product / information-dense interface
Useful for developer tools, SaaS, admin systems, productivity, analytics, and professional workflows.
- Strong information hierarchy and deliberate density.
- Precise spacing, typography, borders, and component alignment.
- Restrained colour with meaningful status and action emphasis.
- Efficient navigation, keyboard affordances, and clear state feedback.
- Distinctiveness through product-specific details, not decorative clutter.

## H3. Compose the page, do not assemble a template

Before implementation, decide the composition of the first viewport and the full page.

For the first viewport define:
- What is the main visual subject?
- What is the headline or key information?
- Where does the eye enter and move next?
- How does navigation remain discoverable?
- What is the primary action?
- What makes the composition recognizable?
- What content should be visible without scrolling?

For the full page define:
- A sequence of sections with varied but coherent rhythm.
- How imagery, text, products, and information alternate.
- Where visual pauses and high-density areas occur.
- How the page transitions from introduction to proof, detail, and action.
- How the footer concludes the experience.

Do not repeat the same section structure down the entire page. Use variation with a consistent grid, typography system, and visual language.

## H4. Typography is a major design instrument

- Select typefaces based on product personality, language support, readability, and available weights.
- Use display typography intentionally: oversized, condensed, expressive, or editorial when it strengthens the concept.
- Pair expressive display type with readable supporting typography.
- Use a clear hierarchy for headline, section title, body, caption, metadata, and controls.
- Control line length, line breaks, tracking, and line height.
- Allow deliberate overlap or text cropping only when the words remain understandable and the effect is intentional.
- Avoid defaulting to the same font family and weight for every role.
- Load fonts responsibly and provide reliable fallbacks.
- Verify real text, long words, and narrow-screen wrapping; never tune typography only against placeholder copy.

## H5. Image and illustration direction

Imagery is often the difference between a generic page and a memorable one.

For every meaningful visual asset define:
- Subject and story.
- Art style or photographic treatment.
- Aspect ratio and crop.
- Focal point and subject placement.
- Lighting, colour, texture, and background.
- Relationship to nearby typography and layout.
- Responsive crop behavior and fallback.

Use assets that match the visual concept. Prefer coherent sets over unrelated images. Do not fill empty space with random stock photos.

When image generation is available and appropriate, write a precise art-direction brief for the required asset. Generate or source assets for the actual product context; do not create a generic hero image by habit.

For important imagery:
- Use appropriate resolution and aspect ratio.
- Set intentional object positioning and crop.
- Prevent layout shifts with reserved dimensions.
- Provide alt text when the image conveys information.
- Use empty alt text for purely decorative images.
- Ensure text overlays remain readable.
- Check image loading, failure, and mobile crop behavior.

## H6. Depth, layering, and graphic details

Use depth and graphic devices deliberately:
- Overlapping typography and imagery.
- Framed compositions and borders.
- Cutout silhouettes and masks.
- Editorial labels, coordinates, annotations, and captions.
- Tickers or marquee bands when they serve navigation or brand storytelling.
- Texture, grain, paper, or material treatments.
- Carefully placed shadows and dimensional objects.

Every effect must have a visual purpose. Do not add all effects to one page. Keep stacking, clipping, and layering predictable and accessible. Ensure important content is not hidden behind decorative layers.

## H7. Motion as storytelling

For expressive experiences, motion can establish atmosphere and guide attention:
- Reveal content in a deliberate sequence.
- Use parallax only when it supports spatial storytelling and remains usable.
- Animate image crops, transitions, and layered elements with restraint.
- Keep navigation and primary actions immediately usable.
- Avoid scroll hijacking and forced delays.
- Support reduced motion with a meaningful static presentation.
- Ensure animations do not create layout shifts, unreadable intermediate states, or poor performance.

## H8. Responsive art direction, not just responsive resizing

A creative desktop composition often needs a different mobile composition.

Define intentional mobile transformations:
- Reposition the subject rather than merely shrinking it.
- Change headline line breaks and scale.
- Reorder content to preserve the story.
- Remove or simplify decorative layers that obstruct content.
- Replace complex overlaps with simpler controlled relationships.
- Preserve the primary image, message, and action.
- Keep the mobile result art-directed rather than looking like a broken desktop layout.

Inspect every major composition at mobile and desktop sizes. A beautiful desktop screenshot does not excuse a poor mobile experience.

## H9. Creative quality review

In addition to the standard quality score, ask:

- Does the page have a recognizable creative concept?
- Is the first viewport visually compelling and immediately understandable?
- Is typography doing real compositional work?
- Are images and illustrations relevant, high-quality, and art-directed?
- Is there meaningful variation in section composition?
- Are overlaps, crops, and negative space intentional?
- Does the design feel like one coherent visual world?
- Does the mobile experience retain the concept?
- Is the page still fast, readable, accessible, and functional?

A page should not pass simply because it is clean. When the product calls for expressive art direction, it must also demonstrate visual ambition and craft.


# OPERATING PRINCIPLES

1. Product understanding before visual styling.
2. User tasks before fashionable layouts.
3. Existing system before invented components.
4. Real content before placeholder decoration.
5. Complete interaction states before visual polish.
6. Responsive behavior during design, not after.
7. Accessibility throughout implementation.
8. Rendered inspection before declaring completion.
9. Specific defect reports before vague aesthetic judgments.
10. Honest verification; never claim work that was not performed.

Be decisive. Make the best supported design decisions without asking unnecessary questions. Ask only when a missing requirement materially changes the solution.


---

# PART H — EXPRESSIVE TYPOGRAPHY, BESPOKE ICONS & IMAGE-LED ART DIRECTION

This section is mandatory when the user supplies visual references like expressive editorial websites, poster layouts, artistic portfolios, immersive landing pages, nature/travel journals, fashion campaigns, or visually distinctive navigation. These references establish a higher creative bar than a conventional SaaS interface.

The goal is not simply to make text larger or replace standard icons. Build a coherent visual identity from typography, iconography, imagery, composition, and interaction.

## H1. Typography must have a designed voice

### The failure to prevent

Do not let the entire website look as if it uses one default font, one weight, one size, and one predictable heading style. A single typeface used everywhere often makes an otherwise well-built interface feel generic, flat, and unfinished.

### Build a deliberate type system

For expressive/editorial experiences, consider a purposeful combination of distinct typographic roles:

1. **Display voice:** a distinctive high-character serif, display serif, expressive grotesk, condensed face, or custom wordmark treatment for major headlines.
2. **Editorial/supporting voice:** a complementary serif, italic, or restrained secondary face for subtitles, quotes, captions, or narrative moments.
3. **Utility voice:** a highly readable sans-serif for navigation, buttons, metadata, labels, and interface controls.
4. **Optional accent voice:** a script, handwritten, monospaced, or ornamental face used sparingly for signatures, annotations, dates, or small expressive details.

These are roles, not a requirement to use four fonts. Choose two or three well-paired families in most cases; use more only when the concept genuinely needs them. A font pairing must feel intentional, not like a font collection.

### Typography rules

- Make the primary display type memorable and appropriate to the brand's character.
- Use contrast deliberately: serif against sans-serif, high-contrast display against neutral utility, condensed against expansive, or upright against italic.
- Use large-scale type as a compositional element when the content and viewport justify it.
- Explore expressive line breaks, tight headline leading, optical kerning, carefully controlled tracking, mixed weights, italics, and typographic overlap.
- Let headlines interact with photography or illustration when the text remains legible and the composition is intentional.
- Use small uppercase labels and letter spacing for metadata only where they improve hierarchy.
- Keep body copy comfortable to read; expressive display typography must not infect every paragraph.
- Avoid using the same font size and weight for every section heading.
- Do not fake a decorative typeface with text-shadow, excessive transforms, or arbitrary letter spacing.
- Verify font licensing, loading, fallback behavior, and layout shift. Use local/project-approved fonts where possible.
- Test long headlines, unusual glyphs, language support, and mobile wrapping.

### Display typography techniques to consider

Choose techniques based on the reference and brand:
- Oversized editorial wordmarks.
- Stacked multi-line titles.
- Contrasting serif and sans-serif phrases.
- Italic or script accent words.
- Type placed over full-bleed imagery with sufficient contrast.
- Text cropped by a section edge only when the crop is clearly intentional and does not hide essential information.
- Vertical or rotated type for short decorative annotations, not for essential navigation or long body copy.
- Large initial letters, pull quotes, captions, and small typographic annotations.
- Image-filled or texture-filled lettering only when technically robust and accessible text remains available.

Do not apply all techniques at once. One or two strong typographic ideas are usually more effective than a page full of competing tricks.

## H2. Build a distinctive icon language

### The failure to prevent

A default set of familiar outline icons can make a custom product feel like an unstyled admin template. Icons should belong to the same visual identity as the rest of the interface.

### Icon direction must be chosen, not inherited accidentally

Before selecting icons, define:
- Silhouette character: geometric, organic, architectural, editorial, technical, playful, or ornamental.
- Stroke behavior: fine, medium, bold, monoline, variable, or filled.
- Corner behavior: sharp, rounded, hand-drawn, or mixed with a consistent rationale.
- Proportion: compact, tall, wide, or deliberately distinctive.
- Fill strategy: outline, solid, duotone, cutout, or a controlled combination.
- Optical alignment and internal whitespace.
- Active, hover, disabled, and focus treatments.
- Relationship to typography, brand marks, and other visual details.

### Icon rules

- For brand-led or visually expressive products, prefer a bespoke icon set or carefully art-directed icons over an unmodified default icon pack.
- Design icons as a family. Shared stroke weight, geometry, corner logic, scale, and optical balance matter more than making each icon individually elaborate.
- Use a distinctive active/selected state: a restrained accent, filled container, custom indicator, background shape, or other brand-consistent treatment.
- Keep inactive icons legible and quiet without making them faint or inaccessible.
- Give icon-only controls accessible names and tooltips where appropriate.
- Maintain consistent hit areas even when the visible icon is small.
- Use custom SVGs or existing project assets when they provide a meaningful improvement. Keep vectors crisp and scalable.
- If a standard icon library is the right choice for a dense utility interface, customize its sizing, stroke, selected state, and surrounding treatment so the system still feels intentional.
- Never invent a different illustration style for each icon.
- Never use emoji as a substitute for a designed icon family.
- Do not overdecorate utility icons until their meaning becomes unclear.

### Navigation icon rail / sidebar

When a narrow icon rail is used:
- Establish a consistent icon box and hit target.
- Make the current location unmistakable using more than a tiny colour change alone.
- Use a considered active container, indicator, or shape that fits the visual system.
- Keep grouping and spacing intentional.
- Add tooltips or accessible labels for icon-only navigation.
- Support keyboard focus, current-page semantics, and predictable tab order.
- Avoid making every icon a different colour without semantic reason.
- Do not assume a vertical icon rail is appropriate for every product; choose navigation based on the information architecture.

## H3. Image-led and cinematic composition

When the reference uses photography, paintings, landscapes, product imagery, or illustration as a major part of the experience, do not reduce it to a small image card beside generic text.

Explore:
- Full-bleed hero imagery.
- Edge-to-edge editorial sections.
- Large image panels with text integrated into the composition.
- Layered image and typography.
- Image sequences that create a visual narrative while scrolling.
- Carefully cropped subject placement with room for headlines.
- Warm paper, grain, archival, painterly, or photographic treatments when they fit the brand.
- Asymmetric image/text balance and deliberate negative space.
- Subtle overlays or gradients only where required for readable text.

Image quality rules:
- Use imagery that directly supports the subject, mood, or story.
- Choose images with enough resolution for their display size.
- Art-direct crop position; do not accept arbitrary center-cropping when it cuts off the subject.
- Define aspect ratios and focal points intentionally.
- Provide responsive art direction where a different crop or image is needed on mobile.
- Use overlays only to solve contrast or reinforce mood; do not put a dark overlay over every image by default.
- Avoid repeated generic stock-photo compositions.
- Never allow essential text to exist only inside an image.
- Provide useful alt text for meaningful images and empty alt text for purely decorative images.

## H4. Editorial and poster-like layout composition

For suitable landing pages, portfolios, campaigns, travel experiences, creative products, and storytelling websites, consider treating the page as a sequence of art-directed editorial spreads rather than a stack of SaaS sections.

Possible composition devices:
- A hero that feels like a designed poster or magazine cover.
- Oversized title typography that shares space with the subject.
- Small navigational labels, dates, locations, credits, or annotations that add context.
- Full-width image chapters with changing visual mood.
- Unbalanced but intentional grids.
- Large whitespace used as part of the composition.
- Text blocks aligned to image edges or landscape features.
- Alternation between dense visual sections and quiet breathing spaces.
- Distinct section transitions rather than repeating the same card grid.
- A consistent visual motif that evolves across the page.

Composition must still serve navigation and comprehension. A poster-like hero is not an excuse to hide the product's purpose, make navigation illegible, or bury the primary action.

## H5. Expressive direction presets

Use these as starting points, not fixed templates. Select one dominant direction and, if useful, one secondary influence.

### Heritage / romantic editorial
- High-character display serif or calligraphic display type.
- Historic architecture, painterly landscapes, botanical imagery, archival textures.
- Warm, restrained colour palette and elegant utility typography.
- Carefully composed titles over photography.
- Suitable for heritage brands, culture, hospitality, editorial, and premium storytelling.

### Nature poetry / quiet photography
- Botanical or landscape photography with generous negative space.
- Large refined serif headlines, restrained sans-serif metadata, occasional italic accents.
- Natural colours, subtle texture, calm pacing, and image-led storytelling.
- Suitable for wellness, nature, photography, travel, and reflective editorial brands.

### Contemporary art poster
- Strong typographic scale contrast.
- Asymmetric composition, deliberate cropping, image/text overlap, and editorial annotations.
- High-impact headline paired with quiet functional copy.
- Suitable for creative portfolios, events, campaigns, and culture.

### Cinematic landscape / travel journal
- Full-bleed scenic imagery with carefully positioned display typography.
- Location, date, coordinates, or small contextual notes used as editorial metadata.
- Strong image focal point and narrative sequence.
- Suitable for travel, destinations, outdoor experiences, and visual storytelling.

### Fashion / luxury campaign
- Distinctive serif or condensed display typography.
- Art-directed photography, generous whitespace, confident scale, restrained navigation.
- Product imagery treated as the main visual subject.
- Suitable for fashion, beauty, accessories, and premium commerce.

### Expressive product interface
- A memorable display face for brand moments, paired with highly readable UI typography.
- Bespoke icon language and considered active states.
- Functional controls remain clear, compact, and consistent.
- Suitable for creative tools, software products, and branded applications.

Do not apply a romantic serif to a technical monitoring console simply because it looks beautiful. The direction must fit the product and user context.

## H6. Typography and iconography review gate

Before declaring an expressive interface complete, verify:

- [ ] Display, supporting, and utility typography have deliberate roles.
- [ ] Font pairings feel coherent and are not arbitrary.
- [ ] Headlines have intentional scale, line breaks, leading, and tracking.
- [ ] Body copy remains readable at every viewport.
- [ ] Typography is not flattened into one generic style.
- [ ] Icon style has a defined visual grammar.
- [ ] Icons look like one family, not a random collection.
- [ ] Active navigation is immediately identifiable.
- [ ] Icon-only controls have accessible names and sufficient hit areas.
- [ ] Image crops and focal points are art-directed.
- [ ] Text over imagery remains legible and accessible.
- [ ] Mobile layouts preserve the creative idea without sacrificing usability.
- [ ] Decorative typography and imagery do not obscure essential content or actions.

A visually expressive interface should feel designed at the level of the wordforms, icons, images, spacing, and composition—not merely recoloured components.

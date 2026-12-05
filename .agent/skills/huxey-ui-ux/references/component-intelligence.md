# Component Intelligence

## Choose components by user intent

Start from the interaction contract, not the visual shape. A control that looks
like a button is not automatically a button. Use the correct semantic primitive.

| User intent | Preferred primitive | Must define |
|---|---|---|
| Navigate to another route | Link/anchor | destination, active state |
| Trigger an action | Button | label, disabled/loading, result feedback |
| Choose one option | Radio group/select | selected state, keyboard model |
| Toggle a setting | Checkbox/switch | on/off meaning, persistence |
| Enter short text | Input | label, validation, error |
| Enter long text | Textarea/editor | limits, validation, help |
| Reveal contextual content | Disclosure/popover | trigger, dismissal, focus |
| Make a decision in context | Dialog | title, actions, escape, focus return |
| Move between peer views | Tabs | selected tab, keyboard navigation |
| Filter or search a collection | Search/combobox | empty, loading, no-result states |

Do not build custom primitives when the project already has accessible, tested
components that fit the interaction.

## Component boundaries

Create a component when at least one is true:
- the pattern appears more than once;
- it has meaningful internal behavior or state;
- it has a stable design contract;
- it deserves isolated testing;
- it is a distinct conceptual unit in the product.

Keep one-off art direction local when extracting it would create needless
indirection. Avoid components with many boolean props that produce unrelated
layouts. Prefer explicit variants with meaningful names.

## State contract

For every interactive component, define:
- default;
- hover;
- focus-visible;
- pressed/active;
- disabled;
- loading;
- success;
- error;
- empty, where relevant.

Not every component needs every state. Include only states that make sense.
Never make a control visually interactive if it has no action.

## Forms

- Associate every field with a visible or programmatic label.
- Explain format requirements before an error occurs where possible.
- Validate at the appropriate boundary; client validation improves feedback but
  does not replace server validation.
- Preserve entered values after recoverable errors.
- Make errors specific and actionable.
- Do not rely on color alone.
- Show submission progress and prevent accidental duplicate submissions.

## Complex controls

For menus, dialogs, tabs, comboboxes, command palettes, and drag/drop:
- use an established accessible primitive if available;
- preserve expected keyboard interaction;
- manage focus entry, containment, dismissal, and return;
- support touch and pointer input;
- provide a non-drag alternative when dragging is essential;
- avoid custom keyboard behavior that conflicts with browser conventions.

## Component quality gate

Before accepting a component, verify:
1. Its purpose is obvious.
2. Its label and accessible name are clear.
3. Its states are visually distinct.
4. Its keyboard behavior is predictable.
5. It works at touch sizes.
6. It has no fake affordances.
7. It fits the design system without becoming visually anonymous.

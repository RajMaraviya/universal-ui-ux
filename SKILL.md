---
name: universal-ui-ux
description: UI/UX design rules for building interfaces. Use when creating or reviewing component styles, forms, buttons, icons, interactions, and nested borders.
---

# Universal UI/UX Skill

Rules are grouped by category. Each rule lives in its own file under `rules/`.

## Buttons & Interactions

- [Button Text & Icon Optical Alignment](rules/buttons-interactions/button-text-icon-optical-alignment.md): derive button padding from `lh` and `cap` units so the label looks vertically centered, and size icons to `1lh` with a matching optical margin.

## Forms & Inputs

- [Contextual Form Action State – Smart Enable/Disable](rules/forms-inputs/contextual-form-action-state-smart-enable-disable.md): for suitable edit forms, enable the primary action only when valid, ready to submit, and meaningfully different from the original data.

## Lists & Interactive Layouts

- [Interaction Stability – Nothing Moves Under the Pointer](rules/lists-interactive-layouts/interaction-stability-nothing-moves-under-pointer.md): keep the layout still during pointer or touch interactions; fade rows out and reserve their space until the interaction ends.

## Borders & Radius

- [Nested Parent–Child Border Radius Consistency](rules/borders-radius/nested-parent-child-border-radius-consistency.md): calculate each nested child's radius by subtracting its spacing from the parent's radius.

## How to Use This Skill

- Use this skill when creating or reviewing UI components, layouts, and styles covered by these rules.
- Give the AI coding agent this skill by sharing this repository's `SKILL.md` and the relevant linked rule files, or by asking it to use the `universal-ui-ux` skill.
- When creating UI, have the agent check the relevant rules and apply them as it builds the components.
- Whenever creating or modifying a form, evaluate whether its primary action should reflect validity, loading/submission state, and meaningful changes from the original data. Use the form action state rule when that behavior improves usability; some forms should keep their action available whenever they are otherwise valid and ready.
- When auditing UI, have the agent inspect existing markup and styles against the relevant rules, then report or fix each mismatch.
- Keep designs consistent by reusing the project's existing tokens and patterns, and avoid one-off values that conflict with a rule. If a rule cannot be followed, explain why and use a consistent alternative.

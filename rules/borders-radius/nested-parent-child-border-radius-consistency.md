# Nested Parent–Child Border Radius Consistency

**Category:** Borders & Radius

**Rule Name:** Nested Parent–Child Border Radius Consistency

## Core Principle

When a child sits inside a parent with space between their borders, calculate the child's corner radius from the parent's radius and that spacing. This keeps the curves aligned instead of making nested corners look uneven.

**Formula:**

```text
Child radius = parent radius - spacing
```

For example, a parent with a `24px` radius and `10px` of space around its child gives the child a `14px` radius.

## Requirements

1. Use the formula whenever a nested child has defined spacing from its parent.
2. Calculate from the immediate parent's radius at every nesting level. A grandchild uses its parent's radius and its own spacing.
3. Avoid arbitrary radius values for nested children when their spacing is defined.
4. A radius cannot be negative. If spacing equals or exceeds the parent's radius, use `0` for the child radius.
5. Use practical CSS that keeps the radius and spacing values together and easy to update.

## CSS Example

```css
.card {
  border-radius: 24px;
  padding: 10px;
}

.card__panel {
  --parent-radius: 24px;
  --space: 10px;
  border-radius: max(0px, calc(var(--parent-radius) - var(--space))); /* 14px */
}
```

Repeat the calculation at each nesting level, using that level's parent's radius and its own spacing:

```css
.card {
  border-radius: 24px;
  padding: 10px;
}

.card__panel {
  --parent-radius: 24px;
  --space: 10px;
  --radius: max(0px, calc(var(--parent-radius) - var(--space))); /* 14px */
  border-radius: var(--radius);
  padding: 6px;
}

.card__panel-content {
  --parent-radius: 14px;
  --space: 6px;
  border-radius: max(0px, calc(var(--parent-radius) - var(--space))); /* 8px */
}
```

In production styles, source the parent's radius and each layer's spacing from the project's design tokens or custom properties so the values stay in sync. `max(0px, ...)` clamps the result to zero and prevents invalid negative radii.

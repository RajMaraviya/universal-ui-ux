# Interaction Stability – Nothing Moves Under the Pointer

**Category:** Lists & Interactive Layouts

**Rule Name:** Interaction Stability – Nothing Moves Under the Pointer

## Core Principle

Nothing should move underneath the user's active pointer or touch interaction.

## Explanation

Users aim with the pointer or finger, then act. If the element under the pointer shifts, collapses, or is replaced between the aim and the action, the user clicks the wrong target. Deleting a list row is the most common case: removing the row instantly pulls every row below it upward, so the next control the user wanted to hit moves into the pointer's path, or the click lands on a neighbor.

This rule keeps the layout still while the user is interacting, and applies the layout change only once the interaction has finished.

## Required Behavior

1. When a user deletes a list row, fade the row out instead of immediately removing it from the layout.
2. Preserve the row's original space during the active pointer or touch interaction.
3. Keep the list height, surrounding rows, and nearby interactive controls in their original positions.
4. Once the pointer leaves the relevant interaction area (or the touch interaction completes), collapse the reserved space using a short ease-out animation.
5. Apply the same principle to other click-triggered interactions that change element dimensions or surrounding layout.

## Implementation Guidance

**Delete with a reserved slot.** Split the removal into two phases:

1. On delete, add a class that fades the row to `opacity: 0` and sets `pointer-events: none`, so the faded row can no longer be clicked. Keep the row in the layout.
2. When the interaction ends (pointer leaves the row or list area, or the touch completes), animate the row's height to `0` and remove it from the DOM when the animation finishes.

```css
.row--removing {
  opacity: 0;
  pointer-events: none;
  transition: opacity 150ms ease-out;
}

.row--collapsing {
  overflow: hidden;
  height: 0;
  padding-block: 0;
  transition: height 200ms ease-out, padding 200ms ease-out;
}
```

```js
function deleteRow(row) {
  row.classList.add("row--removing");

  const collapse = () => {
    row.removeEventListener("pointerleave", collapse);
    row.removeEventListener("touchend", collapse);
    row.classList.add("row--collapsing");
    row.addEventListener("transitionend", () => row.remove(), { once: true });
  };

  row.addEventListener("pointerleave", collapse, { once: true });
  row.addEventListener("touchend", collapse, { once: true });
}
```

Notes:

- Set the row's height explicitly (for example `height: var(--row-h)`) before collapsing. Animating from `auto` does not transition in most browsers.
- Use `transitionend` on the height property, or a fixed timeout as a fallback, so the row is removed even if the transition is skipped (for example under `prefers-reduced-motion`).
- Use `pointer-events: none` on the faded row so a click during the fade cannot trigger a second delete.

**Stable neighbors.** Any control that sits near the affected element should keep its position. Avoid `position: static` reflow for siblings during the interaction; reserve space with the placeholder approach above rather than letting siblings reflow.

**Other click-triggered changes (Required Behavior 5).** Apply the same pattern to any click that changes size or surrounding layout:

- Expanding or collapsing a section: reserve the final height, or animate height with the content area fixed.
- Inline validation messages or error text that appear on click: reserve the message's space with a fixed `min-height`, or place the message in an area that does not push controls.
- Toggling a badge, label, or icon whose width changes: fix the width, or use a `min-width` that fits the largest state.
- Loading states that replace a button label: keep the button's width fixed so the surrounding controls do not shift.

## Expected Behavior

- The row fades out first, then its space closes smoothly.
- The rows below and the list's overall height do not jump while the user is still interacting.
- Controls near the pointer stay in place, so a second click lands where the user expects.
- Layout transitions are short, intentional, and use ease-out timing.

## Expected Outcome

- No unexpected layout shifts during active interactions.
- No accidental clicks on neighboring elements.
- Predictable positioning of interactive controls.
- Smooth and intentional layout transitions.

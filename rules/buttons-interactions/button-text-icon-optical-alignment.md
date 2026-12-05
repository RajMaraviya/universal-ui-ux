# Button Text & Icon Optical Alignment

**Category:** Buttons & Interactions

**Rule:** Button Text & Icon Optical Alignment

## Purpose

A button with equal `8px` vertical and `16px` horizontal padding can still look wrong. Text sits low because the line box includes space above the cap height that is not visible, so the label appears to lean toward the bottom edge. Icons placed next to that text inherit the same imbalance.

This rule derives the padding and icon spacing from the text's own metrics (`lh` for line-height, `cap` for cap-height) instead of fixed pixel values. The spacing then scales with the font size and stays balanced when the font changes.

**Expected visual outcome:**

- The label looks vertically centered between the top and bottom edges of the button, rather than sitting low.
- The gap between an icon and the label matches the optical padding of the button.
- An icon's visible edge sits at the same distance from the button edge as the label, because the icon's margin cancels the difference between horizontal and vertical padding.

## 1. Button text alignment

Use cap-height and line-height to derive the padding, so the text is optically centered even though the box padding is symmetric in intent.

```css
.button {
  --py: 0.5em;
  --px: calc(var(--py) + (1lh - 1cap) / 2);

  gap: var(--px);
  padding: var(--py) var(--px);
}
```

- `--py` is the vertical padding, in `em` so it scales with the font size.
- `--px` is the horizontal padding. It equals `--py` plus half of the line-height space not occupied by the cap height.
- `gap` uses `--px` so the spacing between an icon and the label matches the horizontal padding.

## 2. Button icon alignment

Size the icon to the text's line-height so it matches the visual weight of the label, and offset its margin so it lines up with the button's optical padding.

```css
.icon {
  height: 1lh;
  aspect-ratio: 1;
  margin-inline: calc(var(--py) - var(--px));
}
```

- `height: 1lh` makes the icon as tall as one line of the text it sits beside.
- `aspect-ratio: 1` keeps the icon square at that size.
- `margin-inline` uses `--py` and `--px` inherited from `.button`. Because `--px` is larger than `--py`, the margin is negative and pulls the icon toward the button edge by the same amount the horizontal padding was increased.

## Requirements

- Apply section 1 to the button container and section 2 to the icon element inside it.
- Both sections must use the custom properties from section 1. Do not hard-code `px` values.
- Check browser support for the `lh` and `cap` units before shipping. They require recent browser versions, so keep a fallback if the target browsers do not support them.

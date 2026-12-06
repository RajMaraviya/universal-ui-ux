# Contextual Form Action State – Smart Enable/Disable

**Category:** Forms & Inputs

**Rule Name:** Contextual Form Action State – Smart Enable/Disable

## Core Principle

Whenever designing or developing a form, evaluate whether its primary action should be enabled or disabled based on the form's current state. The action should communicate whether there is a useful, valid submission available.

## Required Behavior

1. For edit or update forms where submitting unchanged data has no useful effect, keep Save/Update disabled until the form contains a meaningful change from its original data.
2. Enable the action when the user changes a value that affects the data being saved and the form is otherwise valid and ready to submit.
3. If the user restores all saved values to their original values, disable the action again.
4. Keep the action disabled while the form is invalid, loading required data, or an earlier submission is in progress. Follow the product's validation and pending-state patterns.
5. Ignore changes that do not affect submitted data, such as focus, open menus, field visitation (`touched`), formatting-only differences that are normalized on save, or transient UI state.

## When to Apply

This behavior is contextual, not mandatory for every form. It usually helps with edit/profile/settings forms where an unchanged update would be redundant. Evaluate it whenever creating or modifying a form.

Keep the primary action normally available (subject to validity and loading/submission constraints) when that is the expected interaction, such as a search or filter form where submitting the same criteria is useful, a refresh/retry action, or a create form whose empty state is a valid starting point. Do not make a button look unavailable just because the form is pristine when submitting it still has a meaningful purpose.

## Implementation Guidance

**Compare submitted values with the original data.** Capture a stable original-value snapshot when loading an edit form. Derive `hasChanges` by comparing only fields that will be submitted, after applying the same normalization used by the save path. Do not rely only on a `dirty` or `touched` flag: those can remain true after a value is reverted or can reflect UI-only changes.

```js
const hasChanges = !deepEqual(
  normalize(submittedValues),
  normalize(originalValues),
);

const canSave = hasChanges && isValid && !isLoading && !isSubmitting;
```

```jsx
<button type="submit" disabled={!canSave}>
  {isSubmitting ? "Saving…" : "Save changes"}
</button>
```

For flat data, compare the relevant fields directly. For nested data, use a well-defined deep comparison or a form library's `dirty` state only if it is measured against the initial values and returns to pristine when values are reverted. Keep the comparison in derived state where possible so it cannot drift out of sync.

**Define meaningful equality.** Normalize values consistently before comparison when the API treats them as equivalent (for example, trimmed text or canonicalized phone numbers). Preserve distinctions the user is actually saving. Exclude UI-only state such as expanded sections, selected tabs, focus, and validation metadata. Include all persisted fields, including intentional clears and changes to nested collections.

**Respect validation and pending states.** The action is available only when the form is valid, initial data has loaded, and no submission is underway. Keep the visible disabled style and actual `disabled` behavior in sync; use an accessible label or status for loading and surface validation errors through the form's normal accessible feedback.

**Example state table:**

| Form state | Save action |
| --- | --- |
| Original values, valid, idle | Disabled |
| Meaningful edit, valid, idle | Enabled |
| Values edited then all restored, valid, idle | Disabled |
| Meaningful edit, invalid | Disabled |
| Loading initial data or submitting | Disabled |
| Only focus, touched state, or UI-only state changed | Unchanged from the data-based state |

## Expected Outcome

- Users cannot submit an unchanged edit form unnecessarily.
- Save/Update becomes available when there is a meaningful, valid change to save.
- Reverting changes restores the unavailable state.
- The action accurately reflects validation, loading, and submission state without blocking forms where repeated submission is useful.

## C2. Empty States

* **First-Time User (Zero Data):** Explain the value of the feature and provide a clear primary call-to-action (CTA) to add the first item.

* **No Search / Filter Results:** Confirm no matches were found, display active filters, and provide a one-click "Clear filters" action.

* **Cleared / Completed:** Reward the user (e.g., "All caught up!") without creating a dead end.

### 3. Error States

* **Inline Validation:** Show specific, actionable feedback directly next to the relevant field.

* **Network / API Failure:** Explain what happened in plain language and include a prominent "Retry" button. Never fail silently.

* **Permission / Auth Errors:** Clearly explain why access is blocked and how to request access or sign back in.

### 4. Partial & Edge-Case Data States

* **Optional Fields Missing:** Handle null or missing avatars, descriptions, or metrics gracefully without broken icons or awkward gaps.

* **Single vs. Multiple Items:** Ensure layouts look balanced with 1 item, 3 items, or 100 items.

* **Permission-Restricted Views:** Show read-only or disabled states clearly when a user lacks edit rights.

### 5. Overflow & Boundary States

* **Long Text:** Define truncation (`ellipsis`), line clamping, or wrapping rules for titles, emails, names, and table cells.

* **Large Datasets:** Plan for pagination, infinite scroll, or virtualization before rendering hundreds of rows.

* **Responsive / Narrow Viewports:** Confirm tables, toolbars, and cards don't clip horizontally or overlap buttons on small screens.

## Audit Checklist Template

When reviewing a screen or component, output findings in this structure:

1. **Missing States Found:** List each gap grouped by category (Loading, Empty, Error, Partial, Overflow).

2. **User Impact:** Briefly explain what breaks or confuses the user if left unhandled.

3. **Recommended Fix:** Provide concise copy, layout behavior, or component changes for each state.
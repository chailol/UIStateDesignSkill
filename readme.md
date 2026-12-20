# UI State Design Skill (`ui-state-design`)

A reusable AI skill for auditing, speccing, and designing complete data-driven UI components. Inspired by [The UI Screens You Forgot to Design](http://www.youtube.com/watch?v=3OxMNHG4usM) by Sajid, this skill ensures you never ship a screen that only works in the "happy path."

## What It Does

When invoked during UI design, prototyping, or code reviews, `ui-state-design` systematically checks components and screens for five commonly overlooked state categories:

1. **Loading States** — Skeletons, spinners, and progressive transitions.
2. **Empty States** — First-time user onboarding, zero search/filter results, and cleared/completed states.
3. **Error States** — Inline validation, network/API failures with retry actions, and permission/auth errors.
4. **Partial & Edge-Case Data States** — Missing optional fields, single vs. many items, and read-only views.
5. **Overflow & Boundary States** — Long text truncation, large dataset pagination/virtualization, and narrow viewport responsiveness.

## File Structure

- `ui-state-design.md` — The core skill definition, state guidelines, and standardized audit checklist template.
- `README.md` — Overview and usage instructions (this file).

## How to Use

### Option 1: Direct Prompting
Attach or paste the contents of `ui-state-design.md` into your AI assistant and ask it to review your design or code:

> "Using `ui-state-design.md`, audit this React dashboard component for missing UI states."

### Option 2: System / Project Skill
If your AI tool supports custom skills or project instructions (e.g., Claude Projects, Cursor Rules, Gemini Gems), add `ui-state-design.md` to your project's skills directory or system instructions.

## Example Output Structure

When auditing a screen or component, the skill outputs findings in three parts:

1. **Missing States Found:** Gaps grouped by category (Loading, Empty, Error, Partial, Overflow).
2. **User Impact:** What breaks or confuses the user if the state is left unhandled.
3. **Recommended Fix:** Concise copy, layout behavior, or component changes for each gap.

## Credits

- Based on concepts from [The UI Screens You Forgot to Design](http://www.youtube.com/watch?v=3OxMNHG4usM) by Sajid.
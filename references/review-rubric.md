# UI Quality Review Rubric

## Severity Definitions
- **Blocker:** Prevents completing a core task, hides critical content, causes data loss, or fails WCAG 2.2 AA on primary controls.
- **Major:** Significant layout break at a target viewport, missing `error`/`empty`/`loading` state, or clear deviation from `DESIGN-SYSTEM-CONTRACT.md`.
- **Minor:** Small spacing/alignment polish, non-critical copy tweak, or minor token mismatch that does not hurt usability.

## Dimension Checks & Evidence

| Dimension | What to Check | Acceptable Evidence |
|---|---|---|
| 1. Task Flow | Entry point, step order, clear primary CTA, confirmation on destructive actions | Walkthrough screenshots or E2E trace |
| 2. Visual Hierarchy | Clear heading levels, scannable grouping, no text truncation/overlap | Rendered screenshots at target sizes |
| 3. Design System | Colors, typography, radii, spacing, and components match contract | Token/component inspection or `compare_design` |
| 4. States | `default`, `loading`, `empty`, `error`, `disabled` behave cleanly | Screenshots or state simulation captures |
| 5. Responsiveness | Mobile (~375px) & desktop (~1280px+) reflow without horizontal scroll | Viewport captures |
| 6. WCAG 2.2 AA | Contrast >= 4.5:1 (3:1 large/UI), keyboard Tab order, visible focus, target >= 24x24 CSS px | Contrast/DOM audit + keyboard check |

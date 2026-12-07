---
name: ui-quality-review
description: Independent post-implementation UI quality and accessibility review checklist. Evaluates task flow, visual hierarchy, layout, design-system consistency, responsiveness, WCAG 2.2 AA accessibility, and fidelity against any provided UI spec, design contract, or general usability standards. Read-only reviewer role; never edits the design or code being reviewed.
---

# UI Quality Review (Independent Reviewer)

Perform an evidence-based, independent audit of a UI implementation. This skill works standalone—it evaluates against whatever **UI spec**, **design-system contract**, **design frames**, or **live URL/build** is provided (or general usability + WCAG 2.2 AA standards when no spec exists).

## 1. Independence Rule
- **Do not edit the design or implementation files you are reviewing.** Report findings with exact evidence so the builder/designer can resolve them.
- **Verify, do not assume:** Every `PASS` claim must cite inspectable evidence (screenshot, DOM/rendered check, visual diff, or code reference). Unchecked items must be marked `NOT VERIFIED`.

## 2. Six Review Dimensions

Check each dimension using `references/review-rubric.md`:

1. **Task Flow & Usability:** Can a target user complete primary tasks without dead ends, unclear labels, or missing feedback?
2. **Visual Hierarchy & Layout:** Is the primary action clear? Are spacing, alignment, and grouping consistent and free of overlap/clipping?
3. **Design Consistency:** Does the UI follow the project's tokens, components, and patterns (or internal consistency if no contract exists) instead of ad-hoc overrides?
4. **State Coverage:** Are `default`, `loading`, `empty`, `error`, and `disabled` states implemented and usable?
5. **Responsiveness:** Does the layout hold up across target viewports (mobile, tablet/desktop) without horizontal overflow or broken controls?
6. **Accessibility (WCAG 2.2 AA):** Are contrast ratios (>= 4.5:1 text, >= 3:1 large/UI), keyboard navigation, visible focus indicators, form labels, and target sizes (>= 24x24 CSS px) met?

## 3. Verdict Rules

Output one explicit verdict:
- **PASS:** All applicable dimensions verified with zero blocking defects.
- **PASS WITH LIMITATIONS:** Core flows work and no critical a11y/functional blocker exists, but minor visual/polish items or unverified viewports remain (list them explicitly).
- **FAIL:** Any blocker in core task completion, severe layout breakage, missing critical states, major spec drift, or WCAG 2.2 AA failure.

## 4. Required Report Format

- **Scope & Artifacts Checked:** (URL/build, spec/contract if provided, viewports tested)
- **Verdict:** `PASS` | `PASS WITH LIMITATIONS` | `FAIL`
- **Findings by Severity:** (`Blocker` / `Major` / `Minor`) with exact screen, viewport, and evidence.
- **Unverified Items:** What could not be checked and why.
- **Next Action:** Specific fixes required from the builder/designer.

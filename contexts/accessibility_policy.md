# Accessibility Policy

This policy outlines our commitment to designing and building
accessible products.  Accessibility is not optional: it ensures
equal access for all users and is legally mandated in many
jurisdictions.

## Standards

- We adhere to **WCAG 2.2 AA** guidelines.  In particular, text and
  non‑text contrast ratios must be at least 4.5:1 for normal text
  and 3:1 for large text【862799391181363†L799-L873】.  Colour usage must
  support users with low vision or colour blindness.
- All interactive elements must be operable via keyboard alone.
- Provide text alternatives (alt text) for images, icons and media.
- Ensure content is robust and compatible with assistive
  technologies such as screen readers.
- Respect **user preferences** (reduced motion, high contrast) via
  CSS media queries.

## Requirements

1. **Keyboard navigation:** Every feature must be usable with
   keyboard only.  Set a logical focus order and implement focus
   outlines.  Provide skip links to jump over repetitive content.
2. **Semantic markup:** Use correct HTML elements (e.g. `<button>`
   for actions, `<nav>` for navigation).  Add ARIA roles only when
   native semantics are insufficient.
3. **Forms:** Associate `<label>` with form fields using `for`
   attributes or label nesting.  Identify required fields and
   validation errors programmatically.
4. **Media & animations:** Provide captions and transcripts for
   audio/video.  Avoid flashing content.  Respect `prefers-reduced-motion`.
5. **Responsiveness:** Design for a range of screen sizes and
   orientations.  Ensure text and components reflow without loss of
   content or functionality.
6. **Testing:** Run automated accessibility scans (e.g. Axe,
   Lighthouse) in CI pipelines and manual audits with screen
   readers.  Document issues and remediation.

## Governance

* Accessibility is part of the **Definition of Done**.  Work cannot
  be signed off until accessibility checks pass.
* The **Accessibility Specialist** coordinates training, audits and
  tooling.  They maintain this policy and update it as standards
  evolve.
* Regularly review the accessibility policy against updates to
  WCAG, legal requirements and user feedback.
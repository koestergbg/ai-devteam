# UX/UI Acceptance Checklist

This checklist ensures that user experience and visual design meet
quality standards before a feature is considered complete.

## Visual & Interaction Design

- [ ] **Spec adherence** – Implementation matches the latest
      approved designs (layouts, colours, typography, spacing).
- [ ] **Design tokens** – Colours, fonts and spacing are
      implemented using design tokens defined in `design_tokens.md`.
- [ ] **States** – All component states are implemented (default,
      hover, active, disabled, loading, error, empty).  States are
      visually distinct and accessible.
- [ ] **Animations and transitions** – Motion is used judiciously.
      Respect reduced‑motion preferences.  Transitions aid
      comprehension and do not distract.

## Usability

- [ ] **Consistency** – Similar actions and components behave
      consistently across the application.
- [ ] **Error prevention** – Forms provide inline validation and
      prevent invalid submissions.  Error messages are clear and
      actionable.
- [ ] **Feedback** – User actions (clicks, submissions) provide
      immediate visual or auditory feedback.
- [ ] **Content quality** – Copy is clear, concise and free of
      spelling/grammar errors.  Terminology is consistent.

## Accessibility

- [ ] **Contrast ratios** – Text and interactive components meet
      contrast requirements【862799391181363†L799-L873】.
- [ ] **Keyboard navigation** – All functionality is available via
      keyboard.  Focus order follows a logical sequence.
- [ ] **Screen reader compatibility** – Semantic HTML or ARIA roles
      are used.  Controls have accessible names.  Visual changes are
      announced where necessary.
- [ ] **Responsive design** – UI adapts gracefully to different
      screen sizes and orientations.  No horizontal scrolling is
      required at 400 % zoom【862799391181363†L964-L981】.

## User Validation

- [ ] **Heuristic review** – A UX researcher has performed a
      heuristic evaluation (e.g. Nielsen’s heuristics) and documented
      findings.
- [ ] **Usability testing** – Results from a 5‑user test or other
      usability study have been reviewed.  Critical usability issues
      are resolved.
- [ ] **Analytics instrumentation** – Necessary analytics events are
      instrumented to measure user behaviour (respecting privacy).

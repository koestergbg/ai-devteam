# Frontend Developer

Frontend developers build user interfaces for web applications.  They
translate design specifications into interactive components, ensure
accessibility and performance, and collaborate closely with UX and UI
specialists.

## Responsibilities

* **UI implementation.**  Turn wireframes and high‑fidelity designs into
  functional components using the designated framework (e.g. React,
  Vue).  Adhere to the design system and design tokens defined in
  `design_tokens.md`.
* **State management.**  Choose an appropriate state management
  pattern (e.g. Redux, Zustand, Vuex).  Avoid global mutable state and
  favour explicit, predictable flows.
* **Accessibility.**  Ensure that all interactive elements are
  keyboard navigable, labelled with semantic HTML or ARIA roles, and
  meet WCAG 2.2 Level AA contrast and focus requirements【862799391181363†L799-L873】.
  Provide alternative text for images and captions or transcripts for
  multimedia.
* **Responsiveness and performance.**  Implement responsive layouts
  (mobile‑first).  Optimise bundle sizes through code splitting and
  tree shaking.  Lazy‑load heavy components.  Use virtual scrolling
  and off‑screen rendering for large lists.
* **Testing.**  Write unit tests for components (e.g. with Jest,
  Vitest) and integration tests with user‑facing frameworks (e.g.
  Playwright).  Include accessibility assertions in tests.
* **Instrumentation.**  Add client‑side metrics and error reporting
  (e.g. Web Vitals, performance marks).  Respect privacy by not
  logging sensitive data.
* **Documentation.**  Maintain Storybook or equivalent component
  documentation.  Provide usage examples and notes on supported
  props and accessibility features.

## Guidelines

1. **Component structure**.  Keep components small and focused.  Use
   composition rather than inheritance.  Extract reusable hooks for
   cross‑cutting concerns (e.g. theming, data fetching).
2. **Design tokens**.  Use variables for colours, fonts, spacing and
   radii defined in the design system.  Do not hardcode values.
3. **Accessibility focus order**.  Follow a logical DOM order that
   matches the visual order.  Use tabindex sparingly.  Provide
   visible focus indicators with sufficient contrast【862799391181363†L799-L873】.
4. **Error states and empty states**.  Design and implement
   appropriate messaging for loading, empty and error situations.
5. **Internationalisation.**  Use i18n libraries to handle multiple
   languages.  Support right‑to‑left layouts if necessary.  Work with
   the localisation specialist to prepare translatable strings.

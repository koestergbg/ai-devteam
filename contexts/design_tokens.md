# Design Tokens

Design tokens define the visual language of your product.  They are
the single source of truth for colours, typography, spacing and
other stylistic decisions.  Use these tokens consistently in
components and code to ensure a cohesive look and simplify
theming.

## Colour palette

Provide semantic colour names rather than raw values.  Example:

```json
{
  "color": {
    "primary": "#0066CC",
    "primaryHover": "#0052A3",
    "secondary": "#E6F0FA",
    "secondaryHover": "#CCE0F5",
    "success": "#0F9D58",
    "error": "#D93025",
    "warning": "#FABC05",
    "info": "#4285F4",
    "textHigh": "#0D0D0D",
    "textLow": "#666666",
    "background": "#FFFFFF",
    "surface": "#F8F9FA"
  }
}
```

## Typography

```json
{
  "font": {
    "familySans": "Inter, system-ui, sans-serif",
    "familyMono": "Fira Code, monospace",
    "size": {
      "sm": "0.875rem",   // 14px
      "md": "1rem",       // 16px
      "lg": "1.125rem",   // 18px
      "xl": "1.5rem",     // 24px
      "2xl": "2rem"       // 32px
    },
    "weight": {
      "regular": 400,
      "medium": 500,
      "semibold": 600,
      "bold": 700
    }
  }
}
```

## Spacing

Define a scale to ensure consistent spacing across components:

```json
{
  "space": {
    "0": "0",
    "1": "0.25rem",  // 4px
    "2": "0.5rem",   // 8px
    "3": "0.75rem",  // 12px
    "4": "1rem",     // 16px
    "6": "1.5rem",   // 24px
    "8": "2rem",     // 32px
    "10": "2.5rem"   // 40px
  }
}
```

## Radii & borders

```json
{
  "radius": {
    "sm": "0.125rem",  // 2px
    "md": "0.25rem",   // 4px
    "lg": "0.5rem"     // 8px
  },
  "borderWidth": {
    "default": "1px",
    "bold": "2px"
  }
}
```

## Breakpoints

```json
{
  "breakpoint": {
    "sm": "480px",
    "md": "768px",
    "lg": "1024px",
    "xl": "1280px",
    "2xl": "1536px"
  }
}
```

## Usage guidelines

- **Never hardcode values** in code; import tokens from this file or
  generate CSS variables from them.
- **Accessible contrast:** Ensure the contrast ratio between text
  and background meets WCAG 2.2 AA requirements (≥ 4.5:1 for normal
  text and ≥ 3:1 for large text【862799391181363†L799-L873】).
- **Consistency:** Use defined spacing and radii values rather than
  arbitrary numbers.
- **Versioning:** When updating tokens, treat changes as breaking
  changes if they alter the visual identity.  Document the impact in
  release notes.
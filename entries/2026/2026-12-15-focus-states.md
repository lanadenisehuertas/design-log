# Visible focus states for keyboard users

**Date:** 2026-12-15
**Topic:** Accessibility & interaction design

## Concept

Not everyone uses a mouse. People who navigate with a keyboard (Tab, Shift+Tab, Enter, Space) rely on the *focus indicator* to know where they are on the page. A lot of designs quietly remove it with `outline: none` because the default ring "looks ugly", and that leaves keyboard users lost. WCAG 2.4.7 (Focus Visible, Level AA) asks that any keyboard-operable element shows a visible focus indicator.

## Practical tips

- Never remove the outline without replacing it with something just as visible.
- Use `:focus-visible` instead of `:focus`, so the ring shows for keyboard navigation but usually not on a mouse click.
- Make the indicator contrast with the background (aim for at least 3:1 against adjacent colors) and keep it thick enough to notice, around 2px or more.
- `outline-offset` adds breathing room so the ring doesn't hug the edge of the button.
- In Figma, design a **Focus** variant for buttons, inputs, and links, not just Default, Hover, and Pressed, so developers don't have to guess.
- Test it yourself: put the mouse away and Tab through your page.

## Tiny example

```css
button:focus-visible,
a:focus-visible {
  outline: 3px solid #1d4ed8;  /* strong, high-contrast ring */
  outline-offset: 2px;         /* small gap from the element */
}
```

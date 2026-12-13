# Color contrast and WCAG ratios

**Date:** 2026-12-13
**Topic:** Accessibility & visual design

## Concept

Contrast is the difference in brightness between text and its background. Low contrast looks "soft" and trendy in a mockup, but on a phone in sunlight, or for someone with low vision, the text simply disappears. WCAG gives us measurable targets so contrast isn't just a gut feeling.

WCAG compares the *relative luminance* of two colors and gives a ratio from 1:1 (identical) to 21:1 (black on white).

## The numbers to remember

| Level | Normal text | Large text (24px+, or 18.66px+ bold) |
|-------|-------------|--------------------------------------|
| AA    | 4.5:1       | 3:1                                  |
| AAA   | 7:1         | 4.5:1                                |

Non-text UI parts that people need to see, like input borders, focus rings, and icons, should reach at least **3:1** against what's next to them (WCAG 2.1, 1.4.11).

## Practical tips

- Check contrast while designing, not at handoff: Figma plugins or the WebAIM Contrast Checker take seconds.
- Light gray placeholder text is a classic failure. `#999` on white is only about 2.8:1.
- Don't rely on color alone for meaning (e.g. errors): add an icon or text too.
- Hover and disabled states need checking too, not just the default.

## Tiny example

```css
/* Fails AA for body text: ~2.8:1 */
.hint { color: #999999; background: #ffffff; }

/* Passes AA: ~4.6:1 */
.hint { color: #767676; background: #ffffff; }
```

`#767676` is a handy "lightest gray that still passes AA on white."

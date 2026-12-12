# Spacing and the 8-point grid

**Date:** 2026-12-12
**Topic:** UI/UX fundamentals & design-to-code

## Concept

Consistent spacing makes an interface feel calm and organized, even before anyone reads a word. When gaps are chosen at random, layouts look slightly "off" and developers end up guessing values. A spacing scale solves this: pick a base unit (usually 4px or 8px) and build every margin, padding, and gap from multiples of it.

The **8-point grid** is the most common version because 8 divides cleanly across most screen densities. A 4px "half step" covers tighter spots like the gap between an icon and its label.

## A simple scale

| Token      | Value | Typical use                              |
|------------|-------|------------------------------------------|
| `space-1`  | 4px   | Icon-to-label gap, small nudges          |
| `space-2`  | 8px   | Inside small elements (badges, chips)    |
| `space-3`  | 12px  | Padding in inputs and buttons            |
| `space-4`  | 16px  | Default card padding, gap between items  |
| `space-6`  | 24px  | Gap between groups, section padding      |
| `space-8`  | 32px  | Space between larger blocks              |
| `space-12` | 48px+ | Space between page sections              |

## Practical tips

1. **Inner spacing should be smaller than outer spacing.** If the padding inside a card is bigger than the gap between cards, the cards stop reading as separate groups.
2. **Space shows relationships.** The gap between a heading and its paragraph should be smaller than the gap between that paragraph and the next heading.
3. **Name spacing by role, not by pixels.** Tokens like `--space-card` or a scale step are easier to keep consistent than typing `17px` in a dozen places.
4. **Stick to the scale, even when it's tempting not to.** If 20px "looks right" but isn't on the scale, try 16px or 24px first — consistency usually matters more than a few pixels.

## Tiny example (CSS)

```css
:root {
  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-6: 24px;
}

.card {
  padding: var(--space-4);
  display: flex;
  flex-direction: column;
  gap: var(--space-2);       /* tight: title, price, details belong together */
}

.card + .card {
  margin-top: var(--space-6); /* looser: separate one card from the next */
}

.button-icon {
  margin-right: var(--space-1);
}
```

Quick check: look at a screen and note every gap. If you find many odd values (13px, 19px, 27px), the layout will benefit from snapping them to the scale.

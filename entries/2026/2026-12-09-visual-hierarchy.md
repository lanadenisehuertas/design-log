# Visual hierarchy basics

**Date:** 2026-12-09
**Topic:** UI/UX fundamentals

## Concept

Visual hierarchy is the order in which a viewer's eye moves through a design. If everything on a screen has the same weight, nothing stands out, and people have to work harder to figure out what matters or what to do next. We create hierarchy with size, weight, color, contrast, spacing, and position — and usually a combination of them.

A good rule of thumb: a user should be able to tell, within a couple of seconds, what the page is about and what the primary action is.

## Practical tips

1. **Design for one primary action per screen.** Make the main button the most prominent element, and style secondary actions as outlines or text links.
2. **Use fewer sizes, but with clear jumps.** Three or four type sizes (e.g., heading, subheading, body, caption) are usually enough. Small differences look like mistakes.
3. **Use weight and color, not just size.** A bold or darker label can outrank a larger but lighter one, which helps in tight layouts like tables and cards.
4. **Let whitespace group things.** Related elements placed close together read as one unit (Gestalt proximity), so spacing can guide the eye without adding more visual noise.

## Tiny example

A product card:

```
Macchiato Blend        ← 20px, bold      (title)
₱320                   ← 16px, semibold (price)
Whole bean · 250g      ← 13px, gray     (details)

[ Add to cart ]        ← filled button  (primary action)
  Save for later       ← text link      (secondary action)
```

The title and the button get the most emphasis; the details recede. Squint at the card — if you can still tell what it is and what to click, the hierarchy works.

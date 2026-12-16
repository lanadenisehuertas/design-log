# Touch target sizes and Fitts's law

**Date:** 2026-12-16
**Topic:** Interaction design & accessibility

## Concept

Fitts's law says the time it takes to hit a target depends on its distance and its size: bigger and closer targets are faster and easier to hit. On touch screens this matters even more, because a fingertip is much less precise than a mouse pointer. Tiny icons packed close together lead to mis-taps, frustration, and real accessibility problems for people with motor impairments.

The common guidelines:

- **Apple HIG:** at least 44 × 44 pt for tappable controls.
- **Material Design:** at least 48 × 48 dp, with about 8 dp between targets.
- **WCAG 2.2, 2.5.8 Target Size (Minimum), AA:** at least 24 × 24 CSS px, or enough spacing around smaller targets. 2.5.5 (Enhanced, AAA) asks for 44 × 44.

## Practical tips

- The *visible* icon can stay small; make the *hit area* bigger with padding.
- Put space between destructive and common actions (Delete shouldn't sit right next to Save).
- Place frequent actions where thumbs reach easily, near the bottom on mobile.
- In Figma, draw the 44 or 48 px hit area as a frame around the icon so devs see the real size.

## Tiny example

```css
/* 20px icon, 44px tap area */
.icon-button {
  display: inline-grid;
  place-items: center;
  min-width: 44px;
  min-height: 44px;
  padding: 12px;
}
```

The icon still looks light, but the button is easy to hit.

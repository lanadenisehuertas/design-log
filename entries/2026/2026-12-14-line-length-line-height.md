# Readable line length and line height

**Date:** 2026-12-14
**Topic:** Typography & readability

## Concept

Good type isn't only about picking a nice font. Two quieter settings decide whether a paragraph feels easy or tiring: how long each line is (the *measure*) and how much space sits between lines (*line height*). Lines that are too long make your eyes lose their place when jumping back to the start of the next line. Lines that are too short break up the rhythm and make you jump back too often.

## The numbers to remember

- **Line length:** about 45–75 characters per line for body text, with ~66 often called the sweet spot (Robert Bringhurst, *The Elements of Typographic Style*).
- **Line height:** around 1.4–1.6 for body text. WCAG 1.4.8 (AAA) asks for line spacing of at least 1.5 within paragraphs.
- Headings can go tighter (around 1.1–1.25) because they're short and large.

## Practical tips

- Use the `ch` unit to cap width by characters instead of guessing pixels.
- Set line height without a unit (`1.5`, not `24px`) so it scales with font size.
- On wide desktop layouts, don't let text stretch edge to edge. Center a narrow column or use a sidebar instead.
- In Figma, preview real paragraphs, not "Lorem ipsum" one-liners.

## Tiny example

```css
article p {
  max-width: 65ch;   /* roughly 65 characters per line */
  line-height: 1.5;  /* unitless, scales with font-size */
}

h1, h2 { line-height: 1.2; }
```

# Affordances and signifiers: making it obvious what can be clicked

*2026-12-28*

An affordance is what an element lets you do: a button can be pressed, a field can be typed in, a slider can be dragged. A signifier is the visual cue that tells people that action is possible. Don Norman made this distinction popular, and it explains a lot of "why didn't anyone click that?" moments. The action can exist, but if nothing signals it, users won't find it.

## What I learned

Flat design removed many old cues like bevels and shadows, so interfaces now lean on other signifiers: color, underlines, icons, cursor changes, and placement. When a clickable card looks exactly like a static one, or plain text is secretly a link, people miss it. The opposite also hurts: styling static text like a button makes users click things that do nothing.

## Practical tips

- Give interactive elements a consistent look across the product, so one link style and one button style.
- Underline links inside body text instead of relying on color alone.
- Add hover and pressed states, and use `cursor: pointer` on clickable elements that aren't native links or buttons.
- Use a chevron or arrow on rows and cards that navigate somewhere.
- Don't make decorative text look interactive.

## Tiny example

```css
/* A clickable card that signals it's clickable */
.card-link {
  cursor: pointer;
  transition: box-shadow 0.15s, transform 0.15s;
}
.card-link:hover {
  box-shadow: 0 4px 12px rgb(0 0 0 / 0.12);
  transform: translateY(-2px);
}
```

My check: if I squint at a screen, can I still tell what's interactive and what isn't?

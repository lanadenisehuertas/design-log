# Jakob's Law: lean on patterns people already know

*2026-12-29*

Jakob's Law, named after Jakob Nielsen, says users spend most of their time on other sites, so they expect yours to work the same way as the ones they already know. Every familiar pattern I reuse is something people don't have to learn again, and every pattern I reinvent costs them a bit of attention.

## What I learned

This doesn't mean every design has to look the same. It means the *mental model* should feel familiar: the logo goes home, the cart sits top right, search looks like a field with a magnifying glass, and swiping a card or pulling to refresh does what it does everywhere else. I can be creative with visuals, type, and motion, and still keep the interaction conventions people rely on.

## Practical tips

- Before designing a component, check how three or four popular apps handle it, then break the convention only if I have a real reason.
- Keep standard placements for navigation, search, cart, and account menus.
- If I do change a familiar pattern, change it gradually or offer a short hint, so people aren't lost.
- Use native controls (`<select>`, `<input type="date">`) when a custom one adds nothing.

## Tiny example

```html
<!-- Familiar: the logo is a link back home -->
<a href="/" aria-label="Home">
  <img src="/logo.svg" alt="Studio Lana logo" />
</a>
```

A static logo that doesn't link home breaks an expectation almost everyone has, even if nobody ever wrote it down.

# Reduced motion: animation that respects people's settings

*2027-01-01*

Some people feel dizzy or sick when things slide, zoom, or spin on screen. Phones and computers have a setting for this, usually called "Reduce motion", and the browser shares it with a website through a CSS media query named `prefers-reduced-motion`. A site only responds to it if someone writes the styles for it.

## What I learned

Reduced motion doesn't have to mean no animation at all. The bigger problem is movement: parallax, large slides, zooms, and anything that loops. A short fade or a color change can usually stay, and it still tells people that something happened. WCAG covers this in two places: 2.2.2 (Level A) asks for a way to pause, stop, or hide movement that starts on its own, lasts more than five seconds, and sits alongside other content. 2.3.3 (Level AAA) says motion triggered by an interaction can be turned off unless it's essential.

## Practical tips

- Write the still version first, then add movement inside `prefers-reduced-motion: no-preference`.
- Swap a slide or zoom for a quick fade instead of removing the feedback completely.
- Put a visible pause button on autoplaying carousels and background videos, because not everyone knows the system setting exists.
- Check JavaScript animations too. A CSS media query won't stop a script from moving things, so read the setting with `matchMedia`.
- Test it without changing the whole computer: Chrome DevTools can emulate the setting in the Rendering tab.

## Tiny example

```css
/* Everyone gets the fade */
.toast {
  animation: fade-in 0.2s ease-out;
}

/* Only people who haven't asked for less motion get the slide */
@media (prefers-reduced-motion: no-preference) {
  .toast {
    animation: fade-in 0.2s ease-out, slide-up 0.2s ease-out;
  }
}

@keyframes fade-in {
  from { opacity: 0; }
}
@keyframes slide-up {
  from { transform: translateY(16px); }
}
```

A good question to ask of any animation: if the movement were gone, would people still understand what just happened?

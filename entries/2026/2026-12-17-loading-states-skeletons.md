# Loading states and skeleton screens

*2026-12-17*

Nothing makes an app feel slower than a blank screen or a lonely spinner. How we show "loading" changes how long the wait *feels*, even when the real time is the same.

## What I learned

- **Under ~1 second:** show nothing extra. A flash of a loader is more distracting than the tiny delay.
- **About 1–10 seconds:** use a **skeleton screen**, gray placeholder blocks shaped like the real content (avatar circle, title bar, two text lines). It tells users *what* is coming and where it will appear, so the layout doesn't jump when data arrives.
- **Over ~10 seconds:** show real progress (a percentage or steps) and let people cancel or keep doing something else.

## Practical tips

- Match the skeleton to the final layout's size so nothing shifts (this also helps Cumulative Layout Shift).
- Keep the shimmer subtle and respect `prefers-reduced-motion`.
- Skeletons are for content. For a button action, put a small spinner *inside* the button and disable it to stop double-submits.
- Don't fake it forever: if loading fails, swap the skeleton for a clear error with a retry button.

## Tiny example

```css
.skeleton {
  background: linear-gradient(90deg, #eee 25%, #f5f5f5 50%, #eee 75%);
  background-size: 200% 100%;
  animation: shimmer 1.2s infinite;
  border-radius: 4px;
}
@keyframes shimmer { to { background-position: -200% 0; } }
@media (prefers-reduced-motion: reduce) { .skeleton { animation: none; } }
```

`<div class="skeleton" style="height:16px;width:60%"></div>` gives a placeholder title line.

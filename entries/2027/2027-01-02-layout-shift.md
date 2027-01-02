# Layout shift: keeping the page still while it loads

*2027-01-02*

Layout shift is when content jumps because something above it loaded late. You start reading a paragraph and an image pushes it down, or you go to tap a link and a banner takes its place. Google measures this with Cumulative Layout Shift (CLS), one of the Core Web Vitals, and a score of 0.1 or less counts as good.

## What I learned

Most shifts come from the browser not knowing how much space to save. An image without dimensions takes up no height until its file starts arriving, then everything below it moves. Adding `width` and `height` attributes fixes this even on responsive pages, because the browser uses them to work out the aspect ratio before the image loads. Shifts right after a tap or key press (within 500 milliseconds) aren't counted in CLS, since people expect the page to change when they do something.

## Practical tips

- Put `width` and `height` on every image and video, using the real proportions of the file.
- Reserve space for embeds, ads, and anything else that loads later with `aspect-ratio` or `min-height`.
- Make a skeleton the same size as the content that replaces it, or the swap becomes its own shift.
- Show late banners and notices as an overlay, or keep a slot for them, instead of pushing the page down.
- Move things with `transform` instead of `top` or `height`, because transforms don't push other elements around.
- Pick a fallback font close in size to the web font, so text doesn't rewrap when the web font arrives.

## Tiny example

```html
<!-- The attributes give the browser a 3:2 ratio to reserve -->
<img src="/poster.jpg" width="1200" height="800" alt="Event poster with the date and venue" />
```

```css
/* The image still scales down, and its space is saved from the start */
img {
  max-width: 100%;
  height: auto;
}
```

To check a page, load it on a slow connection and watch one line of text. Does it stay where it started?

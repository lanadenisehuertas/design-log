# Progressive disclosure: showing the right amount at the right time

*2026-12-20*

When a screen shows every option at once, people have to scan past things they don't need yet. Progressive disclosure keeps the essentials visible and tucks advanced or rarely used details behind a clear control, like "Advanced settings" or "Show more." It makes an interface feel lighter without removing any capability.

## What I learned

The key is deciding what belongs on the first layer. Features most people use most of the time stay visible, while settings that only a few users need, or that only matter in certain cases, move to a second layer. The control that reveals more has to be obvious and say what it opens, otherwise people won't know the option exists. It's also worth remembering the state, so a section someone expanded stays expanded when they come back.

## Practical tips

- Keep one or two levels at most; hiding things three layers deep makes features hard to find.
- Label the toggle by what it reveals, like "Add delivery instructions," not a vague "More."
- Use conditional fields: only ask for a company name after the user picks "Business account."
- Make sure the toggle works with a keyboard and uses `aria-expanded` so screen readers announce whether it is open.

## Tiny example

```html
<button aria-expanded="false" aria-controls="advanced">
  Show advanced filters
</button>
<div id="advanced" hidden>
  <!-- price range, brand, delivery options -->
</div>
```

Start with what most people need, and let the rest be one clear click away.

# Law of Proximity: grouping related elements with space

*2026-12-23*

The Law of Proximity is a Gestalt principle that says elements placed close together are perceived as related, while elements spaced farther apart feel separate. Even without borders, dividers, or background boxes, whitespace alone tells users which labels, inputs, and actions belong together.

## What I learned

When everything on a screen has equal spacing, the eye has to work harder to figure out the structure. In forms especially, putting a label halfway between two inputs makes it ambiguous which field it belongs to. Tighter inner spacing and wider outer spacing create clear visual groups with less clutter than adding extra lines or cards.

## Practical tips

- Pair each form label closely with its input (for example, `4px–8px`), and use a noticeably larger gap (`16px–24px`) before the next field.
- Keep related actions—like a primary button and its secondary cancel link—closer to each other than to unrelated controls.
- Use spacing before reaching for horizontal rules or borders; fewer lines make dense screens feel calmer.
- In card layouts, give the card's internal padding and element gaps tighter values than the gap between separate cards.

## Tiny example

```css
.field {
  display: flex;
  flex-direction: column;
  gap: 6px; /* label stays tightly paired with its input */
}

.form {
  display: flex;
  flex-direction: column;
  gap: 20px; /* clear separation between fields */
}
```

Good spacing lets layout communicate relationships before the user reads a single divider.

# Designing helpful empty states

*2026-12-18*

A blank page with "No data" leaves users wondering if something broke or if they missed a step. Good empty states turn a dead end into a clear next move.

## What I learned

Empty states usually show up in three moments:
- **First-time use:** the user hasn't created anything yet (an empty project list or dashboard).
- **Cleared state:** they finished everything (inbox zero, all tasks done).
- **No results:** a search or filter matched nothing.

Each moment needs a different tone. First-time screens should teach and invite action; cleared states can feel light and rewarding; no-result screens should help the user recover quickly.

## Practical tips

- Explain *why* it's empty in one short sentence, then give one clear primary action (like "Create your first project" or "Reset filters").
- Avoid generic copy like "No items found." Be specific to what belongs there.
- Keep visuals simple: a subtle icon or small illustration adds warmth, while a huge banner can feel loud on repeat visits.
- For search empty states, show the active query or filters so users can adjust them without starting over.

## Tiny example

```html
<section class="empty-state" aria-live="polite">
  <h3>No projects yet</h3>
  <p>Start a project to organize your design files and notes in one place.</p>
  <button type="button">New project</button>
</section>
```

Pairing a short heading, one line of context, and a single button keeps the screen calm and actionable.

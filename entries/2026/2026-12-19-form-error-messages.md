# Writing clear form error messages

*2026-12-19*

A vague "Invalid input" banner forces users to guess what went wrong. Clear inline error messages lower friction and help people recover without losing their place.

## What I learned

Good error states answer two questions right where the mistake happened: *what* failed and *how* to fix it. Timing matters too—showing an error while someone is still typing feels impatient, so validating on blur (when they leave the field) or on submit usually feels calmer. Once an error is visible, clearing it as soon as the input becomes valid gives reassuring feedback.

## Practical tips

- Place the message right below the field instead of only in a top summary, so users don't have to hunt for the problem.
- Never rely on a red border alone—pair color with an icon or clear text so colorblind users still notice it.
- Be specific and polite: say "Password must be at least 8 characters" instead of "Invalid password."
- Connect the error text to the input with `aria-describedby` and mark the field `aria-invalid="true"` for screen readers.

## Tiny example

```html
<label for="email">Email</label>
<input id="email" type="email" aria-invalid="true" aria-describedby="email-error" />
<p id="email-error" class="error-text" role="alert">
  Enter a valid email address, like name@example.com.
</p>
```

Specific copy, visible placement, and proper ARIA attributes turn a frustrating form error into a quick fix.

# Portable HTML Authoring

Use this reference when the runtime has no dedicated HTML-slide skill or presentation framework.

## Start from the bundled template

1. Copy `assets/reporting-deck-template.html` into the user's output directory and give the copy a descriptive name.
2. Keep it as one standalone HTML file unless the user requests a multi-file project.
3. Replace the two example `.slide` elements with the approved cover and the remaining presentation pages.
4. Keep each page inside one `<section class="slide" data-section="…">`.
5. Put presenter-only material inside that slide's `<aside class="notes">`.

Do not edit the bundled source template in place for a user project.

## Adapt the visual system

Change the variables at the top of the file rather than scattering colors and fonts across page-specific CSS:

- `--paper`, `--surface`: background and quiet surfaces;
- `--ink`, `--muted`: primary and secondary text;
- `--accent`, `--accent-soft`: restrained emphasis;
- `--font`: system-font fallback stack.

Preserve `--slide-w: 1600`, `--slide-h: 900`, the stage-scaling logic, and the toolbar outside the slide stage. Add layouts with normal grid or flex flow. Reserve absolute positioning for decorative elements.

## Keep the file portable

- Do not require network fonts, CDNs, npm packages, or remote JavaScript.
- Prefer CSS shapes, gradients, and inline SVG for simple decoration.
- Embed only small, necessary assets as data URLs; otherwise keep assets beside the HTML and use relative paths.
- Use semantic text in HTML. Do not turn audience-facing copy into screenshots merely to avoid layout work.
- Keep keyboard navigation, overview, notes, fullscreen, page count, and print rules working after customization.

## Preview and QA fallbacks

If browser rendering or screenshots are available, render and inspect the cover before asking for approval, then run the complete dual-view QA gate after authoring.

If rendering tools are unavailable:

1. create a cover-only HTML preview from the same template;
2. give the user the file and ask them to open it for visual confirmation;
3. do not build the remaining slides until the user explicitly confirms;
4. after the full deck is built, run available structural checks for slide count, required controls, empty titles, missing notes, external URLs, and malformed markup;
5. state clearly that visual rendering was not available and request a final user-side visual check.

Never label a page `PASS` for visual QA unless it was actually rendered and inspected after the latest HTML/CSS change.

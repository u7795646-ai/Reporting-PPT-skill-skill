# HTML Deck Visual QA

Use this procedure only after the complete HTML deck is feature-complete.

## Required outputs

Create two complete render sets:

1. `clean/`: every slide at 1920×1080 with audience controls hidden.
2. `interactive/`: every slide at a second realistic browser viewport, with navigation, notes, overview, and fullscreen controls visible.

Use a fresh output directory after any HTML or CSS change. Never approve a deck using stale screenshots.

## Inspect every slide individually

Open each image at full size and check in this order:

1. **Top zone:** brand, eyebrow, page title, section marker, and directory navigation.
2. **Primary content:** display metrics, diagrams, charts, images, and dominant cards.
3. **Secondary content:** labels, units, descriptions, sources, and callouts.
4. **Bottom zone:** footer, progress indicator, disclaimer, and interactive controls.
5. **Edges:** confirm nothing is clipped or placed outside the stage.

Do not approve based only on a contact sheet or browser glance.

## Collision tests

A slide fails when any of these occur:

- visible glyphs enter another label or text box;
- a card border crosses text belonging to another region;
- a banner or footer covers body copy;
- controls cover any audience-facing content;
- a title wraps into the primary content region;
- content depends on z-index to hide an underlying collision;
- text is technically inside its box but visibly touches an edge;
- content is clipped, obscured, or unreadable at either viewport.

Nested elements inside their own card are expected to intersect the card's bounds. Do not treat containment as an overlap. Evaluate collisions between independent sibling regions.

## Safe-area rules

- Reserve at least 24px between sibling blocks.
- Reserve at least 32px between large display text and labels, units, badges, or card edges.
- Reserve at least 48px between the slide title zone and the first content region.
- Reserve at least 88px at the bottom when controls overlay the stage.
- Prefer normal grid/flex layout for primary regions. Use absolute positioning only for decorative elements and fixed chrome.

## QA ledger

Record every slide:

```text
01 clean PASS | interactive PASS
02 clean FAIL: metric overlaps label | fixed | rerendered | PASS
03 clean PASS | interactive FAIL: controls cover callout | fixed | rerendered | PASS
```

The final ledger must contain one clean PASS and one interactive PASS for every slide. If one slide fails, fix it and rerender the complete deck before delivery.

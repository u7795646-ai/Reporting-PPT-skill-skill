# Presentation Workflow QA

## First-slide gate

- Only one slide was produced.
- Canvas is exactly 16:9.
- The cover contains no unsupported claims.
- The user was asked to confirm or revise.

## Full HTML

- The first slide matches the approved preview.
- Every formal slide shows the current section when the deck has multiple sections.
- Visible copy is concise and audience-facing.
- Speaker notes preserve the user's intended talk track.
- Every slide has been rendered at 1920×1080 in clean audience mode.
- Every slide has been rendered at a second browser viewport with interactive controls visible.
- Every rendered slide was opened and checked individually at full size; a montage was not used as the sole review.
- The reviewer checked title/eyebrow, metric/label, sibling card, card/banner, footer/content, and control/content collisions.
- Controls are outside the stage or an 88px bottom safe area is reserved.
- Independent sibling regions have at least 24px separation; large display text and secondary labels have at least 32px separation.
- No clipping, overflow, overlap, awkward wrapping, hidden text, tiny text, accidental empty lower half, or weak contrast remains.
- A per-slide QA ledger records a pass for both clean and interactive views.
- All renders were regenerated after the latest HTML edit.
- External claims are sourced; sensitive content has a disclaimer where appropriate.

## PowerPoint

- The user explicitly requested PPT/PPTX.
- Page size is standard 16:9.
- Embedded slide images use aspect-preserving `contain`.
- Page count and order match the HTML deck.
- Speaker notes and source blocks are present.
- Every slide has been rendered from the final PPTX.
- Overflow tests pass.
- Representative PPT renders were compared with the corresponding HTML renders.
- The delivery states whether elements are native/editable or flattened.

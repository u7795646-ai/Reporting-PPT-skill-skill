---
name: reporting-ppt-skill
description: Use when a user provides a speech, talk track, briefing, report, or presentation manuscript and wants it turned into an HTML slide deck, keynote-style presentation, investor deck, or optional PowerPoint/PPTX.
---

# Reporting PPT Skill

## Overview

Turn a speech into a restrained, polished presentation for everyday reporting and display. Preserve the speaker's argument while reducing visible copy, favor calm and elegant styling over spectacle, and never skip the first-slide checkpoint.

## Portability Contract

This skill is self-contained. Optional presentation or HTML-authoring skills may improve execution, but their absence must never block HTML creation.

- If a dedicated HTML-slide skill is available, use it where helpful. Otherwise copy and customize the bundled `assets/reporting-deck-template.html`; read [references/portable-authoring.md](references/portable-authoring.md) before authoring.
- If browser rendering or screenshot tools are available, use them for the first-slide preview and final QA. Otherwise create the first slide as HTML, clearly state that it is the preview artifact, and ask the user to open or inspect it before confirmation.
- If the user requests PPTX, first detect the platform's available presentation, office, or document-conversion tools. Use the best available route; do not assume Codex-only tool names exist.
- Never ask the user to install `html-ppt`, `presentations:Presentations`, or `@oai/artifact-tool` merely to start this workflow.
- If no viable PPTX writer or converter exists after capability detection, keep the verified HTML as the completed primary artifact and explain the PPTX limitation only when the user requests conversion.

## Workflow Contract

Follow this order exactly:

1. Receive and analyze the speech.
2. Recommend audience, duration, aspect ratio, narrative, and visual direction from available context.
3. Produce **only the first-slide image**.
4. Ask the user to confirm or revise that image.
5. Repeat step 3 until the user explicitly confirms.
6. Build and verify the complete HTML deck.
7. Deliver the HTML, then ask whether PPT conversion is needed.
8. If requested, convert to PPTX and verify every page.

Do not generate the complete HTML before the first-slide design is confirmed. Do not create PPTX before the user asks for it.

## Stage Requirements

### 1. Analyze the speech

- Identify the audience outcome and one central takeaway.
- Convert the manuscript into a cumulative narrative, not a transcript dump.
- Target the requested duration. For a 10-minute talk, normally use 7–10 formal slides plus an optional source appendix.
- Separate visible content from speaker notes.
- Browse and verify recent, niche, financial, legal, medical, market, company, product, or statistical claims before using them.
- Prefer authoritative or primary sources. Record material corrections to the user's draft.

### 2. Create the first-slide preview

- Use a fixed 16:9 canvas.
- Render a PNG at an exact 16:9 resolution such as 1600×900 or 1920×1080.
- Show only audience-facing information.
- Establish typography, palette, spacing, graphic language, and density for the entire deck.
- Default to an understated, airy visual direction suitable for routine reports: light or softly tinted backgrounds, low-saturation colors, disciplined typography, generous whitespace, restrained decoration, and clear hierarchy. Avoid loud gradients, excessive glow, ornamental clutter, and exaggerated visual effects unless the user explicitly requests them.
- Avoid placing unverified claims on the cover.
- Deliver the preview image and ask for confirmation or concrete changes.

### 3. Build the complete HTML

- When no stronger local slide framework is available, start from `assets/reporting-deck-template.html` rather than inventing a new runtime. Copy it into the output directory; never modify the bundled source for a user project.
- Apply the confirmed visual system consistently.
- Keep the confirmed calm, elegant character across all pages; variation should come from composition and information hierarchy rather than increasingly dramatic decoration.
- Use 16:9 slides independent of browser viewport; letterbox when the window is not 16:9.
- Show a progress directory or section indicator on every formal slide when the talk has multiple sections.
- Use claim-style slide titles and vary silhouettes without creating a dense app-like dashboard.
- Keep important content visually balanced; do not leave the lower half empty without a deliberate composition.
- Put presenter-only text in `<aside class="notes">`.
- Include source and disclaimer information when external claims or investment content are present.
- Support keyboard navigation, fullscreen, overview, notes, and presenter view.
- Keep interactive controls outside the 16:9 slide stage. If controls must overlay the stage, reserve a bottom safe area of at least 88 CSS pixels and prevent slide content from entering it.
- Produce a portable, self-contained result whenever practical: inline required CSS/JavaScript, avoid platform-specific imports, avoid network-only fonts, and provide robust system-font fallbacks.

### 4. Run the mandatory final HTML QA gate

Complete the HTML first, then perform a separate QA pass before delivery:

1. Freeze the complete deck and count all slides.
2. Render **every slide**, not a sample, at 1920×1080 in clean audience mode.
3. Render **every slide again** in the interactive browser view at a second viewport such as 1440×900, with navigation controls visible.
4. Open and inspect each rendered page at full size. A montage may help compare rhythm, but never substitutes for individual inspection.
5. Check all visible text, charts, cards, decorative graphics, footers, progress indicators, and controls against the collision checklist below.
6. Record a per-slide QA ledger: `slide number → pass` or `slide number → issue → fix`.
7. Fix every issue, then restart rendering from step 2. Do not reuse screenshots created before the latest HTML change.
8. Deliver only when the latest QA ledger shows every slide passed in both views.

Treat this final pass as an independent reread and visual review of the generated result, not merely a code check. Verify wording, hierarchy, consistency, legibility, navigation, and layout under the available runtime. Use standards-based HTML/CSS, system-font fallbacks, and fixed-stage scaling to maximize reliable rendering across browsers, platforms, and AI runtimes; never claim universal pixel identity when fonts or browser engines differ.

**Collision checklist — zero tolerance:**

- title against eyebrow, section label, or top navigation;
- large metric against its label, badge, unit, or card edge;
- sibling cards against each other;
- card copy against banners, footers, or progress bars;
- bottom callouts against navigation controls;
- fixed or absolute elements against flowing content;
- wrapped titles that enter another region;
- clipped text, hidden text, or content outside the 16:9 stage.

Maintain visible separation between independent regions. Use at least 24 CSS pixels between sibling content blocks and at least 32 CSS pixels between large display text and secondary labels.

Read and follow [references/html-visual-qa.md](references/html-visual-qa.md) for the full inspection procedure. The QA pass is a blocking approval gate, not optional polish.

If the platform cannot render or screenshot HTML, follow the fallback in [references/portable-authoring.md](references/portable-authoring.md). Run structural checks, disclose that visual QA was unavailable, and require user-side visual confirmation; never fabricate a rendered PASS ledger.

### 5. Convert to PowerPoint

- Detect available conversion capabilities before choosing an implementation. Prefer, in order: a native presentation/PPTX tool; an installed PPTX library; an office-suite conversion path; or a 16:9 image-based PPTX assembled with an available library.
- Do not refer to unavailable tools as required dependencies. Do not promise editable native objects when the selected route produces flattened slide images.
- Use standard widescreen 16:9.
- Preserve aspect ratio with **contain**, never forced fill.
- If converting through rendered slide images, disclose that slide content is flattened while speaker notes remain available.
- Include presenter notes and `[Sources]` blocks.
- Render every PPTX slide, run overflow checks, and compare representative PPT renders against the HTML renders.
- A correct conversion must satisfy:
  - identical 16:9 aspect ratio;
  - no crop, stretch, or unexpected letterbox;
  - matching page count and order;
  - matching visual scale and margins;
  - no overflow.

## Approval Gates

| Current state | Allowed next action |
|---|---|
| Speech received | Analyze and create first-slide preview |
| Preview rejected or revised | Update preview only |
| Preview explicitly confirmed | Build complete HTML |
| HTML delivered | Ask whether PPTX is needed |
| PPTX requested | Convert and verify |

## Common Failures

| Failure | Required response |
|---|---|
| Full deck generated before preview confirmation | Stop and return to the first-slide checkpoint |
| Speech copied onto slides | Reduce visible copy and move talk track into notes |
| Time-sensitive facts used without verification | Verify before authoring; mark unsupported claims for removal |
| Pages look empty | Increase meaningful visual hierarchy, evidence, or scale; do not add filler prose |
| HTML changes shape with browser viewport | Enforce a fixed 16:9 stage |
| Large text overlaps labels or card boundaries | Reduce the display type or reposition labels; preserve at least 32px separation |
| Cards, banners, or footers overlap | Rebuild the vertical layout; do not patch with z-index alone |
| Bottom navigation covers slide content | Move controls outside the stage or reserve an 88px bottom safe area |
| Only a montage was reviewed | Inspect every rendered slide individually at full size |
| HTML changed after screenshots were created | Discard stale renders and rerun the full QA gate |
| PPT looks stretched or cropped | Confirm both dimensions, switch image fitting to `contain`, rebuild, and re-render |
| PPT claimed editable but uses full-slide images | Disclose flattening or rebuild with native PowerPoint objects |
| Optional helper skill or Codex-specific tool is missing | Continue with standalone HTML; detect a local PPTX route only if conversion is requested |

## Completion Standard

Do not claim completion until the current stage's artifact has been rendered and inspected. At the end of the workflow, the user must have:

- a confirmed visual direction;
- a verified HTML deck with a per-slide QA ledger covering clean and interactive views;
- a verified PPTX only if requested;
- clear disclosure of corrections, sources, and editability limits.

For the detailed QA checklist, read [references/qa-checklist.md](references/qa-checklist.md).

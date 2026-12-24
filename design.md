Cobalt Systems Modernism

Design direction

A strict two-colour graphic system combining Swiss information design, brutalist scale contrast, technical editorial imagery, and optical line experiments. The work should feel engineered rather than decorated: one dominant idea, a visible grid, controlled repetition, and large areas of deliberate empty space.

This document is the source of truth for image generation and manual composition. When a prompt conflicts with these rules, these rules win unless the prompt explicitly declares an exception.

Sections 1–13 govern static graphics output and are unchanged by the addition below — existing prompts, references, and tooling that cite them by number (`product.md`, `image-prompts.md`) stay valid. §14 onward extends the same two-ink, flat-reproduction, Swiss-hierarchy discipline to the system's second surface: the live, interactive UI this design language also ships as (the Brutal UX / Cobalt Systems site). Graphics and UI share one visual law; they differ only where the medium forces it — screen pixels instead of print units, a monospace type family instead of a grotesk one, and a narrow, functional exception to the two-colour rule for things a static poster never has to do (signal a link, an alert, a disabled control).

────────

1. Style invariants

Every output must preserve all seven invariants:

1. Two-colour system: cobalt blue and warm white only.
2. One dominant subject: a single object, structure, letterform, or typographic phrase controls the composition.
3. Hard geometry: rectangular modules, straight rules, stepped contours, parallel lines, or an isometric grid.
4. Swiss hierarchy: clear scale contrast between display type, labels, metadata, and empty space.
5. Flat reproduction: no naturalistic light, glossy 3D rendering, cinematic atmosphere, or photographic colour.
6. Controlled texture: texture describes form or transition; it is never an all-over distressed filter.
7. Disciplined density: choose either a sparse study or a dense technical poster. Do not average the two.

If an image breaks two or more invariants, it is outside the system even if it is blue and white.

These seven invariants are written for static graphics and are binding as written for that surface. §14 carries all seven into the interactive UI, with one declared exception to invariant 1 (functional signal color — see §15) that a still image never needs and a working interface cannot do without.

────────

2. Locked design tokens

Colour

|Token        |Value    |Use                                                        |
|-------------|---------|-----------------------------------------------------------|
|`ink-cobalt` |`#1233C7`|All type, rules, fills, illustration, patterns, and borders|
|`paper-white`|`#F7F6F1`|Ground, knockout type, negative space                      |

• Use these as two physical inks, not as a conventional digital palette.
• Lighter blue values may appear only as cobalt broken into dots, lines, or dither against the paper—not as added grey, lavender, cyan, or gradient colours.
• Either colour may be the ground. Aim for a clear dominant ground rather than a 50/50 split.
• Do not add black, grey, beige, accent colours, shadows, or coloured highlights.

Grid and spacing

• Base unit: u.
• Outer margin: 4u minimum.
• Major grid: 6 columns for a single poster; 12 columns for a spread or pair.
• Gutters: 1u.
• Major elements align to grid edges. Small registration marks may sit on half-units.
• Preserve 25–45% negative space in Optical Line Study mode and 12–25% in Technical Poster mode.
• Use one primary alignment axis and no more than one deliberate grid break.

Line and border

• Fine rule: 0.25u.
• Standard rule: 0.5u.
• Heavy rule/frame: 1u.
• Parallel-line fields use one angle per field, normally 45° or isometric 30°/150°.
• A repeated line system must keep constant stroke width and spacing.
• No rounded corners, brush lines, hand-drawn wobble, or ornamental flourishes.

Typography

• Typeface class: neutral grotesk or condensed utilitarian sans serif.
• Preferred digital choices: Helvetica Neue, Neue Haas Grotesk, Univers, Arial Narrow, or a metrically similar sans serif.
• Display type: uppercase, bold or black, tightly set.
• Secondary labels: uppercase, medium or bold.
• Metadata: uppercase, regular or medium, compact and functional.
• Use only two weights in one composition.
• Display type may be filled, outlined, repeated, offset, stretched vertically, or stepped—but apply only one transformation system per composition.
• Outlined text uses a single cobalt stroke with a white interior; never use bevels, drop shadows, glow, or chrome effects.
• For AI-generated imagery, keep literal text to a short title plus simple numerals. Add complex copy during layout rather than asking the image model to typeset it.

────────

3. Composition modes

This section governs Graphics Mode only — static image generation and manual composition. For the interactive UI implementation of this system, skip to §14.

Select exactly one mode before generating. Both modes share the invariants and tokens above.

Mode A — Technical Poster

Use for systems, cities, architecture, machines, anatomy, networks, maps, and speculative technology.

• Format: one vertical poster by default, approximately 2:3 or 3:5.
• Subject occupies 45–70% of the canvas.
• Depict the subject as a cobalt screenprint, dithered cutout, technical diagram, or isometric construction.
• Pair the hero subject with restrained interface-like information: title, index number, 3–6 metadata labels, fine rules, a small map, barcode-like mark, or registration crosses.
• Use strong hierarchy: one oversized title or number, one hero image, and small supporting data.
• Texture may include halftone, ordered dither, fine screentone, or a single fade built from dot density.
• Keep texture localized to the subject or one transition area.
• A two-poster pair is an optional output format, not a required motif. When used, the posters must behave as siblings: one organic/mechanical subject and one architectural/system subject, with matching margins and type hierarchy.

Mode B — Optical Line Study

Use for abstract marks, letterforms, motion, rhythm, dimensional illusions, and identity experiments.

• Format: one vertical panel or a controlled two-panel study.
• Use one large motif: a letter, stepped contour, rectangular void, stripe field, or extruded word.
• Subject occupies 55–85% of the active panel.
• Choose one operation only: repeat, offset, extrude, crop, warp, outline, or dissolve.
• Typography becomes image; supporting labels are normally omitted.
• Texture is minimal. A dither fade may appear in one object, but halftone, metadata, barcodes, and isometric scenery stay out.
• Preserve broad uninterrupted cobalt or paper fields.

Mode separation rule

Do not place a dense isometric city, a warped display word, a full stripe field, and extensive metadata in the same composition. If a crossover is needed, one mode supplies 80% of the visual language and the other contributes one secondary device only.

────────

4. Texture grammar

Use no more than two texture families in Technical Poster mode and no more than one in Optical Line Study mode.

Allowed:

• Ordered pixel dither
• Coarse or fine halftone dots
• Parallel-line screentone
• One-directional line extrusion
• Subtle paper grain visible mainly in the white ground
• Hard-edged pixel breakup at a localized boundary

Avoid:

• Generic grunge overlays
• Random film noise across the whole canvas
• Multidirectional glitch effects
• RGB splitting, neon glow, lens effects, or chromatic aberration
• Soft airbrush shading without a dot or line structure
• Simultaneous dither, halftone, pixel sorting, scanlines, and distressed ink

Texture must have a job: show depth, create a fade, imply reproduction, or connect repeated forms.

────────

5. Image and spatial treatment

• Use orthographic or shallow isometric construction; avoid wide-angle perspective.
• Depth comes from overlap, scale, negative space, line density, and solid/knockout contrast.
• Forms should remain legible as silhouettes before texture is added.
• Crop boldly but do not crowd every edge.
• Keep one focal region sharp and high contrast.
• No realistic cast shadows. If separation is needed, use an offset cobalt repeat, knockout edge, or denser screen pattern.
• Human or organic subjects should be rendered as technical scans, diagrammatic cutaways, or screenprinted forms—not polished photography.

────────

6. Reference roles

The reference set is not a menu of effects. Each image teaches a specific rule:

|Reference                                  |Primary lesson                                                                                        |
|-------------------------------------------|------------------------------------------------------------------------------------------------------|
|`Système et cybernétique urbaine.png`      |Technical Poster hierarchy: large title/number, hero system image, micro-data, strict vertical grid   |
|`8BD7AB77-AC8D-4AB1-8567-02FEC72B13EA.jpeg`|A single geometric object can carry a controlled dither fade; stripe fields remain separate and simple|
|`6DB40D69-C73E-469D-B0A1-11179310CB85.jpeg`|One-line contour and one-directional typographic extrusion                                            |
|`12FE95F2-6EDF-4AB8-ADE5-60334562CB16.jpeg`|Outline repetition versus one centered tonal object; large quiet fields                               |
|`C77BCC14-EDFF-4449-A639-7D1327005D01.jpeg`|Repetition and line removal as primary operations, not decoration                                     |
|`0CF49828-05BF-4FA5-A1AA-4A2C3BE326CF.png` |Modular stepped geometry, controlled frame weight, and positive/negative reversal                     |

Reference priority when resolving ambiguity:

1. Palette and restraint from the full set
2. Composition mode rules in this document
3. Subject-specific treatment from the closest reference
4. Decorative texture last

────────

7. Master prompt blocks

A. Compact token block

```text
cobalt systems modernism, strict two-ink cobalt blue #1233C7 and warm paper white #F7F6F1, Swiss information hierarchy, brutalist scale contrast, one dominant subject, visible modular grid, hard-edged rectangular geometry, utilitarian grotesk typography, flat screenprint reproduction, structured negative space, precise alignment, controlled repetition, no additional colours
```

Append one mode block:

```text
TECHNICAL POSTER: vertical 2:3 composition, one large diagrammatic or shallow-isometric hero subject, oversized title or index number, restrained micro-labels and technical data, localized ordered dither and halftone, fine registration rules, 12–25% negative space
```

```text
OPTICAL LINE STUDY: vertical panel, one oversized letterform or geometric motif, one transformation operation only, constant-width parallel lines or stepped outline repetition, broad uninterrupted colour fields, minimal texture, 25–45% negative space
```

B. Natural-language master block

```text
Create a rigorously structured two-ink graphic composition using only cobalt blue (#1233C7) and warm paper white (#F7F6F1). Build the layout on a visible Swiss modular grid with precise alignment, hard rectangular geometry, strong scale contrast, and generous intentional negative space. Give the composition one unmistakable dominant subject and one visual operation. Use neutral utilitarian grotesk typography in uppercase, limited to two weights. Treat the artwork as a flat screenprint: create depth only through overlap, knockout shapes, ordered dither, halftone, or constant-width parallel lines. Keep texture localized and functional. Do not introduce naturalistic lighting, extra colours, soft 3D rendering, decorative clutter, or unrelated effects.
```

C. Negative block

```text
no black, no grey ink, no cyan, no purple, no additional accent colour, no photorealistic lighting, no glossy 3D, no gradients made from new colours, no drop shadows, no glow, no rounded UI cards, no soft blobs, no hand-drawn lines, no random grunge, no full-canvas noise, no RGB glitch, no multiple perspective systems, no decorative icons, no crowded collage, no more than two texture families, no illegible paragraphs, no imitation brand logos
```

────────

8. Prompt construction template

Build prompts in this order. Do not add style synonyms after the constraint block.

```text
[SUBJECT AND MESSAGE]

Mode: [Technical Poster | Optical Line Study].
Composition: [format, focal placement, scale, negative-space target].
Geometry: [isometric grid | rectangular modules | stepped contour | parallel-line field].
Typography: [short title or numeral, hierarchy, filled or outlined].
Texture: [zero, one, or two allowed texture families] localized to [specific area].

[NATURAL-LANGUAGE MASTER BLOCK]
[MODE BLOCK]
[NEGATIVE BLOCK]

Output: [aspect ratio and resolution].
```

Example — Technical Poster

```text
A speculative underground mushroom farm shown as a cutaway technical system. Mode: Technical Poster. Vertical 2:3 poster. Place one large shallow-isometric farm structure in the lower two-thirds with a large index “04” and the title “SUBSTRATE SYSTEM” above it. Add only four small data labels and two registration crosses. Use ordered dither for underground depth and fine parallel-line screentone on ventilation shafts; keep all other areas flat. Preserve roughly 18% negative space.

Create a rigorously structured two-ink graphic composition using only cobalt blue (#1233C7) and warm paper white (#F7F6F1). Build the layout on a visible Swiss modular grid with precise alignment, hard rectangular geometry, strong scale contrast, and generous intentional negative space. Give the composition one unmistakable dominant subject and one visual operation. Use neutral utilitarian grotesk typography in uppercase, limited to two weights. Treat the artwork as a flat screenprint: create depth only through overlap, knockout shapes, ordered dither, halftone, or constant-width parallel lines. Keep texture localized and functional.

No additional colours, no naturalistic lighting, no glossy 3D, no cast shadows, no rounded forms, no all-over grunge, no RGB glitch, no decorative collage, no more than two texture families, no long AI-generated text.
```

Example — Optical Line Study

```text
An abstract capital “N” treated as an optical line object. Mode: Optical Line Study. Vertical 2:3 panel with a cobalt ground. Center one oversized white outlined letter occupying 70% of the panel. Repeat its outline in a single down-right direction at constant intervals to form a stepped extrusion. No supporting copy and no secondary motif. Preserve one broad uninterrupted cobalt region.

Use only cobalt blue (#1233C7) and warm paper white (#F7F6F1), a strict modular alignment, hard edges, constant-width lines, and flat screenprint reproduction. No gradients, dither, halftone, metadata, isometric scenery, shadows, glow, extra colours, or multiple transformations.
```

────────

9. Anti-drift checklist

Review every output in this order:

Gate 1 — Immediate rejection

• Are there exactly two hues?
• Is the dominant subject obvious at thumbnail size?
• Was exactly one composition mode selected?
• Is the result flat and graphic rather than cinematic or glossy?

If any answer is no, regenerate before making smaller edits.

Gate 2 — System fit

• Does the work have a clear grid and alignment logic?
• Is there meaningful negative space?
• Is only one primary visual operation in control?
• Are type weights, line widths, and texture families within their limits?
• Does texture describe form rather than coat the image?

Gate 3 — Reference fit

• Could the result sit beside the references without needing an explanation?
• Does it borrow a principle rather than copying a specific composition?
• Has any fashionable but unrelated effect entered the image?

Target score: at least 9 of 10 checks passed, with all Gate 1 checks mandatory.

────────

10. Controlled variation

These variables may change without changing the art direction:

• Cobalt as ground versus paper as ground
• Technical Poster versus Optical Line Study
• Filled versus outlined display type
• Orthographic front view versus shallow isometric view
• One approved texture family versus two in Technical Poster mode
• Sparse top-heavy, centered, or bottom-heavy composition
• Single poster versus explicitly requested paired posters

These changes require a declared exception because they alter the identity:

• A third colour
• Rounded or organic decorative geometry
• Naturalistic photography or lighting
• Serif, script, or humanist typography
• Soft shadows, glass, chrome, or glossy depth
• More than two competing focal subjects
• Mixing both composition modes at equal strength

────────

11. What changed from the original style block

• “Monochromatic cobalt and white” became an exact two-ink palette. This removes blue/purple/grey drift.
• The poster pair became optional. It is an output format, not part of every image’s visual DNA.
• Dense and sparse references became two explicit modes. This prevents the model from combining every reference into one collage.
• Pixel sorting was removed as a default. The references mainly show ordered dither, halftone, line repetition, and localized breakup.
• Flat lighting was clarified. Tonal fades are allowed only when built from cobalt dot or line density, not soft digital lighting.
• Typography received limits. Two weights and one transformation system prevent arbitrary experimental type.
• Texture received a budget and a purpose. This blocks generic grunge and multi-effect noise.
• Composition received measurable constraints. Margins, negative-space ranges, subject scale, and hierarchy can now be checked.
• A rejection checklist was added. The system can be evaluated consistently instead of relying on a vague feeling of similarity.
• The system was extended to a second surface. §14–19 give the same discipline a pixel-native, interactive form — UI tokens, component anatomy, an interaction law, and a UI-specific anti-drift checklist — without touching the wording or numbering of the graphics sections above.

────────

12. Short directive for agents

```text
Follow design.md as a constraint system, not a mood board. First decide which surface you are building for: a static graphic (§§1–13) or an interactive UI (§14–19) — the two are not interchangeable past the shared invariants. For graphics: select one composition mode, preserve the exact two-ink palette, one dominant subject, Swiss grid hierarchy, flat reproduction, and the texture budget; prefer subtraction when uncertain; never combine all reference techniques in one output; before delivery, run the anti-drift checklist (§9) and reject any result that fails Gate 1. For UI: use the UI tokens and component anatomy in §15–16 exactly, obey the interaction law in §17 (no easing, no gradient of emphasis, binary states only), and run the UI anti-drift checklist (§19) before shipping.
```

────────

13. Model syntax cheat sheet

Graphics Mode only — these are image-generation engines, not UI tooling. Per-engine translation of the master prompt blocks in Section 7. Same constraint system, different surface syntax.

| Engine | Strategy | Parameters |
|---|---|---|
| Midjourney v6 | Use the compact token block (§7A). Lean on hard boundary and texture keywords. | `--v 6.1 --style raw --ar 2:3 --stylize 150` (low stylize preserves graphic rigidity) |
| Flux.1 (Dev) | Use the natural-language master block (§7B). Spell out spatial relationships explicitly. | High spatial detail, natural language; instruct literal in-image text explicitly rather than relying on the model to typeset it. |
| DALL-E 3 | Use the natural-language master block (§7B). Call the medium "graphic design" or "risograph print," not "photorealistic." | Explicitly request "flat screenprint reproduction" and "ordered dither," and append the negative block (§7C) as excluded qualities. |

────────

14. UI Application Mode

Sections 14–19 are the second surface this system governs: a live, interactive interface (the Brutal UX / Cobalt Systems site), not a still image. Nothing here is speculative — every token and component described is already implemented in `app/globals.css` and the shared components it styles. Treat this section as documentation of a built, shipping system, not a proposal.

What UI Mode keeps from Graphics Mode, unchanged:

• The two-ink law as the default posture: one structure ink, one paper ground, swappable as a pair (§15).
• Hard geometry, flat reproduction: zero border-radius, zero box-shadow, zero text-shadow, enforced globally, not per-component.
• Swiss hierarchy: a small, fixed type scale with strong size contrast and no in-between sizes (§15).
• Disciplined density: no decorative elements, no filler — every element on screen does one job.

What UI Mode changes, because the medium forces it, and why that is not drift:

• Units are screen pixels, not the abstract print unit `u` from §2. A poster's grid describes proportion on a page that can be printed at any size; an interface's grid describes real, fixed CSS values (`border: 2px solid`, `max-w-5xl`). Converting one to the other would lose exactly the precision both systems exist to guarantee.
• Typography is monospace, not the grotesk/Univers-class sans of §2. Graphics typography is chosen for a printed or rendered poster read from a distance; UI typography is chosen for a dense, data-literal, keyboard-operated interface, where a monospace face keeps numerals and labels aligned in tables and ledgers. Both choices serve the same Swiss-hierarchy goal through the medium-appropriate typeface.
• A third kind of color is permitted, narrowly: functional signal color (§15). A still image never needs to mark a destination different from body text, or distinguish "this is broken" from "this is fine" without words. A working interface does, constantly. The exception is scoped tightly — three fixed, non-swappable roles, never used decoratively, never layered — specifically so it does not become a loophole back into an arbitrary palette.

Select nothing before starting UI work the way Graphics Mode requires selecting a composition mode — there is one UI system, not several. Apply §15–18 directly; verify with §19.

────────

15. UI Design Tokens

Ink pair (the swappable two-ink system; `[data-ink]` on the document root selects the pair, default is cobalt):

|Token              |Value     |Role                                                  |
|-------------------|----------|-------------------------------------------------------|
|`--ink-black`      |`#000000` |Structure ink, `[data-ink="black"]` variant            |
|`--ink-cobalt`     |`#1233C7` |Structure ink, default — the exact `ink-cobalt` token from §2|
|`--paper-white-pure`|`#FFFFFF`|Paper ground, pairs with black ink                     |
|`--paper-white-warm`|`#F7F6F1`|Paper ground, default — the exact `paper-white` token from §2|

`--brutal-black` and `--brutal-white` are the live aliases every component actually renders through; they resolve to one of the two pairs above depending on `[data-ink]`. Toggle with the "C" hotkey or the on-screen INK control. This is the one pair that swaps — never introduce a third structure/ground option.

Functional signal color (the declared exception to invariant 1, see §14 — fixed, non-swappable, never decorative, never combined with each other on the same element):

|Token         |Value     |Role                                                      |Rule                          |
|--------------|----------|-----------------------------------------------------------|-------------------------------|
|`--brutal-red`|`#FF0000` |Alert, destructive, active/pressed state                   |Active states only — never a resting color|
|`--brutal-green`|`#00FF00`|Data, terminal/live-stream readouts                        |Active states only — never a resting color|
|`--brutal-blue`|`#0000EE`|Hyperlinks                                                  |Links only — the classic raw web blue, untouched by the ink toggle|

If a design needs a fourth signal color, it does not belong in this system — reuse one of the three above or remove the thing that needed it.

Typography — monospace only (`ui-monospace, "SF Mono", Menlo, Consolas, monospace`), uppercase, bold for display/section/heading tiers:

|Tier    |Size  |
|--------|------|
|Display |48px  |
|Section |32px  |
|Heading |24px  |
|Body    |16px  |
|Label   |13px  |

No in-between sizes. A component either matches one of these five tiers or it is the wrong size.

Line and border (screen-pixel equivalents of the §2 rule system):

|Weight        |Value|Use                                   |
|--------------|-----|----------------------------------------|
|Standard rule |2px  |Borders, table rules, input frames      |
|Heavy rule    |3px  |Section dividers (`.brutal-divider`) only|

Radius, shadow, motion — forced to zero globally, not opt-in per component: `border-radius: 0`, `box-shadow: none`, `text-shadow: none`, `transition: none`, `animation-duration: 0s`. The one sanctioned exception is the alert flash (§17), which is a binary `steps(1)` toggle, not an eased animation, and therefore does not violate the zero-gloss law — it never produces an in-between frame.

────────

16. UI Component Anatomy & States

Buttons (`.brutal-btn`): bordered, flat, uppercase, bold. Default = paper ground / structure ink. Hover = full invert (structure ink fill, paper ink text) — never a tint or an opacity change. Active = red fill (`--brutal-red`), the one moment a non-ink color is allowed to cover a whole control. Disabled = struck through at full opacity. Brutal law rejects the soft, greyed-out disabled convention: a disabled control should be loud and unambiguous, not quietly faded.

Inputs (`.brutal-input`): bordered, flat, paper ground. Focus = a thick outline at full border weight, never a soft glow or colored ring.

Selection: native checkboxes and native `<select>` elements only. No custom-skinned dropdowns, switches, or multi-selects — the same anti-ornament invariant that forbids decorative icons in a graphic (§1) forbids re-skinning a control the platform already renders correctly.

Tables: every cell ruled at the standard 2px weight (`.brutal-border` per cell or table-wide `border-collapse`), header row uppercase and bold, no zebra striping or hover highlight beyond the ink system's own contrast.

Structural utilities: `.brutal-border` (2px frame around a block), `.brutal-divider` (3px top rule, section breaks only — do not use it as a generic horizontal rule).

────────

17. UI Interaction Law — Slapstick Cause-and-Effect

Input produces consequence in the same frame. No debounce used as a politeness device, no loading shimmer standing in for a result that is actually ready to compute instantly.

Every interactive state is a binary swap, not a gradient of emphasis: a button is either default or inverted, never "slightly emphasized." Hover and active are discrete states with hard edges between them, matching the flat-reproduction invariant's ban on soft transitions in graphics (§1, §5).

Two feedback devices are allowed to be loud, because loud is still instant and still reversible, not gradual:

• Full-surface inversion (`filter: invert(1)` on the document root) as an all-or-nothing consequence device.
• The hard alert flash (`.brutal-alert`, §15) — a `steps(1)` square-wave toggle between red and structure ink, never a fade.

Neither device animates in the conventional sense: both jump between exactly two states with no interpolated frame between them.

────────

18. UI Grid & Responsive Rules

One primary column by default, inside a fixed-width container (`max-w-5xl` for most surfaces, `max-w-6xl` for text-dense ones), with a consistent outer margin (`px-4`). This is the screen analogue of the §2 outer-margin rule, expressed in a real container width instead of an abstract unit.

Multi-column layout is reserved for grouping like components (a card grid, a token swatch pair, a type-scale table) and always collapses to one column below the medium breakpoint (`md:grid-cols-2` / `-3` / `-4`, no column count above 4). This is not the poster's fixed 6-column/12-column grid from §2 — that grid describes proportion on a composed, static page; UI layout describes a container that must still work at phone width, so it is intentionally simpler and collapses rather than shrinking proportionally.

────────

19. UI Anti-Drift Checklist

Run this before shipping any UI change, the way §9 gates a graphic before delivery.

Gate 1 — Immediate rejection

• Is every visible corner square — no rounded corners anywhere, including on hover or focus?
• Is every surface flat — no box-shadow, no text-shadow, no gradient fill?
• Does the only non-ink color on screen belong to one of the three fixed signal roles (§15), and is it used functionally (alert, data, link) rather than decoratively?
• Does every state change (hover, active, focus, disabled) happen in exactly one frame, with no eased transition?

If any answer is no, fix it before making smaller edits — the same subtraction-first instinct as Gate 1 in §9.

Gate 2 — System fit

• Does every text element match one of the five typography tiers in §15, at the correct weight and case?
• Is every border and divider exactly 2px or 3px, with no other weight in use?
• Is every form control a native or near-native element, not a custom-skinned one?
• Is the disabled state struck-through at full opacity, not faded or greyed?

Gate 3 — Reference fit

• Could the new component sit in the existing `/cobalt-systems` component repository without looking like it came from a different system?
• Does it use the ink variables (`--brutal-black` / `--brutal-white`) rather than a hardcoded black or white, so it repaints correctly when the ink is toggled?
• Has any convention from a different, unrelated design system (soft shadows, rounded cards, muted greys, eased transitions) entered the component?

Target score: all Gate 1 checks mandatory, at least 6 of 8 Gate 2/3 checks passed.

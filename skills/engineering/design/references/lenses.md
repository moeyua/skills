# Design Lenses & Deterministic DOM Scan

Project rules in `DESIGN.md` override any conflicting default below. Never scan these silently: every audit must report `PASS` or `FAIL` with concrete evidence (`file:line`, measured DOM values, or screenshot filenames).

## 1. Deterministic browser DOM scan

Whenever a live page or local preview is available, run a script in the headless or live browser across the captured viewports and states before spawning visual reviewers, measuring:

- **Overflow & collisions**: `document.documentElement.scrollWidth > window.innerWidth`, clipped text (`scrollWidth > clientWidth` without intentional ellipsis), and overlapping sibling bounding boxes (`getBoundingClientRect()` collisions such as a toast or badge punching into an adjacent column).
- **Hit targets**: interactive controls (`button`, `a`, `[role="button"]`, inputs) smaller than `24×24 CSS px` on desktop or `44×44 CSS px` on touch viewports.
- **Typography & numeric alignment**: distinct computed `font-size` and `font-weight` counts per screen/section, banned font families, and numeric counters, prices, progress values, versions, or timestamps missing `tabular-nums` (`font-variant-numeric`).
- **Contrast & broken media**: computed foreground-vs-effective-background WCAG contrast below `4.5:1` for body/helper/placeholder text or `3:1` for large text, essential icons, and control borders; `<img>` or `<video>` nodes that failed to load (`naturalWidth === 0`); icon-only controls missing an accessible name.

Feed the measured violations directly into the fix loop and into Sub-agents 1 and 2.

## 2. Atomic 10-lens checklist

### `[Intent & Hierarchy]`

- **Single screen job**: One primary purpose and one unmistakable primary action per screen (peer-metric dashboards may have zero primary CTA).
- **Structural hierarchy**: Visual weight comes from position, whitespace, contrast, and surface tint rather than inflating font sizes everywhere; purpose still reads clearly with color and effects stripped.
- **Coherent action travel**: Sequential `read → act → advance` controls stay visually and physically connected across wide desktop, tall split-screen (`~680–820px`), and mobile (`390px`) viewports—never let `mt-auto` or `justify-between` fling the primary next-step button across an empty chasm.

### `[Typography]`

- **Three-size discipline**: At most **3 font sizes** per screen or section (a 4th only when dense multi-tier data genuinely demands it); separate roles via weight, contrast, spacing, and alignment first.
- **Comfortable measure**: Prose line width stays around `45–75` Latin characters or `22–38` CJK characters.
- **Tabular numbers**: Counts, prices, durations, percentages, versions, dates, and indices apply `tabular-nums`.
- **Consistent role mapping**: Every text role (title, body, label, value, action, metadata) uses one identical style across the entire product.

### `[Layout & Spacing]`

- **Grid alignment**: Edges snap to a clear explicit or implicit column grid so lines of continuation connect related blocks.
- **Proximity over boxes**: Inner group spacing is visibly tighter than outer spacing between groups.
- **Surface order & zero `1px`-box syndrome**: Separate regions strictly in order—**whitespace first, subtle surface tint second, hairline border last**. Eliminate nested bordered cards and strip redundant `1px` pill/box borders from sibling header or card items (back link, counter, mode switch, tag, secondary action).

### `[Color & Contrast]`

- **Role separation**: Structural neutrals (surfaces, body copy, dividers) stay strictly separate from interactive accents (links, primary CTAs, active states)—never reuse an interactive accent hue for static decoration.
- **Coherent palette**: Product UI builds on one neutral ramp (matched warm or cool) reserving extra hues for semantic status (success, warning, danger).
- **Measured contrast**: Body, helper, and placeholder text reach **≥ 4.5:1** over their real backdrop (including over photography or translucent surfaces); large text (`≥ 24px` or `≥ 18.7px` bold), essential icons, and control borders reach **≥ 3:1**; quiet dividers sit around `1.1–1.5:1`.

### `[Affordance & States]`

- **Action tiers**: Highest-contrast fill belongs solely to the primary forward step; cap actions at 2–3 tiers matched to consequence and set destructive actions visibly apart.
- **Honest clickability**: Interactive controls look clickable/tappable; static metadata never masquerades as a button.
- **Complete state matrix**: Every control and view covers `default`, `hover`, `focus-visible` (single tab stop per composite card), `active`, `disabled`, `loading`, `empty`, and `error` with clear progress and outcome feedback.

### `[Copy & Real Content]`

- **Functional copy**: Headings name the subject or outcome plainly (no filler taglines or subtitles narrating an obvious list), buttons start with specific verbs (never vague `"OK"` or `"Submit"`), helper text explains _why_, and placeholders never repeat labels.
- **Zero engineer test-stub strings**: Every visible label, toast, empty state, aria-label, and showcase fixture uses authentic domain copy—ban self-referential developer stubs (`"Dialog · Static"`, `"Default placeholder"`, `"Focus ring demo"`) and ban mechanical substring truncation that leaves half-finished clauses.
- **Extreme-data resilience**: Layout holds up under long names, CJK/translation expansion, empty fields, dense rows, and pure-white, pure-black, or missing dynamic imagery; every empty, blocked, or error state offers a concrete action forward.

### `[Precision & Visuals]`

- **Pixel & radius math**: Zero `1–2px` near-miss alignments or one-off paddings/radii; nested rounded containers follow concentric math (`outer radius = inner radius + padding`, ensuring small heights don't accidentally collapse rectangular radii into pills).
- **Optical correction**: Elements whose geometric center looks off (play triangles inside circles, icon-plus-text padding, outer focus rings shifting perceived edge alignment) are optically balanced.
- **Icon restraint & lighting**: Icons share one family, stroke weight, and size scale; use plain text whenever an icon isn't faster to parse than a word; shadows and highlights agree on one top light source.

### `[Motion]`

- **Causal motion only**: Animations explain state changes, causality, or spatial origin/destination rather than decorating static views.
- **Brisk & accessible**: Task-flow transitions stay quick and quiet (`~120–220ms`), expressive motion is saved for signature moments, and every flow remains instant and clear under `prefers-reduced-motion: reduce` (and `prefers-reduced-transparency` where applicable).

### `[Platform & Accessibility]`

- **Native platform chrome**: Respect target-platform navigation placement, safe areas, window controls, and native chrome constraints (desktop web, macOS/Windows titlebar insets, mobile thumb zones, WeChat Mini Program fixed capsule bar and native player rules).
- **Color-independent state & hit size**: State never relies on color alone (legible in greyscale via label, icon, or shape), and pointer/touch targets meet **≥ 24×24 CSS px** (**≥ 44×44 CSS px** on touch devices).

### `[Restraint & Anti-Slop]`

- **Subtract first**: Every border, shadow, blur, badge, or gradient has a functional job you can state in one sentence.
- **Zero AI-slop clichés**: Reject unmotivated purple/neon gradients, glowing glassmorphism, uppercase monospace eyebrow labels above every heading, colored left-accent borders on rounded cards, stacked multi-border containers, decorative emojis or redundant icons on ordinary text buttons, uniform badges sprinkled across every row, and invented filler tabs or duplicate CTAs added just to make a screen "look busy".

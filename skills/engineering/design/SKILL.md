---
name: design
description: "Build, redesign, prototype, or critique UI screens and components: inspect the live UI and DESIGN.md first, verify rendered screenshots with DOM checks and parallel sub-agents, and sign off on visual craft before delivery. Use whenever creating or changing frontend UI, proposing visual demos, or reviewing screenshots, pages, Figma frames, or UI code."
---

# Design

Reply in the user's language.

- **Structure and numbers, never pretentious adjectives.** State observable layout, control, token, and metric changes ("remove the 4 header boxes; pin the stem `96px` from top"). Cut empty aesthetic filler ("warm breathing room", "immersive flow state", "crafted darkroom vibe").
- **Show a simple Demo on perceptual forks.** When comparing visual styles, themes, or layout directions that prose structure cannot settle—or whenever the user asks for a demo—show a working visual prototype instead of describing aesthetics in text:
  - Inside a runnable frontend repo, prefer a temporary preview route or toggle built on the project's real tokens, primitives, and data (remove temporary preview wiring once settled).
  - For greenfield exploration or cross-platform concept comparison, write a self-contained HTML prototype in a scratch directory **outside** the repo—still using the project's real palette, fonts, logos/media, real copy, and existing functional blocks (zero fake SVG wave art, decorative emojis, or deleted features).
  - Render, screenshot, and inspect the demo yourself (`read_file`) to fix broken layout or AI slop before showing it (skip the 3-way sub-agent audit on exploratory demos; run the full audit once a direction is chosen and built).

## 1. Look before touching or judging UI

Before proposing UI changes, building a demo, or editing frontend code inside a repository:

1. **Read `DESIGN.md` and live code truth**:
   - **`DESIGN.md` exists**: Read it, then inspect the live files it points to (or locate them yourself if pointers are missing)—theme/token stylesheets (`@theme`, `globals.css`, CSS variables), `components/ui/`, the single icon entrypoint, and any static UI verification script. When `DESIGN.md` contradicts live code, report both and ask the user which is authoritative. If `DESIGN.md` has drifted from the `docs` skill's thin format (prose walls without dimension subheadings, copied token/CSS dumps, component inventories, single-component exceptions, inline decision IDs, business behavior, or migration logs), finish the UI task without adding bloat, then offer in one line to reshape it (or suggest `/setup`).
   - **`DESIGN.md` is missing**: Inside a UI repo, ask whether to create a thin `DESIGN.md` (following the `docs` skill's `DESIGN.md` format); if declined or deferred, inspect the repo's stylesheets and primitives directly without blocking. Skip asking for standalone external screenshots or URLs.
2. **Inspect target screens, sibling screens, and platform configs**:
   - Read the target screen (plus 1–2 adjacent sibling screens under the same layout shell when adding or redesigning a view) so new work shares **underlying tokens and primitives**, not copy-pasted CSS that merely looks similar.
   - Check platform config constraints (`app.json` / `page.json` native navigation and capsule rules in Mini Programs, desktop titlebar insets, mobile safe areas).
   - **Inventory existing functional blocks** (banners, progress bars, notices, actions) on any screen being redesigned: preserve every existing feature unless the user explicitly asked to add or remove functionality—never delete features to look "minimal", and never invent filler tabs or duplicate CTAs to look "designed".
3. **See the current rendered UI**:
   - When the app can run or preview locally, open the current screen (or sibling screen), save a **Before** screenshot to an out-of-repo scratch directory, and inspect the PNG yourself (`read_file`).
   - When redesigning an existing screen on a target you cannot render locally (such as native WeChat Mini Program chrome or a device-only view) and no current screenshot exists in the conversation or repo, **ask the user for a screenshot of the current screen instead of guessing from markup**.

Before writing code in **Build** mode, state a 3–4 line **Observed Baseline**: files/configs checked, project tokens & primitives to reuse, existing functional blocks preserved, and what the current rendered screen looks like.

## 2. Critique or Build

Consult [references/lenses.md](references/lenses.md) for the deterministic DOM scan and atomic 10-lens checklist, and [references/parallel-audit.md](references/parallel-audit.md) for the 3-way parallel audit.

### Critique (screenshots, live pages, Figma frames, or existing UI code)

Hold back code edits until the user directs what to change.

- For a repository screen or live URL, capture the screenshot matrix to an out-of-repo scratch folder, run the DOM scan in [references/lenses.md](references/lenses.md), inspect every PNG yourself (`read_file`), and run the **3-way parallel sub-agent audit** in [references/parallel-audit.md](references/parallel-audit.md)—reporting the Cold-Eye `SHIP`/`REWORK` verdict, ranked must-fix defects, open trade-off questions, and the full 10-lens evidence table with zero omitted rows.
- Only when the user explicitly asks for a quick glance on a single pasted image or follow-up tweak, reply concisely in a single pass, labeling raster pixel/contrast reads as `estimate` (versus `measured` from source or DOM).

### Build (creating or modifying screens and components)

1. **Build with real primitives, real copy, and full states.** Reuse project layout shells, UI primitives, icon entrypoints, and semantic classes (zero raw hex codes, arbitrary font-size escapes, one-off radii, or bypassed icon imports). Design `default`, `hover`, `focus-visible`, `active`, `disabled`, `loading`, `empty`, `error`, and long-text/dense-data overflow states together, using real domain copy (zero developer test-stub strings).
2. **Run static gates.** Run the project's static UI gate (if any) alongside typecheck and lint. When you spot recurring mechanical escapes in a repo without a UI gate, suggest codifying a static check script rather than appending micro-rules to `DESIGN.md`.
3. **Verify the rendered UI by blast radius** (store all screenshots outside the repo; **always inspect every PNG yourself with `read_file`**—never rely solely on a browser helper's text summary):
   - **Targeted small tweak** (a single local adjustment the user named): capture and visually inspect the affected view(s) and states, then complete **Step 3 (Designer Sign-off)**.
   - **New screen, layout/theme redesign, or multi-component UI work**: capture the full viewport/theme/scroll screenshot matrix, run the DOM scan in [references/lenses.md](references/lenses.md), inspect every PNG yourself (`read_file`), and run the **3-way parallel sub-agent audit** in [references/parallel-audit.md](references/parallel-audit.md) (including the zero-source **Cold-Eye Aesthetic & UX Director**). Fix every `FAIL` and `REWORK` finding, re-capture, and re-read screenshots (at most 2 parallel audit rounds) before moving to **Step 3**.

## 3. Designer sign-off ("Does it actually look good?")

Passing token rules and DOM checks does not mean a screen looks good. Before delivering any UI or demo, inspect the **final rendered PNGs cold**—as a designer putting your name on the product:

1. **Whole-screen read**: Squinting at each viewport, does this look like **one cohesive interface authored by a real designer**, or like **patched-together engineer boxes**? Does `read → act → next` flow naturally without awkward dead zones?
2. **Mandatory falsification (name the weakest spot)**: Pinpoint the single ugliest, stiffest, or most cluttered spot remaining in the final screenshots. If that spot compromises legibility, collides, drowns text over a busy background, smells like Tailwind `1px`-box slop, or came from stacking local CSS patches onto a warped layout—**rework the layout now, re-screenshot, and re-read**. Never hand over a known visual defect while asking "want me to tweak this?".
3. **Accountable delivery**: In your reply (zero self-congratulatory adjectives), state plainly in 1–2 lines which rendered viewports/states you visually inspected and what visual flaw you caught and resolved during sign-off (plus any genuine taste trade-off left for the user).

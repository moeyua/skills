# 3-Way Parallel Audit & Cold-Eye Director

Use for **Critique** runs and before delivering any **new screen, layout/theme redesign, or multi-component UI change** in **Build** mode. Keeping conflicting concerns in three orthogonal fresh-context reviewers prevents single-context blind spots without triggering 11-way cross-lens thrashing.

## 1. Prepare shared evidence first (main agent)

1. Capture the **screenshot matrix** into a scratch directory **outside** the repository (never pollute `git status`):
   - Every modified route, tab, popover, and dialog state;
   - Both **above-the-fold** and **scrolled** positions on scrollable views;
   - Active theme/surface modes (light, dark, high-contrast/photo backdrops);
   - Target viewport proportions (e.g. `1440×900` desktop, `~768×1024` or `~680×1200` split/tablet, `390×844` mobile).
2. Run the **deterministic DOM scan** (`lenses.md` §1) across those views and save its output.
3. Open and visually inspect **every captured PNG yourself** (`read_file`) to confirm clean capture (no headless viewport clipping or unloaded assets) before dispatching reviewers.

## 2. Spawn all 3 read-only sub-agents in parallel in one turn

Launch all three sub-agents **concurrently in the same turn**, each with a fresh read-only context window. Paste the exact atomic bullets for each sub-agent's assigned lenses from `lenses.md` directly into its prompt.

### Sub-agent 1 — System & Precision Auditor (Code + DOM + Screenshots)

- **Inputs**: `DESIGN.md` (if present), live theme/token stylesheets and `components/ui/` paths, target UI source files, DOM scan results, and all screenshot paths.
- **Owns**:
  1. **`DESIGN.md` & Implementation Unity**: verify the code actually reuses shared project tokens, semantic classes, icon entrypoints, and primitives rather than hardcoding lookalike CSS values;
  2. **`[Typography]`**;
  3. **`[Color & Contrast]`**;
  4. **`[Precision & Visuals]`**.
- **Output required**: For `DESIGN.md & Implementation Unity` and each of the 3 lenses, report `PASS` or `FAIL` with `file:line`, computed DOM metrics, or screenshot filenames, listing every concrete violation.

### Sub-agent 2 — Copy, States & Platform Auditor (Code + DOM + Screenshots)

- **Inputs**: `DESIGN.md`, `GLOSSARY.md` and relevant `specs/` (if present), target UI source files, DOM scan results, and all screenshot paths.
- **Owns**:
  1. **`[Copy & Real Content]`** (audit every visible string, button label, placeholder, toast, empty/error message, and `aria-label` word-by-word);
  2. **`[Affordance & States]`**;
  3. **`[Motion]`**;
  4. **`[Platform & Accessibility]`**.
- **Output required**: For each of the 4 lenses, report `PASS` or `FAIL` with `file:line` and screenshot evidence, quoting any engineer test-stub string, truncated clause, missing state, or platform-chrome breach.

### Sub-agent 3 — Cold-Eye Aesthetic & UX Director (Screenshots ONLY — ZERO source code)

- **Inputs**:
  - All rendered PNG screenshot paths across viewports/themes/scrolls;
  - One sentence stating who the screen is for, its primary job, and the existing functional blocks it must carry;
  - `DESIGN.md` core mood/principles (if present) plus the atomic bullets for **`[Intent & Hierarchy]`**, **`[Layout & Spacing]`**, and **`[Restraint & Anti-Slop]`**.
  - **Withhold all JSX, HTML, and CSS source files and diffs** so this reviewer judges pure visual craft without rationalizing implementation effort.
- **Brief**:
  > Judge these rendered screens cold, as a Design Director deciding whether this UI is genuinely well-designed and ready to ship. Answer:
  >
  > 1. **Verdict (`SHIP` or `REWORK`)**: Does this look like one cohesive product interface authored by a real designer, or like patched-together engineer boxes / generic AI UI?
  > 2. **Whole-screen proportions & flow**: Across wide, split/tall, and mobile screenshots, where do visual hierarchy, whitespace rhythm, background-vs-text clarity, or `read → act → next` eye-to-hand travel feel awkward, cramped, or disconnected?
  > 3. **Lens verdicts (`[Intent & Hierarchy]`, `[Layout & Spacing]`, `[Restraint & Anti-Slop]`)**: Report `PASS` or `FAIL` with screenshot filenames, calling out `1px`-box syndrome, clutter, or decorative slop.
  > 4. **The weakest spot**: Name the single most amateurish or awkward visual detail visible across the screenshots and state the exact visual change required.

## 3. Converge or report

- **During Build**: Fix every `FAIL` and every `REWORK` issue (if local CSS patches warped whole-screen proportions, restructure the layout cleanly rather than stacking another patch), re-capture the affected screenshots, and re-read them yourself. Run at most **2 parallel audit rounds**; if two rules pull in opposite directions on a genuine product taste choice, present that specific trade-off to the user instead of oscillating.
- **During Critique**: Present the aggregated findings in the user's language in two tiers:
  1. **Verdict & priority fixes**: Cold-Eye verdict (`SHIP` / `REWORK` + 1-line holistic read), numbered must-fix issues ordered by user and visual impact (`file:line` or screenshot + user cost + `[Lens]`), and genuine trade-off questions (if any).
  2. **Full audit evidence table (never omit passing rows)**:

     | Dimension                    | Verdict         | Checked files / screenshots & concrete evidence |
     | ---------------------------- | --------------- | ----------------------------------------------- |
     | `DESIGN.md & Token Unity`    | `PASS` / `FAIL` | ...                                             |
     | `[Intent & Hierarchy]`       | `PASS` / `FAIL` | ...                                             |
     | `[Typography]`               | `PASS` / `FAIL` | ...                                             |
     | `[Layout & Spacing]`         | `PASS` / `FAIL` | ...                                             |
     | `[Color & Contrast]`         | `PASS` / `FAIL` | ...                                             |
     | `[Affordance & States]`      | `PASS` / `FAIL` | ...                                             |
     | `[Copy & Real Content]`      | `PASS` / `FAIL` | ...                                             |
     | `[Precision & Visuals]`      | `PASS` / `FAIL` | ...                                             |
     | `[Motion]`                   | `PASS` / `FAIL` | ...                                             |
     | `[Platform & Accessibility]` | `PASS` / `FAIL` | ...                                             |
     | `[Restraint & Anti-Slop]`    | `PASS` / `FAIL` | ...                                             |

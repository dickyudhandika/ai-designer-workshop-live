# Token audit — assets/DESIGN.md vs the Figma workspace

File: `ai-world` (`unsaved-muhwdj6u-q8mjx99w`), page **Session 1 — lo-fi A–D** (`4:659`).
Read via `get_variable_defs` + `get_styles`. **Before: 38 variables, 33 style entries. After: 38 variables, 33 style entries** — no token needed creating.

---

## (a) 38 existing variables — every value matches DESIGN.md

### Workshop Colors (9) — collection `4:404`, mode `4:1`

| Variable | Figma r,g,b (0–1) | Decoded | DESIGN.md | Match |
|---|---|---|---|---|
| `color/background` | 0.99216, 0.98824, 0.97255 | `#FDFCF8` | `#FDFCF8` | ✅ |
| `color/foreground` | 0.10196 ×3 | `#1A1A1A` | `#1A1A1A` | ✅ |
| `color/secondary` | 0.63137 ×3 | `#A1A1A1` | `#A1A1A1` | ✅ |
| `color/muted` | 0.95294, 0.94510, 0.92157 | `#F3F1EB` | `#F3F1EB` | ✅ |
| `color/border` | 0.89804, 0.88627, 0.85098 | `#E5E2D9` | `#E5E2D9` | ✅ |
| `color/muted-foreground` | 0.63137 ×3 | `#A1A1A1` | `#A1A1A1` | ✅ |
| `color/primary` | 0.10196, 0.36863, 1 | `#1A5EFF` | `#1A5EFF` | ✅ |
| `color/primary-foreground` | 1, 1, 1 | `#FFFFFF` | `#FFFFFF` | ✅ |
| `color/destructive` | 0.78039, 0.24314, 0.24314 | `#C73E3E` | `#C73E3E` | ✅ |

**Mismatches: none.** All 9 exact.

### Workshop Spacing (8) — collection `4:414`
`xs 4 · sm 8 · md 12 · lg 16 · xl 24 · 2xl 32 · 3xl 48 · 4xl 64` — ✅ all 8 match the 4px scale.

### Workshop Radius (5) — collection `4:423`
`xs · sm · md · lg · full` — all `0` — ✅ all 5 match.

### Workshop Type (16) — collection `4:429`
`title-h1 56 · h2 48 · h3 40 · h4 32 · h5 24 · h6 20`
`label-xl 24 · lg 18 · md 16 · sm 14 · xs 12`
`paragraph-xl 24 · lg 18 · md 16 · sm 14 · xs 12`
— ✅ all 16 match.

**Verdict: the workspace is already complete for every token Figma variables can express. 0 created, because creating any would be a duplicate.**

---

## (b) Text styles — 16 unique, each duplicated, plus 1 stray

Entries read: **33**. Unique: **17**.

| Style | Count | Values | DESIGN.md | Match |
|---|---|---|---|---|
| `Title/H1–H6` | 2 each (12) | Fauna One Regular; 56/48/40/32/24/20; lh 96/117/120/125/133/140%; ls −1/−1/−1/−0.5/0/0% | same | ✅ |
| `Label/XL–XS` | 2 each (10) | Inter Medium; 24/18/16/14/12; lh 133/133/150/143/133%; ls −1.5/−1.5/−1.1/−0.6/0% | same | ✅ |
| `Paragraph/XL–XS` | 2 each (10) | Inter Regular; 24/18/16/14/12; lh 133/133/150/143/133%; ls −1.5/−1.5/−1.1/−0.6/0% | same | ✅ |
| `Verify/Body` | 1 | Inter Regular 16 / lh 150% | **not in DESIGN.md** | ⚠️ stray |

**Every duplicate is byte-equal to its twin — same name, same size, same font, same metrics.** Nothing was re-created.

### ⚠️ Manual cleanup required (fork has no `delete_text_style` tool)
Open Figma → Local text styles → delete one of each duplicated pair, leaving one `Title/H1`…`Paragraph/XS`, and delete `Verify/Body`. 16 styles should remain.

### ⚠️ DESIGN.md says titles are "Fauna One, **Medium 500**" — not achievable
`figma.loadFontAsync` results, probed directly:
- `Fauna One / Regular` → **loads ✅**
- `Fauna One / Medium` → **`Error: The font "Fauna One Medium" could not be loaded` ❌**

Fauna One ships a single weight. The existing `Title/*` styles already resolve this correctly by using **Regular**. **Fidelity call: use Fauna One Regular for titles** — matching the workspace and the only thing the font offers. Treat DESIGN.md's "Medium 500" for the title category as unachievable.

### ⚠️ Text styles cannot be *applied* through this fork
No `set_text_style` tool exists — only `create_text_style` and `set_text_properties`. So this screen binds **type sizes to `font-size/*` variables** and sets family/style/tracking/leading explicitly from the DESIGN.md tables. Token resolution is achieved; `setTextStyleIdAsync` would need a fork change.

---

## (c) Tokens DESIGN.md declares that Figma variables cannot hold

Figma variable types are `COLOR | FLOAT | STRING | BOOLEAN`. **Effects and timing have no variable type, and no field accepts a variable for them.** Nothing to create; recorded here with exact values.

| Token | Value | Where applied on this screen |
|---|---|---|
| `shadow.subtle` | `0 1px 2px rgba(0,0,0,0.04)` | **Not used.** No surface on this screen is elevated — the search field is an *Input* (border, per contract) and tiles use a muted fill. Recorded for step 7 / implementation. |
| `shadow.elevated` | `0 4px 8px rgba(0,0,0,0.08)` | **Not used.** No popover, dropdown or modal on this screen. |
| `duration.fast` | `150ms` | **N/A** — static mock. Belongs to the coded implementation. |
| `duration.smooth` | `300ms` | **N/A** — static mock. |
| `ease.out` / `ease.in-out` | cubic-bezier | **N/A** — static mock. |

They are applied via literal effect values when a surface genuinely elevates; binding them to `FLOAT` variables would be dead weight since no field could resolve them.

---

## Findings — where DESIGN.md contradicts itself or reality

1. **`muted-foreground` does not pass AA. DESIGN.md is wrong.**
   DESIGN.md states `#A1A1A1` "Must pass AA (4.5:1)" and "`#A1A1A1` passes on `#FDFCF8`". Measured:
   - `#A1A1A1` on `#FDFCF8` → **2.52:1**
   - `#A1A1A1` on `#F3F1EB` → **2.29:1**
   AA for normal text requires **4.5:1**. Both fail. `#A1A1A1` is only usable as non-text (icons, dividers) or at large-text sizes.
   **Consequence for this screen: any text that must be read uses `foreground` (16.96:1). `muted-foreground` is limited to the placeholder-style hint, where the system explicitly assigns it.** Flagged, not silently overridden.

2. **The Card contract contradicts the Elevation rule.** Card declares `border: 1px solid color.border` *and* variant `default` = `shadow.subtle`. The Elevation section says **"Never combine border + shadow on the same element."** Resolved here by using **border, no shadow** (separation, not elevation) — the rule the Elevation section states as absolute.

3. **Two color tokens share one value.** `color/secondary` and `color/muted-foreground` are both `#A1A1A1`. Harmless, but any change to one must change the other or the system silently forks.

4. Contrast that *does* pass: `foreground` on `background` **16.96:1** ✅ · `primary` on `background` **5.00:1** ✅ · `primary-foreground` on `primary` **5.14:1** ✅

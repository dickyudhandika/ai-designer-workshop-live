# Phosphor icons — C hi-fi (`4:1192`)

Six placeholder icon slots in the C hi-fi frame replaced with real Phosphor Icons vectors.
Source: `https://unpkg.com/@phosphor-icons/core@2.1.1/assets/regular/` — weight **Regular**, 16px, all `viewBox="0 0 256 256"`.

Local copies: `inspiration/phosphor/*.svg` (6 files, 6 distinct md5s) and the import payloads `inspiration/phosphor/_layer_*.json`.

---

## How the import works (learned, not assumed)

`import_html_layers` is the only tool in this fork that creates vectors — there is no `create_svg` / `create_icon`. A layer of `type: "SVG"` with an `svg` string is routed to `figma.createNodeFromSvg` (`plugin/src/html-figma/figma/processLayer.ts:21`).

Three properties matter and were each confirmed by probe before building:

1. **`createNodeFromSvg` returns a nested structure, not one vector.** The result is **wrapper FRAME → SVG frame → VECTOR**. The wrapper is created by the import handler and named from `params.name`; the SVG frame is named from the layer's `name`; the actual path is the `VECTOR`.
2. **The layer's `x`/`y` position the *inner* SVG frame, and the wrapper is sized from the root `width`/`height`.** So a layer at `x:8,y:8` inside a 16×16 wrapper puts the icon at the wrapper's edge and clips it. **Layer coords must be `0,0`; the icon's screen position is passed as the import call's `x`/`y`**, which are parent-relative like every other `create_*` tool.
3. **`fill="currentColor"` resolves to `#000000`, not to a token.** Every Phosphor SVG arrives pure black and must be re-coloured. Colour lives on the **innermost `VECTOR`**, not the wrapper or the SVG frame — so that is what gets bound.

## Node map

| Icon | Phosphor name | Wrapper (imported node) | Vector node (bound) | Position (frame-rel) | Token |
|---|---|---|---|---|---|
| `icon/back` | `caret-left` | `4:1238` | `4:1240` | 16, 68 | `color/foreground` |
| `icon/account` | `user-circle` | `4:1241` | `4:1243` | 358, 68 | `color/foreground` |
| `nav/icon-discover` | `compass` | `4:1244` | `4:1246` | 40.75, 786 | `color/foreground` |
| `nav/icon-search` | `magnifying-glass` | `4:1247` | `4:1249` | 138.25, 786 | `color/muted-foreground` |
| `nav/icon-saved` | `bookmark-simple` | `4:1250` | `4:1252` | 235.75, 786 | `color/muted-foreground` |
| `nav/icon-me` | `user` | `4:1253` | `4:1255` | 333.25, 786 | `color/muted-foreground` |

All six wrappers are exactly **16×16**; every vector sits at ~1.5px inset with a 13×13 drawn box (`caret-left` is 6×11, `bookmark-simple` 9×12.5 — correct for their shapes, not a sizing bug).

Removed **6** placeholders in the same pass (`delete_nodes`, confirm:true): `4:1196` (text glyph `‹`), `4:1198` (text glyph `○`), and the four blank 20×20 rectangles `4:1227`, `4:1229`, `4:1231`, `4:1233`. Frame child count stayed at **42** (6 out, 6 in).

## Binding table — every icon CONFIRMED

Each row was verified by reading the `set_bound_variable` **write response**. Note the real key is **`fills`** (plural); this fork never uses `fill` in the response, so a check keyed on the singular reports a false MISSING.

| Icon node | Field | Variable | Response key | Resolved hex | Result |
|---|---|---|---|---|---|
| `4:1240` icon/back | fill | `color/foreground` | `fills` | `#1a1a1a` | **CONFIRMED** |
| `4:1243` icon/account | fill | `color/foreground` | `fills` | `#1a1a1a` | **CONFIRMED** |
| `4:1246` nav/icon-discover | fill | `color/foreground` | `fills` | `#1a1a1a` | **CONFIRMED** |
| `4:1249` nav/icon-search | fill | `color/muted-foreground` | `fills` | `#a1a1a1` | **CONFIRMED** |
| `4:1252` nav/icon-saved | fill | `color/muted-foreground` | `fills` | `#a1a1a1` | **CONFIRMED** |
| `4:1255` nav/icon-me | fill | `color/muted-foreground` | `fills` | `#a1a1a1` | **CONFIRMED** |

**6 / 6 bound. 0 DENIED. 0 hardcoded hex.** Vectors accept variable binding on `fills` in this fork — the untested case from the contract resolved positively.

### A wrong binding I caught and fixed
The first pass bound the three inactive icons to **`VariableID:4:408`**, which is `color/muted` (`#F3F1EB`) — I had mis-mapped the IDs from memory. `#F3F1EB` on the `#FDFCF8` canvas is invisible. Re-read the real IDs from `get_variable_defs`:

| Token | Correct ID | Value |
|---|---|---|
| `color/muted` | `VariableID:4:408` | `#F3F1EB` |
| `color/muted-foreground` | `VariableID:4:410` | `#A1A1A1` |

Re-bound to `4:410` and re-read the resolved fills to confirm `#a1a1a1`. Worth recording because the two tokens share one hex in DESIGN.md's own prose: `color/secondary` (`4:407`) and `color/muted-foreground` (`4:410`) are **both `#A1A1A1`**.

## Visual verification

Six crops at 8× (`lofi-out/_ic-*.png`, 899–3807 bytes). Vision read-back identified each independently and exactly as intended:

| Crop | Identified as | Clipped? |
|---|---|---|
| `_ic-back.png` | chevron / caret pointing left | no — entire stroke inside frame |
| `_ic-account.png` | person inside a circle (head-and-shoulders in a ring) | no |
| `_ic-discover.png` | compass — needle/pointer inside a circle | no |
| `_ic-search.png` | magnifying glass — lens ring with diagonal handle | no |
| `_ic-saved.png` | bookmark — flat top, V-notch bottom | no |
| `_ic-me.png` | person / head-and-shoulders, no circle | no |

The active **Discover** icon reads dark (`#1a1a1a`) against the three inactive ones (`#a1a1a1`) — the intended active/inactive hierarchy, and no second primary was introduced (Search remains the screen's only `#1A5EFF` element).

Geometry unchanged: A `4:660` 45 children, B `4:661` 33, lo-fi C `4:662` 43, D `4:663` 59 — all still at y=0. `get_variable_defs` still reports **38** variables (Colors 9 / Spacing 8 / Radius 5 / Type 16), no duplicates.

## One thing that is not mine

`lofi-out/C-hifi-icons.png` (780×1688) is **622,671 bytes**, versus 61,065 for the same frame earlier — a 10× jump that looks alarming next to the 40–70 KB expectation for a flat screen. It is **not** caused by the icons: the six of them add roughly 2 KB of vector art total.

Row-level pixel analysis puts the high-entropy content at **2× rows 800–1407, i.e. frame y 400–703** — exactly the four `card/media-*` rectangles. Those rectangles now carry **real photographic content** (sampled pixels `055633`, `0f1311`, `0d1210` — actual photo data, not flat fills), so the frame is no longer a flat lo-fi screen and PNG can no longer compress it to ~60 KB. The nav band is unchanged (`#fdfcf8` at frame y=786).

That photo placement happened outside this icon work and was left untouched. It does mean the frame is no longer a pixel-for-pixel token-only render — the card imagery is the user's, and no icon token claim here depends on it.

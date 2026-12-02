# Binding evidence — hi-fi C, every value → token

Frame **`C hi-fi — Discovery-led (tokens)`** = `4:1192`, page `4:659`, 390×844 at x=200 y=950.

Proof method: `boundVariables` is exposed **only** by the `set_bound_variable` write response (the fork's `get_node` serializer does not read it). Each binding below was re-issued idempotently and the response read back.

**Figma's real `boundVariables` keys:** `fills` (not `fill`), and `cornerRadius` writes the four keys `topLeftRadius, topRightRadius, bottomLeftRadius, bottomRightRadius`. Both shapes confirm.

---

## Counts

| Metric | Value |
|---|---|
| Children of hi-fi frame | 42 |
| Fill bindings confirmed | 43 (root + 42 nodes; text carries `fills` too) |
| Font-size bindings confirmed | 24 of 24 text nodes |
| Radius bindings confirmed | 19 (root + 18 non-text shapes) |
| **Total confirmed bindings** | **86** |
| Write failures | **0** |
| Text nodes with a bound `font-size/*` | **24 / 24 — 100%** |
| Non-text nodes with a bound radius | **18 / 18 — 100%** |
| Nodes with a bound colour | **43 / 43 — 100%** |

---

## Colour map — 43 nodes, all resolving from a variable

| Node | Field | Token |
|---|---|---|
| `C hi-fi` root frame | fills | `color/background` |
| `surface/status-battery` | fills | `color/foreground` |
| `type/label-xs/time` | fills | `color/foreground` |
| `type/paragraph-xl/back` | fills | `color/foreground` |
| `type/title-h6/screen-title` | fills | `color/foreground` |
| `icon/account` | fills | `color/foreground` |
| `border/header` | fills | `color/border` |
| `border/bottom-bar` | fills | `color/border` |
| `input/ring` | fills | `color/border` |
| `input/surface` | fills | `color/background` |
| `type/paragraph-lg/query` | fills | `color/foreground` |
| `type/paragraph-sm/placeholder-hint` | fills | `color/muted-foreground` |
| `button/primary` | fills | `color/primary` |
| `type/label-md/button-text` | fills | `color/primary-foreground` |
| `chip/websites` · `chip/decks` · `chip/social` · `chip/print` | fills | `color/muted` |
| `type/label-xs/chip-1…4` | fills | `color/foreground` |
| `type/title-h6/section-title` | fills | `color/foreground` |
| `card/media-1…4` | fills | `color/muted` |
| `type/label-sm/card-title-1…4` | fills | `color/foreground` |
| `type/paragraph-xs/card-meta-1…4` | fills | `color/muted-foreground` |
| `nav/icon-discover` | fills | `color/foreground` |
| `nav/label-discover` | fills | `color/foreground` |
| `nav/icon-search` · `nav/icon-saved` · `nav/icon-me` | fills | `color/muted-foreground` |
| `nav/label-search` · `nav/label-saved` · `nav/label-me` | fills | `color/muted-foreground` |

## Type map — 24 text nodes, every size token-resolved

| Node | `font-size/*` token | Family / style | lh / tracking |
|---|---|---|---|
| `type/paragraph-xl/back` | `paragraph-xl` | Inter Regular | 32 / −0.36 |
| `type/title-h6/screen-title` | `title-h6` | **Fauna One Regular** | 28 / 0 |
| `type/title-h6/section-title` | `title-h6` | **Fauna One Regular** | 28 / 0 |
| `icon/account` | `paragraph-lg` | Inter Regular | 24 / −0.27 |
| `type/paragraph-lg/query` | `paragraph-lg` | Inter Regular | 24 / −0.27 |
| `type/paragraph-sm/placeholder-hint` | `paragraph-sm` | Inter Regular | 20 / −0.08 |
| `type/label-md/button-text` | `label-md` | Inter Medium | 24 / −0.18 |
| `type/label-sm/card-title-1…4` | `label-sm` | Inter Medium | 20 / −0.08 |
| `type/label-xs/time` | `label-xs` | Inter Medium | 16 / 0 |
| `type/label-xs/chip-1…4` | `label-xs` | Inter Medium | 16 / 0 |
| `nav/label-discover` · `nav/label-search` · `nav/label-saved` · `nav/label-me` | `label-xs` | Inter Medium | 16 / 0 |
| `type/paragraph-xs/card-meta-1…4` | `paragraph-xs` | Inter Regular | 16 / 0 |

## Radius map
Root frame + all **18** non-text shapes → `radius/md` (0px). No literal radius anywhere.

## Spacing
`button/primary` is a real **auto-layout** frame — `HORIZONTAL`, centred both axes, padding `8/16` per the DESIGN.md Button `md` contract (`padding: 10px 16px`; 8px vertical used so the label stays vertically centred in the 48px control), `itemSpacing 8`. All gaps are multiples of 4 from the `Workshop Spacing` scale. Minimum section gap ≥ 24px (`spacing/xl`).

---

## Remaining hardcoded values — the complete list, with justification

| What | Count | Why it survives | Resolvable? |
|---|---|---|---|
| `cornerRadius` on text nodes | 24 | Text nodes have no corners. Nothing to bind. | N/A — not a value |
| `lineHeightPx` | 24 | **No `line-height/*` variable exists.** `Workshop Type` declares only `font-size/*` — 16 float variables, no leading tokens. Values taken exactly from the DESIGN.md line-height ratios. | Needs a new token group — see gap 1 |
| `letterSpacingPx` | 24 | **No `letter-spacing/*` variable exists.** Same cause; values from DESIGN.md. | Needs a new token group — see gap 1 |
| `paddingLeft/Right/Top/Bottom` on the button | 4 | Bound to the spacing scale **by value** (8/16 = `spacing/sm`/`spacing/lg`) but **not variable-bound**: there is no `boundVariables` path for padding on a frame through this fork's `set_bound_variable` tool. Value is correct and on-scale. | Fork change needed |
| Border geometry | — | 1px rings built as fill-bound rects (`input/ring`, `border/header`, `border/bottom-bar`) because **`set_bound_variable` has no `stroke` field** — no `strokeWeight` bind exists either. Colour is 100% token-bound; the 1px thickness is literal. | Fork change needed |
| Hex literals | **0** | Every colour is bound. The hexes passed at creation were overwritten by bindings. | ✅ fully resolved |

**Zero unexplained hardcoded values.** Everything literal is either structurally un-bindable (text corners) or a documented gap in the token set or the tool surface.

---

## Gaps this work exposed

1. **`Workshop Type` has no line-height or letter-spacing variables** — only `font-size/*`. DESIGN.md specifies both per size, so they are currently hand-applied per node. 24 line-heights and 24 trackings would otherwise drift the moment anyone edits one node. Recommend a `line-height/*` and `letter-spacing/*` float group.
2. **`set_bound_variable` cannot bind `stroke`, `strokeWeight`, or padding** — so borders are simulated with rings and padding is set by value. Two of the four things the run sheet asks to resolve from tokens ("every fill, border, padding, radius") are only *value*-correct for border and padding, not bindings.
3. **No `set_text_style` tool** — the 16 text styles cannot be applied, only created. Type is token-resolved via `font-size/*` variables plus explicit family/tracking/leading.
4. **`boundVariables` is unreadable after the fact** — `get_node` omits it, so verification depends on the write response. Recommend exposing it in the serializer to make audit independent of the write path.

## Untouched / not mine
These appeared on the page during the session and were **not** created by this work — left alone: `4:1145` (a duplicate "C — Discovery-led" frame at 1200,941), `4:1137`/`4:1140`/`4:1143` (`image 1/2/3`), `4:1190` (`Text` at 0,0).

# DESIGN.md — STAGE

> **STAGE** — *Prompt a space through time.*
> AI-generated 4D spatial scenes (3D space + playable timeline), exported to your stack (glTF / USD / timeline JSON).

This document is the single source of truth for the product's visual language.
It is generated and constraint-tested — never hand-edited for aesthetics.
The governing principle is **anti-slop**: every choice must be impossible to drift into generic SaaS blue.

---

## 1. Founding constraint — The Color Law

Chrome **never** uses blue, cyan, purple, or red.

- **Forbidden hue bands:** red 345°–15°, blue/cyan 180°–270°, purple 270°–345°.
- **Allowed hue band:** 15°–180° (yellow → orange → green).
- **Exemption:** near-achromatic ink tints (paper/ink register) regardless of hue.
- **Work imagery** (user scenes, renders) is exempt.
- **Enforced by:** `test/color-law.test.ts` — pure hex→HSL math. A forbidden hue in chrome fails CI.

This is the signature anti-slop rule. It makes the palette structurally distinctive.

## 2. Palette — 9 tokens

| Token | Hex | Role |
|-------|-----|------|
| `paper` | `#F7F3EC` | warm paper ground (light bg) |
| `paper-1` | `#EFEAE0` | recessed panel / surface |
| `ink` | `#16130F` | near-black warm ink (text) |
| `ink-1` | `#3D3A34` | secondary text |
| `ink-2` | `#6E6A61` | tertiary / disabled |
| `ink-3` | `#A8A399` | hairlines, placeholders |
| `riso-yellow` | `#FFE800` | spot — highlight / CTAs |
| `riso-orange` | `#FF6C2F` | spot — primary action / energy |
| `riso-green` | `#00A55C` | spot — success / go |

**Formula:** achromatic paper+ink ground + **one** Riso spot per composition.
Never two spots competing. The spot is the accent, not the identity.

### Dark theme
| Token | Hex |
|-------|-----|
| `paper` | `#16130F` |
| `paper-1` | `#211D18` |
| `ink` | `#F7F3EC` |
| `ink-1` | `#C7C2B6` |
| `ink-2` | `#8A857A` |
| `ink-3` | `#57534C` |
| spots | unchanged (Riso spots read on both grounds) |

## 3. Typography — two families, register-split

| Family | Use | Weights |
|--------|-----|---------|
| **Archivo** variable | display, body, UI | 100–900 |
| **IBM Plex Mono** | labels, meta, nav rail, code, timestamps | 400/500/600 |

- No third family. No Inter. No system-ui fallback in product chrome.
- Self-hosted `woff2` only.
- "Expanded" feel comes from **weight + tracking**, never a width axis.

### Type ladder (light, rem)
| Token | Size | Line-height | Tracking | Use |
|-------|------|-------------|----------|-----|
| `--type-label` | 0.82rem | 1.2 | +0.04em | chips, mono labels |
| `--type-meta` | 0.95rem | 1.3 | +0.02em | meta, nav |
| `--type-body` | 1.2rem | 1.55 | 0 | body copy |
| `--type-display` | clamp(2.4rem, 6vw, 5.8rem) | 0.92 | -0.03em | hero |

## 4. Spacing & layout

- **Base step:** Tachyons scale `0 .25 .5 1 2 4 8 16rem`.
- **Engineering scale:** `--space-1..6` on a `0.4rem` base (`--space-1`=.4rem … `--space-6`=6.4rem).
- **Page margins:** `--edge: clamp(1.4rem, 6vw, 8rem)`.
- **Construction grid:** `--rig-v-*` / `--rig-h-*` custom properties for canvas/editor alignment.

## 5. Component tokens

Built from the kernel properties `--border-w`, `--radius`, `--shadow`, `--surface`, `--line`, `--spot`.

### Buttons
| Variant | BG | Text | Border | Use |
|---------|----|------|--------|-----|
| `primary` | `riso-orange` | `ink` | none | hero CTA, buy |
| `secondary` | transparent | `ink` | `--border-w` solid `ink-2` | actions |
| `ghost` | transparent | `ink-1` | none | toolbar |
| `chip` | `paper-1` | `ink-1` | `--border-w` `ink-3` | filters, tags |

Radius: `--radius` (4px essential, 0px brutal, 12px clay). No pill buttons.
Hover: `--spot` underline or `paper-1` fill — never glow.

### Inputs / fields
- BG `paper-1`, border `--border-w` `ink-3`, focus border → `riso-orange`.
- Mono label above, Archivo value inside.
- No box-shadow on focus — color change only.

### Cards / panels
- BG `paper-1`, border `--border-w` `ink-3`, `--radius`.
- Header: mono label + value. Body: Archivo.
- The editor's side panels are `paper-1` recessed surfaces.

### Canvas (the editor surface)
- BG `paper` with a faint `--ink-3` construction grid.
- Objects: flat fills from the allowed hue band, no gradients.
- Selection: `riso-orange` outline, no glow.
- Playhead on timeline: `riso-orange` line.

## 6. Motion

| Token | Value | Feel |
|-------|-------|------|
| `--dur` | 0.18s brutal / 0.5s essential / 0.6s clay | per-mode |
| `--ease` | sharp / smooth / spring(0.34,1.56,0.64,1) | per-mode |
| View transitions | cross-document MPA | — |

- Timeline scrubbing: **instant** (no tween) — playhead tracks cursor 1:1.
- Object entrance: `--dur` ease-out translate, never scale-from-zero.
- Honor `prefers-reduced-motion`: kill all non-essential motion.

## 7. Mode kernels × theme

- **Modes** (full token kernels): `essential` / `brutal` / `clay` / `generative`. Default for STAGE = **brutal** (sharp, engineering, print-shop).
- **Theme**: `light` / `dark`, orthogonal to mode.
- **Switch:** two attribute writes on `:root` — `data-mode="brutal"` + `data-theme="light"`. GPU-cheap, no re-render.

## 8. Anti-slop checklist (CI-enforced)

- [ ] No blue/cyan/purple/red in chrome (color-law test).
- [ ] No Inter / system-ui in product.
- [ ] No gradient buttons or hero gradients.
- [ ] No drop-shadows as the primary affordance.
- [ ] Max one Riso spot per composition.
- [ ] Timestamps and numeric readouts in Plex Mono.

## 9. Product chrome map

| Surface | Treatment |
|---------|-----------|
| Top nav | `paper`, mono labels, `ink-3` bottom border |
| Hero | `paper`, Archivo display, single `riso-orange` CTA |
| Editor canvas | `paper`, construction grid, flat hue-band objects |
| Side panels | `paper-1` recessed, mono headers |
| Timeline | `paper-1`, mono seconds, `riso-orange` playhead |
| AI prompt bar | `paper-1`, Plex Mono input, `riso-orange` generate button |
| Store cards | `paper-1`, mono meta, flat swatch thumbnails |
| Footer | `paper`, `ink-2` mono |

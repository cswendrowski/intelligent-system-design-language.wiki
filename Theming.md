# Theming & Styles

ISDL lets you control a system's look **from the source `.isdl` file** — no hand-editing generated CSS. You declare a small vocabulary of style tokens and ISDL compiles them into the sheet. There are three layers, from simplest to most powerful:

1. **Theme tokens** — `config { theme { ... } }` for system-wide defaults, and a per-field `theme: { ... }` override. Covered on this page.
2. **Sidecar stylesheets** — `sheetStyles` / `globalStyles` SCSS files for bespoke atmosphere (web fonts, grain, shadows, chat cards) a token can't express. [Below](#sidecar-stylesheets).
3. **`custom.css`** — the regeneration-safe escape hatch for anything else. See [Custom Code & Styles](Custom-Code).

> [!TIP]
> Reach for the highest layer that does the job. Many systems only need a `theme { }` block.

---

## The `theme { }` block

Declared inside [`config`](Config). Every token compiles to a `--isdl-*` CSS custom property and is applied with a sensible fallback, so **an unthemed system looks exactly as it did before** — tokens only change what you set.

```isdl
config Noir {
    id = "blackwater-files"
    label = "Blackwater Files"

    theme {
        // palette roots
        primary: #c9a227,
        background: #16130f,
        text: #d6cfbf,

        // grouped component blocks
        border  { color: #3a3128, radius: 0 },
        font    { family: "'Special Elite', monospace" },
        heading { color: #c9a227, font: "'Oswald', sans-serif", transform: "uppercase" }
    }
}
```

The vocabulary is a **hybrid**: flat *palette roots* for the colors used everywhere, plus *grouped component blocks* whose inner names are plain CSS sub-properties.

### Palette roots

| Token | Sets | Notes |
|-------|------|-------|
| `primary: #hex` | The system's lead color | Paints the field highlight edge; also the default for the per-document color picker. |
| `secondary: #hex` | Picker seed | Default for the secondary color picker (whole-sheet). |
| `tertiary: #hex` | Picker seed | Default for the tertiary color picker (whole-sheet). |
| `background: #hex` | The sheet surface color | Paints the whole sheet (window + Vuetify app + page texture). |
| `text: #hex` | Body text color | Propagates through every component. |

### Grouped component blocks

Each block styles one target; the inner names are the plain CSS sub-property, so the block name supplies the prefix.

| Block | Properties | Styles |
|-------|-----------|--------|
| `border { }` | `color: #hex`, `width: <px>`, `radius: <px>` | The field wrapper's border + corner rounding. |
| `font { }` | `family: "<stack>"`, `size: <px>` | The body font and base text size. |
| `heading { }` | `color: #hex`, `font: "<stack>"`, `size: <px>`, `transform: "<css>"` | Card titles and the document name. `transform` is a CSS value like `"uppercase"`. |
| `disabledText { }` | `color: #hex`, `size: <px>` | Play-mode (read-only) field text. See [Readable play mode](#readable-play-mode). |
| `width { }` | `min: <px>`, `max: <px>` | A field wrapper's min/max width. **Per-field only** — see [Scope](#token-scope). |
| `height { }` | `min: <px>`, `max: <px>` | A field wrapper's min/max height. **Per-field only.** |

### Sizes & units

Size-like values accept a bare number (treated as pixels) **or** an explicit `px` literal:

```isdl
border { width: 2, radius: 6 }        // 2px, 6px
width  { min: 120px, max: 240px }      // explicit px
```

> [!NOTE]
> Sizes are pixel-based today. Other CSS units (`%`, `em`, `vw`) are not yet supported in tokens — use a [sidecar stylesheet](#sidecar-stylesheets) if you need them.

### Punctuation

Entries are **comma-separated**, exactly like every other parameter list in ISDL — both the top-level tokens and the entries inside a group. (No trailing comma after the last entry.)

```isdl
theme {
    primary: #c9a227,
    border  { color: #3a3128, width: 2, radius: 6 }
}
```

The one bit of latitude is **optional**: a group may be written with or without a colon before its brace, so both `border { … }` and `border: { … }` parse — use whichever reads best.

---

## Per-field overrides

Any [field](Fields) can carry a `theme: { }` param that overrides the theme **for that field only**, using the same grouped vocabulary:

```isdl
// Luck gets a blood-red edge, beating the global amber — on this field alone.
attribute Luck(theme: { primary: #8b1e1e })

// A wider, bordered, taller number field.
number Health(theme: {
    primary: #c0392b,
    border:  { color: #c0392b, width: 3px, radius: 8px },
    width:   { min: 120px, max: 240px },
    height:  { min: 40px }
})
```

A per-field value cascades over the global default automatically.

### Token scope

The `theme { }` and `theme: { }` blocks share one grammar, but not every token makes sense in both places. ISDL **validates** this and reports an error if you cross the line:

| Tokens | Allowed in `config { theme }` | Allowed in field `theme:` |
|--------|:---:|:---:|
| `primary`, `border` | ✅ | ✅ |
| `width`, `height` | ❌ (a field-sizing concept) | ✅ |
| `secondary`, `tertiary`, `background`, `text`, `font`, `heading`, `disabledText` | ✅ | ❌ (whole-sheet concepts) |

The rule of thumb: a token works **per-field** only if it visibly affects an individual field. Sheet-wide chrome (body font, surface, headings, the color pickers) is **config-only**; field sizing (`width`/`height`) is **field-only**.

```isdl
// ❌ error: 'width' sizes an individual field, not the whole system
config T { theme { width { min: 100px } } }

// ❌ error: 'background' is a whole-sheet token with no per-field effect
number Foo(theme: { background: #222222 })
```

---

## Theming layout containers

`row`, `column`, and `section` accept a `theme: { }` too — for **sizing and box chrome on the container itself**, using the same vocabulary. Unlike field and global themes (which compile to inheriting `--isdl-*` variables), a container's theme compiles to a plain inline `style="…"` of real CSS on that element, so **it sizes the container without leaking into the fields nested inside it**.

```isdl
// A constrained row, a sized column, and a bordered section card.
row(theme: { width: { max: 800px }, height: { min: 120px } }) {

    section Vitals(theme: {
        width:  { max: 640px },
        border: { color: #c9a227, width: 2px, radius: 12px },
        background: #1a1410,
        text:   #f0e6d2
    }) {
        column(theme: { width: { min: 80px, max: 160px } }) {
            number Health
        }
    }
}
```

Each container accepts a different slice of the vocabulary — and ISDL validates it:

| Tokens | `row` / `column` | `section` |
|--------|:---:|:---:|
| `width`, `height` | ✅ | ✅ |
| `border` | ❌ | ✅ |
| `background`, `text` | ❌ | ✅ |
| `primary`, `font`, `heading`, `disabledText`, … | ❌ | ❌ |

A **row** and a **column** are pure layout, so they only take **sizing** (`width` / `height`). A **section** is a visible card, so it additionally takes the box chrome that paints that card — `border`, `background`, and `text`. (A section's chrome lands on its inner `<v-card>`; see [Generated class names](#generated-class-names).)

```isdl
// ❌ error: a row only accepts sizing tokens
row(theme: { border: { color: #c9a227 } }) { … }

// ❌ error: 'font' is a whole-sheet token, not a section chrome token
section S(theme: { font: { family: "Roboto" } }) { … }
```

---

## Readable play mode

In **Play mode** most fields are disabled (read-only) by default unless marked otherwise so values can't be edited by accident. ISDL keeps that text **fully readable by default** — a solid dark on-field color at full opacity, rather than the faded gray Vuetify uses (which is hard to read). The "you can't edit this" cue comes from the missing border and caret, not from washed-out text.

Recolor or resize it with the `disabledText { }` block:

```isdl
theme {
    disabledText { color: #555555, size: 13 }
}
```

---

## Per-document color pickers

By default, each actor/item sheet has a **Setup Colors** button letting players pick their own `primary` / `secondary` / `tertiary` colors (stored per document). Those pickers default to your theme's palette values, and a player's pick overrides the theme for their sheet.

For an **art-directed** system whose look should be fixed, turn the pickers off in [`config`](Config):

```isdl
config Noir {
    id = "blackwater-files"
    userColors = false   // no per-document color pickers; the theme is the law
}
```

---

## Sidecar stylesheets

When a token can't express what you want — a loaded web font, film grain, a vignette, hard shadows, a chat-card tweak — point `config` at one or both sidecar `.scss` files that live next to your `.isdl`. They differ only in **scope**:

```isdl
config Noir {
    id = "blackwater-files"
    sheetStyles  = "noir.scss"          // scoped to the character sheets
    globalStyles = "noir-global.scss"   // scoped to the whole system (chat cards, dialogs, …)
}
```

| Option | Scoped under | Use for |
|--------|-------------|---------|
| `sheetStyles` | `.<id>.vue-application` | The generated character sheets — field tweaks, sheet atmosphere, display type. |
| `globalStyles` | `.<id>` | **Every** surface the system renders — sheets *and* chat cards, dialogs, datatables, prompts. The only way to style non-sheet surfaces like chat cards. |

ISDL compiles each with the same Sass pipeline it uses internally and **auto-scopes** every rule under the relevant selector, so a careless rule can't leak into other systems or core Foundry UI. Leading `@use` / `@import` (e.g. a Google Font) are hoisted to the top so they load correctly.

Your sidecar can reference the theme tokens via their CSS variables:

```scss
// noir.scss — bespoke atmosphere the tokens can't express
@import url('https://fonts.googleapis.com/css2?family=Special+Elite&display=swap');

.window-content {
    // film grain over the themed surface
    &::after {
        content: "";
        position: absolute; inset: 0; pointer-events: none;
        background: radial-gradient(ellipse at center, transparent 55%, rgba(0,0,0,.75) 100%);
    }
}

// reuse the theme's lead color for a bespoke rule
.section .v-card-title {
    letter-spacing: 0.18em;
    border-bottom: 1px solid var(--isdl-primary);
}
```

---

## Generated class names

Every element ISDL renders carries **stable, predictable classes** so a [sidecar stylesheet](#sidecar-stylesheets) or [`custom.css`](Custom-Code) can target it without inspecting the generated HTML. The pattern is always `.isdl-<type>` (every element of that type) plus, where the element is named, `.isdl-<type>-<name>` (that one element, name lowercased).

| Element | Always-on class | Named class | Notes |
|---------|-----------------|-------------|-------|
| **Field** (any type) | `.isdl-field` | `.isdl-field-<name>` | On the field's component root. `.isdl-field` is what the theme tokens themselves consume; `.isdl-field-<name>` is where a per-field `theme:` override lands. |
| **Section** | `.isdl-section` | `.isdl-section-<name>` | On the outer grid cell (`<v-col>`). The visible box is the inner `<v-card>` — a section's `theme:` and borders paint **the card**, so target `.isdl-section-<name> .v-card` for box chrome. Also still carries the legacy `.section` class. |
| **Row** | `.isdl-row` | — | Rows are unnamed, so there's no per-row class. On the `<v-row>`. |
| **Column** | `.isdl-column` | — | Columns are unnamed. On the `<v-col>`. |

```scss
// sheetStyles.scss — target by stable class, no generated-markup guesswork
.isdl-field-health { font-weight: 700; }          // one specific field
.isdl-field { letter-spacing: 0.01em; }           // every field

.isdl-section-attributes .v-card {                // one section's visible box
    box-shadow: 0 0 12px var(--isdl-primary, #0003);
}
.isdl-row    { gap: 0.5rem; }                      // every row
.isdl-column { align-content: start; }            // every column
```

// Todo: all of the .isdl-number class names and such

> [!NOTE]
> `<name>` is the ISDL name **lowercased**, with no spaces (names are single identifiers). A field `MaxHealth` → `.isdl-field-maxhealth`; a section `Status Effects` isn't possible (names can't contain spaces), but `StatusEffects` → `.isdl-section-statuseffects`.

These classes are **not** the same thing as the `theme: { }` tokens. The tokens are the high-level, validated, cross-version way to style; the classes are the low-level escape hatch for when a token doesn't exist for what you want. Prefer tokens; reach for the classes from a sidecar when you must.

---

## CSS variable reference

Every token compiles to a `--isdl-*` custom property on the sheet root (global) or the `.isdl-field-<name>` wrapper (per-field). These are the names to reference from a [sidecar stylesheet](#sidecar-stylesheets) or [`custom.css`](Custom-Code):

| Token | CSS variable |
|-------|--------------|
| `primary` | `--isdl-primary` |
| `secondary` / `tertiary` | `--isdl-secondary` / `--isdl-tertiary` |
| `background` | `--isdl-background` |
| `text` | `--isdl-text` |
| `border { color }` | `--isdl-border` |
| `border { width }` | `--isdl-border-width` |
| `border { radius }` | `--isdl-radius` |
| `font { family }` | `--isdl-font` |
| `font { size }` | `--isdl-font-size` |
| `heading { color / font / size / transform }` | `--isdl-heading-color` / `-font` / `-size` / `-transform` |
| `disabledText { color / size }` | `--isdl-disabled-color` / `--isdl-disabled-size` |
| `width { min / max }` | `--isdl-width-min` / `--isdl-width-max` |
| `height { min / max }` | `--isdl-height-min` / `--isdl-height-max` |

Every field also carries two stable classes you can target: `.isdl-field` (on every field) and `.isdl-field-<name>` (the specific field, lowercased).

> [!NOTE]
> A token's variable only holds the value **you set** in `theme { }`. The color tokens `--isdl-primary`, `--isdl-text`, and `--isdl-disabled-color` are always defined (they carry a sensible default until themed); the rest are undefined until set, and the generated styles supply their default via a `var(token, fallback)` fallback. So when you reference a token from a sidecar or `custom.css`, **include your own fallback** for the ones that may be unset — e.g. `var(--isdl-border, #ccc)`.

---

## See also

- [Config](Config) — where `theme`, `styles`, and `userColors` live
- [Fields](Fields) — the per-field params that accept `theme:`
- [Custom Code & Styles](Custom-Code) — the `custom.css` / `custom.mjs` escape hatch and the full styling-tier breakdown

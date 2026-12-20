# Actuar · Brand System

Actuar brand assets and usage rules: full logo, symbol, wordmark, gradients and print sheet, in SVG, PNG and vector PDF.

`index.html` is the brand system page (in Portuguese), with usage rules, measured contrast, tokens and every download. It is live at https://actuar.github.io/brand-system/. `the-new-brand.html` is the page that presents the rebrand.

File names are in Portuguese on purpose: the pages at https://actu.ar link to these files by name.

---

## Color concept

The symbol carries the color and the wordmark carries the name. The name steps back into a dark neutral so the colored symbol leads: it is the distinctive asset of the brand.

The neutral is not pure black (`#000000` is harsh and cheap on a brand). It is a **blue-tinted near-black** `#0A1130`, still inside the structure/blue family of the system. A neutral with an accent, not a generic one.

| Role | Color | Meaning |
|---|---|---|
| Orange | `#FB5423` | energy & action: the human |
| Blue | `#1B2FEB` | trust & structure: the core |
| Cyan | `#1FEFFF` | movement & recurrence: the flow |
| Wordmark | `#0A1130` | blue-tinted near-black: the base |
| White | `#FFFFFF` | reverse / paper |

---

## Structure

```
brand-system/
├── index.html      Brand system (full page)
├── logo/           Full lockup (symbol + wordmark)
├── wordmark/       Name only, no symbol
├── symbol/         Symbol only (mark/icon) + .ico favicons
├── gradient/       Symbol, wordmark and block in gradient (2 and 3 colors), for expressive pieces
├── comemorativas/  Themed logos for special dates (Brazil, Valentine's Day, Halloween)
├── print/          Multi-page PDF ready for print vendors
├── wallpapers/     Wallpapers, desktop and mobile (coming soon)
└── social/         Social media templates (coming soon)
```

### logo/ · full lockup

| File | Use |
|---|---|
| `actuar-logo-cor-fundo-claro` | Color symbol + `#0A1130` name, on light/white backgrounds. **Default.** |
| `actuar-logo-cor-fundo-escuro` | Color symbol + white name, on blue/dark backgrounds or photos. |
| `actuar-logo-mono-escura` | All `#0A1130` (1 ink), on light backgrounds. Stamps, fax, one-color print. |
| `actuar-logo-mono-branca` | All white (1 ink), on dark backgrounds. |

### wordmark/ · name only

| File | Color | Use |
|---|---|---|
| `actuar-wordmark-claro` | `#0A1130` | Primary, on light backgrounds. Contrast 18.5:1. |
| `actuar-wordmark-branca` | `#FFFFFF` | Reverse, on dark/blue backgrounds. |
| `actuar-wordmark-vibrante` | `#1B2FEB` | Optional, marketing pieces. Contrast 7.92:1. |

### symbol/ · symbol only

The mark alone, without the name, for favicons, app icons, avatars and small spaces.

| File | Use |
|---|---|
| `actuar-simbolo-cor` | Color (orange/blue/cyan). Works on light **or** dark backgrounds. Default. |
| `actuar-simbolo-escuro` | Single-color `#0A1130`, on light backgrounds. |
| `actuar-simbolo-branco` | Single-color white, on dark backgrounds. |

Each version ships a multi-resolution `.ico` (16 to 256 px), plus a generic `favicon.ico` (the color one). Usage: `<link rel="icon" href="favicon.ico">`.

### gradient/ · gradient versions

Symbol and wordmark with the brand colors in a gradient. For covers, campaigns and expressive moments, **never as the primary signature**.

| File | Ramp |
|---|---|
| `actuar-simbolo-gradiente-2cor` | Orange → cyan (`#FB5423 → #1FEFFF`), more direct and contrasted. |
| `actuar-simbolo-gradiente-3cor` | Orange → blue → cyan (`#FB5423 → #1B2FEB → #1FEFFF`), the full spectrum. |
| `actuar-wordmark-gradiente-2cor` | Orange → cyan. |
| `actuar-wordmark-gradiente-3cor` | Orange → blue → cyan. |
| `actuar-bloco-gradiente-2cor` | Block (symbol and wordmark stacked) in orange → cyan. |
| `actuar-bloco-gradiente-3cor` | Block in orange → blue → cyan. |

> The gradient wordmark goes against the base rule (the name steps back into the dark). Keep it for expressive pieces and use the solid wordmark in the standard signature. SVG and PNG only, no PDF, because the gradient does not reproduce well in CMYK.

### comemorativas/ · themed logos

Special versions of the logo for commemorative dates and seasonal campaigns. Occasional use, **never as the institutional signature**.

| File | Theme |
|---|---|
| `actuar-logo-brasil` | Brazil: green and yellow, civic dates. |
| `actuar-logo-dia-dos-namorados` | Valentine's Day (Dia dos Namorados). |
| `actuar-logo-halloween` | Halloween. |

> **Never** the solid wordmark in orange or cyan. Orange would say "action/impulse" and cyan would say "movement/recurrence" (and it disappears on white, 1.41:1). The symbol is the energy and the wordmark is the base.

---

## Download

The whole kit in one file: [actuar-brand-kit.zip](https://github.com/Actuar/brand-system/releases/latest/download/actuar-brand-kit.zip). It is rebuilt automatically on every change to `main` and holds `logo/`, `wordmark/`, `symbol/`, `gradient/`, `comemorativas/`, `print/` and this README.

## Formats

- **SVG**: vector, for web and screens. Transparent background.
- **PNG**: bitmap with transparency, for quick use (slides, docs).
- **PDF**: outlined vector, for print.
- **ICO**: multi-resolution favicon (symbol), 16 to 256 px.

> Gradients ship in SVG and PNG only, no PDF, because the gradient does not reproduce well in CMYK.

## Print

`print/actuar-folha-de-impressao.pdf` holds the 8 outlined pieces plus the Pantone / CMYK equivalence table.

| Color | HEX | Pantone (C) | CMYK |
|---|---|---|---|
| Orange | `#FB5423` | 165 C | 0 · 75 · 90 · 0 |
| Blue | `#1B2FEB` | 2727 C | 85 · 70 · 0 · 0 |
| Cyan | `#1FEFFF` | 306 C | 55 · 0 · 5 · 0 |
| Wordmark | `#0A1130` | 2767 C | 100 · 90 · 40 · 50 |
| White | `#FFFFFF` | | paper |

> Approximate values, files are RGB. Assign the ICC profile and export PDF/X at the print vendor, and confirm Pantone against a physical swatch book before any print run.

---

## Tokens (CSS)

```css
:root {
    /* Brand */
    --brand-orange: #FB5423;   /* energy & action · the human */
    --brand-blue:   #1B2FEB;   /* trust & structure · the core */
    --brand-cyan:   #1FEFFF;   /* movement & recurrence · the flow */
    --brand-white:  #FFFFFF;

    /* Wordmark */
    --brand-wordmark:         #0A1130;   /* primary · blue-tinted near-black */
    --brand-wordmark-reverse: #FFFFFF;   /* reverse on dark/blue */
    --brand-wordmark-vibrant: #1B2FEB;   /* optional · colored version (marketing) */

    /* Gradients (expressive pieces) */
    --brand-gradient-2: linear-gradient(100deg, #FB5423, #1FEFFF);
    --brand-gradient-3: linear-gradient(100deg, #FB5423, #1B2FEB 52%, #1FEFFF);

    /* Display P3 (modern screens) */
    --brand-orange-p3: color(display-p3 0.9110 0.3776 0.2157);
    --brand-blue-p3:   color(display-p3 0.1235 0.1823 0.8852);
    --brand-cyan-p3:   color(display-p3 0.4424 0.9236 0.9880);
}
```

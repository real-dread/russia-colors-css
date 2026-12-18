<p align="center"><a href="https://jino.ru/"><picture><source media="(prefers-color-scheme: dark)" srcset="jino-logo-dark.svg"><img src="jino-logo.svg" alt="Jino — cloud technologies" width="240"></picture></a></p>

# Russia Colors 2027 CSS

**A tiny classless CSS framework for building UI in the official _Colors of Russia 2027_ palette.**

Add one stylesheet to plain, semantic HTML and get a finished, accessible page — headings, text, links,
buttons, forms, tables, code, navigation, light and dark themes — in the five national colours of 2027.
No classes, no build step, no JavaScript. About 10 KB minified.

![Screenshot of Russia Colors 2027 CSS](screenshot.png)

## The palette

_Colors of Russia 2027_ is the national colour palette for 2027. It was presented on **30 November 2026** by the
Council for the Development and Promotion of the New Russian Style in Public Space at the National Center
«Russia». Each of the five shades is tied to an event, phenomenon or image that matters to the country in 2027.
The palette is the first step towards a national colour system for design, architecture and the urban
environment, and a new one will be chosen every year.

| | Colour | HEX | RGB | CMYK | CSS variable | Meaning |
|---|---|---|---|---|---|---|
| 🟥 | **Victory Carnation** | `#DC052D` | 220, 5, 45 | 7, 100, 91, 1 | `--rc-carnation` | A colour of the grateful memory of generations and of the strength of a people able to withstand any trial. Red carnations are brought to memorials and laid at the Eternal Flame; 2027 marks 85 years since the Battle of Stalingrad, which opened the way to Victory. In Russian culture red has long stood for beauty and celebration. |
| 🟧 | **Amur Tiger** | `#DF8E4C` | 223, 142, 76 | 10, 51, 80, 0 | `--rc-tiger` | A colour of strength, courage and harmony with nature. The Amur tiger is one of the best-known symbols of the Russian Far East; on the brink of extinction in the 20th century, its population has recovered thanks to protection. Yellow-orange conveys energy, movement and the warmth of the sun. |
| 🟩 | **Ural Malachite** | `#005F53` | 0, 95, 83 | 90, 40, 67, 29 | `--rc-malachite` | A colour of depth and creation, of craftsmanship and diligence. Deep green recalls the forests, mountains and hidden treasures of the Urals, the stone-cutters who turned stone into works of art, and Pavel Bazhov's tales that made the image of the Urals known far beyond the region. |
| 🟦 | **Aivazovsky Blue** | `#5E848C` | 94, 132, 140 | 67, 37, 39, 5 | `--rc-aivazovsky` | A colour of faith, hope, development and change. It is tied to the Black Sea and the canvases of Ivan Aivazovsky, whose 210th anniversary falls in 2027, and blends the shades of storm waves, thunderclouds and clear sky: a reminder that light can be seen even in hard times. |
| ⬜ | **Russian Arctic** | `#D5E3EB` | 213, 227, 235 | 15, 5, 4, 0 | `--rc-arctic` | A colour of purity, resilience, reliability, scale and wide-open horizons. Grey-blue conveys the austere beauty of the North, where ice, snow, water and sky change with the season and the weather. The Arctic means natural resources, transport routes, science and infrastructure, and is home to indigenous peoples who keep their traditions. |

## Installation

Download [`russia-colors.min.css`](russia-colors.min.css) and link it from the `<head>` of your page:

```html
<link rel="stylesheet" href="russia-colors.min.css">
```

That's it — write ordinary HTML. Open [`index.html`](index.html) to see every element styled.

## How the palette is applied

The framework maps the palette onto interface roles. Every text/background pair meets **WCAG 2.1 AA** contrast
(4.5:1 or better).

| Role | Light theme | Dark theme |
|---|---|---|
| Links, buttons, focus (`--accent`) | Ural Malachite `#005F53` — 7.6:1 | Amur Tiger `#DF8E4C` — 6.5:1 |
| Hover (`--accent-hover`) | darker Ural Malachite `#00483F` | lighter Amur Tiger `#F0B98A` |
| Borders (`--border`) | Aivazovsky Blue `#5E848C` | Aivazovsky Blue `#5E848C` |
| Secondary text (`--text-light`) | darker Aivazovsky Blue `#4F6E75` — 5.5:1 | `#A9BFC6` |
| Block backgrounds (`--accent-bg`) | Russian Arctic tint `#ECF2F6` | `#18302E` |
| Inline code (`--code`) | Victory Carnation `#DC052D` — 5.1:1 | lightened Carnation `#FF6F86` |
| Highlighted text (`<mark>`) | Amur Tiger tint `#F1CCAE` | Amur Tiger `#DF8E4C` |
| Disabled controls (`--disabled`) | Russian Arctic `#D5E3EB` | `#0B1716` |

The dark theme switches on automatically with the visitor's system setting (`prefers-color-scheme: dark`).

## Using the colours in your own styles

All five colours are exposed as CSS custom properties, so your own components stay on-palette:

```css
.badge   { background: var(--rc-carnation); color: #fff; }
.callout { background: var(--rc-arctic); border-left: 4px solid var(--rc-aivazovsky); }
.price   { color: var(--rc-malachite); }
```

To change how the framework uses them, override the role variables after including the stylesheet:

```css
:root {
  --accent: var(--rc-carnation);   /* red links and buttons */
  --accent-hover: #b8042a;
}
```

## Browser support

Any evergreen browser (Chrome, Edge, Firefox, Safari, Yandex Browser). Uses CSS custom properties.

## Credits and licence

Russia Colors 2027 CSS is a re-themed fork of **[Simple.css](https://github.com/kevquirk/simple.css)** by
Kev Quirk. All layout and element styles come from Simple.css; this fork replaces its colours with the
_Colors of Russia 2027_ palette, adds the palette variables and documents them. Thank you, Kev!

Released under the [MIT License](LICENSE), like the original.

Made by [Jino](https://jino.ru/) — cloud technologies.

This is an independent project. It is not affiliated with or endorsed by the National Center «Russia», the
Council for the Development and Promotion of the New Russian Style in Public Space, or any government body.
The palette's names and colour codes are used as published.

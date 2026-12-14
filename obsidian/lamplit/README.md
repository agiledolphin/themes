# Lamplit

English · [简体中文](README.zh-CN.md)

**One theme, twelve palettes.** Pick a scheme for dark mode and another for light mode, from any palette you like.

![Lamplit: palettes, outlines and Mermaid diagrams in each scheme's colors](highlights.gif)

## Get started

1. Install **Lamplit** from **Settings → Appearance → Themes → Manage**.
2. Install **Style Settings** from the Community Plugins list.
3. Open **Settings → Style Settings → Lamplit** and pick a **Dark Mode Scheme** and a **Light Mode Scheme**.

Without Style Settings you get Wonderland, and no way to switch palettes.

## Palettes

![The twelve palettes, each in dark and light](palettes.png)

| Palette | Dark | Light | After |
|---------|------|-------|-------|
| **Wonderland** | Underground, Office District | Lab | Murakami's *Hard-Boiled Wonderland*: ink black and a single brass accent (original) |
| **Merino** | Dark | Light | The Merino terminal themes: neutral grounds, GitHub Primer colors |
| **Big Wave** | Pipeline | Spray | Tatsuro Yamashita's *Big Wave*: ocean navy, spray white, a coral title |
| **Impression** | Havre | Brume | Monet's *Impression, Sunrise*: grey-green mist and one orange sun |
| **Bauhaus** | Weimar | Dessau | The Bauhaus: three primaries, solid blocks, square corners |
| **Shanghai** | Bund | Wukang | Shanghai across the Huangpu: river-ink ground, the Bund's gold, the Pearl's magenta |
| **Tuttomondo** | Subway | Pisa | After the 1989 mural *Tuttomondo* in Pisa: heavy outlines, hard shadows, solid tags and highlights |
| **Fuchun** | Shengshan | Wuyong | Huang Gongwang's *Dwelling in the Fuchun Mountains*: five shades of ink, a cinnabar seal, Kaiti headings and brush-stroke rules |
| **Walden** | Woods | Herbarium | Henry David Thoreau's *Walden*: deep pine and fern green, wild berry H1, herbarium paper |
| **Himalaya** | Everest, Moraine | Snowline | High Himalaya & Roerich's canvases: slate night, twilight moraine, summit gold H1, glacier cyan |
| **TokyoNight** | Storm, Night, Moon | Day | The official [tokyonight.nvim](https://github.com/folke/tokyonight.nvim) palette |
| **Catppuccin** | Mocha, Macchiato, Frappé | Latte | The official [Catppuccin](https://catppuccin.com) palette |

## Features

![Shape differences across Bauhaus, Tuttomondo and Fuchun](shapes.png)

- **Some palettes change shape, not just color**: Bauhaus has square corners and solid highlights; Tuttomondo draws heavy outlines and hard shadows, with solid tags and highlights; Fuchun sets headings in Kaiti, draws rules and highlights like brush strokes, and stamps tags and checked tasks as cinnabar seals
- **Same look in Reading view and Live Preview**: headings, code, tables, quotes, tags, highlights and links match
- **File type icons** in the file explorer: notes, images, canvases, bases, PDFs, audio and video
- **Mermaid diagrams in your scheme's colors**, in dark and light mode: flowcharts, sequence, pie, class, state, Gantt, ER, git and mindmap diagrams
- **Callouts**: all 13 official types, each with its own color
- **Obsidian's own colors follow the scheme too**: colored highlights, canvas cards, the graph view and the accent color in menus and buttons
- **Task states (13 icons)**: core round checkboxes plus 9 monochrome SVG icons that follow the scheme (see table below)
- **Note helper `cssclasses`**: per-note layout helpers for wide lines, image grids, centered images, relaxed tables and card grids (see table below)
- **Plugin styling**: themed [Omnisearch](https://github.com/scambier/obsidian-omnisearch) highlights and [Tasks](https://github.com/obsidian-tasks-group/obsidian-tasks) Flatpickr date picker in both dark and light modes
- **Print & PDF export**: clean page breaks for headings, code blocks, callouts, tables and Mermaid diagrams
- **Search highlights** in a color of their own, apart from highlighted text and the selection
- **Bilingual typography**: system sans (`-apple-system`) + PingFang SC → Hiragino Sans GB → Noto Serif SC, with `tabular-nums` in tables and ordered lists

The Style Settings page also offers **Hide Folder Icons**, **Hide File Icons**, **Color Folders**, **Use Default Mermaid Colors**, **Always Show Note Path** (by default the header path appears on hover), **Dim Images in Dark Mode** (full brightness on hover), **Cards Layout** (floating workspace cards) and **Heading Spacing** (`Compact` / `Balanced` / `Relaxed`, synced across Reading view and Live Preview).

### Note helpers (`cssclasses`)

Add any combination to a note's frontmatter:

```yaml
---
cssclasses: [wide, center-images]
---
```

| Class | Effect |
|-------|--------|
| `wide` | Expands readable line length to `1000px` |
| `full-width` | Expands readable line length to `100%` |
| `img-grid` | Lays out consecutive images in a paragraph as a responsive grid (Reading view) |
| `center-images` | Centers embedded images in Reading view and Live Preview |
| `table-relaxed` | Increases table line height to `1.8` for dense text |
| `cards` | Turns Markdown tables into a responsive card grid (Reading view) |

### Task states

| Syntax | Meaning | Syntax | Meaning |
|--------|---------|--------|---------|
| `- [ ]` | Unchecked | `- [?]` | Question |
| `- [x]` | Done | `- [!]` | Important |
| `- [/]` | In progress | `- [i]` | Info |
| `- [-]` | Cancelled | `- [*]` | Star |
| `- [>]` | Forwarded | `- [I]` | Idea |
| `- [<]` | Scheduled | `- ["]` | Quote |
| | | `- [b]` | Bookmark |

## Good to know

- **The picture above has Color Folders on.** It is off by default, and each scheme looks a little different when it is on.
- **Color Folders follows position, not name.** Each top-level folder takes the next of 8 colors from the scheme, so a new top-level folder shifts the colors after it. In a long file list, Obsidian removes folders that are scrolled out of view, so the remaining ones renumber and can change color while you scroll. A theme cannot avoid this, because it only has CSS.
- **macOS context menus.** Obsidian uses native system menus by default, and themes cannot style those. To see themed menus, turn off **Settings → Interface → Advanced → Native menus**.

## Install by hand

1. Download `theme.css` and `manifest.json` from the [latest release](https://github.com/agiledolphin/lamplit/releases/latest).
2. Put them in `<your-vault>/.obsidian/themes/Lamplit/`. The folder must be named exactly `Lamplit`: Obsidian silently skips a theme whose folder name differs from the manifest's `name`, even by case.
3. Restart Obsidian and select **Lamplit** in **Settings → Appearance → Themes**.

## Source

The files in `agiledolphin/lamplit` are generated. Their sources, and the same palettes for Typora, are in [agiledolphin/themes](https://github.com/agiledolphin/themes). Report issues in that repository.

## Credits

- Palettes: [tokyonight.nvim](https://github.com/folke/tokyonight.nvim) by [@folke](https://github.com/folke); [Catppuccin](https://catppuccin.com) by the Catppuccin org; Merino after the Merino Light / Dark terminal themes (GitHub Primer colors); Big Wave after the cover of Tatsuro Yamashita's *Big Wave*; Impression after Claude Monet's *Impression, Sunrise*; Bauhaus after the Bauhaus school; Shanghai after the two banks of the Huangpu; Tuttomondo in the spirit of the 1989 mural *Tuttomondo* in Pisa, with colors of our own; Fuchun after Huang Gongwang's *Dwelling in the Fuchun Mountains*; Walden after Thoreau's *Walden*; Himalaya after the high Himalaya and Roerich's canvases; Wonderland is original
- Design reference: [Minimal](https://github.com/kepano/obsidian-minimal) by [@kepano](https://github.com/kepano)
- Icons: [Lucide](https://lucide.dev), the set Obsidian itself uses

## License

MIT

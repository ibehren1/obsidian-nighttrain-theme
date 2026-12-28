# Nighttrain

A dark-only theme for [Obsidian](https://obsidian.md): graphite panels, thin borders, and a few signal colors that each mean something.

![A note in the Nighttrain theme, with a checklist, a table and a warning callout](screenshots/reading.png)

- **Amber** marks what is active, selected or needs attention.
- **Blue** marks references: links and tags.
- **Dashed amber** marks links to notes that don't exist yet.
- **Green and red** mark success and errors.

Nighttrain has no light palette. In light mode you get Obsidian's default colors.

## Screenshots

### Editor

![Live Preview editor with properties, links and tasks](screenshots/editor.png)

### Callouts

![Eight callout types, each with a colored left edge](screenshots/callouts.png)

### Code

![JavaScript and Python code blocks with syntax highlighting](screenshots/code.png)

### Canvas

![A canvas with colored cards joined by arrows](screenshots/canvas.png)

### Graph view

![Graph view with missing notes shown in amber](screenshots/graph.png)

### Bases

![A Bases table listing four stations](screenshots/bases.png)

### Search

![Search results in the sidebar with matches highlighted](screenshots/search.png)

### Command palette

![The command palette open over a note](screenshots/command-palette.png)

### Settings

![The Appearance settings screen](screenshots/settings.png)

## Installation

Nighttrain isn't in the community directory yet. To install it by hand:

1. Create the folder `<your vault>/.obsidian/themes/Nighttrain/`.
2. Copy `manifest.json` and `theme.css` into it.
3. In Obsidian, open **Settings → Appearance**, set **Base color scheme** to **Dark**, and choose **Nighttrain** under **Themes**.

Requires Obsidian 1.10.6 or later. Tested on 1.16.2 for macOS.

## Accent color and fonts

The accent is amber by default. If you set your own in **Settings → Appearance → Accent color**, Nighttrain uses that instead. Links and tags stay blue.

The theme doesn't set any fonts, so your font settings apply.

## Contrast

Colors are chosen to meet the WCAG 2 AA contrast ratios: 4.5:1 for text and 3:1 for the edges of controls such as inputs and buttons. Links are underlined, so they don't rely on color alone. A very dark custom accent color can bring some text below those ratios.

This covers the theme's colors only, not the accessibility of Obsidian or its plugins.

## Exporting to PDF

Obsidian exports PDFs in light mode, so they come out on white pages. If yours are dark, check your plugins. For example, the Handwriting plugin has a setting called **Color of page background in exports**.

## Development

All the styles are in `theme.css`.

```bash
npm install
npm run lint
```

The lint rules come from [stylelint-config-obsidianmd](https://github.com/obsidianmd/stylelint-config), which also runs on GitHub for every push.

`sample-vault/` holds the notes used in the screenshots. To preview the theme there, copy `manifest.json` and `theme.css` into `sample-vault/.obsidian/themes/Nighttrain/` (ignored by git), then open the folder as a vault.

To raise the patch version in every file that records it:

```bash
npm version patch --no-git-tag-version
```

## License

[MIT](LICENSE). Built from the [Obsidian sample theme](https://github.com/obsidianmd/obsidian-sample-theme).

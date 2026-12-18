# Nanquim Theme (VS Code)

A dark theme inspired by **Vira Carbon**: charcoal background `#0A0A0A`, sea-green accent `#80CBC4` and soft
pastel syntax colors. It has a Neovim companion (`nanquim.nvim`) generated from the same palette, so code looks
the same in both editors.

*Nanquim* is Portuguese for India ink.

## Themes

| Theme | Background |
|---|---|
| **Nanquim** | charcoal `#0A0A0A` |
| **Nanquim Black** | pure black `#000000` |
| **Nanquim Midnight** | deep navy, soft blue accent |
| **Nanquim Ocean** | deep sea blue, aqua accent |
| **Nanquim Forest** | green-black, sage accent |
| **Nanquim Moss** | olive-black, lime accent |
| **Nanquim Mocha** | warm coffee, amber accent |
| **Nanquim Rose** | wine-black, rose accent |
| **Nanquim Plum** | purple-black, lavender accent |
| **Nanquim Dusk** | indigo, periwinkle accent |
| **Nanquim Slate** | lighter blue-gray, steel accent (softer contrast) |
| **Nanquim Graphite** | lighter neutral gray, sea-green accent (softer contrast) |

**Black palettes**: black or near-black backgrounds, each with its own syntax colors.

| Theme | Background | Mood |
|---|---|---|
| **Nanquim Onyx** | pure black | muted, low-saturation pastels |
| **Nanquim Aurora** | pure black | northern lights: aqua, mint, violet |
| **Nanquim Glacier** | pure black | icy blues and frost |
| **Nanquim Jade** | pure black | jade greens and gold |
| **Nanquim Amethyst** | pure black | violets and orchid |
| **Nanquim Sumi** | near black `#090908` | Japanese ink: indigo, vermilion, ochre |
| **Nanquim Sakura** | near black `#0A0809` | cherry blossom pinks and leaf green |
| **Nanquim Ember** | near black `#0A0908` | warm embers: copper, amber |
| **Nanquim Velvet** | near black `#0B0708` | wine and gold |
| **Nanquim Coral** | near black `#080A0A` | tropical teal and coral |

![Black palettes in VS Code](preview-black-palettes.png)

**IR family**: inspired by IR Black. Pure black, cream text, gray comments, **no italics**. Same balance as
the original; only the hues change.

| Theme | Keywords | Strings |
|---|---|---|
| **Nanquim IR Seafoam** | lavender | aqua |
| **Nanquim IR Dune** | cyan | gold |
| **Nanquim IR Lagoon** | lilac | cyan |
| **Nanquim IR Peach** | mint | peach |
| **Nanquim IR Blossom** | pink | sky blue |
| **Nanquim IR Olive** | olive | pink |
| **Nanquim IR Salmon** | salmon | periwinkle |
| **Nanquim IR Sand** | sand | orchid |
| **Nanquim IR Amber** | amber | lilac |
| **Nanquim IR Frost** | sky blue | lime |

![IR family in VS Code](preview-ir-variants.png)

The first twelve share the same syntax colors. Black only changes the backgrounds; the tinted variants also change the UI
accent and the comment color to match their hue. See `PALETTE.md` for the exact values.

![All Nanquim variants](preview-variants.png)

## Installation

**From the .vsix (easiest)**

```bash
code --install-extension nanquim-theme-1.5.0.vsix
```

Or in VS Code: `Extensions` → `...` → **Install from VSIX...**

**From the folder**

Copy this folder to `~/.vscode/extensions/nanquim-theme` and restart VS Code.

Then press `Ctrl+K Ctrl+T` (`Cmd+K Cmd+T` on macOS) and pick any **Nanquim** theme.

## Colors look different than expected?

Something else is probably overriding the theme colors:

1. Open `Ctrl+Shift+P` → **Preferences: Open User Settings (JSON)**.
2. Look for `workbench.colorCustomizations` and `editor.tokenColorCustomizations`.
   Theme extensions such as **Vira** write the accent, borders and line highlight into these blocks, and
   unscoped entries apply to *every* theme. Delete those blocks, or move their content inside
   `"[Vira Carbon]": { ... }`.
3. Also look for `viraTheme.*` settings, and disable or uninstall the Vira extension if you no longer use it.
4. Make sure `editor.semanticHighlighting.enabled` is not `false`.

## Recommended settings

```jsonc
{
  "workbench.colorTheme": "Nanquim",
  "editor.semanticHighlighting.enabled": true,
  "editor.bracketPairColorization.enabled": true,
  "editor.guides.bracketPairs": "active",
  "editor.cursorBlinking": "smooth",
  "window.titleBarStyle": "custom"
}
```

## Palette

See `PALETTE.md`: every color, its contrast, and which color paints each element.

## Rebuilding / customizing

The `source/` folder has the palette (`palette.json`) and the generators. Edit the JSON and run, from this folder:

```sh
python3 source/build_vscode.py .                     # rebuild every theme in themes/
python3 source/build_docs.py PALETTE.md              # rebuild PALETTE.md
python3 source/build_nvim.py path/to/nanquim.nvim    # optional: rebuild the Neovim palette and terminal extras
```

### Exporting one theme to Neovim (or a terminal)

`build_nvim.py` writes every variant by default. To export only the ones you want, pass `--only` with the
variant names (lowercase, comma-separated; `default` is the base Nanquim):

```sh
python3 source/build_nvim.py --list                                  # print every variant name
python3 source/build_nvim.py path/to/nanquim.nvim --only sakura      # just Sakura
python3 source/build_nvim.py path/to/nanquim.nvim --only default,onyx,coral
```

This writes:

- `lua/nanquim/palette.lua`: the base palette plus only the selected variants in `M.variants`.
- `extras/<terminal>/nanquim-<variant>.*`: color files for kitty, alacritty, ghostty, wezterm and Windows
  Terminal, only for the selected variants. Each file says in its first lines how to include it.

Each variant in `M.variants` is a set of palette keys that replace the base ones. Black and the tinted
variants replace backgrounds (and accent and comments); the black palettes (Onyx, Aurora, Sakura...) also
replace the syntax colors (`cyan`, `blue`, `purple`, `red`, `yellow`, `green`, `orange`, `pink`, `steel`).
To get those in Neovim, the `nanquim.nvim` plugin has to merge the variant over the whole palette, not only
the background keys. The IR variants (names start with `ir-`, e.g. `--only ir-frost`) also change roles and turn
italics off; that is written to `M.variant_meta` in `palette.lua`, which the plugin has to read too.

For one-off tweaks without touching the theme, use `workbench.colorCustomizations` and
`editor.tokenColorCustomizations` scoped to the theme, e.g. `"[Nanquim]": { ... }`, in settings.json.

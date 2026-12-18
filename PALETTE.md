# Nanquim palette

A dark theme inspired by Vira Carbon: charcoal background, sea-green accent and soft pastel syntax colors.

Single source: `palette.json`. The VS Code theme and the Neovim theme are both generated from it, so the same roles use the same colors in both editors.

Contrast is measured against the `bg` background (#0A0A0A), per WCAG (4.5:1 = AA for text).

## Backgrounds (layers, darkest to lightest)

| Name | Hex | Contrast | Used for |
|---|---|---|---|
| `bg_dim` | `#060606` | 1.0:1 | Shadows; inactive windows with `dim_inactive` (Neovim) |
| `bg` | `#0A0A0A` | 1.0:1 | Main background: editor, sidebar, tabs, status bar, terminal |
| `bg_1` | `#111213` | 1.1:1 | Surface: cursor line, inputs, hovers, floating windows, VS Code suggest widget |
| `bg_2` | `#17181A` | 1.1:1 | Raised: Neovim completion menu, focused list item, widget titles |
| `bg_3` | `#1E2023` | 1.2:1 | Hover/selection inside menus, secondary buttons |
| `bg_4` | `#2A2D31` | 1.4:1 | Text selection, float borders, active indent guides, Neovim window separators |
| `border` | `#1C1E21` | 1.2:1 | Dividers between VS Code panels |
| `line_nr` | `#3A3D42` | 1.8:1 | Line numbers |

## Text

| Name | Hex | Contrast | Used for |
|---|---|---|---|
| `fg` | `#D9D9D9` | 14.0:1 | Main text, variables |
| `fg_1` | `#B4B5B8` | 9.7:1 | Secondary text: menus, general UI |
| `fg_2` | `#85868C` | 5.5:1 | Muted text: sidebar, current line number, blockquotes |
| `fg_3` | `#5C5D63` | 3.0:1 | Subtle text: comments, inactive tabs, inlay hints |

## Accents

| Name | Hex | Contrast | Used for |
|---|---|---|---|
| `teal` | `#80CBC4` | 10.6:1 | UI accent (active tab, badges, buttons, matches, normal mode); hints |
| `cyan` | `#6EBAD7` | 9.1:1 | Keywords, control flow, operators, punctuation, headings |
| `blue` | `#6A90D0` | 6.1:1 | Functions and methods; info; git modified |
| `purple` | `#A178C4` | 5.7:1 | Declarations (const, let, fn, class), attributes, decorators |
| `pink` | `#D6808F` | 6.9:1 | Booleans, language constants (null, nil, None), regex, escapes |
| `red` | `#C85E60` | 4.9:1 | Properties, keys (JSON/YAML), HTML tags, modules; error; git deleted |
| `orange` | `#CD775C` | 6.0:1 | Numbers, type parameters, CSS ids; git conflict |
| `yellow` | `#D5B05F` | 9.6:1 | Types, classes, interfaces, components; warning; search |
| `green` | `#A3C679` | 10.3:1 | Strings; git added; success |
| `steel` | `#90A9BC` | 8.1:1 | self/this, enum members, readonly properties, CSS properties |
| `gold` | `#FFCC00` | 13.1:1 | Cursor |

## Bright variants (terminal ANSI 8-15)

| Name | Hex | Contrast | Used for |
|---|---|---|---|
| `bright_red` | `#D97A7C` | 6.6:1 | ANSI 9 |
| `bright_green` | `#B8D696` | 12.3:1 | ANSI 10 |
| `bright_yellow` | `#E2C47F` | 11.7:1 | ANSI 11 |
| `bright_blue` | `#89A9DE` | 8.3:1 | ANSI 12 |
| `bright_purple` | `#B795D4` | 7.8:1 | ANSI 13 |
| `bright_cyan` | `#8CCBE3` | 11.1:1 | ANSI 14 |
| `white` | `#FFFFFF` | 19.8:1 | ANSI 15 |

## Syntax roles

| Role | Color | Hex | Style | What it paints |
|---|---|---|---|---|
| `comment` | `fg_3` | `#5C5D63` | italic | Comments |
| `keyword` | `cyan` | `#6EBAD7` | — | Keywords (`new`, `in`, `typeof`) |
| `control` | `cyan` | `#6EBAD7` | italic | Control flow (`if`, `for`, `return`, `import`) |
| `storage` | `purple` | `#A178C4` | — | Declarations (`const`, `let`, `function`, `class`, `def`, `fn`) |
| `operator` | `cyan` | `#6EBAD7` | — | Operators |
| `punctuation` | `cyan` | `#6EBAD7` | — | Punctuation and delimiters |
| `function` | `blue` | `#6A90D0` | — | Functions and methods (definition and call) |
| `type` | `yellow` | `#D5B05F` | — | Types, classes, interfaces, structs |
| `property` | `red` | `#C85E60` | — | Properties / fields |
| `key` | `red` | `#C85E60` | — | Object keys, JSON, YAML, TOML |
| `tag` | `red` | `#C85E60` | — | HTML/XML tags |
| `module` | `red` | `#C85E60` | italic | Namespaces, modules, packages |
| `attribute` | `purple` | `#A178C4` | — | HTML attributes |
| `decorator` | `purple` | `#A178C4` | italic | Decorators, annotations, macros |
| `string` | `green` | `#A3C679` | — | Strings |
| `number` | `orange` | `#CD775C` | — | Numbers |
| `type_param` | `orange` | `#CD775C` | — | Type parameters / generics |
| `boolean` | `pink` | `#D6808F` | — | `true` / `false` |
| `constant` | `pink` | `#D6808F` | — | Language constants (`null`, `nil`, `None`) |
| `regex` | `pink` | `#D6808F` | — | Regular expressions |
| `escape` | `pink` | `#D6808F` | — | Escapes (`\n`, `&amp;`) |
| `self` | `steel` | `#90A9BC` | italic | `self` / `this` |
| `enum_member` | `steel` | `#90A9BC` | — | Enum members, constants |
| `readonly` | `steel` | `#90A9BC` | — | Readonly properties |
| `variable` | `fg` | `#D9D9D9` | — | Variables |
| `parameter` | `fg` | `#D9D9D9` | italic | Parameters |
| `heading` | `cyan` | `#6EBAD7` | bold | Headings (Markdown) |
| `link` | `red` | `#C85E60` | underline | Links |

## Diagnostics

| Level | Color | Hex |
|---|---|---|
| error | `red` | `#C85E60` |
| warn | `yellow` | `#D5B05F` |
| info | `blue` | `#6A90D0` |
| hint | `teal` | `#80CBC4` |
| ok | `green` | `#A3C679` |

## Git

| State | Color | Hex |
|---|---|---|
| added | `green` | `#A3C679` |
| modified | `blue` | `#6A90D0` |
| deleted | `red` | `#C85E60` |
| untracked | `green` | `#A3C679` |
| ignored | `fg_3` | `#5C5D63` |
| conflict | `orange` | `#CD775C` |

## UI rules

- **One background**: editor, sidebar, tabs, status bar and terminal all use `bg`. Areas are separated by borders, not by blocks of color.
- **Elevation by layers**: the higher an element floats, the lighter its background (`bg_1` → `bg_2` → `bg_3`).
- **One accent**: `teal` is the only highlight color of the UI. Every other color is for syntax or state.
- **Translucent backgrounds**: diff, search and diagnostic backgrounds are the state color mixed into `bg` (alpha in VS Code, `blend()` in Neovim).
- **Bracket pairs**: `yellow` → `purple` → `cyan`, repeating (VS Code). In Neovim, rainbow-delimiters gets the same colors; set its highlight order to `RainbowDelimiterYellow`, `RainbowDelimiterViolet`, `RainbowDelimiterCyan` to match.
- **Modes (Neovim)**: normal `teal`, insert `green`, visual `purple`, replace `red`, command `yellow`, terminal `cyan`.

## Black variant (VS Code: Nanquim Black · Neovim: nanquim-black)

Available in both editors. Same palette and same roles; only the background layers move one step down, so the background is pure black. The distance between layers is kept, so the selection, the cursor line and floating windows remain distinguishable.

| Name | Default | Black | Contrast of `fg_3` (comments) |
|---|---|---|---|
| `bg_dim` | `#060606` | `#0A0A0A` |  |
| `bg` | `#0A0A0A` | `#000000` | 3.2:1 |
| `bg_1` | `#111213` | `#0C0D0E` | 3.0:1 |
| `bg_2` | `#17181A` | `#131416` |  |
| `bg_3` | `#1E2023` | `#1A1C1F` |  |
| `bg_4` | `#2A2D31` | `#26292D` |  |
| `border` | `#1C1E21` | `#17181B` |  |
| `line_nr` | `#3A3D42` | `#34373C` |  |

In Black, `bg_dim` is *lighter* than the background: with `dim_inactive = true`, unfocused windows turn charcoal (`#0A0A0A`) while the focused one stays black.

## Tinted variants (VS Code: Nanquim <Name> · Neovim: nanquim-<name>)

Each one tints the background layers with a single hue and swaps the UI accent (`teal`, plus `bright_cyan` for hovers) for a color that matches it. `fg_3` (comments) is tinted too and kept at 3.2:1 or more against `bg`. Syntax colors and roles are the same as the default theme.

| Variant | `bg` | `bg_1` | `bg_4` (selection) | Accent | Comments | Contrast of comments |
|---|---|---|---|---|---|---|
| Midnight | `#090C11` | `#0E131C` | `#212B40` | `#7FB4CA` | `#5C6475` | 3.3:1 |
| Ocean | `#070E11` | `#0C181C` | `#1C3942` | `#6FC2C6` | `#55676D` | 3.3:1 |
| Forest | `#090F0C` | `#101914` | `#253A2F` | `#8FC2A2` | `#536A5E` | 3.3:1 |
| Moss | `#0E0F0A` | `#171811` | `#343927` | `#B5C27A` | `#646A53` | 3.4:1 |
| Mocha | `#100D0A` | `#191511` | `#3A3027` | `#D8A657` | `#6F6358` | 3.3:1 |
| Rose | `#0F0A0B` | `#191113` | `#3A262B` | `#D6909F` | `#755C62` | 3.2:1 |
| Plum | `#0D0A0F` | `#161019` | `#33253A` | `#B49CD6` | `#6D5C75` | 3.2:1 |
| Dusk | `#0A0A12` | `#10101C` | `#24243F` | `#9AA5E6` | `#60607B` | 3.2:1 |
| Slate | `#14161A` | `#1B1E23` | `#323942` | `#8EB3CF` | `#606B7B` | 3.4:1 |
| Graphite | `#191919` | `#212121` | `#3D3D3D` | `#80CBC4` | `#6E6E6E` | 3.4:1 |

## Black palettes (VS Code: Nanquim <Name> · Neovim: nanquim-<name>)

Pure black (`#000000`) or near-black backgrounds, each with its own syntax palette. The roles stay the same as the default theme (keywords use `cyan`, functions `blue`, types `yellow`, strings `green`, and so on); only the color behind each name changes. Every syntax color has 6:1 or more against `bg`, and comments 3.3:1 or more.

| Variant | `bg` | Accent | keyword | function | storage | property | type | string | number | constant | Comments |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Onyx | `#000000` | `#A9B7C6` | `#8C9BB4` | `#D8CCB0` | `#A797C2` | `#C9A3A3` | `#CDBD8C` | `#9DB898` | `#D3A07E` | `#C49AB4` | `#616161` (3.4:1) |
| Aurora | `#000000` | `#7FD8C6` | `#78C8D8` | `#8AB4F8` | `#B79CF2` | `#F0A3C0` | `#E9D48C` | `#97E0A8` | `#F5B48A` | `#E79CE0` | `#53626A` (3.3:1) |
| Glacier | `#000000` | `#8CC8F0` | `#7DB4E6` | `#A9D6F2` | `#9AA6F0` | `#B5C6E0` | `#9FE3DC` | `#C2E2B2` | `#E9C28E` | `#D2AEEA` | `#58616F` (3.4:1) |
| Jade | `#000000` | `#6CCBA2` | `#6CC4A0` | `#8DD3C4` | `#9DB8E8` | `#D9BA78` | `#E6D08E` | `#ADD67C` | `#E3A274` | `#D2A2DA` | `#51675E` (3.5:1) |
| Amethyst | `#000000` | `#B894F4` | `#B18CF0` | `#8DB2F6` | `#D78DE2` | `#F0A9C8` | `#F0D192` | `#A9E0B4` | `#F5B183` | `#F28DB4` | `#6B5C75` (3.4:1) |
| Sumi | `#090908` | `#D9805F` | `#7D90C8` | `#E2D3B4` | `#A887B8` | `#D98463` | `#D7B46B` | `#9DB78A` | `#E39C6B` | `#C97D8E` | `#69635D` (3.4:1) |
| Sakura | `#0A0809` | `#E8A0B8` | `#E6A0B8` | `#9EC4E8` | `#C7A4E2` | `#F0B4A2` | `#E9D0A2` | `#A9D2A2` | `#F2A28E` | `#DE8FB0` | `#755C64` (3.3:1) |
| Ember | `#0A0908` | `#F0A35E` | `#E8875E` | `#F0C47C` | `#D9806A` | `#E4AB8C` | `#F2D58C` | `#BCC67C` | `#F59D6E` | `#E57A7E` | `#72625A` (3.4:1) |
| Velvet | `#0B0708` | `#E0B470` | `#D98C9C` | `#E8C992` | `#BC86B4` | `#E2A292` | `#EFD7A2` | `#B9CA92` | `#F0A17A` | `#E37E90` | `#785E63` (3.4:1) |
| Coral | `#080A0A` | `#FF9E80` | `#5EC8C0` | `#80B9F0` | `#F08C8C` | `#F2AA92` | `#F0D07C` | `#A2D892` | `#FFA080` | `#F49AC2` | `#55696D` (3.4:1) |

## IR family (VS Code: Nanquim IR <Name> · Neovim: nanquim-ir-<name>)

Inspired by the vim colorscheme IR Black: pure black background, cream text (`#F6F3E8`), gray comments and **no italics anywhere**. Each variant keeps IR Black's lightness and saturation for every role and rotates the hues (in OKLCH), so the balance stays the same and only the colors change. Strings are kept vivid, as in the original. Terminal and state colors (errors, git) are IR Black's own in all of them.

These variants also change which color each role uses (`role_sets.irblack` in palette.json):

| Role | Palette key | | Role | Palette key |
|---|---|---|---|---|
| keyword, storage, tag | `ir_keyword` | | if/return/for | `ir_statement` |
| function | `ir_func` | | type, module | `ir_type` |
| property, self, attribute | `ir_ident` | | string | `ir_string` |
| number | `ir_number` | | constant, boolean | `ir_const` |
| decorator, regex | `ir_special` | | escape | `ir_delim` |

| Variant | keyword | statement | function | type | property | string | number | constant |
|---|---|---|---|---|---|---|---|---|
| IR Seafoam | `#BDBFFA` | `#8E8EC7` | `#E5DDA9` | `#EFFFED` | `#E1BDE9` | `#00FFC2` | `#FF8AAB` | `#81CEBE` |
| IR Dune | `#82D5DD` | `#4CA4AD` | `#FFCECC` | `#FEF8F4` | `#A2D3F6` | `#FEC200` | `#AAAAFF` | `#C8BE82` |
| IR Lagoon | `#DBB6E6` | `#AA85B4` | `#C9E6BB` | `#EBFFF9` | `#F1BACE` | `#00EAFE` | `#FF9371` | `#82C9DB` |
| IR Peach | `#98D6B1` | `#64A582` | `#F9CBED` | `#FEF8F8` | `#93DBDA` | `#FF986D` | `#56C0FF` | `#E6AF8B` |
| IR Blossom | `#EEB1CA` | `#BC8097` | `#B1EAD5` | `#F1FCFE` | `#F5BCB2` | `#5FC2FF` | `#FD9B00` | `#97C1EC` |
| IR Olive | `#C5CB91` | `#939A60` | `#DAD6FF` | `#FFF7FD` | `#ADD9B5` | `#FE8EB6` | `#00D8D7` | `#E8A9B2` |
| IR Salmon | `#F4B3AA` | `#C18278` | `#A9E8F0` | `#F5FAFF` | `#EBC39E` | `#A0B2FE` | `#C2BB00` | `#B6B6EC` |
| IR Sand | `#DAC38B` | `#A8925A` | `#CCDCFE` | `#FBF8FF` | `#C1D4A4` | `#FE8CEB` | `#00DA9C` | `#E1A9C8` |
| IR Amber | `#E7BC8F` | `#B58C5D` | `#BFE0FE` | `#F9F9FF` | `#D1CF9C` | `#DB96FE` | `#3FD566` | `#D6ACD8` |
| IR Frost | `#97CFE8` | `#659DB7` | `#FDD1BD` | `#FFF9EB` | `#B9CCF4` | `#E3ED68` | `#CF98FE` | `#B3C496` |

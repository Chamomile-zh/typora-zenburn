# Zenburn Theme for Typora

A Typora theme ported from [bbatsov/zenburn-emacs](https://github.com/bbatsov/zenburn-emacs) (`v2.11.0`), preserving the original low-contrast, warm gray palette designed to be easy on the eyes.

## Files

- [`zenburn.css`](./zenburn.css): Complete Typora theme stylesheet (full Zenburn palette CSS variables, Markdown typography, tables, blockquotes, task lists, GitHub-style alerts, CodeMirror syntax highlighting, Source Code Mode, sidebar/search/menu/dialog UI, and light print/PDF export styling).

## Installation

1. Open Typora and go to **Preferences → Appearance → Open Theme Folder**.
   Common default paths:
   - **Linux**: `~/.config/Typora/themes/`
   - **macOS**: `~/Library/Application Support/abnerworks.Typora/themes/`
   - **Windows**: `%APPDATA%\Typora\themes\`
2. Copy `zenburn.css` into that `themes` directory.
3. Restart Typora and select **Zenburn** from the **Themes** menu.

## Color Mapping (`zenburn-theme.el`)

| Element | Zenburn Variable | Hex |
| --- | --- | --- |
| Background | `zenburn-bg` | `#3F3F3F` |
| Foreground text | `zenburn-fg` | `#DCDCCC` |
| Code block / Blockquote / Sidebar background | `zenburn-bg-05` | `#383838` |
| Selection background | `zenburn-blue-5` | `#366060` |
| H1 / H2 / H3 | `orange` / `green+4` / `blue-1` | `#DFAF8F` / `#BFEBBF` / `#7CB8BB` |
| H4 / H5 / H6 | `yellow-2` / `cyan` / `green+2` | `#D0BF8F` / `#93E0E3` / `#9FC59F` |
| Links | `zenburn-yellow` | `#F0DFAF` |
| Highlight (`<mark>`) | `zenburn-yellow` on `zenburn-bg` | `#F0DFAF` / `#3F3F3F` |
| Inline code | `zenburn-cyan` | `#93E0E3` |
| Comments | `zenburn-comment` (`green`) | `#7F9F7F` |
| Strings | `zenburn-string` (`red`) | `#CC9393` |
| Keywords | `zenburn-keyword` (`yellow`) | `#F0DFAF` |
| Function names | `zenburn-function-name` (`cyan`) | `#93E0E3` |
| Variable names / Properties | `zenburn-variable-name` (`orange`) | `#DFAF8F` |
| Types | `zenburn-type` (`blue-1`) | `#7CB8BB` |
| Numbers / Constants | `zenburn-constant` (`green+4`) | `#BFEBBF` |

## Customization

The full set of `--zenburn-*` custom properties is defined in `:root` at the top of `zenburn.css` (mirroring `zenburn-default-colors-alist` and `zenburn-default-semantic-colors-alist` in Emacs). To customize any color (similar to `zenburn-override-colors-alist`), override the corresponding variables in a `zenburn.user.css` file in your Typora `themes` folder.

## License

GPL-3.0, matching the upstream [bbatsov/zenburn-emacs](https://github.com/bbatsov/zenburn-emacs) theme.

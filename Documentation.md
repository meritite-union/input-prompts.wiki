## Known Issues
- Colors provided do not match their respective platforms.
- Arrows are not consistently present in PS symbols.
- Steam Deck prompts not yet available.

## File System & Nomenclature
- For consistency, all files are arranged within a 7 subtype structure (6 folders + 1 filename).
- These categories are arranged as follows:
   - `platform` - The target platform for a respective prompt set: `xbox`, `pc`, etc.
   - `theme` - The theme for prompts: `light` or `dark`. Note this is based on the background, not color of the prompts themselves.
   - `type` - What on a controller the prompt represents: `button`, `dpad`, etc.
   - `category` - Where within that type of prompt the prompt falls: `bumper`, `primary`, `stick_click`, etc.
   - `subcategory` - If further categorization is necessary, a subcategory is provided (`l`, `r`, etc.). Note if this is not needed, `subcategory` is marked as `_`.
   - `fill` - Fill mode for individual prompt. If the prompt depicts a single control: `none`, `flat`, `solid`, `border`. If the prompt depicts multiple controls: `transparent`, `opaque`, `filled`.
   - `name.svg` _or_ `name.png` - The name of the specific prompt. Occasionally, variants of the same prompt will be in the same folder. In such a case, the filename will be adjusted accordingly.
- All filenames and directories are lowercase + digits 0-9. Underscores (`_`) are **only** used to signify a blank, such as no category or no buttons selected. Multiple words are combined with no separation (i.e. `synccolortext` for `sync` `color` `text`) to accomodate this.
### Categories and their meanings
- `button` - *(Single fill mode)* The default prompt type. Indicates one standard button that can be pressed.
- `stick` - *(Multiple fill mode)* An analog thumbstick that can be rotated 360 degrees. These prompts include directional arrow markers for finer direction.
- `dpad` - *(Multiple fill mode)* A directional pad (D-pad). Directions are indicated through fill mode.
- `layout` - *(Multiple fill mode)* Displays the press state of a set of buttons (typically four directional buttons). Behaves similarly to `dpad`.
- `key` - *(Single fill mode)* A button on a keyboard. Behaves identically to `button`.
- `mouse` - *(Single fill mode)* Depicts a mouse with a click state or action.
### Subcategories

### Fill modes
#### Single fill mode
These fill modes are indicated for prompts depicting a single control.
- `none` - A partially transparent border around control shape with an opaque inner label.
- `flat` - Similar to `none`, but with a fully opaque border.
- `solid` - A filled in control shape with no border. Inner label cut out.
- `border` - Similar to `solid`, but with an added partially transparent border for emphasis.

| `none` | `flat` | `solid` | `border` |
| --- | --- | --- | --- |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://github.com/meritite-union/input-prompts/blob/main/github_assets/sample_fill_modes/dark/button/primary/_/none/a.png"><source media="(prefers-color-scheme: light)" srcset="https://github.com/meritite-union/input-prompts/blob/main/github_assets/sample_fill_modes/light/button/primary/_/none/a-1.png"><img alt="The Meritite Union's Input Prompts" src="https://github.com/meritite-union/input-prompts/blob/main/github_assets/sample_fill_modes/dark/button/primary/_/none/a.png"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="https://github.com/meritite-union/input-prompts/blob/main/github_assets/sample_fill_modes/dark/button/primary/_/flat/a.png"><source media="(prefers-color-scheme: light)" srcset="https://github.com/meritite-union/input-prompts/blob/main/github_assets/sample_fill_modes/light/button/primary/_/flat/a-1.png"><img alt="The Meritite Union's Input Prompts" src="https://github.com/meritite-union/input-prompts/blob/main/github_assets/sample_fill_modes/dark/button/primary/_/flat/a.png"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="https://github.com/meritite-union/input-prompts/blob/main/github_assets/sample_fill_modes/dark/button/primary/_/solid/a.png"><source media="(prefers-color-scheme: light)" srcset="https://github.com/meritite-union/input-prompts/blob/main/github_assets/sample_fill_modes/light/button/primary/_/solid/a-1.png"><img alt="The Meritite Union's Input Prompts" src="https://github.com/meritite-union/input-prompts/blob/main/github_assets/sample_fill_modes/dark/button/primary/_/solid/a.png"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="https://github.com/meritite-union/input-prompts/blob/main/github_assets/sample_fill_modes/dark/button/primary/_/border/a.png"><source media="(prefers-color-scheme: light)" srcset="https://github.com/meritite-union/input-prompts/blob/main/github_assets/sample_fill_modes/light/button/primary/_/border/a-1.png"><img alt="The Meritite Union's Input Prompts" src="https://github.com/meritite-union/input-prompts/blob/main/github_assets/sample_fill_modes/dark/button/primary/_/border/a.png"></picture> |
#### Multiple fill mode
These fill modes are indicated for prompts depicting multiple controls.
- `transparent` - `none` indicates false. `border` indicates true.
- `opaque` - `flat` indicates false. `solid` indicates true.
- `filled` - `solid` indicates false. `border` indicates true. Recommended only for large use due to low contrast.

| `transparent` | `opaque` | `filled` |
| --- | --- | --- |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://github.com/meritite-union/input-prompts/blob/main/github_assets/sample_fill_modes/dark/layout/_/primary/transparent/d.png"><source media="(prefers-color-scheme: light)" srcset="https://github.com/meritite-union/input-prompts/blob/main/github_assets/sample_fill_modes/light/layout/_/primary/transparent/d.png"><img alt="The Meritite Union's Input Prompts" src="https://github.com/meritite-union/input-prompts/blob/main/github_assets/sample_fill_modes/dark/layout/_/primary/transparent/d.png"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="https://github.com/meritite-union/input-prompts/blob/main/github_assets/sample_fill_modes/dark/layout/_/primary/opaque/d.png"><source media="(prefers-color-scheme: light)" srcset="https://github.com/meritite-union/input-prompts/blob/main/github_assets/sample_fill_modes/light/layout/_/primary/opaque/d.png"><img alt="The Meritite Union's Input Prompts" src="https://github.com/meritite-union/input-prompts/blob/main/github_assets/sample_fill_modes/dark/layout/_/primary/opaque/d.png"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="https://github.com/meritite-union/input-prompts/blob/main/github_assets/sample_fill_modes/dark/layout/_/primary/filled/d.png"><source media="(prefers-color-scheme: light)" srcset="https://github.com/meritite-union/input-prompts/blob/main/github_assets/sample_fill_modes/light/layout/_/primary/filled/d.png"><img alt="The Meritite Union's Input Prompts" src="https://github.com/meritite-union/input-prompts/blob/main/github_assets/sample_fill_modes/dark/layout/_/primary/filled/d.png"></picture> |
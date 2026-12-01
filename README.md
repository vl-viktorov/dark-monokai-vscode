<h1 align="center">Dark Monokai</h1>

<p align="center">The charcoal workspace of <strong>Dark (Visual Studio)</strong> with Monokai syntax and a lime green accent.</p>

## A look at the theme

Function names share their lime green with buttons and links. In the Explorer, the same hue becomes a faint tint behind the selected file. The title bar and status bar are both charcoal, leaving the brightest colors for the code.

| In the editor | Color | Detail |
| --- | --- | --- |
| Function names | `#88CC00` · Lime | Regular weight |
| Function parameters | `#FD971F` · Orange | Italic |
| Storage types | `#60CBE0` · Cyan | Italic |
| Keywords | `#E5226A` · Pink | |
| Strings | `#E5CF00` · Yellow | |
| Numbers | `#AE81FF` · Violet | |

The theme uses TextMate rules for syntax highlighting. The exact styling follows the grammar of the language you’re editing.

## Install locally

1. Clone the repository or download and unzip it anywhere on your computer. You can keep the files in a folder of your choice.
2. In VS Code, open the Command Palette and run **Developer: Install Extension from Location…**.
3. Select the folder containing this README and the theme’s `package.json`.
4. Open the Command Palette again, run **Preferences: Color Theme**, and select **Dark Monokai**.

## Make it yours

Open [the theme file](./themes/dark-monokai.json) to edit the palette. The `colors` section controls the interface; `tokenColors` contains the named syntax rules. For example, edit **Function argument** to change both the color and italic style of parameters. Reload the window to see your changes.

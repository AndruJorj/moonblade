# Development Notes

## Source and runtime

The game is implemented in a single WST source file:

```text
moonblade.wst
```

The source header identifies the target as **WST 0.0.6**. WST is a required external runtime and is maintained in its own repository:

<https://github.com/AndruJorj/wst>

Run the game from the project directory:

```sh
wst moonblade.wst
```

## Rendering model

MOONBLADE draws its graphics in the terminal. Its internal canvas is 80 columns by 48 pixel rows. Each terminal cell displays two vertically stacked pixels using the Unicode upper-half block character (`▀`), with the foreground and background colours representing the two pixels.

This gives the game an 80 × 48 pixel-art canvas while occupying an 80 × 24 terminal grid. The renderer groups adjacent cells that share a colour pair to reduce terminal output.

The source builds a colour palette and style lookup table, defines pixel-art tiles and character sprites, and renders field scenes, menus, dialogue, maps, title art, battle backdrops, and effects.

## Terminal constraints

The startup routine checks the terminal dimensions and exits with a message if the terminal is smaller than 80 columns or 24 rows. The game is designed for true-colour output. Testing should use a terminal emulator that supports 24-bit colour and renders the Unicode block character correctly.

Avoid changes that assume a larger fixed canvas. The game centres its 80 × 24 interface in a larger terminal.

## Save data

The game stores progress in `moonblade.sav`, in the process's current working directory. This is runtime data and should not be committed. The repository's `.gitignore` excludes it.

## Scripted mode

The source checks the `MB_SCRIPTED` environment variable. When it is set to `1`, certain waits and presentation delays are skipped to support scripted/test runs:

```sh
MB_SCRIPTED=1 wst moonblade.wst
```

This mode is intended for automated or scripted execution; it is not the normal way to experience the game.

## Testing changes

There is no separate automated test suite included in this repository at present. At minimum, manually verify:

- The game starts in a terminal of at least 80 × 24.
- The title screen and name-entry screen render correctly.
- Walking, interaction, dialogue, menus, and the world map work.
- A new game can be started and saved.
- A saved game can be continued.
- A representative battle can be completed.
- The game remains readable in a true-colour terminal.

When changing the rendering code, check both foreground and background colours: the two-colour half-block renderer depends on both.

## Screenshots

Place captured images in `screenshots/`. Use descriptive, lowercase filenames such as:

```text
screenshots/title-screen.png
screenshots/overworld.png
screenshots/battle.png
screenshots/dialogue.png
```

Update the README's Screenshots section when images are added.

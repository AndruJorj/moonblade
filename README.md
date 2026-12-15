<div align="center">

# MOONBLADE
### The Legend of the Broken Moon

*A terminal-born science-fantasy adventure.*

**Explore Lumeria · Recover the Moon Shards · Reforge the Moonblade**

</div>

---

MOONBLADE is a colourful, story-driven, turn-based role-playing game written in **[WST](https://github.com/AndruJorj/wst)**. Set out from Pebblebrook, explore the continent of Lumeria, meet its peculiar inhabitants, delve into dangerous places, and face Lord Vexor before he devours the Moon.

The game draws on the feel of classic console-era JRPGs: an overworld to explore, towns and dungeons, random encounters, menu-driven battles, character progression, equipment, spells, treasure, and a decidedly unserious cast of characters. Its presentation is built directly in the terminal using coloured Unicode half-block characters to create a high-resolution pixel-art canvas.

> **Runtime requirement:** MOONBLADE requires WST and a true-colour terminal at least **80 columns by 24 rows**.


## Features

- A large, procedurally generated overworld: the continent of Lumeria.
- Towns, castles, caves, temples, ruins, and other explorable locations.
- Colourful terminal pixel art rendered with the Unicode upper-half block character.
- Animated environments, battle scenes, effects, and title presentation.
- Turn-based, menu-driven combat with enemies, special abilities, and boss encounters.
- Experience, levels, hit points, magic points, equipment, items, shops, and inns.
- Spells learned as the hero grows stronger.
- A story told through dialogue, events, and a scrolling opening crawl.
- A save-and-continue option.
- A sense of humour. The cat has opinions.

## Requirements

- [WST](https://github.com/AndruJorj/wst).
- A terminal emulator with true-colour (24-bit) colour support.
- A terminal window measuring at least **80 × 24** character cells.
- A keyboard.

The game uses terminal control, colour, cursor positioning, and Unicode output. A terminal that lacks true-colour support or does not render the `▀` character correctly may display the game improperly.

## Installation

### 1. Install WST

MOONBLADE is a WST program. WST is a required runtime dependency; it is not bundled with this repository.

Visit the WST language repository for installation instructions and the latest source:

**[https://github.com/AndruJorj/wst](https://github.com/AndruJorj/wst)**

Install WST and ensure that the `wst` command is available in your terminal.

### 2. Get MOONBLADE

Clone this repository:

```sh
git clone https://github.com/AndruJorj/moonblade.git
cd moonblade
```

Or download the repository as a ZIP from GitHub and extract it.

### 3. Run the game

From the repository directory:

```sh
wst moonblade.wst
```

The game checks the terminal dimensions at startup. If the window is too small, enlarge it to at least 80 columns and 24 rows, then launch the game again.

## How to Play

Start a new game from the title screen, enter a hero's name, and follow the opening story. The first objective is in Pebblebrook: investigate the sword in the stone.

Explore the world, speak to people, open chests, visit shops and inns, and enter landmarks. Combat begins through encounters while travelling. Battles use a command menu; choose an action and confirm it.

The main menu provides access to character status, items, magic, equipment, Sir Purrcival's hints, the world map, saving, and quitting.

For the complete control reference, see **[docs/CONTROLS.md](docs/CONTROLS.md)**.

For an overview of the adventure and its systems, see **[docs/GAMEPLAY.md](docs/GAMEPLAY.md)**.

## Saving

Choose **SAVE GAME** from the main menu. The game writes its save data to:

```text
moonblade.sav
```

Choose **CONTINUE** on the title screen to load an existing save.

## Repository Contents

```text
moonblade/
├── .github/
│   └── ISSUE_TEMPLATE/
│       ├── bug_report.md
│       └── feature_request.md
├── docs/
│   ├── CONTROLS.md
│   ├── GAMEPLAY.md
│   └── DEVELOPMENT.md
├── screenshots/
│   └── .gitkeep
├── .gitignore
├── CHANGELOG.md
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── README.md
├── SECURITY.md
└── moonblade.wst
```

## Dependency

- **WST programming language:** [github.com/AndruJorj/wst](https://github.com/AndruJorj/wst)

MOONBLADE depends on WST to interpret and execute its source. WST is maintained separately and is not included in this repository.


---

<div align="center">

**MOONBLADE — The Legend of the Broken Moon**

*Made with love, WST, and far too many pixels.*

</div>

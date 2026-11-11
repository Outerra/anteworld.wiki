In Outerra, a mod is a folder inside `game/mods`. Outerra reads a small config file in this folder, `mod.cfg`, and from it knows the name of the mod and which scripts to run. Everything else, like HTML menus, keys and maps, goes into the same folder.

A mod can be a whole game with its own maps, and other mods can add new content to it.

On this page you will see how to make a mod from zero. As examples we use Transport Minigame, a game mod where the player delivers cargo with trucks.

**What is on this page:**

- [Section 1](#1-what-is-in-a-mod): what is in a mod
- [Section 2](#2-modcfg): mod.cfg
- [Section 3](#3-maps-templates): maps (templates)
- [Section 4](#4-starting-the-mod-in-the-game): starting the mod in the game
- [Section 5](#5-adding-content-to-another-mod): adding content to another mod
- [Section 6](#6-common-problems): common problems

---

## 1. What is in a mod

A mod is a folder in `game/mods`. This is the folder of Transport Minigame:

```
game/mods/transport_minigame/
├── mod.cfg                  the config file of the mod
├── transport_minigame.js    the game script
├── ...                      other script files the game script loads
├── www/                     HTML menus
├── defaults/
│   └── iomap/               custom keys
├── templates/               maps of the game
├── preview_images/          pictures for the mod menu
└── thumbnail.jpg            small picture for the mod menu
```

| Part | What it is |
|---|---|
| `mod.cfg` | the only file every mod needs. It says the name of the mod and which scripts to run (section 2) |
| scripts | the code of the mod, for example the game script |
| `www/` | the HTML menus. The game script opens them with `open_window("www/...")` |
| `defaults/iomap/` | custom keys, see the "How to make custom keybinding" page |
| `templates/` | maps that belong to the mod (section 3) |
| pictures | `thumbnail.jpg` and the `preview_images` folder, shown in the mod menu |

You only need the parts your mod uses. A small mod can have just `mod.cfg` and one script.

---

## 2. mod.cfg

### 2.1 Example

This is the `mod.cfg` of Transport Minigame:

```
scripts = ["transport_minigame.js"],
category = "game",
name = "transport_minigame",
unique_id = "C0r29oRNvQwn-R8R+dXU",
thumbnail_image = "thumbnail.jpg",
description = "Transport minigame is a highly detailed, open-world transport and logistics simulation ...",
preview_images = ["preview_images\1.jpg", "preview_images\2.jpg", "preview_images\3.jpg"]
```

Every line is `name = value`, and the lines are separated with commas.
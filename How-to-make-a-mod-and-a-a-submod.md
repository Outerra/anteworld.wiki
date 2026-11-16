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

### 2.2 Fields

| Field | What it is |
|---|---|
| `scripts` | list of script files Outerra runs when the mod starts. For a game mod, this is the game script |
| `category` | what kind of mod it is. A game is `"game"`, a map of a game is `".template"` (section 3) |
| `name` | the name of the mod |
| `unique_id` | an ID that is different for every mod. Other files use it to point to this mod. Outerra creates it for you, you don't write it yourself |
| `thumbnail_image` | the small picture of the mod |
| `description` | a text about the mod |
| `preview_images` | list of bigger pictures of the mod |

The file paths in `mod.cfg` are inside the mod's folder. So `"thumbnail.jpg"` means `game/mods/your_mod/thumbnail.jpg`.

---

## 3. Maps (templates)

### 3.1 What a template is

A game mod can have its own maps. They are called templates and they go into the `templates` folder, one folder for every map. Transport Minigame has 3 maps:

```
templates/
├── Kiyoska/
├── Moon_test/
└── Tatrolia/
```

A map is not only on Earth. `Moon_test` is a map on the Moon.

Inside a map folder there are these files:

```
templates/Moon_test/
├── mod.cfg                         the config file of the map
├── game.cfg                        settings of the map, like the planet
├── banner.jpg                      picture of the map
├── cache/                          data Outerra needs to load the map
├── campos/                         data Outerra needs to load the map
└── transport_minigame_zones.js     a file only Transport Minigame uses (see 3.3)
```

| File | What it is |
|---|---|
| `mod.cfg` | name of the map and which game it belongs to (see 3.2) |
| `game.cfg` | settings of the map. For example `planet = "moon"` for a map on the Moon |
| `banner.jpg` | the picture the launcher shows when this map is selected |
| `cache/`, `campos/` | data that Outerra uses to load the map |

### 3.2 The mod.cfg of a template

Every map folder has its own `mod.cfg`. This is the `mod.cfg` of `Moon_test`:

```
category = ".template",
description = "Moon template for Outerra Transport Minigame",
name = "Moon_test",
unique_id = "yU+uNU7gQ9UOBkhD9cwR",
template_game_uid = "C0r29oRNvQwn-R8R+dXU"
```

| Field | What it is |
|---|---|
| `category` | `".template"`, so Outerra knows this is a map |
| `name`, `description` | name and text of the map |
| `unique_id` | the ID of this map |
| `template_game_uid` | the `unique_id` of the game this map belongs to. Here it is the ID of Transport Minigame |

`template_game_uid` connects the map to the game. If it is not the same as the game's `unique_id`, the map doesn't belong to the game.

### 3.3 Files that belong to the game

A map folder can also have files that only your game uses. Transport Minigame keeps the zones of every map (gas stations, factories, the start position…) in a file called `transport_minigame_zones.js` inside the map folder. When the game starts, the game script reads this file from the active map:

```js
// In the game script: read the zones file of the active map
let raw = this.get_file_content("transport_minigame_zones.js", 0);
```

This way every map has its own zones, but the game script is the same for all maps.

## 4. Starting the mod in the game

1. Put your mod folder into `game/mods`.
2. Start Outerra and open the mod menu.
3. Select your mod. For a game mod, also select one of its maps.

When the mod starts, Outerra runs the scripts from `scripts` in `mod.cfg`. For a game script, this is when `on_initialize()` is called.

---

## 5. Adding content to another mod

A game mod can let other mods add content to it, without changing the game's files. Transport Minigame does this: another mod can add new vehicles, trailers, cargo or zones.

### 5.1 How it works

1. The other mod has a file with a special name, for Transport Minigame it is `transport_minigame_mod.js`.
2. When the game starts, the game script looks for this file in all mods that are turned on.
3. If it finds the file, it reads the content and adds it to the game.

If the other mod is turned off, its content is not added. So the player can turn the extra content on and off like a normal mod.

### 5.2 The other mod's folder

The other mod is a normal mod with its own folder in `game/mods` and its own `mod.cfg`:

```
game/mods/transport_minigame_mod/
├── mod.cfg
└── transport_minigame_mod.js
```

```
scripts = ["transport_minigame_mod.js"],
name = "transport_minigame_mod",
unique_id = "39vvMl8UbT-I0KRVq4n3"
```

### 5.3 The file

The file has one object called `TRANSPORT_MINIGAME_MOD_DATA`. Inside it there are sections for the things you want to add. For example, a mod that adds one new truck and one new cargo:

```js
var TRANSPORT_MINIGAME_MOD_DATA = {
    "vehicles": {
        "my_truck": {
            "id": "my_truck",
            "name": "My Truck",
            "price": 20000,
            "path": "my_mod/vehicles/my_truck/my_truck"
        }
    },
    "cargos": {
        "bricks": {
            "id": "bricks",
            "name": "Bricks",
            "reward": 800,
            "type": "crates"
        }
    }
};
```
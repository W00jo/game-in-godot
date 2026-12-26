# Game title

Project structure for a game in Godot Engine 4.x+ and git.

## Overview

A reusable starter template for Godot 4.x+ projects, loosely following the entity-based (*by entity*) layout described by [rp.wtf](https://rp.wtf/articles/organizing-files-in-godot/). Keeps the actual Godot project isolated inside `src/` so docs, raw source files, and store media stay out of the engine's FileSystem panel.

> **After creating a repo from this template:** replace the title and overview above with a short description of your game and its genre.

## Project structure

```text
.
├── docs/                  # Design docs, notes, and CHANGELOG.md
├── raw_assets/            # Git-ignored source files (.blend, scans, .afdesign, etc.)
├── storefront_assets/     # Screenshots, GIFs, and itch.io / Steam media
├── src/                   # Godot project root (res://)
│   ├── addons/            # Third-party Godot plugins
│   ├── autoload/          # Autoload singletons (e.g. game_manager.gd)
│   ├── entities/          # Game entities grouped by entity (scene + script + assets)
│   ├── levels/            # Numbered levels or acts (01_..., 02_...)
│   ├── script_templates/  # Custom GDScript templates for "Attach Node Script"
│   ├── shared/            # Reused resources (audio, fonts, materials, scripts, translations, ui)
│   ├── ui/                # Top-level screens (main_menu, hud, pause_menu)
│   └── project.godot
├── .gitattributes         # Fixes GDScript language detection and normalizes LF line endings
├── .gitignore             # Ignores .godot/, lockfiles, backups, and raw_assets/
└── README.md
```

## How to run

1. Click **Use this template** on GitHub and clone your new repository.
2. Open Godot Engine 4.x+ and import **`src/project.godot`** *(choose `src/`, not the repository root)*.
   * If creating a brand-new project inside `src/`, set **Version Control Metadata** to **None** (this repo already includes `.gitignore`).
3. To register the starter singleton, go to **Project → Project Settings → Globals → Autoload** and add `res://autoload/game_manager.gd`.
4. Press `F5` to run.

## Naming conventions

These naming conventions follow the Godot Engine style. Breaking these will make your code clash with the built-in naming conventions, leading to inconsistent code. As a summary table:

| Type | Convention | Example |
| --- | --- | --- |
| File and folder names | snake_case | `game_manager.gd`, `enemy_sprite.png`, `` |
| class_name | PascalCase | `class_name Control` |
| Node names | PascalCase | `Camera3D`, `Player` |
| Functions | snake_case | `func load_level():` |
| Variables | snake_case | `var particle_effect` |
| Signals | snake_case | always in past tense `signal door_opened` |
| Constants | CONSTANT_CASE | `const MAX_SPEED = 200` |
| enum names | PascalCase | `enum Element` |
| enum members | CONSTANT_CASE | `{EARTH, WATER, AIR, FIRE}` |

## Code order

```gdscript
01. @tool, @icon, @static_unload
02. class_name
03. extends
04. ## doc comment

05. signals
06. enums
07. constants
08. static variables
09. @export variables
10. remaining regular variables
11. @onready variables

12. _static_init()
13. remaining static methods
14. overridden built-in virtual methods:
 1. _init()
 2. _enter_tree()
 3. _ready()
 4. _process()
 5. _physics_process()
 6. remaining virtual methods
15. overridden custom methods
16. remaining methods
17. subclasses
```

## Credits

List any free/paid assets, tools, or contributors here.

*Summarised from the [Godot Engine GDScript style guide](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_styleguide.html). Folder structure inspired by [Organizing files in Godot | rp.wtf](https://rp.wtf/articles/organizing-files-in-godot/).*

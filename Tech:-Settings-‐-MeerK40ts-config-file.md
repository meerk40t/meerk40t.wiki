# MeerK40t Settings File (meerk40t.cfg)

This article explains the general structure and behavior of MeerK40t's main settings/configuration file (commonly created as `<profile>.cfg`, e.g. `meerk40t.cfg`). It covers format, conventions, programmatic access, and practical tips for editing and troubleshooting.

---

## Overview ✅
- The main settings file is an INI-style configuration file parsed by Python's `configparser` and managed by the `Settings` class (`meerk40t.kernel.settings.Settings`).
- The Kernel constructs the filename as `f"{profile}.cfg"` and passes it to `Settings` (the active profile is supplied when the `Kernel` is instantiated).
- Settings are stored as a dictionary-of-dictionaries in memory and written to disk during `write_configuration()`.

---

## Where the file lives 🔍
- Settings use a safe per-application user directory (see `get_safe_path`) — typically under the user's profile/workdir (the Kernel exposes this via `kernel.os_information["WORKDIR"]`).
- `Settings` will create the directory if `create=True` is used when resolving the safe path.

---

## File format & conventions 🔧
- Standard INI sections: `[Section Name]` with `key = value` pairs.
- Convention: sections may use spaces to represent subpaths or names (e.g., `operation 000001`). The `Settings` helper methods `derivable()` and `section_set()` provide convenient ways to enumerate these grouped sections.
- Values are stored as strings; `Settings.literal_dict()` and reading helpers use `ast.literal_eval` to restore Python literals (numbers, lists, tuples) where appropriate.
- Sections are not guaranteed to be ordered (use lexicographic sorting when a deterministic order is required). Many parts of the app rely on zero-padded numeric suffixes to preserve ordering (e.g., `000001`).

---

## Common usage and section patterns 📋
- Global kernel settings live at the top-level sections saved by `Kernel` itself (because `Kernel` inherits `Settings`).
- Many subsystems create their own `.cfg` files using `Settings(kernel.name, "<name>.cfg")` (examples: `penbox.cfg`, `magnets.cfg`, `op_export.cfg`).
- `derivable(prefix)` yields full section names that start with the given prefix (useful for grouped data like `material` and `material <index>`).
- `section_set()` yields the set of top-level section prefixes.

---

## Reading and writing (programmatic) 🧠
Key `Settings` methods you’ll commonly use:
- `read_configuration()` — parse file into memory (called on `Settings` init unless ignored)
- `write_configuration()` — write memory to disk (creates backups if configured)
- `read_persistent(type, section, key, default)` — read a typed value
- `write_persistent(section, key, value)` — write a value
- `read_persistent_object(section, obj)` — populate an object's `__dict__` with typed values from a section
- `write_persistent_dict(section, dict)` — write a dictionary of attributes
- `derivable(section)` — iterate derivable sections (child subsections)
- `keylist(section)` — iterate keys in a section
- `clear_persistent(section)` / `delete_persistent(section, key)` — clearing data helpers

Example: read all section names
```python
from meerk40t.kernel.settings import Settings
settings = Settings(kernel.name, "meerk40t.cfg")
for section in settings.section_set():
    print(section)
```

Example: typed read
```python
speed = settings.read_persistent(int, "LaserSettings", "max_speed", 100)
```

---

## Backup & persistence behavior 💾
- `Settings` supports a `create_backup` flag. When enabled, `write_configuration()` rotates backups (`.bak`, `.ba1`, ... up to 5 versions) before writing the new file.
- To prevent saving during some operations (for example during tests or bulk changes) use `settings.prevent_persisting = True`.
- `ignore_settings=True` when constructing `Settings` will skip reading the file at initialization (useful for tests or temporary objects).

---

## Caveats & practical tips ⚠️
- Percent signs (`%`) are handled specially by `configparser`; the `write_configuration()` implementation escapes `%` by doubling (`%%`) when writing values.
- When you edit a file manually:
  - Use the same section naming conventions used by the app (e.g., zero-padded suffixes for numeric ordering).
  - Keep `type` keys in operation-like sections if editing operation presets.
  - Ensure string values are quoted if they include characters that could be interpreted as Python literals, or avoid ambiguous forms to allow `ast.literal_eval` to work reliably.
- For deterministic loads of grouped sections, sort `list(settings.derivable(prefix))` as the code often does.

---

## Example snippet
```
[/]
# Main program settings
inkscape_path = 
svg_not_supported = 0
update_check = 1
update_frequency = 1
check_for_betas = False
print_shutdown = False
preferred_device = lhystudios
activated_device = grbl

[space]

- origin_x = 0.0
- origin_y = 0.0
- right_positive = True

[elements]
# Generic settings for element behaviour
use_undo = True
undo_levels = 20
classify_new = True
...

[planner]
# Planner settings
do_optimization = True
auto_spooler = True
opt_raster_optimisation = True
...

[lhystudios]
# Configuration for a K40 device
registered_path = provider/device/lhystudios
name = LihuiyuDevice
extension = egv
...

[themes]
# Appearance settings
forced_theme = light

[colors]
# UI Color valuesra
manipulation = #A07FA0
manipulation_handle = #A07FA0
laserpath = #FF000040
...

[camera/0]
# Settings for camera no 0 in the system
width = 640
height = 480
fps = 30
...

[newly]
# configuration for a newly device
registered_path = provider/device/newly
name = newly
extension = hpgl

[grbl]
# configuration for a grbl device
registered_path = provider/device/grbl
name = GRBLDevice
extension = gcode
...

[window/windowname]
# section per window storing dimension and position
width = 765
height = 769
x = 583
y = 200

[keymap] 
# (command mappings)
right = translate 1mm 0
left = translate -1mm 0
up = translate 0 -1mm
...

[alias]
+scale_up = .timerscale_up 0 0.1 .scale 1.02
+translate_right = .timertranslate_right 0 0.1 translate 1mm 0
burn = planz clear copy preprocess validate blob preopt optimize spool
...
```
---

## Where to look in the codebase 🔎
- `meerk40t/kernel/settings.py` — implementation details for INI parsing, typed reads/writes, derivable sections and backups
- `meerk40t/kernel/kernel.py` — Kernel initialization creates the primary `<profile>.cfg` via `Settings`
- Other usages: `meerk40t/core/elements` (operations.cfg), `meerk40t/gui/*` (preferences, material manager), and tests (`test/test_settings.py`) for usage patterns


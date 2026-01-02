# Material Library (operations.cfg)

This article documents MeerK40t's material library format (typically stored in `operations.cfg`), how the app uses it, and practical guidance for editing, importing/exporting, and programmatic access.

---

## Overview ✅
- `operations.cfg` is an INI-style configuration file (parsed with Python's `configparser`) used to persist material operation presets (cut, engrave, raster, image operations).
- Each material is stored as a top-level group with a metadata section and one or more operation subsections.
- The file is managed via the application's `Settings` interface (`meerk40t.kernel.settings.Settings`) and typically created as `Settings(kernel.name, "operations.cfg", create_backup=True)` by the `Elements` service.

---

## File structure and naming conventions 🔧
- Material metadata section:
  - Format: `<Material> info`
  - Purpose: Hold descriptive fields about the material (human-readable material name, title, thickness, laser type preference, notes, author, etc.).

- Operation subsections:
  - Format: `<Material> <index>` where `index` is zero-padded (6 digits by convention) e.g. `Plywood 000001`.
  - Each operation subsection contains `type = <OpType>` and other node attributes written as string values.
  - Child nodes (effects, nested operations) are saved as additional sections by appending extra numeric groups to the section name (e.g. `Plywood 000001 000000`).

- Example sections:
```ini
[Plywood info]
material = Plywood
title = Plywood 3mm
thickness = 3 mm
laser = 0
note = Example plywood profile

[Plywood 000000]
type = Cut
id = C1
speed = 1
power = 1000
stroke = #000000

[Plywood 000001]
type = Engrave
id = E1
speed = 50
power = 500
```

---

## Common keys & value types 📋
- Required key for operations: `type` (string). Other common keys:
  - `id`, `label`, `speed`, `power`, `stroke`, `fill`, `effects`, `note`, `author`, etc.
- Values are written as strings in the INI file. The loader will use `ast.literal_eval` where needed to restore lists, tuples or numeric values.

---

## How the app reads and writes the file (internals) 🧠
- `Settings` provides methods such as `read_persistent`, `write_persistent`, `derivable`, `section_set`, and `write_configuration`.
- Loading operations:
  - `Elements.load_persistent_op_list(name)` enumerates subsections from `settings.derivable(name)`, sorts them lexicographically, reads `type` + attributes and constructs node instances via `Node().create(type=..., **attrs)`.
  - The tree structure is reconstructed by treating section names as parent/child segments.
- Saving operations:
  - `Node.save(settings, section)` and `settings.write_persistent_dict(...)` write node attributes to a section. The app also writes a `<Material> info` section for metadata.

---

## Ordering and zero-padding ⚠️
- Sections are loaded in lexicographic order. Zero-padding indexes (e.g., 6 digits) ensures numeric ordering matches intended display order.
- Reordering in the Material Manager is done by renaming subsections with new sequential zero-padded suffixes and writing them back.

---

## Import / Export and sharing 🌐
- The Material Manager supports importing files of several formats (`*.lib`, `*.ini`, `*.clb`, `*.cfg`) and offers options for consolidation and compensation (lens sizes and wattage adjustments).
- Export: the UI can write a standalone file (commonly `op_export.cfg`) containing a section for the selected material (`<Material> info` + its operations).
- Sharing: the app contains a small upload flow which posts the exported config to a community endpoint when the user chooses to share a preset.

---

## Practical tips & caveats ⚠️
- Percent signs are escaped by the write routine to accommodate configparser's `%` handling.
- The `Settings.literal_dict()` will attempt to `ast.literal_eval` saved values to restore lists and numeric types.
- If you edit the INI file by hand: keep `type = <OpType>` present and avoid removing the `info` section unless you intend to lose metadata.
- If multiple device types are associated, unit display (power/speed) can be mixed; the UI detects mixed modes and will fall back to sensible defaults.

---

## Quick programmatic examples 💻
- Load a material's operation list:
```python
# `elements` is the Elements service instance
op_list, op_info = elements.load_persistent_op_list("Plywood")
```
- Read raw sections via `Settings` directly:
```python
from meerk40t.kernel.settings import Settings
settings = Settings(kernel.name, "operations.cfg")
for section in settings.section_set():
    print(section)
```
- Export a material:
```python
# Material Manager and Elements have helper functions to write an export file (op_export.cfg).
# The Material Manager uses Settings(kernel.name, "op_export.cfg") and then writes the info + sections.
```

---

## Where to look in the codebase 🔎
- `meerk40t/core/elements/elements.py` (creation of `self.op_data`, `load_persistent_op_list`, save/load logic)
- `meerk40t/kernel/settings.py` (INI read/write helpers: `read_configuration`, `write_configuration`, `derivable`, `section_set`, `read_persistent_object`, `write_persistent_dict`)
- `meerk40t/gui/materialmanager.py` (UI for managing, importing, exporting, sharing materials)
- `meerk40t/core/node/node.py` (default `save()` and `load()` behavior for nodes)


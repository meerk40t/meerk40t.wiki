# Online Help: Material Manager

## Overview

The Material Manager in MeerK40t is a comprehensive library system that helps you manage and organize laser cutting/engraving settings for different materials. It's designed to save you time by storing optimized laser parameters for various materials, thicknesses, and laser types.

## Location in MeerK40t

This help section is accessed from:
- `meerk40t\gui\materialmanager.py` - Main material manager implementation
- `meerk40t\core\elements\element_types.py` - Operation type definitions
- Configuration stored in `operations.cfg` in the MeerK40t working directory

## Category

**GUI**

## Description

## What the Material Manager Does
Main Purpose: The Material Manager acts as a centralized database for material-specific laser settings, allowing you to:

- Store Material Profiles: Save complete sets of laser operations (cut, engrave, raster, image) with optimized parameters
- Import from Other Software: Load material libraries from popular laser programs like LightBurn (.clb files) and EZCAD (.lib/.ini files)
- Apply Settings Quickly: Load material profiles into your operations tree or status bar with just a few clicks
- Organize and Filter: Browse materials by type, thickness, or laser compatibility

## What Library Entries Are Used For
Each library entry (material profile) contains a complete set of laser operations optimized for a specific material. Here's what each entry includes:

### Basic Information
- Title: Display name for the material profile
- Material Type: What you're cutting/engraving (Plywood, Acrylic, Leather, etc.)
- Thickness: Material thickness specification
- Laser Type: Compatible laser device
- Power Rating: Laser power (in Watts)
- Lens Size: Focal lens diameter (in mm)
- Notes: Additional usage instructions or conversion details

### Laser Operations
Each material profile contains multiple operations with specific parameters:
- Cut Operations: For through-cutting materials
- Engrave Operations: For surface marking
- Raster Operations: For photo/image engraving
- Image Operations: For bitmap processing

### Operation Parameters
For each operation, the library stores:
- Power (0-1000 ppi): Laser intensity
- Speed (mm/s): Movement speed
- Frequency (kHz): Pulse rate (for fiber lasers)
- Passes: Number of repetitions
- Effects: Special processing like hatches or wobbles
- Color Coding: Visual identification in the interface

## How Library Entries Work
- Storage: All settings are saved in operations.cfg in your MeerK40t working directory
- Usage: When you select a material profile:
* Click "Load into Tree" to replace your current operations
* Click "Use for statusbar" to make operations available as quick-access icons
The system applies all the optimized parameters automatically

## Import Features
You can import material libraries from other laser software, with automatic compensation for different lens sizes or laser power levels to ensure settings work correctly with your hardware.

## Practical Benefits
- Consistency: Get the same results every time with proven settings
- Time Savings: No need to experiment with parameters for common materials
- Hardware Optimization: Settings are tailored for specific laser configurations

## How to Use

### Accessing Material Manager

The Material Manager can be opened from:
- **Menu**: Configuration → Material Library
- **Console**: `window toggle MatManager`
- **Button**: Material Library button in the configuration section

The interface consists of three main sections:
- **Library Tree**: Hierarchical view of available material profiles
- **Operation Preview**: Detailed view of operations in the selected material
- **Material Details**: Editable properties of the selected material

### Filtering Materials

Use the filter controls at the top to narrow down the material library:

#### Material Filter
- Enter material names (e.g., "Plywood", "Acrylic", "Leather")
- Supports partial matching and multiple materials

#### Thickness Filter
- Enter thickness values (e.g., "3mm", "1/8")
- Filters materials by their specified thickness

#### Laser Type Filter
- Select from available laser types in your system
- Shows only materials compatible with the selected laser

#### Reset Filter
- Clears all filters to show the complete library

### Browsing Material Library

The library tree organizes materials hierarchically:

#### Categorization Options
- **By Material**: Groups by material type (Plywood, Acrylic, etc.)
- **By Laser**: Groups by laser device type
- **By Thickness**: Groups by material thickness

#### Tree Structure
- **Top Level**: Category groups (Material/Laser/Thickness)
- **Middle Level**: Subcategories within the grouping
- **Bottom Level**: Individual material entries with operation counts

### Viewing Material Details

When a material is selected, the details panel shows:

#### Basic Information
- **Title**: Display name of the material profile
- **Material**: Material type (Plywood, Acrylic, etc.)
- **Thickness**: Material thickness specification
- **Laser**: Compatible laser device type

#### Technical Details
- **Power**: Laser power rating (typically in Watts)
- **Lens Size**: Focal lens diameter (typically in mm)

#### Notes
- Additional information and usage notes
- Import conversion details
- Special handling instructions

### Managing Operations

The operation preview table shows all laser operations in the selected material:

#### Operation Columns
- **#**: Operation sequence number
- **Operation**: Operation type (Cut, Engrave, Raster, Image)
- **Id**: Unique operation identifier
- **Label**: Descriptive operation name
- **Power [ppi]**: Laser power setting (0-1000)
- **Speed [mm/s]**: Cutting/engraving speed
- **Frequency [kHz]**: Pulse frequency (for fiber lasers)
- **Passes**: Number of operation repetitions
- **Effects**: Applied effects (hatches, wobbles)

#### Editing Operations
- **Inline Editing**: Click on values to edit directly
- **Right-Click Menu**: Access advanced operations
- **Color Coding**: Visual distinction between operation types

### Creating New Materials

#### From Current Operations
1. Set up operations in the main operations tree
2. Click **"Get current"** to capture current settings
3. Enter material details (name, thickness, laser type)
4. Click **"Set"** to save the material profile

#### Create Empty Material
1. Click **"Add new"** to create a blank material profile
2. Configure material properties
3. Add operations using the right-click menu in the preview table

### Importing Material Libraries

#### Supported Formats
- **LightBurn (.clb)**: LightBurn material library files
- **EZCAD (.lib/.ini)**: EZCAD material database files
- **MeerK40t (.cfg)**: MeerK40t operations configuration

#### Import Process
1. Click **"Import"** button
2. Select the library file to import
3. Configure compensation settings if needed:
   - **Compensate Lens-Sizes**: Adjust for different focal lens sizes
   - **Compensate Power-Levels**: Adjust for different laser power ratings
   - **Consolidate same thickness**: Group similar materials together

#### Compensation Settings
When importing from different systems, you can compensate for hardware differences:

- **Lens Size Compensation**: Adjusts power/speed for different focal lengths
- **Power Level Compensation**: Scales settings for different laser power ratings
- **Automatic Optimization**: Prevents power settings from exceeding safe limits

### Applying Material Settings

#### Load into Operations Tree
1. Select a material from the library
2. Click **"Load into Tree"**
3. Choose whether to clear existing operations or merge
4. Material operations are added to the operations branch

#### Use for Status Bar
1. Select a material from the library
2. Click **"Use for statusbar"**
3. Material operations become available in the status bar icons
4. Quick access to frequently used material settings

### Managing Material Library

#### Right-Click Operations (Library Tree)
- **Add new**: Create a new material profile
- **Get current**: Capture current operations tree
- **Load into Tree**: Apply material to operations
- **Use for statusbar**: Set as status bar defaults
- **Duplicate**: Copy an existing material profile
- **Delete**: Remove a material profile
- **Delete all**: Clear the entire library
- **Sort by...**: Change categorization method
- **Expand/Collapse**: Control tree display

#### Right-Click Operations (Operations Table)
- **Add Raster/Image/Engrave/Cut**: Insert new operation types
- **Duplicate**: Copy an existing operation
- **Delete**: Remove an operation
- **Load into Tree**: Apply single operation to tree
- **Use for statusbar**: Add to status bar defaults
- **Color all [type]**: Apply color coding to operation type
- **Add/Remove effects**: Apply hatches, wobbles, etc.
- **Fill missing ids/labels**: Auto-generate missing identifiers

### Sharing Materials

#### Community Contribution
1. Select a material profile
2. Click **"Share"** button
3. Enter your name for attribution
4. Material is uploaded to the MeerK40t community server
5. Helps other users with similar materials

#### Automatic Processing
- Settings are packaged into a configuration file
- Includes all operation parameters and metadata
- Anonymized for privacy (no personal information included)

## Technical Details

### Storage Format
Material settings are stored in the `operations.cfg` file using a hierarchical structure:
```
[material_name info]
title=Display Name
material=Material Type
thickness=3mm
laser=0
power=50W
lens=2.0mm
note=Additional information

[material_name 000001]
type=op cut
id=C1
label=Cut (100%, 5mm/s)
power=1000
speed=5
passes=1
color=#FF0000
```

### Signal Integration
The Material Manager integrates with several system signals:
- `rebuild_tree`: Updates operations tree after changes
- `default_operations`: Updates status bar operation icons

### Import Processing
- **LightBurn Import**: Parses XML structure, converts parameters
- **EZCAD Import**: Reads INI-style format, maps to MeerK40t operations
- **MeerK40t Import**: Direct configuration file import with validation

### Compensation Algorithms
- **Lens Compensation**: Power scales with lens area ratio (D₁²/D₂²)
- **Power Compensation**: Linear scaling of power settings
- **Safety Limits**: Prevents power settings exceeding 100% (1000 ppi)

### Performance Considerations
- Large libraries may impact loading performance
- Import operations process files sequentially
- Settings validation occurs during save operations

## Related Topics

*Link to related help topics:*

- [[Online Help: Operations]]
- [[Online Help: Laser Panel]]
- [[Online Help: Configuration]]
- [[Online Help: Tree]]

## Screenshots

### Material Manager Main Interface
The main Material Manager window displays three primary sections:
- **Library Tree (Left)**: Hierarchical view of material profiles organized by category
- **Operation Preview (Center)**: Detailed table showing all operations in the selected material
- **Material Details (Right)**: Editable properties panel for the selected material profile
- **Filter Controls (Top)**: Material, Thickness, and Laser Type filters with Reset button

### Library Tree View
The library tree shows material organization options:
- **Categorization Dropdown**: Options to group by Material, Laser, or Thickness
- **Hierarchical Structure**: Top-level categories, subcategories, and individual material entries
- **Material Counts**: Shows number of operations in each material profile
- **Right-Click Menu**: Context menu with Add new, Duplicate, Delete, and other management options

### Operation Preview Table
The operations table displays detailed laser parameters:
- **Column Headers**: #, Operation, Id, Label, Power [ppi], Speed [mm/s], Frequency [kHz], Passes, Effects
- **Operation Types**: Color-coded rows for Cut, Engrave, Raster, and Image operations
- **Inline Editing**: Clickable cells for direct parameter modification
- **Right-Click Menu**: Options to Add operations, Duplicate, Delete, and apply effects

### Material Details Panel
The details panel shows comprehensive material information:
- **Basic Properties**: Title, Material type, Thickness, Laser compatibility
- **Technical Specs**: Power rating and Lens Size specifications
- **Notes Section**: Additional usage notes and import conversion details
- **Action Buttons**: Get current, Set, Share, and other material management controls

### Import Dialog
The import dialog handles external material library files:
- **File Selection**: Browse button for selecting .clb, .lib, .ini, or .cfg files
- **Compensation Options**: Checkboxes for Lens-Size and Power-Level compensation
- **Consolidation Setting**: Option to group materials of same thickness
- **Progress Display**: Shows import processing status and results

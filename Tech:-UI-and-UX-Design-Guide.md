**Last Updated**: December 2025

A comprehensive guide for designing and implementing user interfaces in MeerK40t. This document covers both design principles and practical implementation patterns using MeerK40t's GUI framework.

---

## Table of Contents

1. [Overview](#overview)
2. [Core Design Principles](#core-design-principles)
3. [Implementation Architecture](#implementation-architecture)
4. [wxUtils Extended Controls](#wxutils-extended-controls)
5. [Choices System](#choices-system)
6. [Layout Best Practices](#layout-best-practices)
7. [Accessibility Guidelines](#accessibility-guidelines)
8. [Common Patterns](#common-patterns)
9. [Do's and Don'ts](#dos-and-donts)
10. [Troubleshooting](#troubleshooting)
11. [Summary](#summary)

---

## Overview

MeerK40t's GUI is built on **wxPython** with custom extensions in `meerk40t/gui/wxutils.py` and a sophisticated declarative configuration system through **Choices**. The architecture prioritizes:

- **Consistency**: Uniform appearance and behavior across all panels
- **Accessibility**: Support for dark mode, color blindness, screen readers
- **Declarative UI**: Use Choices for property panels instead of hand-coding controls
- **DPI Awareness**: All sizing must account for high-DPI displays
- **Cross-platform**: Works identically on Windows, Linux, macOS

**Key Files**:
- `meerk40t/gui/wxutils.py` - Extended wxPython controls (2065 lines)
- `meerk40t/gui/choicepropertypanel.py` - Declarative property panel system (2772 lines)
- `meerk40t/gui/preferences.py` - Example of choices-based configuration UI
- `meerk40t/gui/mwindow.py` - Base window class with theming support

---

## Core Design Principles

### 1. Accessibility First

#### Color Blindness
**CRITICAL**: Under no circumstances should color be the only indication of the state of something.

**❌ Bad Example**:
```
Grey element = Raster operation
Blue element = Vector operation
```
Color alone is insufficient for users with color vision deficiency.

**✅ Good Example**:
```
Grey element with "R" icon = Raster operation
Blue element with "V" icon = Vector operation
```
Combine color with icons, text labels, or patterns.

**Reference**: [Color Blindness in User Interfaces](https://uxdesign.cc/color-blindness-in-user-interfaces-66c27331b858)

**Implementation**:
- Always provide text labels or icons alongside color indicators
- Use patterns, shapes, or textures as additional differentiators
- Test with color blindness simulators
- MeerK40t's theme system provides consistent color palettes that work in both light and dark modes

#### Dark Mode Support
All GUI components must support dark mode through MeerK40t's theme system.

**Implementation**:
```python
# Apply theme colors to any custom panel
self.context.themes.set_window_colors(self)

# Get theme-specific colors
bg_color = self.context.themes.get("win_bg")
fg_color = self.context.themes.get("text_fg")
highlight = self.context.themes.get("highlight")
```

**Extended controls from wxutils.py automatically apply theme colors**:
- `wxButton` - themed button
- `wxCheckBox` - themed checkbox
- `wxStaticText` - themed labels
- `TextCtrl` - themed text input
- `wxComboBox` - themed dropdown
- `wxRadioBox` - themed radio buttons
- `ScrolledPanel` - themed scrollable container

### 2. Consistency

#### Visual Consistency
- Use standard spacing: 5px between related controls, 10px between sections
- Use consistent label alignment (typically left-aligned)
- Use standard control heights (23px at default DPI)
- Follow the section→subsection→control hierarchy

#### Behavioral Consistency
- All text inputs should support standard keyboard shortcuts (Ctrl+A, Ctrl+C, etc.)
- All numeric inputs should validate on focus lost
- All changes should dispatch appropriate signals for live updates
- Use standard error handling (show errors via channels, not message boxes)

### 3. DPI Awareness

**ALWAYS** use `dip_size()` for any hardcoded sizes - never use raw pixel values.

**❌ Wrong**:
```python
control.SetMinSize((100, 23))  # Breaks on high-DPI displays
```

**✅ Correct**:
```python
from meerk40t.gui.wxutils import dip_size
control.SetMinSize(dip_size(self, 100, 23))  # Scales properly
```

**How `dip_size()` works**:
```python
def dip_size(frame, x, y):
    """Convert device-independent pixels to actual pixels based on DPI"""
    wxsize = wx.Size(x, y)
    try:
        dipsize = frame.FromDIP(wxsize)
        return dipsize
    except AttributeError:
        return wxsize  # Fallback for older wxPython
```

### 4. Progressive Disclosure

Don't overwhelm users with all options at once.

**Techniques**:
- Use **collapsible sections** (StaticBoxSizer with Show/Hide)
- Use **tabbed interfaces** (wx.Notebook) for related but distinct settings
- Use **pages in ChoicePropertyPanel** to organize choices into logical groups
- Show advanced options only when needed (conditional enabling)

**Example from Preferences**:
```python
self.notebook_main.AddPage(self.panel_main, _("General"))
self.notebook_main.AddPage(self.panel_input_output, _("Input/Output"))
self.notebook_main.AddPage(self.panel_classification, _("Classification"))
self.notebook_main.AddPage(self.panel_ops, _("Operations"))
self.notebook_main.AddPage(self.panel_gui, _("GUI"))
```

### 5. Immediate Feedback

Users should see the effect of their changes immediately.

**Implementation**:
- Use signals to propagate changes: `self.context.signal("refresh_scene")`
- Update previews in real-time where feasible
- Provide visual confirmation of actions (status messages via channels)
- Disable controls that are not applicable in current state

### 6. Prevent Errors

Design to prevent errors rather than just catching them.

**Techniques**:
- Use dropdowns instead of free text when options are limited
- Validate numeric inputs and constrain ranges
- Disable invalid actions rather than showing error messages
- Provide sensible defaults
- Use tooltips to explain requirements

**Example**:
```python
choices = [{
    "attr": "power",
    "object": self.operation,
    "type": float,
    "default": 1000.0,
    "label": _("Power (ppi)"),
    "tip": _("Laser power in pulses per inch"),
    "minimum": 0,
    "maximum": 1000,
    "step": 10,
}]
```

### 7. Clarity Over Cleverness

The interface should be immediately understandable.

**Guidelines**:
- Use clear, descriptive labels: "Laser Power (ppi)" not "PWR"
- Provide tooltips for all non-obvious controls
- Use standard icons from `meerk40t/gui/icons.py`
- Organize logically by workflow, not by technical architecture
- Use sections with descriptive headers

### 8. Responsive Performance

GUI should remain responsive even during long operations.

**Implementation**:
- Use background threads for long-running tasks
- Show progress indicators: `wx.BusyCursor()` or progress bars
- Use `wx.CallAfter()` for UI updates from worker threads
- Avoid blocking the main thread
- Use signals for asynchronous updates

**Example**:
```python
with wx.BusyCursor():
    # Long operation
    self.process_large_file()
```

### 9. Platform Conventions

Respect platform-specific UI conventions.

**Platform Differences**:
- **Windows**: Buttons have borders, menu bar in window
- **macOS**: Buttons are flatter, menu bar at screen top
- **Linux**: Varies by desktop environment

**MeerK40t handles this through wxPython's native rendering** - don't override unless necessary.

### 10. Keyboard Navigation

All functionality must be accessible via keyboard.

**Requirements**:
- All controls must be reachable via Tab/Shift+Tab
- Buttons must respond to Enter/Space
- Dialogs must have default and cancel buttons
- Provide keyboard shortcuts for common actions
- Support standard text editing shortcuts

---

## Implementation Architecture

### MeerK40t GUI Stack

```
┌─────────────────────────────────────────┐
│   User-Facing Panels                    │
│   (Configuration, Properties, Tools)    │
└─────────────────────────────────────────┘
                    │
┌─────────────────────────────────────────┐
│   ChoicePropertyPanel                   │
│   Declarative UI from Choice Dicts      │
└─────────────────────────────────────────┘
                    │
┌─────────────────────────────────────────┐
│   wxUtils Extended Controls             │
│   Theme-aware, enhanced wxPython        │
└─────────────────────────────────────────┘
                    │
┌─────────────────────────────────────────┐
│   wxPython (Cross-platform GUI)         │
└─────────────────────────────────────────┘
```

### Window Hierarchy

```
MWindow (Base class with theming)
  ├─ Configuration windows (device settings)
  ├─ Tool windows (alignment, material manager)
  └─ Property panels (element properties)

Each window contains:
  ├─ wx.Notebook (tabs) or single panel
  │   └─ ChoicePropertyPanel or custom panel
  │       └─ StaticBoxSizer (sections)
  │           └─ Controls from wxutils
```

### Component Registration

GUI components register with the kernel:

```python
def plugin(kernel, lifecycle=None):
    if lifecycle == "register":
        kernel.register("window/Alignment", Alignment)
        kernel.register("wxpane/TreePanel", register_panel_tree)
```

---

## wxUtils Extended Controls

`meerk40t/gui/wxutils.py` provides enhanced controls that **automatically apply theming** and provide additional functionality. **ALWAYS use these instead of raw wxPython controls**.

### Core Extended Controls

#### ScrolledPanel
**Use when content might exceed available space** (most property panels need this).

```python
from meerk40t.gui.wxutils import ScrolledPanel

class MyPanel(ScrolledPanel):
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        # Add controls...
        
        # Enable scrolling
        self.SetupScrolling()
```

**When to use**:
- Property panels with many controls
- Configuration panels
- Any panel where content height is dynamic or large

**Found in 20+ MeerK40t panels**:
- `ChoicePropertyPanel` - Base class
- `ConfigurationInterfacePanel` - Device configs
- `MaterialPanel` - Material library
- `ImagePropertyPanel` - Image properties
- All property panels in `meerk40t/gui/propertypanels/`

#### StaticBoxSizer
**Use for grouping related controls with a visible border and label**.

```python
from meerk40t.gui.wxutils import StaticBoxSizer

section = StaticBoxSizer(
    self,
    id=wx.ID_ANY,
    label=_("Laser Settings"),
    orientation=wx.VERTICAL
)
section.Add(power_control, 0, wx.EXPAND, 0)
section.Add(speed_control, 0, wx.EXPAND, 0)
main_sizer.Add(section, 0, wx.EXPAND, 0)
```

**Benefits over wx.StaticBoxSizer**:
- Automatic theme color application
- Simplified enable/disable of entire section
- Consistent styling across MeerK40t

**Example from LihuiyuAccelerationChart**:
```python
info = StaticBoxSizer(self, wx.ID_ANY, _("Info"), wx.VERTICAL)
info.Add(explanation_text, 0, wx.EXPAND, 0)
main_sizer.Add(info, 0, wx.EXPAND, 0)
```

#### TextCtrl
**Use for all text and numeric input**.

```python
from meerk40t.gui.wxutils import TextCtrl

# Basic text input
name_input = TextCtrl(self, wx.ID_ANY, "")
name_input.SetMinSize(dip_size(self, 200, 23))

# With signal binding
name_input.Bind(wx.EVT_TEXT, self.on_name_changed)
```

**Features**:
- Automatic theme colors
- Standard keyboard shortcuts work
- Compatible with ChoicePropertyPanel

#### wxButton
**Use for all buttons**.

```python
from meerk40t.gui.wxutils import wxButton

btn = wxButton(self, wx.ID_ANY, _("Apply"))
btn.SetBitmap(icon.GetBitmap(resize=icon_size))
btn.Bind(wx.EVT_BUTTON, self.on_apply)
```

**Features**:
- Theme-aware colors
- Supports icons with text
- Standard focus behavior

#### wxCheckBox
**Use for all boolean inputs**.

```python
from meerk40t.gui.wxutils import wxCheckBox

checkbox = wxCheckBox(self, wx.ID_ANY, label=_("Enable feature"))
checkbox.SetValue(True)
checkbox.Bind(wx.EVT_CHECKBOX, self.on_checkbox_changed)
```

**Features**:
- Theme-aware colors
- Accessible label
- Works in ChoicePropertyPanel

#### wxComboBox
**Use for dropdown selections**.

```python
from meerk40t.gui.wxutils import wxComboBox

combo = wxComboBox(
    self,
    wx.ID_ANY,
    choices=["Option 1", "Option 2", "Option 3"],
    style=wx.CB_DROPDOWN | wx.CB_READONLY
)
combo.SetSelection(0)
combo.Bind(wx.EVT_COMBOBOX, self.on_selection_changed)
```

#### wxRadioBox
**Use for mutually exclusive options** (replaces wx.RadioBox which doesn't support dark mode properly).

```python
from meerk40t.gui.wxutils import wxRadioBox

radio = wxRadioBox(
    parent=self,
    id=wx.ID_ANY,
    label=_("Operation Mode"),
    choices=[_("Fast"), _("Balanced"), _("Quality")],
    majorDimension=1,  # Vertical layout
    style=wx.RA_SPECIFY_COLS
)
radio.SetSelection(1)
radio.Bind(wx.EVT_RADIOBOX, self.on_radio_changed)
```

**Why use this instead of wx.RadioBox**:
- Properly supports dark mode theming
- Consistent with MeerK40t theme system
- wx.RadioBox doesn't honor parent colors

#### wxStaticText
**Use for all text labels**.

```python
from meerk40t.gui.wxutils import wxStaticText

label = wxStaticText(self, wx.ID_ANY, _("Laser Power:"))
```

**Features**:
- Automatic theme colors
- Translation support via `_()`

### Utility Functions

#### dip_size()
**REQUIRED for all hardcoded sizes**.

```python
from meerk40t.gui.wxutils import dip_size

# Set control size
control.SetMinSize(dip_size(self, 200, 23))

# Set window size
dialog.SetSize(dip_size(dialog, 400, 300))

# In sizer spacing
sizer.AddSpacer(dip_size(self, 10, 10)[0])
```

#### get_matrix_scale() / get_gc_scale()
**For rendering graphics with proper scaling**.

```python
from meerk40t.gui.wxutils import get_gc_scale

def on_paint(self, event):
    dc = wx.PaintDC(self)
    gc = wx.GraphicsContext.Create(dc)
    scale = get_gc_scale(gc)
    # Adjust line widths based on scale
    pen_width = 1.0 / scale
```

#### create_menu_for_choices()
**Create context menus from choices dictionaries**.

```python
from meerk40t.gui.wxutils import create_menu_for_choices

choices = [
    {"label": _("Action 1"), "type": "action", "action": self.do_action1, "kwargs": {}},
    {"label": _("Action 2"), "type": "action", "action": self.do_action2, "kwargs": {}},
]
menu = create_menu_for_choices(self, choices)
self.PopupMenu(menu)
```

### Advanced Controls

#### wxListCtrl
**List control with automatic column width persistence**.

```python
from meerk40t.gui.wxutils import wxListCtrl

list_ctrl = wxListCtrl(
    self,
    wx.ID_ANY,
    style=wx.LC_REPORT | wx.LC_SINGLE_SEL,
    context=self.context,
    list_name="my_list_columns"  # For saving column widths
)
list_ctrl.InsertColumn(0, _("Name"))
list_ctrl.InsertColumn(1, _("Value"))
```

**Features**:
- Automatically saves/restores column widths
- Automatically adjusts last column to fill space
- Theme-aware colors

#### EditableListCtrl
**List control with inline text editing**.

```python
from meerk40t.gui.wxutils import EditableListCtrl

list_ctrl = EditableListCtrl(
    self,
    wx.ID_ANY,
    style=wx.LC_REPORT | wx.LC_EDIT_LABELS,
    context=self.context,
    list_name="editable_list"
)
```

#### HoverButton
**Button with hover color effects**.

```python
from meerk40t.gui.wxutils import HoverButton

btn = HoverButton(self, wx.ID_ANY, _("Hover Me"))
btn.SetFocusColour(wx.Colour(100, 150, 200))
```

---

## Choices System

The **Choices system** is MeerK40t's declarative approach to building property panels. Instead of manually creating controls and binding events, you define a list of **choice dictionaries** that describe what properties to edit, and `ChoicePropertyPanel` automatically generates the UI.

### Why Use Choices?

**✅ Benefits**:
- **Declarative**: Describe what you want, not how to build it
- **Less code**: 10 lines of choices vs 50+ lines of manual UI code
- **Consistency**: All panels look and behave the same
- **Automatic features**: Type validation, signal dispatching, theming, persistence
- **Easy maintenance**: Change one dictionary entry instead of refactoring UI code

**❌ When NOT to use Choices**:
- Highly custom visualizations (graphs, canvas rendering)
- Non-standard interaction patterns
- Controls that don't map to object properties

### Basic Choices Structure

Each choice is a dictionary with required and optional keys:

```python
{
    # REQUIRED
    "object": obj,           # Object containing the property
    "attr": "property_name", # Attribute name on the object
    "type": str,            # Python type: bool, str, int, float, Length, Angle, Color
    
    # COMMON OPTIONAL
    "label": _("Display Label"),     # User-visible label
    "default": default_value,        # Default if attribute doesn't exist
    "tip": _("Tooltip text"),        # Hover help text
    
    # LAYOUT
    "page": "Page Name",             # Group into pages
    "section": "_10_Section Name",   # Group into sections (numeric prefix for order)
    "subsection": "Subsection",      # Group into subsections
    
    # STYLING
    "style": "option",               # Control style: button, option, radio, binary, etc.
    "width": 200,                    # Control width
    
    # VALIDATION
    "minimum": 0,                    # Minimum value (numeric types)
    "maximum": 100,                  # Maximum value (numeric types)
    "step": 1,                       # Step size for spinners
    
    # CONDITIONAL
    "conditional": (condition_obj, "condition_attr"),  # Enable only when condition_attr is true
}
```

### Type Mapping

`ChoicePropertyPanel` automatically creates appropriate controls based on `type`:

| Type | Default Control | Alternative Styles |
|------|----------------|-------------------|
| `bool` | `wxCheckBox` | `"button"` - Toggle button<br>`"color"` - Color button toggle |
| `str` | `TextCtrl` | `"option"` - Dropdown (requires `choices`)<br>`"color"` - Color button (hex color string)<br>`"info"` - Read-only label |
| `int` | `TextCtrl` with validation | `"option"` - Dropdown<br>`"slider"` - Slider control |
| `float` | `TextCtrl` with validation | `"slider"` - Slider control |
| `Length` | `TextCtrl` with unit conversion | Shows current unit |
| `Angle` | `TextCtrl` with angle units | Supports degrees, radians |
| `Color` | Color button | Shows color preview |
| `list` | `wxComboBox` | Multi-select via `choices` key |

### Simple Example

```python
from meerk40t.gui.choicepropertypanel import ChoicePropertyPanel

class MyOperation:
    def __init__(self):
        self.name = "Engrave"
        self.power = 50.0
        self.speed = 100.0
        self.enabled = True

op = MyOperation()

choices = [
    {
        "object": op,
        "attr": "name",
        "type": str,
        "label": _("Operation Name"),
        "tip": _("Name of this operation"),
    },
    {
        "object": op,
        "attr": "power",
        "type": float,
        "label": _("Power (%)"),
        "tip": _("Laser power percentage"),
        "minimum": 0,
        "maximum": 100,
    },
    {
        "object": op,
        "attr": "speed",
        "type": float,
        "label": _("Speed (mm/s)"),
        "minimum": 1,
        "maximum": 500,
    },
    {
        "object": op,
        "attr": "enabled",
        "type": bool,
        "label": _("Enabled"),
    },
]

panel = ChoicePropertyPanel(
    parent,
    wx.ID_ANY,
    context=context,
    choices=choices
)
panel.SetupScrolling()
```

**Result**: Automatically generates:
- Text input for name
- Validated float input for power (0-100)
- Validated float input for speed (1-500)
- Checkbox for enabled

All changes automatically update the `op` object and dispatch signals.

### Organized Layout Example

Use `page`, `section`, and `subsection` to create a hierarchical layout:

```python
choices = [
    # Page 1: Basic Settings
    {
        "object": op,
        "attr": "name",
        "type": str,
        "label": _("Name"),
        "page": "Basic",
        "section": "_10_General",
    },
    {
        "object": op,
        "attr": "enabled",
        "type": bool,
        "label": _("Enabled"),
        "page": "Basic",
        "section": "_10_General",
    },
    
    # Page 1: Laser Settings
    {
        "object": op,
        "attr": "power",
        "type": float,
        "label": _("Power"),
        "page": "Basic",
        "section": "_20_Laser",
        "subsection": "Power",
    },
    {
        "object": op,
        "attr": "speed",
        "type": float,
        "label": _("Speed"),
        "page": "Basic",
        "section": "_20_Laser",
        "subsection": "Speed",
    },
    
    # Page 2: Advanced Settings
    {
        "object": op,
        "attr": "advanced_option",
        "type": bool,
        "label": _("Advanced Feature"),
        "page": "Advanced",
        "section": "_10_Options",
    },
]

panel = ChoicePropertyPanel(
    parent,
    wx.ID_ANY,
    context=context,
    choices=choices
)
```

**Result**: Creates a clean hierarchy:
```
Basic Page
  ├─ General Section
  │   ├─ Name
  │   └─ Enabled
  └─ Laser Section
      ├─ Power Subsection
      │   └─ Power
      └─ Speed Subsection
          └─ Speed

Advanced Page
  └─ Options Section
      └─ Advanced Feature
```

**Section naming convention**: Use `_NN_Name` prefix where `NN` is a number for ordering:
- `_10_General` appears before `_20_Laser`
- `_05_Quick` appears first
- `_99_Advanced` appears last

### Dropdown/Option Style

For properties with limited valid values, use `style="option"` with `choices`:

```python
{
    "object": op,
    "attr": "mode",
    "type": str,
    "label": _("Operation Mode"),
    "style": "option",
    "choices": [
        ("engrave", _("Engrave")),
        ("cut", _("Cut")),
        ("raster", _("Raster")),
    ],
    "default": "engrave",
}
```

**Choices format**: List of `(value, display_label)` tuples.

### Color Picker Style

```python
{
    "object": element,
    "attr": "stroke",
    "type": str,
    "label": _("Stroke Color"),
    "style": "color",
    "default": "#000000",
}
```

Displays a button showing the current color. Clicking opens color picker dialog.

### Button Style for Booleans

```python
{
    "object": settings,
    "attr": "reset_defaults",
    "type": bool,
    "label": _("Reset to Defaults"),
    "style": "button",
}
```

Shows a button that toggles the boolean value (useful for action-like booleans).

### Conditional Enabling

Automatically enable/disable controls based on other properties:

```python
choices = [
    {
        "object": op,
        "attr": "use_advanced",
        "type": bool,
        "label": _("Use Advanced Settings"),
    },
    {
        "object": op,
        "attr": "advanced_power",
        "type": float,
        "label": _("Advanced Power"),
        "conditional": (op, "use_advanced"),  # Only enabled when use_advanced=True
    },
]
```

**How it works**: ChoicePropertyPanel automatically monitors `use_advanced` and enables/disables the `advanced_power` control accordingly.

### Using Registered Choices

Instead of defining choices inline, you can register them globally and reference by name:

```python
# In device.py or plugin.py
def register_device_choices(device):
    choices = [
        {
            "object": device,
            "attr": "bed_width",
            "type": Length,
            "label": _("Bed Width"),
        },
        # ... more choices
    ]
    device.context.kernel.register("choices/device_config", choices)

# In GUI panel
panel = ChoicePropertyPanel(
    parent,
    wx.ID_ANY,
    context=context,
    choices="device_config"  # Reference registered choices
)
```

**Benefits**:
- Reuse same choices in multiple panels
- Centralize device configuration
- Easy to extend via plugins

### Constraint Parameter

Show only specific choices using the `constraint` parameter:

```python
# Show only first 10 choices
panel = ChoicePropertyPanel(
    parent,
    context=context,
    choices=all_choices,
    constraint=(0, 9)
)

# Show only specific pages
panel = ChoicePropertyPanel(
    parent,
    context=context,
    choices=all_choices,
    constraint=("Basic", "Laser")
)

# Show all EXCEPT specific pages
panel = ChoicePropertyPanel(
    parent,
    context=context,
    choices=all_choices,
    constraint=("-Advanced", "-Debug")  # Leading hyphen = exclude
)
```

### Real-World Example: Preferences

From `meerk40t/gui/preferences.py`:

```python
class PreferencesInputOutput(wx.Panel):
    def __init__(self, *args, context=None, **kwds):
        wx.Panel.__init__(self, *args, **kwds)
        self.context = context
        self.context.themes.set_window_colors(self)
        
        sizer_main = wx.BoxSizer(wx.VERTICAL)
        
        # Use ChoicePropertyPanel with registered choices
        self.panel_input_output = ChoicePropertyPanel(
            self,
            id=wx.ID_ANY,
            context=self.context,
            choices="preferences",           # Registered choices
            constraint="Input/Output",        # Show only "Input/Output" page
        )
        self.panel_input_output.SetupScrolling()
        sizer_main.Add(self.panel_input_output, 1, wx.EXPAND, 0)
        
        self.SetSizer(sizer_main)
        self.Layout()
```

**Result**: Clean, maintainable code that automatically generates a full configuration panel with proper theming, validation, and signal dispatching.

---

## Layout Best Practices

### Sizer Hierarchy

wxPython uses **sizers** for layout (not absolute positioning). Think of sizers as flexible containers.

**Common sizers**:
- `wx.BoxSizer(wx.VERTICAL)` - Stack controls vertically
- `wx.BoxSizer(wx.HORIZONTAL)` - Arrange controls horizontally
- `wx.GridBagSizer()` - Grid with spanning (complex layouts)
- `StaticBoxSizer` - BoxSizer with border and label

**Basic pattern**:
```python
main_sizer = wx.BoxSizer(wx.VERTICAL)

# Add section
section = StaticBoxSizer(self, wx.ID_ANY, _("Settings"), wx.VERTICAL)
section.Add(control1, 0, wx.EXPAND, 0)
section.Add(control2, 0, wx.EXPAND, 0)
main_sizer.Add(section, 0, wx.EXPAND, 0)

# Apply sizer
self.SetSizer(main_sizer)
self.Layout()
```

### Sizer Flags

Understanding sizer flags is crucial for proper layout:

| Flag | Meaning |
|------|---------|
| `wx.EXPAND` | Control expands to fill available space |
| `wx.ALIGN_CENTER_VERTICAL` | Center vertically within space |
| `wx.ALIGN_CENTER_HORIZONTAL` | Center horizontally |
| `wx.ALIGN_RIGHT` | Align to right edge |
| `wx.ALL` | Apply border on all sides |
| `wx.LEFT \| wx.RIGHT` | Apply border on specific sides |

**Proportion** (first number in `Add()`):
- `0` - Fixed size (uses minimum size)
- `1+` - Takes proportional share of extra space

**Example**:
```python
# Label: Fixed size, left-aligned
sizer.Add(label, 0, wx.ALIGN_CENTER_VERTICAL | wx.LEFT, 5)

# Text control: Expands to fill, 5px border all sides
sizer.Add(text_ctrl, 1, wx.EXPAND | wx.ALL, 5)

# Button: Fixed size, right-aligned
sizer.Add(button, 0, wx.ALIGN_RIGHT | wx.ALL, 5)
```

### Standard Layout Pattern

```python
class MyPanel(ScrolledPanel):
    def __init__(self, *args, context=None, **kwargs):
        super().__init__(*args, **kwargs)
        self.context = context
        self.context.themes.set_window_colors(self)
        
        # Main vertical sizer
        main_sizer = wx.BoxSizer(wx.VERTICAL)
        
        # Section 1: Basic Settings
        section1 = StaticBoxSizer(self, wx.ID_ANY, _("Basic"), wx.VERTICAL)
        
        # Label + control pair
        row1 = wx.BoxSizer(wx.HORIZONTAL)
        label1 = wxStaticText(self, wx.ID_ANY, _("Name:"))
        label1.SetMinSize(dip_size(self, 100, -1))  # Fixed label width
        row1.Add(label1, 0, wx.ALIGN_CENTER_VERTICAL, 0)
        
        text1 = TextCtrl(self, wx.ID_ANY, "")
        text1.SetMinSize(dip_size(self, 200, 23))
        row1.Add(text1, 1, wx.EXPAND, 0)
        
        section1.Add(row1, 0, wx.EXPAND | wx.ALL, 5)
        
        # Section 2: Advanced Settings
        section2 = StaticBoxSizer(self, wx.ID_ANY, _("Advanced"), wx.VERTICAL)
        checkbox = wxCheckBox(self, wx.ID_ANY, _("Enable advanced mode"))
        section2.Add(checkbox, 0, wx.ALL, 5)
        
        # Add sections to main sizer
        main_sizer.Add(section1, 0, wx.EXPAND | wx.ALL, 5)
        main_sizer.Add(section2, 0, wx.EXPAND | wx.ALL, 5)
        
        # Apply and enable scrolling
        self.SetSizer(main_sizer)
        self.SetupScrolling()
```

### Spacing Guidelines

**Standard spacing**:
- **5px**: Between related controls (label and input)
- **10px**: Between sections
- **23px**: Standard control height (at base DPI)
- **100px**: Typical label width (use `dip_size`)
- **200px**: Typical input width (use `dip_size`)

**Adding space**:
```python
sizer.AddSpacer(dip_size(self, 10, 10)[0])  # 10px vertical space
```

### Responsive Design

**Make panels adapt to window size**:
```python
# Controls that should expand horizontally
sizer.Add(control, 1, wx.EXPAND, 0)  # proportion=1

# Controls that should stay fixed
sizer.Add(button, 0, 0, 0)  # proportion=0

# Sections that grow to fill vertical space
main_sizer.Add(section, 1, wx.EXPAND, 0)

# Sections that stay compact
main_sizer.Add(button_row, 0, wx.EXPAND, 0)
```

### Common Patterns

#### Label + Input Row
```python
row = wx.BoxSizer(wx.HORIZONTAL)
label = wxStaticText(self, wx.ID_ANY, _("Property:"))
label.SetMinSize(dip_size(self, 100, -1))
row.Add(label, 0, wx.ALIGN_CENTER_VERTICAL | wx.RIGHT, 5)

input_ctrl = TextCtrl(self, wx.ID_ANY, "")
input_ctrl.SetMinSize(dip_size(self, 200, 23))
row.Add(input_ctrl, 1, wx.EXPAND, 0)

sizer.Add(row, 0, wx.EXPAND | wx.ALL, 5)
```

#### Button Row (Right-aligned)
```python
button_sizer = wx.BoxSizer(wx.HORIZONTAL)
button_sizer.AddStretchSpacer()  # Push buttons to right

btn_ok = wxButton(self, wx.ID_OK, _("OK"))
btn_cancel = wxButton(self, wx.ID_CANCEL, _("Cancel"))
button_sizer.Add(btn_ok, 0, wx.RIGHT, 5)
button_sizer.Add(btn_cancel, 0, 0, 0)

main_sizer.Add(button_sizer, 0, wx.EXPAND | wx.ALL, 10)
```

#### Checkbox List
```python
section = StaticBoxSizer(self, wx.ID_ANY, _("Options"), wx.VERTICAL)
for option in options:
    cb = wxCheckBox(self, wx.ID_ANY, option.label)
    cb.SetValue(option.enabled)
    section.Add(cb, 0, wx.ALL, 3)
main_sizer.Add(section, 0, wx.EXPAND | wx.ALL, 5)
```

---

## Accessibility Guidelines

### Screen Reader Support

**Requirements**:
- All controls must have accessible labels
- Use standard wxPython controls (they have built-in accessibility)
- Provide tooltips with `SetToolTip()`
- Set help text with `SetHelpText()`

**Example**:
```python
control = TextCtrl(self, wx.ID_ANY, "")
control.SetToolTip(_("Enter the laser power in watts"))
control.SetHelpText("laser_power_input")
```

### Keyboard Shortcuts

**Standard shortcuts to implement**:
- `Ctrl+S` - Save
- `Ctrl+O` - Open
- `Ctrl+Z` - Undo
- `Ctrl+Y` - Redo
- `Ctrl+A` - Select All
- `Escape` - Cancel/Close dialog
- `Enter` - Confirm/OK

**Implementation**:
```python
def on_key_down(self, event):
    from meerk40t.gui.wxutils import get_key_name
    
    keyvalue = get_key_name(event)
    if keyvalue == "ctrl+s":
        self.on_save()
    elif keyvalue == "escape":
        self.Close()
    else:
        event.Skip()  # Let other handlers process

self.Bind(wx.EVT_KEY_DOWN, self.on_key_down)
```

### Focus Management

**Ensure logical tab order**:
- Tab through controls in visual/logical order
- Set initial focus: `control.SetFocus()`
- Dialogs should focus the primary input
- Disabled controls should not be in tab order (automatic)

### High Contrast Support

**MeerK40t's theme system supports high contrast automatically**:
- Uses system theme colors
- All extended controls from wxutils apply theme colors
- Test in Windows High Contrast mode

---

## Common Patterns

### Creating a Configuration Panel

```python
from meerk40t.gui.choicepropertypanel import ChoicePropertyPanel
from meerk40t.gui.mwindow import MWindow
from meerk40t.gui.wxutils import ScrolledPanel
from meerk40t.gui.icons import icons8_administrative_tools
import wx

class MyConfigPanel(ScrolledPanel):
    def __init__(self, *args, context=None, device=None, **kwargs):
        super().__init__(*args, **kwargs)
        self.context = context
        self.device = device
        self.context.themes.set_window_colors(self)
        
        # Define choices
        choices = [
            {
                "object": device,
                "attr": "bed_width",
                "type": Length,
                "label": _("Bed Width"),
                "section": "_10_Dimensions",
            },
            {
                "object": device,
                "attr": "bed_height",
                "type": Length,
                "label": _("Bed Height"),
                "section": "_10_Dimensions",
            },
        ]
        
        # Create panel
        main_sizer = wx.BoxSizer(wx.VERTICAL)
        
        self.panel = ChoicePropertyPanel(
            self,
            wx.ID_ANY,
            context=self.context,
            choices=choices
        )
        main_sizer.Add(self.panel, 1, wx.EXPAND, 0)
        
        self.SetSizer(main_sizer)
        self.SetupScrolling()

class MyConfigWindow(MWindow):
    def __init__(self, *args, **kwargs):
        super().__init__(width=600, height=400, *args, **kwargs)
        self.SetTitle(_("Device Configuration"))
        self.SetIcon(icons8_administrative_tools.GetIcon())
        
        self.panel = MyConfigPanel(self, context=self.context, device=self.device)
        
        sizer = wx.BoxSizer(wx.VERTICAL)
        sizer.Add(self.panel, 1, wx.EXPAND, 0)
        self.SetSizer(sizer)
        self.Layout()

# Register with kernel
kernel.register("window/MyConfig", MyConfigWindow)
```

### Creating a Property Panel for Elements

```python
from meerk40t.gui.wxutils import ScrolledPanel
import wx

class ElementPropertyPanel(ScrolledPanel):
    def __init__(self, *args, context=None, node=None, **kwargs):
        super().__init__(*args, **kwargs)
        self.context = context
        self.node = node
        self.context.themes.set_window_colors(self)
        
        self.choices = self.build_choices()
        
        main_sizer = wx.BoxSizer(wx.VERTICAL)
        self.panel = ChoicePropertyPanel(
            self,
            wx.ID_ANY,
            context=self.context,
            choices=self.choices
        )
        main_sizer.Add(self.panel, 1, wx.EXPAND, 0)
        
        self.SetSizer(main_sizer)
        self.SetupScrolling()
        
        # Listen for node updates
        self.context.listen("element_property_update", self.on_element_update)
    
    def build_choices(self):
        if self.node is None:
            return []
        
        choices = [
            {
                "object": self.node,
                "attr": "label",
                "type": str,
                "label": _("Name"),
            },
        ]
        
        # Add type-specific properties
        if hasattr(self.node, "stroke"):
            choices.append({
                "object": self.node,
                "attr": "stroke",
                "type": str,
                "style": "color",
                "label": _("Stroke"),
            })
        
        return choices
    
    def on_element_update(self, origin, *args):
        # Refresh panel when element changes
        if origin == self.node:
            self.rebuild_panel()
    
    def pane_hide(self):
        # Cleanup when panel is hidden
        self.context.unlisten("element_property_update", self.on_element_update)

# Register property panel
kernel.register("property/ElementProperty", ElementPropertyPanel)
```

### Creating a Custom Tool Window

```python
from meerk40t.gui.mwindow import MWindow
from meerk40t.gui.wxutils import wxButton, wxStaticText, dip_size
import wx

class MyToolWindow(MWindow):
    def __init__(self, *args, **kwargs):
        super().__init__(width=300, height=200, *args, **kwargs)
        self.SetTitle(_("My Tool"))
        
        panel = wx.Panel(self)
        self.context.themes.set_window_colors(panel)
        
        main_sizer = wx.BoxSizer(wx.VERTICAL)
        
        label = wxStaticText(panel, wx.ID_ANY, _("Tool Description"))
        main_sizer.Add(label, 0, wx.ALL, 10)
        
        button = wxButton(panel, wx.ID_ANY, _("Execute"))
        button.Bind(wx.EVT_BUTTON, self.on_execute)
        main_sizer.Add(button, 0, wx.ALIGN_CENTER | wx.ALL, 10)
        
        panel.SetSizer(main_sizer)
        
        sizer = wx.BoxSizer(wx.VERTICAL)
        sizer.Add(panel, 1, wx.EXPAND, 0)
        self.SetSizer(sizer)
        self.Layout()
    
    def on_execute(self, event):
        self.context.signal("tool_executed")

# Register tool window
kernel.register("window/MyTool", MyToolWindow)
```

### Using Notebook Tabs

```python
import wx

class TabbedConfigWindow(MWindow):
    def __init__(self, *args, **kwargs):
        super().__init__(width=600, height=500, *args, **kwargs)
        self.SetTitle(_("Configuration"))
        
        notebook = wx.Notebook(self)
        self.context.themes.set_window_colors(notebook)
        
        # Tab 1: Basic Settings
        panel1 = ChoicePropertyPanel(
            notebook,
            wx.ID_ANY,
            context=self.context,
            choices="device_config",
            constraint="Basic"
        )
        panel1.SetupScrolling()
        notebook.AddPage(panel1, _("Basic"))
        
        # Tab 2: Advanced Settings
        panel2 = ChoicePropertyPanel(
            notebook,
            wx.ID_ANY,
            context=self.context,
            choices="device_config",
            constraint="Advanced"
        )
        panel2.SetupScrolling()
        notebook.AddPage(panel2, _("Advanced"))
        
        sizer = wx.BoxSizer(wx.VERTICAL)
        sizer.Add(notebook, 1, wx.EXPAND, 0)
        self.SetSizer(sizer)
        self.Layout()
```

---

## Do's and Don'ts

### ✅ DO

#### Use Extended Controls
```python
# ✅ CORRECT
from meerk40t.gui.wxutils import wxButton, TextCtrl, wxCheckBox
btn = wxButton(self, wx.ID_ANY, _("OK"))
```

#### Use dip_size for All Sizes
```python
# ✅ CORRECT
control.SetMinSize(dip_size(self, 200, 23))
dialog.SetSize(dip_size(dialog, 400, 300))
```

#### Use ChoicePropertyPanel for Property Editing
```python
# ✅ CORRECT
choices = [
    {"object": obj, "attr": "name", "type": str, "label": _("Name")},
]
panel = ChoicePropertyPanel(self, wx.ID_ANY, context=context, choices=choices)
```

#### Apply Themes
```python
# ✅ CORRECT
self.context.themes.set_window_colors(self)
```

#### Use ScrolledPanel for Long Content
```python
# ✅ CORRECT
class MyPanel(ScrolledPanel):
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        # ... add controls ...
        self.SetupScrolling()
```

#### Use Translated Strings
```python
# ✅ CORRECT
label = wxStaticText(self, wx.ID_ANY, _("Laser Power"))
```

#### Provide Tooltips
```python
# ✅ CORRECT
control.SetToolTip(_("Enter laser power in watts (0-1000)"))
```

#### Use StaticBoxSizer for Sections
```python
# ✅ CORRECT
section = StaticBoxSizer(self, wx.ID_ANY, _("Settings"), wx.VERTICAL)
```

### ❌ DON'T

#### Don't Use Raw wxPython Controls
```python
# ❌ WRONG - No theme support
btn = wx.Button(self, wx.ID_ANY, "OK")

# ✅ CORRECT
from meerk40t.gui.wxutils import wxButton
btn = wxButton(self, wx.ID_ANY, _("OK"))
```

#### Don't Use Hardcoded Pixel Sizes
```python
# ❌ WRONG - Breaks on high-DPI
control.SetMinSize((200, 23))

# ✅ CORRECT
from meerk40t.gui.wxutils import dip_size
control.SetMinSize(dip_size(self, 200, 23))
```

#### Don't Manually Create Property Panels
```python
# ❌ WRONG - Too much code, no consistency
sizer = wx.BoxSizer(wx.VERTICAL)
label1 = wx.StaticText(self, wx.ID_ANY, "Name:")
sizer.Add(label1, 0, 0, 0)
text1 = wx.TextCtrl(self, wx.ID_ANY, "")
text1.Bind(wx.EVT_TEXT, lambda e: setattr(obj, "name", text1.GetValue()))
sizer.Add(text1, 0, wx.EXPAND, 0)
# ... 50 more lines ...

# ✅ CORRECT - Declarative, consistent
choices = [{"object": obj, "attr": "name", "type": str, "label": _("Name")}]
panel = ChoicePropertyPanel(self, wx.ID_ANY, context=context, choices=choices)
```

#### Don't Skip Theming
```python
# ❌ WRONG - White background in dark mode
panel = wx.Panel(self)

# ✅ CORRECT
panel = wx.Panel(self)
self.context.themes.set_window_colors(panel)
```

#### Don't Forget ScrolledPanel
```python
# ❌ WRONG - Content gets cut off
class MyLongPanel(wx.Panel):
    pass

# ✅ CORRECT
from meerk40t.gui.wxutils import ScrolledPanel
class MyLongPanel(ScrolledPanel):
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        # ...
        self.SetupScrolling()
```

#### Don't Use Untranslated Strings
```python
# ❌ WRONG
label = wxStaticText(self, wx.ID_ANY, "Power Settings")

# ✅ CORRECT
label = wxStaticText(self, wx.ID_ANY, _("Power Settings"))
```

#### Don't Rely on Color Alone
```python
# ❌ WRONG - Color blind users can't distinguish
if is_error:
    label.SetForegroundColour(wx.RED)
else:
    label.SetForegroundColour(wx.GREEN)

# ✅ CORRECT - Color + text/icon
if is_error:
    label.SetForegroundColour(wx.RED)
    label.SetLabel(_("❌ Error: Connection failed"))
else:
    label.SetForegroundColour(wx.GREEN)
    label.SetLabel(_("✅ Connected"))
```

#### Don't Use wx.StaticBoxSizer Directly
```python
# ❌ WRONG - No theme support
sizer = wx.StaticBoxSizer(wx.VERTICAL, self, "Settings")

# ✅ CORRECT
from meerk40t.gui.wxutils import StaticBoxSizer
sizer = StaticBoxSizer(self, wx.ID_ANY, _("Settings"), wx.VERTICAL)
```

---

## Troubleshooting

### Controls Don't Respect Dark Mode

**Problem**: Controls show white background in dark mode.

**Solution**: Use extended controls from wxutils and apply theme:
```python
from meerk40t.gui.wxutils import wxButton, TextCtrl, wxCheckBox
self.context.themes.set_window_colors(self)
```

### Panel Content Is Cut Off

**Problem**: Panel content doesn't scroll.

**Solution**: Inherit from `ScrolledPanel` and call `SetupScrolling()`:
```python
from meerk40t.gui.wxutils import ScrolledPanel

class MyPanel(ScrolledPanel):
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        # Add controls...
        self.SetupScrolling()
```

### Controls Look Tiny on High-DPI Display

**Problem**: Hardcoded pixel sizes look tiny on 4K displays.

**Solution**: Use `dip_size()` for all sizes:
```python
from meerk40t.gui.wxutils import dip_size
control.SetMinSize(dip_size(self, 200, 23))
```

### ChoicePropertyPanel Not Updating Values

**Problem**: Changes in controls don't update the object.

**Solution**: Ensure `object` and `attr` are correct in choice dictionary:
```python
{
    "object": my_device,      # Must be the actual object
    "attr": "power",          # Must be a valid attribute name
    "type": float,
    "label": _("Power"),
}
```

**Check**:
```python
# Verify attribute exists
assert hasattr(my_device, "power")

# Verify attribute is writable
my_device.power = 100.0  # Should not raise error
```

### Signal Not Propagating

**Problem**: Changes don't trigger UI updates.

**Solution**: Ensure object dispatches signals:
```python
class MyOperation:
    def __init__(self, context):
        self.context = context
    
    @property
    def power(self):
        return self._power
    
    @power.setter
    def power(self, value):
        self._power = value
        # Dispatch signal for UI updates
        self.context.signal("opupdate", self)
```

### Layout Not Responsive

**Problem**: Window doesn't resize properly.

**Solution**: Set proportion correctly in sizers:
```python
# Fixed size section
main_sizer.Add(button_row, 0, wx.EXPAND, 0)

# Section that grows
main_sizer.Add(content_panel, 1, wx.EXPAND, 0)
```

### Sections Not Organizing Properly

**Problem**: Sections appear in wrong order in ChoicePropertyPanel.

**Solution**: Use numeric prefixes in section names:
```python
"section": "_10_General",   # Appears first
"section": "_20_Advanced",  # Appears second
"section": "_30_Debug",     # Appears third
```

### Tooltips Not Showing

**Problem**: Tooltips don't appear on hover.

**Solution 1**: Set tooltip directly:
```python
control.SetToolTip(_("This is a helpful tooltip"))
```

**Solution 2**: Add `tip` key to choice dictionary:
```python
{
    "object": obj,
    "attr": "power",
    "type": float,
    "label": _("Power"),
    "tip": _("Laser power in watts (0-1000)"),
}
```

### Controls Not Enabled/Disabled by Conditional

**Problem**: Conditional enabling doesn't work.

**Solution**: Ensure condition object and attribute are correct:
```python
{
    "object": settings,
    "attr": "advanced_mode",
    "type": bool,
    "label": _("Advanced Mode"),
},
{
    "object": settings,
    "attr": "advanced_option",
    "type": str,
    "label": _("Advanced Setting"),
    "conditional": (settings, "advanced_mode"),  # References same object
}
```

**Check**: Condition attribute must be a boolean.

---

## Summary

### Key Takeaways

1. **Use Extended Controls**: Always use controls from `wxutils.py` for automatic theming
2. **Use ChoicePropertyPanel**: Declarative UI is faster, more consistent, and easier to maintain
3. **DPI Awareness**: Always use `dip_size()` for sizes
4. **Accessibility**: Color + text/icons, dark mode support, keyboard navigation
5. **ScrolledPanel**: Use for any panel with dynamic or large content
6. **Theming**: Call `self.context.themes.set_window_colors(self)` on all panels
7. **Translation**: Wrap all user-visible strings with `_()`
8. **Consistency**: Follow existing patterns in MeerK40t codebase

### Quick Reference Card

```python
# Import essentials
from meerk40t.gui.wxutils import (
    ScrolledPanel, StaticBoxSizer, TextCtrl, dip_size,
    wxButton, wxCheckBox, wxComboBox, wxRadioBox, wxStaticText
)
from meerk40t.gui.choicepropertypanel import ChoicePropertyPanel

# Panel template
class MyPanel(ScrolledPanel):
    def __init__(self, *args, context=None, **kwargs):
        super().__init__(*args, **kwargs)
        self.context = context
        self.context.themes.set_window_colors(self)
        
        # Use ChoicePropertyPanel for properties
        choices = [
            {"object": obj, "attr": "prop", "type": str, "label": _("Label")},
        ]
        panel = ChoicePropertyPanel(self, wx.ID_ANY, context=context, choices=choices)
        
        # Or custom layout
        main_sizer = wx.BoxSizer(wx.VERTICAL)
        section = StaticBoxSizer(self, wx.ID_ANY, _("Section"), wx.VERTICAL)
        
        control = TextCtrl(self, wx.ID_ANY, "")
        control.SetMinSize(dip_size(self, 200, 23))  # Always use dip_size
        section.Add(control, 0, wx.EXPAND | wx.ALL, 5)
        
        main_sizer.Add(section, 0, wx.EXPAND | wx.ALL, 5)
        self.SetSizer(main_sizer)
        self.SetupScrolling()  # Enable scrolling
```

### Essential Patterns

| Task | Pattern |
|------|---------|
| Create property panel | `ChoicePropertyPanel(parent, choices=choices, context=context)` |
| Add scrolling | `class MyPanel(ScrolledPanel)` + `self.SetupScrolling()` |
| Create section | `StaticBoxSizer(self, wx.ID_ANY, _("Label"), wx.VERTICAL)` |
| Set control size | `control.SetMinSize(dip_size(self, 200, 23))` |
| Apply theme | `self.context.themes.set_window_colors(self)` |
| Translate text | `_("Text to translate")` |
| Add tooltip | `control.SetToolTip(_("Helpful tip"))` |
| Horizontal row | `wx.BoxSizer(wx.HORIZONTAL)` |
| Vertical stack | `wx.BoxSizer(wx.VERTICAL)` |
| Expanding control | `sizer.Add(control, 1, wx.EXPAND, 0)` |
| Fixed control | `sizer.Add(control, 0, 0, 0)` |

### Where to Look for Examples

- **Basic patterns**: `meerk40t/gui/preferences.py`
- **ChoicePropertyPanel usage**: `meerk40t/gui/propertypanels/operationpropertymain.py`
- **Custom panels**: `meerk40t/gui/alignment.py`
- **Device configuration**: `meerk40t/grbl/gui/grblconfiguration.py`
- **Scrolled panels**: Any panel in `meerk40t/gui/propertypanels/`
- **Extended controls**: `meerk40t/gui/wxutils.py` (source)

---

## Related Documentation

- **[Tech: Choices](Tech:-Choices)** - Comprehensive Choices system documentation
- **[Tech: Contexts](Tech:-Contexts)** - Context system and persistent settings
- **[Tech: Registered Objects](Tech:-Registered-objects)** - Plugin registration system
- **[Tech: Signals](Tech:-Signals)** - Signal-based communication
- **[Tech: Channels](Tech:-Channels)** - Stream-oriented messaging

---

**Version History**:
- **December 2025**: Comprehensive overhaul with design principles, implementation patterns, and examples
- **February 2021**: Original basic version (color blindness principle only)

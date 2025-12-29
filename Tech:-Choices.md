## Overview

**Choices** are MeerK40t's dynamic configuration system that provides a unified way to define, display, and manage settings across the application. They bridge the gap between persistent settings storage and UI presentation, allowing developers to declaratively define configuration options that automatically generate appropriate UI controls.

**Key Characteristics:**
- **Declarative**: Settings defined as dictionaries with metadata
- **UI-agnostic**: Same definition works for properties panels, menus, and CLI
- **Type-safe**: Built-in type enforcement with validation
- **Context-aware**: Automatically persists settings to context paths
- **Extensible**: Supports custom types and validation functions
- **Dynamic**: UI updates automatically reflect changes

## Core Concepts

### What Are Choices?

Choices are `list[dict]` objects where each dictionary defines a single configuration option with its metadata:

```python
choices = [
    {
        "attr": "bedwidth",           # Attribute name on object
        "object": self,               # Object that has the attribute
        "default": "320mm",           # Default value
        "type": str,                  # Data type
        "label": _("Bed Width"),      # User-visible label
        "tip": _("Width of the laser bed"),  # Tooltip
        "section": "_10_Workspace",   # Settings section
    },
    {
        "attr": "laser_enabled",
        "object": self,
        "default": True,
        "type": bool,
        "label": _("Enable Laser"),
        "tip": _("Enable laser output during operations"),
    },
]
```

### Required Properties

Every choice must have these minimum properties:

| Property | Type | Description |
|----------|------|-------------|
| `attr` | str | Attribute name on the object (e.g., "bedwidth") |
| `object` | Any | Object instance that stores the attribute |
| `default` | Any | Default value if not set |
| `type` | type | Python type: `bool`, `int`, `float`, `str`, `Color`, or "action" |
| `label` | str | User-visible label (should use `_()` for translation) |

### Optional Properties

Additional properties customize behavior and appearance:

| Property | Type | Description |
|----------|------|-------------|
| `tip` | str | Tooltip/help text for the option |
| `section` | str | Settings section (prefix with `_NN_` for ordering) |
| `subsection` | str | Subsection within a section |
| `submenu` | str | Submenu name for menu rendering |
| `style` | str | UI widget style: "combo", "combosmall", "slider" |
| `choices` | list | List of valid values for combo boxes |
| `exclusive` | bool | Whether combo choices are exclusive (default: True) |
| `min` | float | Minimum value for numeric types |
| `max` | float | Maximum value for numeric types |
| `step` | float | Step increment for sliders |
| `hidden` | bool | Hide from UI (but still persist) |
| `signals` | str | Signal to emit on change: "restart", "rebuild", etc. |
| `validate` | callable | Custom validation function |
| `onchange` | callable | Callback when value changes |
| `separate_before` | bool | Add separator before item in menus |
| `separate_after` | bool | Add separator after item in menus |
| `enabled` | callable | Function returning bool for dynamic enable/disable |

## Registering Choices

### Service Registration

Services (like device drivers) register choices during initialization:

```python
class GRBLDevice(Service):
    def __init__(self, kernel, path):
        super().__init__(kernel, path)
        
        choices = [
            {
                "attr": "bedwidth",
                "object": self,
                "default": "320mm",
                "type": str,
                "label": _("Bed Width"),
                "tip": _("Width of the laser bed"),
                "section": "_10_Bed Dimensions",
            },
            {
                "attr": "bedheight",
                "object": self,
                "default": "220mm",
                "type": str,
                "label": _("Bed Height"),
                "tip": _("Height of the laser bed"),
                "section": "_10_Bed Dimensions",
            },
        ]
        
        # Register choices with a sheet name
        self.register_choices("bed_dim", choices)
```

**Sheet Names**: Choices are organized into "sheets" which are logical groupings:
- `"bed_dim"` - Bed dimensions and workspace
- `"grbl-effects"` - GRBL-specific operation effects
- `"serial"` - Serial port configuration
- `"tcp"` - TCP/IP connection settings

### Automatic Setting Initialization

When choices are registered with a `Context` object, settings are automatically initialized:

```python
def register_choices(self, sheet, choices):
    """
    Registers choices to a given sheet.
    If object is a Context, automatically initializes settings.
    """
    key = f"choices/{sheet}"
    if key in self._registered:
        # Append to existing choices
        others = self._registered[key]
        others.extend(choices)
        self.register(key, others)
    else:
        self.register(key, choices)
    
    # Initialize settings automatically
    for c in choices:
        obj = c["object"]
        if isinstance(obj, Context):
            # Sets: obj.attr = default (if not already set)
            obj.setting(c["type"], c["attr"], c["default"])
```

**This means**:
- Context attributes are automatically created with default values
- Values persist to disk (in `.meerk40t` directory)
- Settings are restored on next application launch

## Choice Types and UI Rendering

### Boolean Choices

Boolean choices render as checkboxes in properties panels and checked menu items in menus:

```python
{
    "attr": "laser_enabled",
    "object": self,
    "default": True,
    "type": bool,
    "label": _("Enable Laser Output"),
    "tip": _("Enable or disable laser output during operations"),
}
```

**UI Behavior:**
- **Properties Panel**: Checkbox with label
- **Menu**: Checkable menu item (checked/unchecked)
- **Value Access**: `device.laser_enabled` → `True` or `False`

### Integer and Float Choices

Numeric choices render as text input fields or sliders:

```python
{
    "attr": "power",
    "object": self,
    "default": 500,
    "type": int,
    "label": _("Power (mW)"),
    "tip": _("Laser power in milliwatts"),
    "min": 0,
    "max": 1000,
}

{
    "attr": "speed",
    "object": self,
    "default": 25.5,
    "type": float,
    "label": _("Speed (mm/s)"),
    "tip": _("Travel speed in millimeters per second"),
    "min": 0.1,
    "max": 500.0,
    "step": 0.1,
}
```

**UI Behavior:**
- **Properties Panel**: Text input with validation
- **With `style="slider"`**: Slider control with min/max/step
- **Menu**: Not typically displayed (use actions instead)

### String Choices

String choices can be simple text fields or combo boxes:

```python
# Simple text input
{
    "attr": "device_name",
    "object": self,
    "default": "My Laser",
    "type": str,
    "label": _("Device Name"),
    "tip": _("User-friendly name for this device"),
}

# Combo box with choices
{
    "attr": "home_corner",
    "object": self,
    "default": "auto",
    "type": str,
    "style": "combo",  # Renders as dropdown
    "choices": [
        "auto",
        "top-left",
        "top-right",
        "bottom-left",
        "bottom-right",
        "center",
    ],
    "label": _("Home Corner"),
    "tip": _("Corner where laser homes to"),
}

# Small combo box (compact)
{
    "attr": "z_home_command",
    "object": self,
    "default": "$HZ",
    "type": str,
    "style": "combosmall",
    "choices": ["$HZ", "G28 Z"],
    "exclusive": False,  # Allow custom values
    "label": _("Z-Homing Command"),
    "tip": _("Command to home Z-axis"),
}
```

**Style Options:**
- **No style**: Text input field
- **`style="combo"`**: Full-size dropdown/combo box
- **`style="combosmall"`**: Compact dropdown
- **`exclusive=False`**: User can enter custom values not in choices list

### Color Choices

Color choices render as color picker buttons:

```python
{
    "attr": "laser_color",
    "object": self,
    "default": Color("red"),
    "type": Color,
    "label": _("Laser Color"),
    "tip": _("Color to use for laser path visualization"),
}
```

**UI Behavior:**
- **Properties Panel**: Button showing current color, opens `wx.ColourDialog`
- **Value**: `Color` object from `svgelements` library
- **Access**: `device.laser_color.hex` → "#FF0000"

### Action Choices

Action choices execute functions when selected (menu items/buttons):

```python
{
    "type": "action",
    "label": _("Reset to Defaults"),
    "tip": _("Reset all settings to factory defaults"),
    "action": lambda: self.reset_defaults(),
    "args": tuple(),      # Arguments to pass to action
    "kwargs": dict(),     # Keyword arguments
}

{
    "type": "action",
    "label": _("Test Connection"),
    "tip": _("Test device connection"),
    "action": self.test_connection,
    "submenu": _("Diagnostics"),
    "separate_before": True,
}
```

**UI Behavior:**
- **Properties Panel**: Button that executes action
- **Menu**: Normal menu item that calls function
- **No Persistence**: Actions don't store values

## Organization and Sectioning

### Sections and Subsections

Use `section` and `subsection` to organize choices hierarchically:

```python
choices = [
    {
        "attr": "bedwidth",
        "object": self,
        "default": "320mm",
        "type": str,
        "label": _("Bed Width"),
        "section": "_10_Bed Dimensions",  # Main section
    },
    {
        "attr": "bedheight",
        "object": self,
        "default": "220mm",
        "type": str,
        "label": _("Bed Height"),
        "section": "_10_Bed Dimensions",
    },
    {
        "attr": "flip_x",
        "object": self,
        "default": False,
        "type": bool,
        "label": _("Flip X"),
        "section": "_20_Axis Configuration",  # Different section
        "subsection": "_10_Flip Axis",       # Sub-grouping
    },
    {
        "attr": "flip_y",
        "object": self,
        "default": True,
        "type": bool,
        "label": _("Flip Y"),
        "section": "_20_Axis Configuration",
        "subsection": "_10_Flip Axis",
    },
    {
        "attr": "swap_xy",
        "object": self,
        "default": False,
        "type": bool,
        "label": _("Swap XY"),
        "section": "_20_Axis Configuration",
        "subsection": "_20_Axis Corrections",  # Different subsection
    },
]
```

**Numeric Prefixes for Ordering:**
- Sections/subsections are sorted alphabetically
- Prefix with `_NN_` (e.g., `_10_`, `_20_`) to control order
- Higher numbers appear later in the UI

**Visual Organization:**
- Properties panels group by section, then subsection
- Creates collapsible sections in UI
- Improves readability and navigation

### Menu Submenus

For menus, use `submenu` to create hierarchical structures:

```python
choices = [
    {
        "type": "action",
        "label": _("Connect"),
        "action": self.connect,
        "submenu": _("Connection"),
    },
    {
        "type": "action",
        "label": _("Disconnect"),
        "action": self.disconnect,
        "submenu": _("Connection"),
    },
    {
        "type": "action",
        "label": _("Reset"),
        "action": self.reset,
        "submenu": _("Advanced"),
        "separate_before": True,
    },
]
```

**Result:**
```
Menu
 ├─ Connection ▶
 │   ├─ Connect
 │   └─ Disconnect
 └─ Advanced ▶
     ├─ ─────────
     └─ Reset
```

### Separators

Add visual separators in menus:

```python
{
    "type": "action",
    "label": _("Dangerous Action"),
    "action": self.danger,
    "separate_before": True,   # Line before this item
    "separate_after": True,    # Line after this item
}
```

## Advanced Features

### Dynamic Choices

Choices can be generated dynamically based on runtime conditions:

```python
def get_serial_port_choices(self):
    """Generate choices for available serial ports"""
    import serial.tools.list_ports
    
    ports = [port.device for port in serial.tools.list_ports.comports()]
    
    choices = [
        {
            "attr": "serial_port",
            "object": self,
            "default": ports[0] if ports else "COM1",
            "type": str,
            "style": "combo",
            "choices": ports,
            "label": _("Serial Port"),
            "tip": _("Select serial port for device communication"),
        }
    ]
    return choices

# Register dynamically
self.register_choices("serial", get_serial_port_choices(self))
```

### Conditional Visibility

Use `hidden` or custom logic to hide choices conditionally:

```python
{
    "attr": "advanced_option",
    "object": self,
    "default": False,
    "type": bool,
    "label": _("Advanced Option"),
    "hidden": not self.expert_mode,  # Only show in expert mode
}
```

### Validation Functions

Add custom validation to enforce constraints:

```python
def validate_power(value):
    """Ensure power is within safe limits"""
    try:
        power = int(value)
        if 0 <= power <= 1000:
            return True, power
        else:
            return False, "Power must be between 0 and 1000"
    except ValueError:
        return False, "Invalid number"

{
    "attr": "power",
    "object": self,
    "default": 500,
    "type": int,
    "label": _("Power"),
    "validate": validate_power,
}
```

### Change Callbacks

Execute code when settings change:

```python
def on_bed_size_changed(value):
    """Recalculate workspace when bed size changes"""
    self.update_workspace()
    self.refresh_display()

{
    "attr": "bedwidth",
    "object": self,
    "default": "320mm",
    "type": str,
    "label": _("Bed Width"),
    "onchange": on_bed_size_changed,
}
```

### Signal Emission

Emit signals when settings change to notify other components:

```python
{
    "attr": "signal_updates",
    "object": self,
    "default": True,
    "type": bool,
    "label": _("Device Position Updates"),
    "tip": _("Show device position in UI"),
    "signals": "restart",  # Emits signal to restart feature
}
```

**Common signal values:**
- `"restart"` - Feature needs restart
- `"rebuild"` - Rebuild required
- `"refresh"` - Refresh display
- Custom signal names

### Enabling/Disabling Dynamically

Control whether a choice is editable based on other settings:

```python
{
    "attr": "z_offset",
    "object": self,
    "default": 0.0,
    "type": float,
    "label": _("Z-Offset"),
    "enabled": lambda: self.supports_z_axis,  # Only enabled if Z-axis supported
}
```

## Common Patterns

### Device Configuration

Standard pattern for device settings:

```python
class DeviceDriver(Service):
    def __init__(self, kernel, path):
        super().__init__(kernel, path)
        
        # Bed dimensions
        self.register_choices("bed_dim", [
            {
                "attr": "bedwidth",
                "object": self,
                "default": "320mm",
                "type": str,
                "label": _("Bed Width"),
                "tip": _("Width of the laser bed"),
                "section": "_10_Bed Dimensions",
            },
            {
                "attr": "bedheight",
                "object": self,
                "default": "220mm",
                "type": str,
                "label": _("Bed Height"),
                "tip": _("Height of the laser bed"),
                "section": "_10_Bed Dimensions",
            },
        ])
        
        # Orientation settings
        self.register_choices("orientation", [
            {
                "attr": "flip_x",
                "object": self,
                "default": False,
                "type": bool,
                "label": _("Flip X Axis"),
                "section": "_20_Orientation",
            },
            {
                "attr": "flip_y",
                "object": self,
                "default": True,
                "type": bool,
                "label": _("Flip Y Axis"),
                "section": "_20_Orientation",
            },
            {
                "attr": "swap_xy",
                "object": self,
                "default": False,
                "type": bool,
                "label": _("Swap X/Y Axes"),
                "section": "_20_Orientation",
            },
        ])
        
        # Connection settings (dynamic)
        self.register_choices("connection", self.get_connection_choices())
```

### Operation Parameters

Define operation-specific settings:

```python
def get_operation_choices(device):
    """Standard operation parameter choices"""
    return [
        {
            "attr": "speed",
            "object": device,
            "default": 25.0,
            "type": float,
            "label": _("Speed (mm/s)"),
            "tip": _("Travel speed during operation"),
            "section": "_10_Operation",
            "min": 0.1,
            "max": 500.0,
        },
        {
            "attr": "power",
            "object": device,
            "default": 500,
            "type": int,
            "label": _("Power"),
            "tip": _("Laser power level"),
            "section": "_10_Operation",
            "min": 0,
            "max": 1000,
        },
        {
            "attr": "passes",
            "object": device,
            "default": 1,
            "type": int,
            "label": _("Number of Passes"),
            "tip": _("How many times to repeat the operation"),
            "section": "_20_Advanced",
            "min": 1,
            "max": 100,
        },
    ]
```

### Effect Choices

Define visual effects or processing options:

```python
def get_effect_choices(device):
    """Effects that can be applied to operations"""
    return [
        {
            "attr": "enable_air_assist",
            "object": device,
            "default": True,
            "type": bool,
            "label": _("Air Assist"),
            "tip": _("Enable air assist during cutting"),
        },
        {
            "attr": "enable_autofocus",
            "object": device,
            "default": False,
            "type": bool,
            "label": _("Auto Focus"),
            "tip": _("Automatically focus before operations"),
        },
        {
            "attr": "dwell_time",
            "object": device,
            "default": 0.0,
            "type": float,
            "label": _("Dwell Time (ms)"),
            "tip": _("Pause duration at start of each operation"),
            "min": 0.0,
            "max": 10000.0,
        },
    ]
```

### Multi-Sheet Organization

Organize related choices across multiple sheets:

```python
class ComplexDevice(Service):
    def __init__(self, kernel, path):
        super().__init__(kernel, path)
        
        # Physical workspace
        self.register_choices("bed_dim", get_bed_dimension_choices(self))
        
        # Axis configuration
        self.register_choices("orientation", get_orientation_choices(self))
        
        # Communication
        self.register_choices("serial", get_serial_choices(self))
        self.register_choices("tcp", get_tcp_choices(self))
        
        # Operation defaults
        self.register_choices("defaults", get_operation_choices(self))
        
        # Visual effects
        self.register_choices("effects", get_effect_choices(self))
        
        # Advanced tuning
        self.register_choices("advanced", get_advanced_choices(self))
```

## UI Integration

### Properties Panels

Properties panels automatically render choices:

```python
from meerk40t.gui.propertypanels import create_property_panel

class DevicePropertiesPanel(wx.Panel):
    def __init__(self, parent, context):
        super().__init__(parent)
        self.context = context
        
        # Get registered choices
        choices = context.lookup("choices/bed_dim")
        
        # Create property controls from choices
        self.property_panel = create_property_panel(
            self,
            choices,
            context
        )
```

**Result**: Automatically generates:
- Checkboxes for booleans
- Text inputs for strings/numbers
- Color pickers for colors
- Combo boxes for choice lists
- Grouped by section/subsection

### Dynamic Menus

Create menus from choices:

```python
from meerk40t.gui.wxutils import create_menu_for_choices

class DeviceMenu:
    def create_menu(self, parent):
        choices = self.context.lookup("choices/connection")
        menu = create_menu_for_choices(parent, choices)
        return menu
```

**Result**: Automatically generates:
- Checkable items for booleans
- Normal items for actions
- Submenus from `submenu` property
- Separators from `separate_before`/`after`

### Console Access

Choices are accessible via context settings:

```bash
# List all settings
context .

# Get specific setting
context bedwidth

# Set setting
context bedwidth 400mm

# Toggle boolean
context flip_x true
```

## Best Practices

### 1. Use Translation Functions

**✅ Always:**
```python
{
    "label": _("Bed Width"),
    "tip": _("Width of the laser bed in millimeters"),
}
```

**❌ Never:**
```python
{
    "label": "Bed Width",  # Not translatable!
    "tip": "Width of the laser bed",
}
```

### 2. Provide Descriptive Tips

**✅ Good:**
```python
{
    "label": _("Flip X"),
    "tip": _("Flip the X-axis direction. Use this if your laser moves in the wrong direction horizontally."),
}
```

**❌ Poor:**
```python
{
    "label": _("Flip X"),
    "tip": _("Flip X"),  # Not helpful!
}
```

### 3. Use Numeric Section Prefixes

**✅ Good:**
```python
{
    "section": "_10_Bed Dimensions",
    "section": "_20_Orientation",
    "section": "_30_Advanced",
}
```

**❌ Poor:**
```python
{
    "section": "Bed Dimensions",     # Alphabetical order
    "section": "Orientation",        # May not be desired order
    "section": "Advanced",
}
```

### 4. Set Appropriate Defaults

**✅ Good:**
```python
{
    "attr": "bedwidth",
    "default": "320mm",  # Common K40 size
    "type": str,
}
```

**❌ Poor:**
```python
{
    "attr": "bedwidth",
    "default": "",  # Empty default!
    "type": str,
}
```

### 5. Use Min/Max for Numeric Values

**✅ Good:**
```python
{
    "attr": "power",
    "default": 500,
    "type": int,
    "min": 0,
    "max": 1000,  # Safety limit
}
```

**❌ Poor:**
```python
{
    "attr": "power",
    "default": 500,
    "type": int,
    # No limits - user could enter 999999!
}
```

### 6. Group Related Choices

**✅ Good:**
```python
self.register_choices("bed_dim", [...])      # Bed settings
self.register_choices("orientation", [...])  # Orientation settings
self.register_choices("connection", [...])   # Connection settings
```

**❌ Poor:**
```python
self.register_choices("settings", [...])  # Everything in one sheet
```

### 7. Use Combo Boxes for Limited Options

**✅ Good:**
```python
{
    "attr": "home_corner",
    "default": "auto",
    "type": str,
    "style": "combo",
    "choices": ["auto", "top-left", "top-right", "bottom-left", "bottom-right"],
}
```

**❌ Poor:**
```python
{
    "attr": "home_corner",
    "default": "auto",
    "type": str,
    # Free text - user could typo "top-lft"
}
```

### 8. Validate User Input

**✅ Good:**
```python
def validate_bed_size(value):
    try:
        # Parse "320mm" to 320.0
        size = float(value.replace("mm", ""))
        if 10 <= size <= 2000:
            return True, f"{size}mm"
        return False, "Size must be between 10mm and 2000mm"
    except:
        return False, "Invalid size format"

{
    "attr": "bedwidth",
    "validate": validate_bed_size,
}
```

**❌ Poor:**
```python
{
    "attr": "bedwidth",
    "type": str,
    # No validation - accepts "xyz" or "-1000"
}
```

## Troubleshooting

### Choice Not Appearing in UI

**Problem**: Choice defined but not showing in properties panel.

**Solutions**:
```python
# 1. Check if sheet is registered
choices = context.lookup("choices/bed_dim")
print(choices)  # Should not be None

# 2. Check hidden property
{
    "attr": "my_option",
    "hidden": False,  # Make sure not hidden
}

# 3. Verify section name
{
    "section": "_10_MySection",  # Matches UI section
}
```

### Setting Not Persisting

**Problem**: Changes don't save across application restarts.

**Solutions**:
```python
# 1. Ensure object is a Context
{
    "object": self,  # self must be instance of Context
}

# 2. Check context path is valid
print(self._path)  # Should be something like "/device/laser0"

# 3. Verify settings directory exists
import os
from meerk40t.kernel.functions import get_safe_path
settings_dir = get_safe_path("meerk40t", create=True)
print(f"Settings: {settings_dir}")
```

### Validation Not Working

**Problem**: Invalid values accepted.

**Solution**:
```python
# Validation function must return (bool, value) tuple
def validate(value):
    if is_valid(value):
        return True, value  # Accept
    else:
        return False, "Error message"  # Reject

{
    "validate": validate,
}
```

### Menu Not Updating

**Problem**: Changes to choices don't reflect in menus.

**Solution**:
```python
# Menus cache choices - need to regenerate
def update_menu(self):
    # Get fresh choices
    choices = self.context.lookup("choices/connection")
    
    # Recreate menu
    self.menu = create_menu_for_choices(self, choices)
    
    # Trigger UI update
    self.Refresh()
```

### Type Mismatch Errors

**Problem**: `TypeError` when setting values.

**Solution**:
```python
# Ensure type matches attribute usage
{
    "attr": "power",
    "type": int,  # Must match: self.power = 500 (int)
}

{
    "attr": "enabled",
    "type": bool,  # Must match: self.enabled = True (bool)
}

# For strings with units:
{
    "attr": "bedwidth",
    "type": str,  # Store as "320mm" string
}
```

## Advanced Topics

### Custom Choice Types

Define custom types for specialized settings:

```python
class Temperature:
    def __init__(self, celsius):
        self.celsius = celsius
    
    def __str__(self):
        return f"{self.celsius}°C"

# Register custom renderer
def render_temperature_choice(panel, choice):
    # Create custom UI for temperature
    pass

{
    "attr": "target_temp",
    "object": self,
    "default": Temperature(25),
    "type": Temperature,
    "label": _("Target Temperature"),
    "renderer": render_temperature_choice,
}
```

### Dependent Choices

Make choices depend on other choices:

```python
{
    "attr": "use_z_axis",
    "object": self,
    "default": False,
    "type": bool,
    "label": _("Enable Z-Axis"),
},
{
    "attr": "z_offset",
    "object": self,
    "default": 0.0,
    "type": float,
    "label": _("Z-Offset"),
    "enabled": lambda: self.use_z_axis,  # Only enabled if Z-axis enabled
}
```

### Choice Migration

Handle choice evolution across versions:

```python
def migrate_choices_v1_to_v2(choices):
    """Migrate old choice format to new"""
    for choice in choices:
        # Rename old attribute
        if choice["attr"] == "old_name":
            choice["attr"] = "new_name"
        
        # Add new required field
        if "section" not in choice:
            choice["section"] = "_00_General"
    
    return choices
```

## Summary

Choices provide powerful, declarative configuration in MeerK40t:

**Core Benefits:**
- ✅ Single definition for UI, persistence, and validation
- ✅ Automatic settings management with Context integration
- ✅ Flexible UI rendering (panels, menus, CLI)
- ✅ Type-safe with built-in validation
- ✅ Extensible with custom types and validators

**Best Practices:**
- ✅ Always use `_()` for translatable strings
- ✅ Provide descriptive tips and labels
- ✅ Use section prefixes for ordering
- ✅ Set appropriate defaults and limits
- ✅ Validate user input
- ✅ Group related choices into sheets
- ✅ Use combo boxes for limited options

**Remember:**
- Choices = declarative configuration
- Register with `service.register_choices(sheet_name, choices)`
- Automatic persistence for Context objects
- UI generation from same definition
- Validation and type enforcement included

For real-time data streams, use **Channels**.
For state change notifications, use **Signals**.
For configuration settings, use **Choices**.

## Important Note

**Persistent settings in MeerK40t are provided by the [Contexts](Tech:-Contexts) system.** This page provides a brief overview, but for comprehensive documentation including storage location, API reference, usage patterns, and best practices, please see **[Tech: Contexts - Persistent Settings Section](Tech:-Contexts#persistent-settings)**.

## Overview

MeerK40t automatically persists user settings, device configuration, and application state across sessions. This persistence system is integrated into the **Context** architecture, providing seamless automatic storage without requiring manual save/load code.

**Key Features:**
- **Automatic**: Settings saved on shutdown, loaded on startup
- **Type-safe**: Enforces int, float, str, bool, list, tuple types
- **Context-scoped**: Each context path has independent persistent storage
- **OS-aware**: Uses platform-appropriate directories (~/.config/meerk40t on Linux/Mac, %LOCALAPPDATA%\meerk40t on Windows)
- **Hierarchical**: Settings organized by context path (e.g., `/device/laser0/settings.json`)

## Quick Start

### Basic Usage

```python
class MyDevice(Service):
    def __init__(self, kernel, path):
        super().__init__(kernel, path)
        
        # Register settings with types and defaults
        self.setting(str, "device_name", "My Laser")
        self.setting(int, "power", 500)
        self.setting(float, "speed", 25.5)
        self.setting(bool, "enabled", True)
        self.setting(list, "recent_files", [])
        
        # Now use the values directly as attributes
        if self.enabled:
            self.connect(self.device_name)
            self.set_power(self.power)
```

**How it works:**
1. Call `context.setting(type, "key", default)` in `__init__`
2. If setting exists in persistent storage, it's loaded
3. Otherwise, default value is used
4. Value is set as attribute on object
5. Changes are automatically saved on shutdown

### Storage Locations

**Windows:**
```
%LOCALAPPDATA%\meerk40t\
└── contexts\
    └── device\
        └── laser0\
            └── settings.json
```

**Linux/Mac:**
```
~/.config/meerk40t/
└── contexts/
    └── device/
        └── laser0/
            └── settings.json
```

## API Quick Reference

### Register Setting

```python
# Basic registration
self.setting(str, "my_setting", "default_value")

# Now access as attribute
print(self.my_setting)  # Loaded value or "default_value"
self.my_setting = "new_value"  # Will persist
```

### Manual Operations

```python
# Force immediate save
context.flush()

# Read specific setting
value = context.read_persistent(str, "my_setting")

# Write specific setting
context.write_persistent("my_setting", "new_value")

# Clear all settings for this context
context.clear_persistent()
```

### Object Attributes

```python
# Save all object attributes to persistent storage
class Config:
    bedwidth = "320mm"
    bedheight = "220mm"

config = Config()
context.write_persistent_attributes(config)

# Load from persistent storage into object attributes
context.read_persistent_attributes(config)
```

## Supported Types

| Type | Example | Notes |
|------|---------|-------|
| `str` | `"value"` | Strings |
| `int` | `500` | Integers |
| `float` | `25.5` | Floating point numbers |
| `bool` | `True`, `False` | Booleans |
| `list` | `[1, 2, 3]` | Lists (JSON-serializable items) |
| `tuple` | `(0, 0)` | Tuples (JSON-serializable items) |

**Note**: Complex objects must be JSON-serializable. For non-JSON-serializable data, serialize manually before storing.

## Common Patterns

### Device Configuration

```python
class LaserDevice(Service):
    def __init__(self, kernel, path):
        super().__init__(kernel, path)
        
        # Bed dimensions
        self.setting(str, "bedwidth", "320mm")
        self.setting(str, "bedheight", "220mm")
        
        # Device settings
        self.setting(bool, "flip_x", False)
        self.setting(bool, "flip_y", True)
        self.setting(str, "serial_port", "COM3")
        self.setting(int, "baud_rate", 115200)
```

### GUI Preferences

```python
class MyWindow(MWindow):
    def __init__(self, context):
        self.context = context
        
        # Window state
        self.context.setting(bool, "show_grid", True)
        self.context.setting(bool, "show_ruler", True)
        self.context.setting(str, "theme", "dark")
        self.context.setting(list, "recent_files", [])
```

### Module State

```python
class MyModule(Module):
    def __init__(self, context, path):
        self.context = context
        
        # Module-specific settings
        self.context.setting(int, "last_position_x", 0)
        self.context.setting(int, "last_position_y", 0)
        self.context.setting(bool, "auto_save", True)
```

## Important Rules

### ✅ Do This

```python
# Always call setting() before accessing
self.setting(str, "device_name", "Default")
print(self.device_name)  # Safe

# Initialize in __init__
def __init__(self, kernel, path):
    super().__init__(kernel, path)
    self.setting(str, "value", "default")
```

### ❌ Don't Do This

```python
# Don't access without setting() first
print(self.device_name)  # Error if not previously set!

# Don't rely on direct assignment for persistence
self.my_setting = "value"  # Won't persist without setting()!
```

## Automatic Persistence

**What's automatically persisted:**
- Any attribute set via `setting()`
- Changes to those attributes during runtime
- Attribute names NOT starting with `_`

**What's NOT persisted:**
- Attributes starting with `_` (e.g., `self._internal_state`)
- Attributes not registered with `setting()`
- Complex objects that aren't JSON-serializable
- Methods and functions

## Lifecycle

```python
# Startup
# 1. Context created
context = kernel.get_context("/device/laser0")

# 2. Settings registered and loaded
context.setting(str, "device_name", "Default")
# Loads from: ~/.config/meerk40t/contexts/device/laser0/settings.json

# 3. Use settings during runtime
context.device_name = "My Laser"  # Modified value

# Shutdown  
# 4. Settings automatically flushed
# Saves to: ~/.config/meerk40t/contexts/device/laser0/settings.json
```

## Troubleshooting

### Settings Not Persisting

**Problem**: Changes don't save across sessions.

**Solution**:
```python
# Ensure using setting() method
self.setting(str, "value", "default")
self.value = "new"  # This will persist

# Force immediate save if needed
self.flush()
```

### Wrong Type

**Problem**: TypeError when accessing settings.

**Solution**:
```python
# Use consistent types
self.setting(int, "power", 500)
self.power = 600  # Correct type

# Not:
self.power = "600"  # Wrong type!
```

### Settings Location

**Problem**: Can't find settings file.

**Solution**:
```python
from meerk40t.kernel.functions import get_safe_path
settings_dir = get_safe_path("meerk40t", create=True)
print(f"Settings stored in: {settings_dir}")
```

## Migration Between Versions

```python
class DeviceV2(Service):
    def __init__(self, kernel, path):
        super().__init__(kernel, path)
        
        # Try to load old setting
        old_speed = self.read_persistent(str, "speed")
        if old_speed is not None:
            # Migrate: old "speed" (mm/s) → new "speed_mm_min" (mm/min)
            speed_mm_min = float(old_speed) * 60
            self.write_persistent("speed_mm_min", speed_mm_min)
        
        # Register new setting
        self.setting(float, "speed_mm_min", 1500.0)
```

## For Comprehensive Documentation

This page provides a quick overview of persistent settings. For complete information including:

- **Detailed API reference** (all methods and parameters)
- **Context hierarchy** and path organization
- **Storage internals** and file formats
- **Advanced patterns** (multi-instance, hierarchical config)
- **Best practices** (8+ practices with examples)
- **Troubleshooting guide** (common problems and solutions)
- **Console commands** for runtime inspection

**See: [Tech: Contexts - Persistent Settings](Tech:-Contexts#persistent-settings)**

The Contexts documentation provides the definitive guide to MeerK40t's persistence system, including examples from actual device drivers and GUI components.

## Summary

**Key Takeaways:**
- Persistent settings are provided by the **Contexts** system
- Use `context.setting(type, key, default)` in `__init__`
- Access settings as direct attributes
- Changes automatically saved on shutdown
- Each context path has independent storage
- Platform-appropriate directories used

**Remember:**
- Always call `setting()` before accessing
- Use consistent types
- Settings with `_` prefix are NOT persisted
- Force save with `flush()` if needed

For the complete guide with all details, examples, and best practices:
→ **[Tech: Contexts Documentation](Tech:-Contexts)**

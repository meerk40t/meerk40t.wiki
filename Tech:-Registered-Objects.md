## Overview

**Registered Objects** form the foundation of MeerK40t's plugin architecture and service discovery system. The registration system provides a hierarchical, path-based registry where plugins, services, and modules can register and discover functionality, enabling loose coupling and dynamic extensibility.

**Key Characteristics:**
- **Path-based**: Hierarchical organization using `/` separators (e.g., `provider/device/grbl`)
- **Type-agnostic**: Can register classes, functions, data structures, or any Python object
- **Service-aware**: Supports both kernel-level and service-level registrations
- **Dynamic discovery**: Lookup, match, and find operations for runtime discovery
- **Lifecycle-integrated**: Automatic `sub_register()` calls for extended registration
- **Feature flags**: Built-in feature detection system

## Core Concepts

### What Are Registered Objects?

Registered objects are **references** (not instances) stored in a hierarchical dictionary, accessible by path strings. They enable:

- **Service providers**: Device drivers, modules, GUI components
- **Feature discovery**: Dynamic lookup of available functionality
- **Plugin hooks**: Extension points for plugins to register into
- **Configuration data**: Metadata, device info, operation definitions
- **UI elements**: Buttons, panels, property pages, menu items

```python
# Registration - storing a reference
kernel.register("provider/device/grbl", GRBLDevice)

# Lookup - retrieving the reference
device_class = kernel.lookup("provider/device/grbl")

# Instantiation - creating instance from registered class
device = device_class(kernel, path="/device/laser0")
```

### Registration Hierarchy

The registration system uses a hierarchical path structure:

```
provider/
├── device/
│   ├── grbl           # GRBL device class
│   ├── lhystudios     # Lihuiyu device class
│   ├── ruida          # Ruida device class
│   └── balor          # Balor galvo class
├── friendly/
│   ├── grbl           # User-friendly device name + priority
│   ├── lhystudios     # User-friendly device name + priority
│   └── ruida          # User-friendly device name + priority
module/
├── inspector          # Inspector module class
├── console            # Console module class
└── camera             # Camera module class
window/
├── Console            # Console window class
├── Preferences        # Preferences window class
└── DeviceManager      # Device manager window class
wxpane/
├── spooler            # Spooler panel registration function
├── Ribbon             # Ribbon panel registration function
└── Tree               # Tree panel registration function
button/
├── control/
│   ├── Pause          # Pause button definition (dict)
│   ├── Stop           # Stop button definition (dict)
│   └── Home           # Home button definition (dict)
└── device/
    ├── Configuration  # Config button definition (dict)
    └── Controller     # Controller button definition (dict)
property/
├── ImageNode/
│   ├── ImageProperty          # Image property panel class
│   ├── SharpenProperty        # Sharpen panel class
│   └── ImageVectorisation     # Vectorization panel class
└── PathNode/
    └── PathProperty           # Path property panel class
dev_info/
├── grbl-co2           # Device info dict for GRBL
├── ruida-beta         # Device info dict for Ruida
└── lhymicro-m2nano    # Device info dict for Lihuiyu
spoolerjob/
├── grbl               # GRBL spooler job class
├── ruida              # Ruida spooler job class
└── lhystudios         # Lihuiyu spooler job class
load/
├── SVGLoader          # SVG file loader class
├── DXFLoader          # DXF file loader class
└── RDLoader           # Ruida file loader class
emulator/
├── grbl               # GRBL emulator class
├── ruida              # Ruida emulator class
└── lhystudios         # Lihuiyu emulator class
feature/
├── wx                 # wxPython available
├── coolant            # Coolant plugin available
└── rotary             # Rotary plugin available
```

## Registration API

### Basic Registration

```python
# Register an object at a path
kernel.register("provider/device/mydevice", MyDeviceClass)

# Unregister an object
kernel.unregister("provider/device/mydevice")
```

**How `register()` works:**
1. Stores object in `kernel._registered[path] = obj`
2. If object has `sub_register(kernel)` method, calls it automatically
3. Triggers `lookup_change(path)` to notify listeners
4. Enables discovery via `lookup()`, `match()`, `find()`

### Sub-Registration Pattern

When an object is registered, if it has a `sub_register()` static method, the kernel automatically calls it:

```python
class MyWindow(MWindow):
    @staticmethod
    def sub_register(kernel):
        # Register related objects automatically
        kernel.register("wxpane/MyPanel", register_panel_function)
        kernel.register(
            "button/control/MyButton",
            {
                "label": _("My Button"),
                "icon": my_icon,
                "tip": _("Opens My Window"),
                "action": lambda v: kernel.console("window toggle MyWindow\n"),
            },
        )

# When this is registered, sub_register() is called automatically
kernel.register("window/MyWindow", MyWindow)
```

**Common sub_register() patterns:**
- **Windows register panels**: Window classes register their AUI panes
- **Windows register buttons**: Window classes register toolbar buttons
- **Modules register commands**: Modules register console commands
- **Tools register menus**: Tools register menu items

## Discovery API

### Lookup - Exact Path Match

```python
# Lookup single object by exact path
device_class = kernel.lookup("provider/device/grbl")

# Returns None if not found
result = kernel.lookup("nonexistent/path")  # → None

# Lookup from context (same behavior)
device_class = context.lookup("provider/device/grbl")
```

**Lookup precedence:**
1. Active services (checked first in order of activation)
2. Kernel-level registrations

### Lookup All - Regex Match

```python
# Find all device providers
for device_class in kernel.lookup_all("provider/device/.*"):
    print(f"Found device: {device_class}")

# Find all image property panels
for panel_class in kernel.lookup_all("property/ImageNode/.*"):
    panel = panel_class(parent, context=context, node=node)
```

**`lookup_all()` returns a generator** of matching objects.

### Match - Path Discovery

```python
# Get all matching paths (returns path strings, not objects)
for path in kernel.match("provider/device/.*"):
    print(f"Registered at: {path}")

# Get just suffix names
for name in kernel.match("provider/device/.*", suffix=True):
    print(f"Device name: {name}")  # "grbl", "ruida", etc.
```

**`match()` returns path strings**, not the registered objects.

### Find - Full Information

```python
# Get object, full path, and suffix name
for obj, full_path, suffix in kernel.find("provider/device/.*"):
    print(f"Object: {obj}")
    print(f"Full path: {full_path}")
    print(f"Suffix: {suffix}")
```

**`find()` returns tuple**: `(registered_object, full_path, suffix_name)`

### Has Feature - Feature Detection

```python
# Check if feature is available
if kernel.has_feature("wx"):
    # wxPython is available
    import wx

if kernel.has_feature("coolant", "rotary"):
    # Both coolant and rotary plugins available
    pass

# Set a feature flag
kernel.set_feature("my_plugin")
```

**Features are stored at**: `feature/{feature_name}` → `True`

## Common Registration Patterns

### Device Provider Pattern

```python
def plugin(kernel, lifecycle=None):
    if lifecycle == "register":
        from .device import MyDevice
        
        # Register device provider
        kernel.register("provider/device/mydevice", MyDevice)
        
        # Register friendly name with priority
        kernel.register("provider/friendly/mydevice", ("My Laser Device", 7))
        
        # Register device information
        kernel.register(
            "dev_info/mydevice-co2",
            {
                "provider": "provider/device/mydevice",
                "friendly_name": _("CO2 Laser (MyDevice)"),
                "extended_info": _("Device description..."),
                "priority": 0,
                "family": _("CO2 Lasers"),
                "choices": [
                    {
                        "attr": "label",
                        "object": None,
                        "default": "MyDevice",
                        "type": str,
                        "label": _("Label"),
                    },
                    # More choices...
                ],
            },
        )
        
        # Register spooler job handler
        from .spoolerjob import MySpoolerJob
        kernel.register("spoolerjob/mydevice", MySpoolerJob)
        
        # Register file loader
        from .loader import MyLoader
        kernel.register("load/MyLoader", MyLoader)
        
        # Register emulator
        from .emulator import MyEmulator
        kernel.register("emulator/mydevice", MyEmulator)
```

### GUI Window Pattern

```python
class MyWindow(MWindow):
    @staticmethod
    def sub_register(kernel):
        # Register panel function
        kernel.register("wxpane/MyPanel", register_my_panel)
        
        # Register toolbar button
        kernel.register(
            "button/control/MyWindow",
            {
                "label": _("My Window"),
                "icon": my_icon,
                "tip": _("Opens My Window"),
                "help": "mywindow",
                "action": lambda v: kernel.console("window toggle MyWindow\n"),
                "priority": 10,  # Display order
            },
        )
    
    @staticmethod
    def submenu():
        # Menu location: (main_menu, submenu_item)
        return "Tools", "My Window"
    
    @staticmethod
    def helptext():
        return _("Description of My Window functionality")

# Register the window class
kernel.register("window/MyWindow", MyWindow)
# sub_register() is called automatically
```

### Property Panel Pattern

```python
class MyPropertyPanel(wx.Panel):
    name = "My Properties"
    
    @staticmethod
    def accepts(node):
        """Check if this panel should be shown for this node"""
        return isinstance(node, MyNodeType)
    
    def set_widgets(self, node):
        """Update widgets to reflect node data"""
        self.node = node
        # Update controls
    
    def signal(self, signal, *args):
        """Handle signals from node changes"""
        if signal == "modified":
            self.set_widgets(self.node)

# Register for specific node type
kernel.register("property/MyNodeType/MyProperty", MyPropertyPanel)

# Properties automatically discovered and displayed
```

### Module Pattern

```python
class MyModule(Module):
    def module_open(self, *args, **kwargs):
        """Called when module is opened"""
        self.initialize()
    
    def module_close(self, *args, **kwargs):
        """Called when module is closed"""
        self.cleanup()

# Register module
kernel.register("module/mymodule", MyModule)

# Open module in context
module = context.open("module/mymodule", arg1="value")
```

### Button Registration Pattern

```python
# Simple button dict
kernel.register(
    "button/control/MyButton",
    {
        "label": _("My Button"),
        "icon": my_icon,  # Icon function or None
        "tip": _("Tooltip text"),
        "help": "help_topic",  # Help system topic
        "action": lambda v: kernel.console("my_command\n"),
        "priority": 0,  # Display order (higher = later)
        "toggle": {  # Optional toggle button
            "attr": "my_state",
            "object": context,
            "default": False,
        },
        "rule_enabled": lambda v: True,  # Optional enable/disable
        "rule_visible": lambda v: True,  # Optional show/hide
    },
)
```

**Button categories:**
- `button/control/*` - Main control buttons (pause, stop, home, etc.)
- `button/device/*` - Device-specific buttons (config, controller, etc.)
- `button/tool/*` - Tool buttons

### File Loader Pattern

```python
class MyFileLoader:
    @staticmethod
    def load_types():
        """Return supported file extensions"""
        return ("myformat", "Myformat Files (*.myf)")
    
    @staticmethod
    def load(context, elements_modifier, pathname, **kwargs):
        """Load file and create elements"""
        with open(pathname, 'r') as f:
            data = f.read()
        
        # Parse and create elements
        elements_modifier.add_element(...)
        
        return True

# Register loader
kernel.register("load/MyFormatLoader", MyFileLoader)
```

### Emulator Pattern

```python
class MyEmulator:
    def __init__(self, context):
        self.context = context
    
    def write(self, data):
        """Process device commands"""
        # Emulate device behavior
        pass

# Register emulator
kernel.register("emulator/mydevice", MyEmulator)
```

## Service-Level Registration

Services can register objects at their service path:

```python
class MyDevice(Service):
    def __init__(self, kernel, path):
        super().__init__(kernel, path)
        
        # Register at service path (not kernel level)
        self.register("window/Controller", ControllerWindow)
        self.register("window/Configuration", ConfigWindow)
        
        # Register buttons
        self.register(
            "button/control/Controller",
            {
                "label": _("Controller"),
                "icon": icons8_connected,
                "action": lambda e: self("window toggle Controller\n"),
            },
        )

# Service registrations are checked BEFORE kernel registrations
# This allows device-specific overrides
```

**Service registration benefits:**
- **Device-specific**: Different devices can provide different functionality
- **Priority lookup**: Checked before kernel registrations
- **Automatic cleanup**: Removed when service is detached

## Dynamic Lookup Listeners

React to registration changes automatically:

```python
from meerk40t.kernel import lookup_listener

class MyComponent:
    @lookup_listener("provider/device/.*")
    def on_device_registered(self, old=None, new=None):
        """Called when device providers change"""
        # Update available devices list
        self.refresh_device_list()
```

**Lookup listeners are triggered when:**
- Objects are registered at matching paths
- Objects are unregistered from matching paths
- Services are activated/deactivated

## Console Integration

The `register` console command provides runtime inspection:

```bash
# List all registered paths
register

# List matching paths
register provider/device

# Show specific registration
register provider/device/grbl
```

## Common Registration Paths

### Provider Paths

| Path | Purpose | Registered Type |
|------|---------|-----------------|
| `provider/device/{name}` | Device driver class | Class |
| `provider/friendly/{name}` | User-friendly name + priority | Tuple (str, int) |
| `module/{name}` | Module class | Class |

### Device Information

| Path | Purpose | Registered Type |
|------|---------|-----------------|
| `dev_info/{id}` | Device metadata | Dict |
| `spoolerjob/{name}` | Spooler job handler | Class |
| `load/{name}Loader` | File loader | Class |
| `emulator/{name}` | Device emulator | Class |

### GUI Components

| Path | Purpose | Registered Type |
|------|---------|-----------------|
| `window/{Name}` | Window class | Class |
| `wxpane/{Name}` | Panel registration function | Function |
| `button/{category}/{Name}` | Button definition | Dict |
| `property/{NodeType}/{Name}` | Property panel class | Class |

### Feature Flags

| Path | Purpose | Registered Type |
|------|---------|-----------------|
| `feature/wx` | wxPython available | Bool |
| `feature/coolant` | Coolant plugin loaded | Bool |
| `feature/rotary` | Rotary plugin loaded | Bool |
| `feature/{plugin}` | Custom plugin feature | Bool |

## Best Practices

### 1. Use Hierarchical Paths

**✅ Good:**
```python
kernel.register("provider/device/grbl", GRBLDevice)
kernel.register("provider/device/ruida", RuidaDevice)
kernel.register("button/control/Pause", pause_button_def)
kernel.register("button/device/Configuration", config_button_def)
```

**❌ Avoid:**
```python
kernel.register("grbl", GRBLDevice)  # Not hierarchical
kernel.register("pause_button", pause_button_def)  # No category
```

### 2. Register in Lifecycle Phases

**✅ Good:**
```python
def plugin(kernel, lifecycle=None):
    if lifecycle == "register":
        # Registration phase
        kernel.register("provider/device/mydevice", MyDevice)
    elif lifecycle == "boot":
        # Boot phase - after registrations complete
        device = kernel.lookup("provider/device/mydevice")
```

**❌ Avoid:**
```python
def plugin(kernel, lifecycle=None):
    # No lifecycle check - runs every time!
    kernel.register("provider/device/mydevice", MyDevice)
```

### 3. Use sub_register() for Related Objects

**✅ Good:**
```python
class MyWindow(MWindow):
    @staticmethod
    def sub_register(kernel):
        kernel.register("wxpane/MyPanel", register_panel)
        kernel.register("button/control/MyButton", button_def)

kernel.register("window/MyWindow", MyWindow)
# sub_register() called automatically
```

**❌ Avoid:**
```python
# Manual registration - not automatic
kernel.register("window/MyWindow", MyWindow)
kernel.register("wxpane/MyPanel", register_panel)
kernel.register("button/control/MyButton", button_def)
```

### 4. Check Lookup Results

**✅ Good:**
```python
device_class = kernel.lookup("provider/device/grbl")
if device_class is None:
    channel(_("GRBL device not available"))
    return
device = device_class(kernel, path)
```

**❌ Avoid:**
```python
device_class = kernel.lookup("provider/device/grbl")
device = device_class(kernel, path)  # Crashes if None!
```

### 5. Use Regex for Discovery

**✅ Good:**
```python
# Find all devices
for device_class in kernel.lookup_all("provider/device/.*"):
    available_devices.append(device_class)

# Find all property panels for node type
for panel in kernel.lookup_all(f"property/{node_type}/.*"):
    panels.append(panel)
```

**❌ Avoid:**
```python
# Hardcoded paths - inflexible
devices = [
    kernel.lookup("provider/device/grbl"),
    kernel.lookup("provider/device/ruida"),
    # Misses plugins!
]
```

### 6. Unregister on Cleanup

**✅ Good:**
```python
class MyService(Service):
    def __init__(self, kernel, path):
        super().__init__(kernel, path)
        self.register("my/resource", MyResource())
    
    def shutdown(self):
        self.unregister("my/resource")
```

**❌ Avoid:**
```python
# Registration never cleaned up - memory leak
class MyService(Service):
    def __init__(self, kernel, path):
        super().__init__(kernel, path)
        self.register("my/resource", MyResource())
    # No cleanup
```

### 7. Use Feature Flags Properly

**✅ Good:**
```python
def plugin(kernel, lifecycle=None):
    if lifecycle == "cli":
        kernel.set_feature("my_plugin")
    
    if lifecycle == "invalidate":
        # Check dependencies
        if not kernel.has_feature("wx"):
            return True  # Invalidate - can't load without wx
        return False
```

**❌ Avoid:**
```python
def plugin(kernel, lifecycle=None):
    # No feature flag - hard to detect if loaded
    if lifecycle == "register":
        kernel.register("provider/device/mydevice", MyDevice)
```

## Troubleshooting

### Object Not Found During Lookup

**Problem**: `lookup()` returns `None`.

**Solutions:**
```python
# 1. Check registration happened
if kernel.lookup("provider/device/grbl") is None:
    # Not registered yet or at all
    pass

# 2. Verify lifecycle timing
def plugin(kernel, lifecycle=None):
    if lifecycle == "register":
        kernel.register("provider/device/grbl", GRBLDevice)
    elif lifecycle == "boot":
        # Now safe to lookup
        grbl = kernel.lookup("provider/device/grbl")

# 3. Check for typos in path
kernel.register("provider/device/grbl", GRBLDevice)
result = kernel.lookup("provider/device/grbl")  # Not "provider/devices"!
```

### sub_register() Not Called

**Problem**: `sub_register()` method not automatically invoked.

**Solutions:**
```python
# 1. Must be static method
class MyWindow(MWindow):
    @staticmethod  # Required!
    def sub_register(kernel):
        kernel.register("wxpane/MyPanel", register_panel)

# 2. Check object was registered
kernel.register("window/MyWindow", MyWindow)
# sub_register() called here

# 3. Verify method signature
@staticmethod
def sub_register(kernel):  # Exactly this signature
    pass
```

### Registration Conflicts

**Problem**: Multiple objects registered at same path.

**Solutions:**
```python
# 1. Unregister first if updating
kernel.unregister("provider/device/mydevice")
kernel.register("provider/device/mydevice", NewDeviceClass)

# 2. Use unique paths per service
# Service-level registrations don't conflict with kernel
service.register("window/Controller", ControllerWindow)  # Per-service
kernel.register("window/Controller", GenericController)  # Kernel-level

# 3. Check for plugin conflicts
# Two plugins registering same path - one wins
```

### Regex Match Not Working

**Problem**: `match()` or `find()` returns no results.

**Solutions:**
```python
# 1. Use proper regex syntax
for path in kernel.match("provider/device/.*"):  # Correct
    pass

for path in kernel.match("provider/device/*"):  # Wrong - not glob!
    pass

# 2. Escape special characters
for path in kernel.match(r"provider/device\..*"):  # Escaped dot
    pass

# 3. Use find() for debugging
for obj, path, suffix in kernel.find("provider/.*"):
    print(f"Found: {path}")  # Shows what's actually registered
```

### Service Registration Priority

**Problem**: Wrong object returned from lookup.

**Solutions:**
```python
# Service registrations are checked FIRST
class MyDevice(Service):
    def __init__(self, kernel, path):
        super().__init__(kernel, path)
        # This overrides kernel registration
        self.register("window/Controller", MyCustomController)

# Kernel registration
kernel.register("window/Controller", GenericController)

# Active service registration takes precedence
controller = kernel.lookup("window/Controller")
# Returns MyCustomController (service) not GenericController (kernel)
```

## Advanced Patterns

### Conditional Registration

```python
def plugin(kernel, lifecycle=None):
    if lifecycle == "register":
        kernel.register("provider/device/mydevice", MyDevice)
        
        # Only register GUI if wx available
        if kernel.has_feature("wx"):
            from .gui import MyDeviceGUI
            kernel.register("window/MyDeviceGUI", MyDeviceGUI)
```

### Dynamic Registration

```python
class PluginManager:
    def load_plugin(self, plugin_path):
        # Load external plugin
        plugin_module = importlib.import_module(plugin_path)
        
        # Register plugin components
        if hasattr(plugin_module, 'DEVICE_CLASS'):
            kernel.register(
                f"provider/device/{plugin_module.NAME}",
                plugin_module.DEVICE_CLASS
            )
```

### Registration Delegation

```python
class MyService(Service):
    def __init__(self, kernel, path):
        super().__init__(kernel, path)
        
        # Delegate to helper function
        self.register_components()
    
    def register_components(self):
        """Centralized registration"""
        self.register("window/Controller", Controller)
        self.register("window/Configuration", Configuration)
        
        for i in range(10):
            self.register(f"tool/tool_{i}", create_tool(i))
```

### Registration Validation

```python
def plugin(kernel, lifecycle=None):
    if lifecycle == "register":
        kernel.register("provider/device/mydevice", MyDevice)
    
    elif lifecycle == "boot":
        # Validate registration worked
        device = kernel.lookup("provider/device/mydevice")
        if device is None:
            kernel.channel("error")(_("Failed to register MyDevice!"))
        else:
            kernel.channel("debug")(_("MyDevice registered successfully"))
```

## Summary

Registered objects provide MeerK40t's foundation for plugin architecture:

**Core Benefits:**
- ✅ Hierarchical path-based organization
- ✅ Dynamic service discovery and feature detection
- ✅ Loose coupling between components
- ✅ Automatic sub-registration support
- ✅ Service-level and kernel-level registrations
- ✅ Regex-based pattern matching

**Best Practices:**
- ✅ Use hierarchical paths (`provider/device/name`)
- ✅ Register in appropriate lifecycle phases
- ✅ Implement `sub_register()` for related objects
- ✅ Check lookup results before use
- ✅ Use regex for discovery, not hardcoded paths
- ✅ Unregister during cleanup
- ✅ Set feature flags for detection

**Remember:**
- Registered objects are **references**, not instances
- Service registrations have **priority** over kernel
- `sub_register()` is called **automatically** on registration
- Use `lookup()` for exact paths, `lookup_all()` for patterns
- Feature flags enable conditional functionality

For hierarchical configuration, use **Contexts**.
For message streams, use **Channels**.
For state change notifications, use **Signals**.
For declarative UI configuration, use **Choices**.
For service discovery and plugins, use **Registered Objects**.

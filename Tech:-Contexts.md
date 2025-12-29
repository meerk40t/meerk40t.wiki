## Overview

**Contexts** are MeerK40t's hierarchical configuration and namespace system. They provide path-based isolation for settings, modules, and resources, allowing different parts of the application to maintain independent state while sharing a common infrastructure.

**Key Characteristics:**
- **Hierarchical**: Organized in tree structure with paths like `/device/laser0`
- **Path-scoped**: Settings and modules isolated by path
- **Persistent**: Automatic saving/loading of settings to disk
- **Delegating**: Provides access to all kernel functions with path awareness
- **Module-aware**: Manages module lifecycle and dependencies
- **Type-safe**: Enforces type constraints for settings

## Core Concepts

### What Are Contexts?

Contexts are path-relative snapshots of the kernel that serve as the primary interface between modules and the kernel. Each context:

- Lives at a specific path (e.g., `/device/laser0`, `/camera/1`)
- Has its own persistent settings storage
- Can access other contexts via paths
- Delegates to kernel functions with path context
- Manages modules opened at its location

```python
# Get context at path
context = kernel.get_context("/device/laser0")

# Context path
print(context.path)  # → "/device/laser0"

# Derive subpath context
camera_context = context.derive("camera/0")  # → "/device/laser0/camera/0"

# Access root context
root = context.root  # → "/" context
```

### Path Hierarchy

Contexts follow a hierarchical path structure similar to filesystems:

```
/                           # Root context
├── device/
│   ├── laser0/            # First laser device
│   │   ├── camera/
│   │   │   └── 0/        # Camera attached to laser0
│   │   └── rotary/       # Rotary attachment for laser0
│   ├── laser1/           # Second laser device
│   └── camera/           # Standalone camera device
├── module/
│   ├── console/
│   └── gui/
└── plugin/
    ├── coolant/
    └── vectrace/
```

**Path Conventions:**
- Start with `/` for absolute paths
- No leading `/` for relative paths
- Use `/` as path separator
- Hierarchical nesting for relationships
- Clear, descriptive names

## Creating and Accessing Contexts

### Getting Contexts

```python
# From kernel - absolute path
context = kernel.get_context("/device/laser0")

# From another context - absolute path
laser_context = context.get_context("/device/laser0")

# From context - relative path
subcontext = context.derive("settings")
# If context.path = "/device", derives "/device/settings"

# Root context
root = context.root  # Always returns "/" context
root = kernel.get_context("/")
```

### Path Utilities

```python
# Get absolute path from relative
context = kernel.get_context("/device/laser0")
abs_path = context.abs_path("camera/0")
# → "/device/laser0/camera/0"

# Relative paths become absolute
abs_path = context.abs_path("settings")
# → "/device/laser0/settings"

# Absolute paths stay absolute
abs_path = context.abs_path("/global/config")
# → "/global/config" (not appended)

# Current context path
print(context.path)  # → "/device/laser0"
```

### Iterating Contexts

```python
# Get all subpaths of a context
for path, subcontext in context.subpaths():
    print(f"Subpath: {path}")
    # Process subcontext

# Example: Close all device subcontexts
device_context = kernel.get_context("/device")
for path, ctx in device_context.subpaths():
    ctx.destroy()
```

## Persistent Settings

One of the most powerful features of contexts is automatic persistent storage of settings.

### Setting Registration

The `setting()` method registers a setting with automatic persistence:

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
        self.setting(tuple, "position", (0, 0))
```

**How `setting()` works:**
1. Checks if attribute already exists on object
2. If not, loads from persistent storage
3. If not in storage, uses default value
4. Sets attribute on object
5. Returns the value

**Type Conversion:**
- Values are coerced to the specified type
- Safe conversion with fallback to default
- Type checking on access

### Persistent Storage Location

Settings are stored in OS-specific directories:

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

**Per-Context Files:**
- Each context path gets its own JSON file
- Settings automatically saved on shutdown
- Loaded on application startup
- Hierarchical directory structure matches context paths

### Reading and Writing Settings

```python
# Automatic via setting()
context.setting(str, "bedwidth", "320mm")
print(context.bedwidth)  # → "320mm"

# Direct read (if already set)
value = context.read_persistent(str, "bedwidth")

# Direct write (force immediate save)
context.write_persistent("bedwidth", "400mm")

# Flush all current attributes to disk
context.flush()

# Read object attributes from persistent storage
class Config:
    bedwidth = "320mm"
    bedheight = "220mm"

config = Config()
context.read_persistent_attributes(config)
# Loads stored values into config object

# Write object attributes to persistent storage
context.write_persistent_attributes(config)
# Saves all config attributes to disk
```

### Setting Best Practices

**✅ Good:**
```python
def __init__(self, kernel, path):
    super().__init__(kernel, path)
    
    # Initialize all settings upfront
    self.setting(str, "device_name", "Laser Cutter")
    self.setting(int, "power", 500)
    self.setting(bool, "enabled", True)
    
    # Now use the values
    if self.enabled:
        self.connect(self.device_name)
```

**❌ Avoid:**
```python
def __init__(self, kernel, path):
    super().__init__(kernel, path)
    
    # Don't access without setting() first
    if self.enabled:  # Error if not previously set!
        pass
    
    # Don't set raw attributes expecting persistence
    self.my_setting = "value"  # Won't persist!
    
    # Do call setting() instead
    self.setting(str, "my_setting", "value")
```

### Clearing Settings

```python
# Clear all settings for this context
context.clear_persistent()

# Destroy context and all subcontexts
context.destroy()  # Clears settings and closes subpaths
```

## Modules and Lifecycle

Contexts manage module instances and their lifecycle.

### Opening Modules

```python
# Register a module type
kernel.register("module/inspector", InspectorModule)

# Open module at a context
context = kernel.get_context("/device/laser0")
inspector = context.open("module/inspector")

# Open with initialization arguments
inspector = context.open("module/inspector", device=laser, debug=True)

# Open with custom instance name
inspector = context.open_as(
    "module/inspector",  # Registered path
    "my_inspector",      # Instance path (name)
    device=laser
)
```

**Module Opening Process:**
1. Check if module already open at instance path
2. If exists, call `restore()` method (if it exists) with args/kwargs
3. If not exists, lookup registered module class
4. Instantiate with `(context, instance_path, *args, **kwargs)`
5. Store in `context.opened[instance_path]`
6. Trigger `LIFECYCLE_MODULE_OPENED` event
7. Return module instance

### Checking Open Modules

```python
# Check if module is open
inspector = context.get_open("module/inspector")
if inspector is not None:
    # Module is open, use it
    inspector.refresh()
else:
    # Module not open
    pass

# Get all opened modules
for instance_path, module in context.opened.items():
    print(f"Open: {instance_path}")
```

### Closing Modules

```python
# Close a specific module
context.close("module/inspector")

# Closing process:
# 1. Triggers LIFECYCLE_MODULE_CLOSED event
# 2. Calls module.module_close() if exists
# 3. Removes from context.opened
```

### Module Restore Pattern

Modules can implement `restore()` to handle re-opening:

```python
class InspectorModule:
    def __init__(self, context, path, device):
        self.context = context
        self.path = path
        self.device = device
        self.setup()
    
    def restore(self, device):
        """Called when module opened again"""
        self.device = device
        self.refresh()
    
    def close(self):
        """Called during module close"""
        self.cleanup()
```

## Kernel Delegation

Contexts delegate most operations to the kernel with path context.

### Console Commands

```python
# Execute console command
context.console("bedwidth 320mm\n")

# Register console command at this context
@context.console_command("test")
def test_command(command, channel, _, **kwargs):
    channel("Test command executed")

# Console function (delayed execution)
func = context.console_function("bedwidth 320mm")
func()  # Execute later
```

### Signals

Contexts provide path-scoped signal operations:

```python
# Send signal from this context
context.signal("device_connected", device_info)
# Signal sent with path: "/device/laser0"

# Listen to signals
context.listen("device_connected", on_connected)

# Unlisten
context.unlisten("device_connected", on_connected)

# Get last signal
origin, message = context.last_signal("device_connected")
```

**Context-scoped signals automatically include the context path**, making it easy to filter signals by source.

### Channels

```python
# Get channel (creates if not exists)
channel = context.channel("debug")

# Channel with options
usb_log = context.channel("usb", buffer_size=500)

# Send to channel
channel("Debug message")

# Channels are global but can be organized by context path
device_channel = context.channel(f"{context.path}/usb")
```

### Registration and Lookup

```python
# Register object at path
context.register("provider/device", GRBLDevice)

# Unregister
context.unregister("provider/device")

# Lookup registered object
device_class = context.lookup("provider/device/grbl")

# Lookup all matching
for item in context.lookup_all("provider/device/*"):
    print(item)

# Check if feature exists
if context.has_feature("provider/camera"):
    # Camera support available
    pass

# Pattern matching
for match in context.match(r"provider/device/.*"):
    print(match)
```

### Threading

```python
# Create managed thread
def background_task():
    while True:
        # Do work
        pass

thread = context.threaded(
    background_task,
    thread_name="worker",
    daemon=True
)

# Thread with result callback
def task():
    return "result"

def on_complete(result):
    print(f"Task completed: {result}")

thread = context.threaded(
    task,
    thread_name="task",
    result=on_complete
)
```

### Job Scheduling

```python
# Schedule a job
def periodic_task():
    print("Running periodic task")

job = context.schedule(Job(
    run=periodic_task,
    interval=1.0,  # Every second
    times=10       # Run 10 times
))

# Unschedule job
context.unschedule(job)

# Schedule console function
func = context.console_function("status\n")
job = context.schedule(Job(run=func, interval=5.0))
```

## Common Patterns

### Device Context Pattern

Standard pattern for device drivers:

```python
class LaserDevice(Service):
    def __init__(self, kernel, path):
        super().__init__(kernel, path)
        
        # Register persistent settings
        self.setting(str, "bedwidth", "320mm")
        self.setting(str, "bedheight", "220mm")
        self.setting(bool, "flip_x", False)
        self.setting(bool, "flip_y", True)
        self.setting(str, "serial_port", "COM3")
        
        # Device-specific channels
        self.usb_log = self.channel("usb", buffer_size=500)
        self.status_channel = self.channel("status", buffer_size=100)
        
        # Listen to device signals
        self.listen("device_connected", self.on_connected)
        self.listen("device_disconnected", self.on_disconnected)
    
    def on_connected(self, origin, device_info):
        self.status_channel("[green]● Connected[/green]")
    
    def on_disconnected(self, origin):
        self.status_channel("[red]○ Disconnected[/red]")
    
    def shutdown(self):
        """Called during shutdown"""
        # Settings auto-saved, but can force flush
        self.flush()
```

### Multi-Instance Pattern

Managing multiple instances of the same type:

```python
# Camera plugin with multiple cameras
class CameraPlugin:
    def __init__(self, kernel):
        self.kernel = kernel
        self.cameras = []
    
    def add_camera(self, camera_id):
        # Each camera gets its own context
        camera_context = kernel.get_context(f"/camera/{camera_id}")
        
        # Settings isolated per camera
        camera_context.setting(str, "device_path", f"/dev/video{camera_id}")
        camera_context.setting(int, "resolution_x", 1920)
        camera_context.setting(int, "resolution_y", 1080)
        camera_context.setting(bool, "auto_exposure", True)
        
        # Open camera module at this context
        camera = camera_context.open("module/camera", camera_id=camera_id)
        self.cameras.append(camera)
        
        return camera

# Result: Each camera has independent settings
# /camera/0/settings.json
# /camera/1/settings.json
# /camera/2/settings.json
```

### Hierarchical Configuration

Organizing related settings hierarchically:

```python
# Device has multiple subsystems
device = kernel.get_context("/device/laser0")

# Controller settings
controller_context = device.derive("controller")
controller_context.setting(str, "connection_type", "usb")
controller_context.setting(int, "baud_rate", 115200)
controller_context.setting(int, "timeout", 5000)

# Driver settings
driver_context = device.derive("driver")
driver_context.setting(bool, "optimize_travel", True)
driver_context.setting(bool, "auto_home", True)
driver_context.setting(float, "max_speed", 500.0)

# GUI settings
gui_context = device.derive("gui")
gui_context.setting(bool, "show_grid", True)
gui_context.setting(bool, "show_ruler", True)
gui_context.setting(str, "theme", "dark")

# Result: Organized settings
# /device/laser0/controller/settings.json
# /device/laser0/driver/settings.json
# /device/laser0/gui/settings.json
```

### Settings Migration

Handling settings evolution across versions:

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
            # Clear old setting
            # (Can't delete, but can document as deprecated)
        
        # Register new setting
        self.setting(float, "speed_mm_min", 1500.0)
```

### Context-Aware Logging

Using context paths for organized logging:

```python
class Module:
    def __init__(self, context, path):
        self.context = context
        self.path = path
        
        # Create module-specific channel
        self.log = context.channel(f"{path}/log", buffer_size=1000)
    
    def process(self):
        self.log(f"[{self.path}] Processing started")
        # Do work
        self.log(f"[{self.path}] Processing complete")

# Result: Each module has its own log channel
# /device/laser0/module1/log
# /device/laser0/module2/log
# /device/laser1/module1/log
```

### Shared Resources Pattern

Sharing resources across contexts:

```python
# Register shared resource at root
kernel.register("/shared/font_manager", FontManager())
kernel.register("/shared/theme_manager", ThemeManager())

# Access from any context
class Panel:
    def __init__(self, context):
        self.context = context
        
        # Lookup shared resources
        self.fonts = context.lookup("/shared/font_manager")
        self.themes = context.lookup("/shared/theme_manager")
    
    def render(self):
        font = self.fonts.get_font("console")
        theme = self.themes.get_theme("dark")
        # Use shared resources
```

## Advanced Features

### Context Destruction

Properly clean up contexts and their resources:

```python
# Destroy context and all subcontexts
context.destroy()

# Destruction process:
# 1. Clear persistent settings
# 2. Close all subpath contexts
# 3. Remove from kernel.contexts

# Close subpaths only (keep main context)
context.close_subpaths()
```

### Dynamic Context Creation

Create contexts on-demand:

```python
class DynamicDeviceManager:
    def __init__(self, kernel):
        self.kernel = kernel
        self.devices = {}
    
    def add_device(self, device_id, device_type):
        # Create unique context for device
        path = f"/device/{device_type}/{device_id}"
        context = self.kernel.get_context(path)
        
        # Initialize device at this context
        device_class = self.kernel.lookup(f"provider/device/{device_type}")
        device = device_class(self.kernel, path)
        
        self.devices[device_id] = device
        return device
    
    def remove_device(self, device_id):
        device = self.devices.pop(device_id)
        # Clean up device context
        device.destroy()
```

### Context-Based Feature Flags

Use contexts for feature toggles:

```python
# Root context for global features
root = kernel.get_context("/")
root.setting(bool, "feature_experimental_ui", False)
root.setting(bool, "feature_cloud_sync", True)
root.setting(bool, "feature_beta_tools", False)

# Check features anywhere
class Module:
    def __init__(self, context):
        self.context = context
    
    def render(self):
        if self.context.root.feature_experimental_ui:
            self.render_experimental()
        else:
            self.render_stable()
```

### Per-User, Per-Device Settings

Organize settings by user and device:

```python
# User context
user_context = kernel.get_context(f"/user/{username}")
user_context.setting(str, "theme", "dark")
user_context.setting(str, "language", "en")
user_context.setting(list, "recent_projects", [])

# Device context (user-specific)
device_context = user_context.derive(f"device/{device_id}")
device_context.setting(str, "nickname", "My Laser")
device_context.setting(bool, "favorite", True)

# Result:
# /user/john/settings.json
# /user/john/device/laser0/settings.json
# /user/jane/settings.json
# /user/jane/device/laser0/settings.json
```

## Console Integration

### Context Command

Access contexts from console:

```bash
# List all contexts
context

# List settings at context
context .

# Get specific setting
context bedwidth

# Set setting
context bedwidth 400mm

# Change to different context
context /device/laser1
context bedwidth

# Derive subcontext
context camera/0
```

**Context console commands:**
- `context` - List all contexts
- `context .` - Show current context settings
- `context <setting>` - Get setting value
- `context <setting> <value>` - Set setting value
- `context <path>` - Switch to different context

## Best Practices

### 1. Use Appropriate Path Hierarchy

**✅ Good:**
```python
/device/laser0          # Device instance
/device/laser0/camera   # Device subsystem
/device/laser1          # Different device instance
/module/console         # Application module
/plugin/coolant         # External plugin
```

**❌ Avoid:**
```python
/laser0                 # Not descriptive
/camera                 # Ambiguous - which device?
/thing1                 # Meaningless names
```

### 2. Initialize Settings in __init__

**✅ Good:**
```python
def __init__(self, kernel, path):
    super().__init__(kernel, path)
    
    # All settings initialized upfront
    self.setting(str, "name", "Default")
    self.setting(int, "value", 100)
    
    # Now safe to use
    print(self.name, self.value)
```

**❌ Avoid:**
```python
def __init__(self, kernel, path):
    super().__init__(kernel, path)
    
    # Don't use without setting() first
    print(self.name)  # Error if not previously set!
```

### 3. Use Consistent Type Specifications

**✅ Good:**
```python
self.setting(str, "bedwidth", "320mm")
self.setting(int, "power", 500)
self.setting(bool, "enabled", True)
self.setting(list, "files", [])
```

**❌ Avoid:**
```python
self.setting(str, "bedwidth", 320)  # Type mismatch!
self.setting(int, "power", "500")   # Wrong type!
```

### 4. Flush Important Settings Immediately

**✅ Good:**
```python
def save_critical_state(self):
    self.critical_value = new_value
    self.flush()  # Save immediately
```

**❌ Avoid:**
```python
def save_critical_state(self):
    self.critical_value = new_value
    # Waits until shutdown - could be lost!
```

### 5. Clean Up in Shutdown

**✅ Good:**
```python
def shutdown(self):
    # Flush any pending settings
    self.flush()
    
    # Close resources
    self.close_resources()
    
    # Unlisten signals
    self.unlisten("signal", self.handler)
```

**❌ Avoid:**
```python
def shutdown(self):
    pass  # No cleanup - leaks resources!
```

### 6. Use Derive for Subcontexts

**✅ Good:**
```python
camera_context = device_context.derive("camera/0")
# Maintains hierarchy
```

**❌ Avoid:**
```python
camera_context = kernel.get_context("/camera/0")
# Loses relationship to device
```

### 7. Document Context Paths

**✅ Good:**
```python
class CameraPlugin:
    """
    Camera plugin for MeerK40t.
    
    Context Paths:
        /camera/{id} - Camera instance (id = 0, 1, 2, ...)
        /camera/{id}/settings - Camera configuration
        /device/{device}/camera - Camera attached to device
    
    Settings:
        device_path (str): Path to camera device
        resolution_x (int): Horizontal resolution
        resolution_y (int): Vertical resolution
    """
```

## Troubleshooting

### Setting Not Persisting

**Problem**: Changes don't save across application restarts.

**Solutions:**
```python
# 1. Ensure using setting() method
self.setting(str, "value", "default")
self.value = "new"  # This will persist

# Not:
self.value = "new"  # Won't persist without setting()!

# 2. Force immediate flush
self.flush()

# 3. Check persistence directory
from meerk40t.kernel.functions import get_safe_path
settings_dir = get_safe_path("meerk40t", create=True)
print(f"Settings: {settings_dir}")
```

### Context Not Found

**Problem**: `context.lookup()` returns None.

**Solutions:**
```python
# 1. Check path is registered
result = kernel.lookup("path/to/resource")
if result is None:
    print("Not registered!")

# 2. Verify registration happened
kernel.register("path/to/resource", MyClass)

# 3. Check lifecycle timing
# Registration may not have happened yet
```

### Module Won't Open

**Problem**: `context.open()` raises ValueError.

**Solutions:**
```python
# 1. Verify module is registered
module_class = kernel.lookup("module/inspector")
if module_class is None:
    print("Module not registered!")
    # Register it:
    kernel.register("module/inspector", InspectorModule)

# 2. Check module signature
# Must accept: (context, instance_path, *args, **kwargs)
class InspectorModule:
    def __init__(self, context, path, *args, **kwargs):
        pass
```

### Settings Have Wrong Type

**Problem**: TypeError when accessing settings.

**Solutions:**
```python
# Specify correct type in setting()
self.setting(int, "power", 500)  # Not str!

# Type is enforced:
self.power = "abc"  # Stored as string in JSON
# On reload:
self.setting(int, "power", 500)  # Converts "abc" to int (fails)

# Solution: Use consistent types
self.setting(int, "power", 500)
self.power = 600  # Correct type
```

### Memory Leak from Contexts

**Problem**: Contexts not being garbage collected.

**Solutions:**
```python
# 1. Destroy contexts when done
context.destroy()

# 2. Close unused modules
context.close("module/unused")

# 3. Unlisten signals
context.unlisten("signal", handler)

# 4. Close subpaths
context.close_subpaths()
```

## Summary

Contexts provide hierarchical, persistent configuration in MeerK40t:

**Core Benefits:**
- ✅ Path-based isolation and organization
- ✅ Automatic persistent settings with type safety
- ✅ Module lifecycle management
- ✅ Delegated access to kernel functions
- ✅ Hierarchical namespace for resources

**Best Practices:**
- ✅ Use descriptive, hierarchical paths
- ✅ Initialize settings with `setting()` in `__init__`
- ✅ Use consistent types for settings
- ✅ Flush critical settings immediately
- ✅ Clean up in shutdown methods
- ✅ Use `derive()` for subcontexts
- ✅ Document context paths and settings

**Remember:**
- Contexts = path-scoped configuration
- Settings automatically persist to disk
- Each context has independent state
- Proper cleanup prevents resource leaks
- Use hierarchy for organization

For message streams, use **Channels**.
For state change notifications, use **Signals**.
For declarative UI configuration, use **Choices**.
For persistent, path-scoped settings, use **Contexts**.

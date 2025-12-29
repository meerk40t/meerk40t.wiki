## Overview

The Kernel is the central hub of communication and management in MeerK40t. It provides a plugin-based architecture with lifecycle management, thread-safe job scheduling, signal-based inter-module communication, channel-based messaging, settings persistence, and a command console system.

## Kernel Architecture

### Core Components

The Kernel class (`meerk40t/kernel/kernel.py`) provides:

- **Plugin System**: Dynamic loading and lifecycle management
- **Service Architecture**: Domain-based service registration and activation
- **Context System**: Path-based configuration and settings management
- **Threading**: Safe multi-threading with job scheduling
- **Communication**: Signal/channel system for inter-module messaging
- **Console System**: Command-line interface and scripting capabilities
- **Persistence**: Automatic saving/loading of configuration data

### Kernel Initialization

```python
from meerk40t.kernel import Kernel

kernel = Kernel(
    name="MeerK40t",
    version="0.9.8920",
    profile="MeerK40t",
    ansi=True,              # Enable ANSI color codes
    ignore_settings=False,  # Load settings from disk
    delay=0.05,            # Job scheduler delay (20 ticks/second)
    language=None,          # Translation language
    restarted=False         # Whether this is a restart
)
```

## Context System

### What are Contexts?

Contexts (`meerk40t/kernel/context.py`) are path-relevant snapshots of the kernel. They serve as the primary interface between modules and the kernel, providing:

- **Path-based organization**: Settings organized in hierarchical paths
- **Persistent storage**: Automatic saving/loading of configuration
- **Attribute access**: Direct attribute access to settings
- **Derivation**: Sub-contexts can be created for specific scopes

### Context Paths

Contexts are organized in hierarchical paths:
- `device/grbl` - GRBL device settings
- `gui/panels` - GUI panel settings
- `elements/operations` - Operation settings

### Creating and Using Contexts

```python
# Get root context
root = kernel.get_context("/")

# Derive a sub-context
device_context = root.derive("device/grbl")

# Access settings (automatically persisted)
device_context.speed = 1000
device_context.power = 50

# Settings are automatically saved/loaded
# Settings starting with _ are not persisted
```

### Context Methods

- **`derive(path)`**: Create a sub-context at the given path
- **`abs_path(subpath)`**: Get absolute path from relative subpath
- **`get_context(path)`**: Get context at specific path
- **`subpaths()`**: Generate all subpaths of current context
- **`setting(type, attr, default)`**: Set a typed setting with default
- **`write_persistent(key, value)`**: Force write to persistent storage
- **`clear_persistent()`**: Clear persistent settings

## Service System

### What are Services?

Services (`meerk40t/kernel/service.py`) extend Contexts with additional capabilities:

- **Domain registration**: Services register under specific domains (e.g., "device", "gui")
- **Lifecycle management**: Services follow attachment/detachment lifecycles
- **Context extension**: Services extend kernel contexts with domain-specific attributes
- **Multiple instances**: Multiple services can exist per domain with activation switching

### Service vs Context

- **Context**: Path-based configuration snapshot, derived from kernel
- **Service**: Active domain-specific functionality, extends context with capabilities
- Services are contexts with additional registration and activation capabilities
- Use contexts for settings, use services for active functionality

### Service Registration

```python
from meerk40t.kernel.service import Service

class MyService(Service):
    def __init__(self, kernel):
        super().__init__(kernel, "domain_name")
        # Service initialization

def plugin(kernel, lifecycle=None):
    if lifecycle == "register":
        service = MyService(kernel)
        kernel.add_service("domain_name", service)
        kernel.activate("domain_name", service)  # Activate immediately
```

### Service Activation

- Multiple services can be registered for the same domain
- Only the activated service's commands are available in the console
- Use `kernel.activate("domain", service)` to switch active services
- Deactivated services' commands are not accessible but remain registered
- Services extend the kernel context: `kernel.domain_name` gives access to the active service

### Service Lifecycle Methods

Services can override these methods:
- **`service_attach()`**: Called when service is attached
- **`service_detach()`**: Called when service is detached
- **`shutdown()`**: Called during kernel shutdown

## Signal System

### Overview

The signal system enables event-driven communication between components. Signals are processed asynchronously in a queue.

### Sending Signals

```python
# Send a signal from context
context.signal("device_connected", device_info)

# Send a signal from kernel
kernel.signal("signal_name", origin_path, *message)
```

### Listening to Signals

```python
# Method 1: Using listen method
def on_device_connected(origin, device_info):
    print(f"Device connected: {device_info}")

kernel.listen("device_connected", on_device_connected, lifecycle_object)

# Method 2: Using decorator
@kernel.signal_listener("device_connected")
def on_device_connected(origin, device_info):
    print(f"Device connected: {device_info}")
```

### Signal Processing

- **Queued Processing**: Signals are processed asynchronously in a queue
- **Thread Safety**: Safe signal handling across threads
- **Path-based Routing**: Signals include origin path for context
- **Listener Management**: Dynamic addition/removal of listeners
- **Last Signal**: `kernel.last_signal(signal)` returns last signal payload

### Signal Channels

The kernel provides special channels for signal monitoring:
- `signals` - Signal notifications (excludes high-frequency signals)
- `signals-all` - All signal notifications

## Channel System

### Overview

Channels provide a publish-subscribe messaging system for inter-module communication.

### Creating Channels

```python
# Create a channel
console_channel = kernel.channel("console", timestamp=True, ansi=True)

# Or from context
channel = context.channel("console")
```

### Sending Messages

```python
# Send a message
channel("System initialized")

# With formatting
channel("[blue][bold]Important message[/bold]", ansi=True)
```

### Watching Channels

```python
def message_handler(message):
    print(f"Received: {message}")

channel.watch(message_handler)
```

### Channel Features

- **Buffering**: Configurable message buffers with size limits
- **Formatting**: ANSI color codes and BBCode support
- **Threading**: Thread-safe message handling
- **Watching**: Multiple subscribers can watch channels
- **Timestamps**: Automatic timestamping of messages

## Threading and Scheduling

### Job Scheduler

The Kernel provides a job scheduling system for background tasks:

```python
# Schedule a recurring job
job = kernel.add_job(
    run=my_function,
    name="my_job",
    interval=1.0,  # Run every second
    times=None,     # Run indefinitely (None) or specific number
    run_main=True   # Run in main thread (False for background thread)
)

# Remove a job
kernel.remove_job(job)
```

### Scheduler Features

- **Recurring Jobs**: Jobs can run at intervals
- **One-time Jobs**: Jobs can run once after a delay
- **Thread Safety**: Jobs can run in main thread or background
- **Job Management**: Add, remove, and query jobs
- **Configurable Delay**: Default 0.05 seconds (20 ticks/second)

## Plugin Lifecycle

### Lifecycle Phases

Plugins go through these phases in order:
1. **`plugins`** - Plugin discovery and loading
2. **`preregister`** - Pre-registration setup
3. **`register`** - Register providers and services
4. **`configure`** - Configuration phase
5. **`boot`** - Boot phase (early initialization)
6. **`postboot`** - Post-boot (commands and late initialization)
7. **`start`** - Start phase (final initialization)

### Plugin Function

```python
def plugin(kernel, lifecycle=None):
    if lifecycle == "register":
        kernel.register("provider/device/grbl", GRBLDevice)
    elif lifecycle == "postboot":
        init_commands(kernel)
    elif lifecycle == "boot":
        # Early initialization
        pass
```

## Settings Persistence

### Automatic Persistence

Settings are automatically persisted when accessed via context attributes:
- Settings not starting with `_` are persisted
- Settings are saved to disk automatically
- Settings are loaded on kernel initialization

### Manual Persistence

```python
# Force write to persistent storage
context.write_persistent("key", value)

# Clear persistent settings
context.clear_persistent()
```

## Registration System

### Registering Objects

```python
# Register an object at a path
kernel.register("provider/device/grbl", GRBLDevice)

# Register in a service
service.register("path/to/object", my_object)

# Unregister
kernel.unregister("provider/device/grbl")
```

### Finding Registered Objects

```python
# Find objects matching a pattern
for obj, path in kernel.find("provider/device", ".*"):
    print(f"Found: {path}")

# Check if path exists
if kernel.has_path("provider/device/grbl"):
    device = kernel.find("provider/device/grbl")[0]
```

## Translation System

The kernel provides internationalization support:

```python
# Get translation function
_ = kernel.translation

# Use in code
message = _("Text to translate")

# Translation is automatically loaded based on kernel language setting
```

## Best Practices

1. **Use contexts for settings** - Don't access kernel directly for configuration
2. **Use services for active functionality** - Services provide domain-specific behavior
3. **Use signals for events** - Don't use direct function calls for cross-module communication
4. **Use channels for messages** - Don't use print() for user messages
5. **Respect lifecycle phases** - Register in appropriate phases
6. **Handle thread safety** - Use kernel's threading utilities
7. **Clean up resources** - Unregister listeners and close contexts

## See Also

- [Tech: Console](Tech:-Console) - Console command system
- Kernel implementation: `meerk40t/kernel/kernel.py`
- Context implementation: `meerk40t/kernel/context.py`
- Service implementation: `meerk40t/kernel/service.py`


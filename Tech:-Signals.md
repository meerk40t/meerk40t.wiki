# Tech: Signals - Comprehensive Guide

## Overview

The **Signal System** in MeerK40t provides event-driven communication between components in a thread-safe, efficient manner. Unlike channels (which are for continuous message streams), signals are designed for **state changes** and **events** where only the most recent information matters.

**Key Characteristics:**
- **State-oriented**: Only the last message is guaranteed to be delivered
- **Thread-safe**: Signals processed asynchronously via queue batching
- **Deduplicating**: Multiple rapid signals collapse into single trigger
- **Lifecycle-aware**: Automatic attachment/detachment based on object lifecycle
- **Context-scoped**: Signals can be targeted to specific paths

## Signal vs Channel Comparison

Understanding when to use signals versus channels is critical:

| Feature | Signals | Channels |
|---------|---------|----------|
| **Purpose** | State changes & events | Message streams & logging |
| **Delivery** | Only last message guaranteed | All messages delivered |
| **Threading** | Queue-based batch processing | Direct delivery with buffering |
| **Use Case** | "Device connected", "setting changed" | "Console output", "status messages" |
| **Rapid Calls** | Collapse into single trigger | Each message queued |
| **New Listeners** | Receive last message immediately | No historical messages |
| **Performance** | Optimized for frequent updates | Optimized for continuous streams |

**When to use Signals:**
- Device state changes (connected/disconnected)
- Configuration changes (setting modified)
- User interface updates (selection changed, emphasized)
- Job status updates (started/paused/completed)
- System events (plugin loaded, device activated)

**When to use Channels:**
- Console output and logging
- Real-time status messages
- Debug information streams
- Progress reporting with every step
- Communication requiring message history

## Core API

### Sending Signals

```python
# Basic signal with path and message
kernel.signal("device_connected", "/device/laser", device_info)

# Signal with multiple message parameters
kernel.signal("element_property_update", context_path, element_id, property_name, new_value)

# Signal with no path (global)
kernel.signal("shutdown", None)

# Signal from Context
context.signal("setting_changed", setting_name, old_value, new_value)
```

**Signal Signature:**
```python
def signal(self, code: str, path: Optional[str], *message) -> None:
    """
    @param code: Signal code/name (e.g., "device_connected")
    @param path: Path scope for signal (e.g., "/device/laser0") or None
    @param message: Variable number of message parameters
    """
```

**Important Notes:**
- Signals are **not processed immediately** - they're queued for batch processing
- Only the **last signal** of a given code is retained in the queue
- Path can be `None` for global signals or specific like `"/device/laser0"`

### Listening to Signals

There are three ways to listen to signals:

#### 1. Using `@signal_listener` Decorator (Recommended)

The `@signal_listener` decorator automatically attaches listeners during plugin lifecycle:

```python
from meerk40t.kernel.service import Service
from meerk40t.kernel.kernel import signal_listener

class MyService(Service):
    def __init__(self, kernel, context):
        super().__init__(kernel, context)
        # Listeners automatically attached when service is added
    
    @signal_listener("device_connected")
    def on_device_connected(self, origin, device_info):
        """Triggered when device connects"""
        print(f"Device connected from {origin}: {device_info}")
    
    @signal_listener("element_property_update")
    @signal_listener("modified")  # Can listen to multiple signals
    def on_element_changed(self, origin, *message):
        """Triggered on element changes"""
        print(f"Element changed: {message}")
```

**Decorator Features:**
- Automatically attached during `_signal_attach()` lifecycle phase
- Automatically detached during `_signal_detach()` cleanup
- Can apply multiple decorators to listen to different signals
- New listener receives the last message immediately if one exists

#### 2. Using `kernel.listen()` Method

For dynamic listener attachment:

```python
def my_listener(origin, *message):
    print(f"Signal from {origin}: {message}")

# Attach listener
kernel.listen("device_connected", my_listener)

# Attach with lifecycle object for automatic cleanup
kernel.listen("device_connected", my_listener, lifecycle_object=self)

# Later: detach listener
kernel.unlisten("device_connected", my_listener)
```

**Important**: Listeners attached with `listen()` must be manually detached with `unlisten()` unless you provide a lifecycle object.

#### 3. Using Context Signals (Context-scoped)

For context-specific signals:

```python
# Listen to signals within context scope
context.listen("setting_changed", on_setting_changed)

# Send context-scoped signal
context.signal("setting_changed", "bedwidth", old_value, new_value)

# Unlisten
context.unlisten("setting_changed", on_setting_changed)
```

Context signals automatically prepend the context path, making them ideal for device/module-specific events.

### Lifecycle Object Pattern

The **lifecycle object** parameter enables automatic cleanup:

```python
class DevicePanel(wx.Panel):
    def __init__(self, parent, context):
        super().__init__(parent)
        self.context = context
        
        # Attach with self as lifecycle object
        context.listen("device_state", self.on_device_state, lifecycle_object=self)
        
    def on_device_state(self, origin, state):
        # Update panel based on device state
        pass

# When panel is destroyed, all listeners with lifecycle_object=self
# are automatically detached during cleanup
```

**How it works:**
- `_signal_detach(cookie)` removes all listeners attached with that lifecycle object
- Called automatically during service/module cleanup
- Prevents memory leaks from orphaned listeners

## Signal Processing Architecture

### Queue-based Batch Processing

Signals use a sophisticated queuing system for thread safety and performance:

```
Signal Emitted → Message Queue → Process Queue (scheduled) → Batch Processing
                                        ↓
                                 1. Add listeners
                                 2. Remove listeners  
                                 3. Process signals
                                 4. Update last_message cache
```

**Queue Processing Details:**

```python
# Signal emission - writes to queue
kernel.signal("device_connected", "/device/laser0", device_info)
# → Stored in self._message_queue["device_connected"] = ("/device/laser0", (device_info,))

# Later: process_queue() called by scheduler
kernel.process_queue()
# → Moves messages to self._processing
# → Processes add/remove listener queues
# → Calls all attached listeners
# → Stores in self._last_message for new listeners
```

**Key Implementation Points:**
- **Three queues**: `_message_queue` (incoming), `_processing` (active), `_last_message` (cache)
- **Three locks**: `_message_queue_lock`, `_process_lock`, plus `_add_lock` and `_remove_lock`
- **Deduplication**: Only last signal per code retained
- **Thread safety**: All queue operations are locked
- **Scheduler-driven**: `process_queue()` called periodically by job scheduler

### Signal Processing Flow

```python
def process_queue(self, *args) -> None:
    """Process signals, adding/removing listeners"""
    # 1. Lock and swap message queue
    with self._process_lock:
        with self._message_queue_lock:
            self._processing.update(self._message_queue)
            self._message_queue.clear()
        
        # 2. Add new listeners (and send last message)
        self._process_add_listeners()
        
        # 3. Remove detached listeners
        self._process_remove_listeners()
        
        # 4. Process all queued signals
        self._process_signal_queue()
        
        # 5. Clear processing queue
        self._processing.clear()
```

**Why this architecture?**
- Prevents race conditions from multi-threaded signal emission
- Batches multiple signals for efficiency
- Ensures listener changes are atomic
- Maintains consistent signal state across threads

### Last Message Cache

New listeners immediately receive the last message sent on that signal:

```python
# Signal sent before listener attached
kernel.signal("device_state", "/device/laser0", "ready")

# Later: attach listener
@signal_listener("device_state")
def on_device_state(origin, state):
    print(f"Device state: {state}")
# → Immediately receives: "Device state: ready"
```

**Implementation:**
```python
def _process_add_listeners(self):
    for signal, funct, lso in add:
        # Add to listeners
        self.listeners[signal].append((funct, lso))
        
        # If last message exists, send it immediately
        if signal in self._last_message:
            origin, message = self._last_message[signal]
            funct(origin, *message)  # Call listener with cached message
```

**Use cases:**
- UI panels need current device state when opened
- Plugins need current configuration on activation
- Debug panels need current selection state

### Querying Last Signal

You can query the last signal without attaching a listener:

```python
# Get last signal for a code
origin, message = kernel.last_signal("device_state")
if origin:
    print(f"Last device state from {origin}: {message}")
else:
    print("No device state signal sent yet")
```

## Common Signal Patterns

### Device State Signals

```python
# Device driver signals
class GRBLDevice(Service):
    def connect(self):
        # Signal device connection
        self.kernel.signal("device_connected", self.context.path, self.device_info)
    
    def disconnect(self):
        # Signal device disconnection
        self.kernel.signal("device_disconnected", self.context.path)
    
    @signal_listener("pipe;usb_status")
    def on_usb_status(self, origin, connected):
        """React to USB connection changes"""
        if connected:
            self.attempt_reconnect()
```

**Common device signals:**
- `device_connected` - Device successfully connected
- `device_disconnected` - Device disconnected
- `pipe;usb_status` - USB connection state changed
- `pipe;status` - Communication pipe status
- `driver;position` - Laser head position update

### Element/UI Signals

```python
# Element selection signals
class ElementPanel(wx.Panel):
    @signal_listener("emphasized")
    def on_emphasized_changed(self, origin, elements):
        """Update when emphasized elements change"""
        self.update_display(elements)
    
    @signal_listener("selected")
    def on_selection_changed(self, origin, elements):
        """Update when selection changes"""
        self.update_properties(elements)
    
    @signal_listener("element_property_update")
    def on_element_updated(self, origin, element_id, property_name, value):
        """Update when element property changes"""
        self.refresh_element(element_id)
```

**Common UI signals:**
- `emphasized` - Emphasized elements changed
- `selected` - Selected elements changed
- `modified` - Elements modified
- `altered` - Element tree structure changed
- `element_property_update` - Specific property changed

### Configuration Signals

```python
# Settings change signals
class DeviceService(Service):
    def update_setting(self, name, value):
        old_value = self.setting_value
        self.setting_value = value
        
        # Signal setting change
        self.context.signal("setting_changed", name, old_value, value)
    
    @signal_listener("bedwidth")
    @signal_listener("bedheight")
    def on_bed_size_changed(self, origin, value):
        """React to bed size changes"""
        self.update_workspace_bounds()
```

**Common configuration signals:**
- `bedwidth`, `bedheight` - Workspace dimensions
- `scale_x`, `scale_y` - Scale factors
- `flip_x`, `flip_y` - Flip settings
- `swap_xy` - Coordinate swap
- `home_corner` - Home position corner

### Plugin Lifecycle Signals

```python
# Lifecycle signals
def plugin(kernel, lifecycle=None):
    if lifecycle == "postboot":
        # Signal plugin ready
        kernel.signal("plugin_loaded", "/plugins/myplugin", plugin_info)
    
    elif lifecycle == "shutdown":
        # Signal plugin cleanup
        kernel.signal("plugin_unloading", "/plugins/myplugin")
```

**Common lifecycle signals:**
- `plugin_loaded` - Plugin successfully loaded
- `started` - Application started
- `shutdown` - Application shutting down
- `activate;device` - Device activated
- `pane` - Pane opened/closed

## Signal Naming Conventions

### Standard Format

```
<category>;<subcategory>;<action>
```

**Examples:**
- `pipe;usb_status` - Pipe category, USB status
- `driver;position` - Driver category, position update
- `activate;device` - Activation category, device activated

### Common Prefixes

| Prefix | Meaning | Example |
|--------|---------|---------|
| `pipe;` | Communication pipe events | `pipe;usb_status`, `pipe;status` |
| `driver;` | Driver-level events | `driver;position`, `driver;mode` |
| `device;` | Device-level events | `device;connected`, `device;state` |
| `element_` | Element tree events | `element_property_update`, `element_removed` |
| `activate;` | Activation events | `activate;device`, `activate;module` |

### Path Conventions

Signal paths follow MeerK40t's hierarchical path structure:

```python
# Global signals (no specific path)
kernel.signal("shutdown", None)

# Device-scoped signals
kernel.signal("device_connected", "/device/laser0", info)
kernel.signal("device_connected", "/device/laser1", info)

# Module-scoped signals
kernel.signal("module_opened", "/module/rotary", state)

# Plugin-scoped signals
kernel.signal("plugin_loaded", "/plugins/camera", plugin_info)
```

**Path hierarchy:**
```
/                          # Root
├── device/
│   ├── laser0/
│   ├── laser1/
│   └── camera/
├── module/
│   ├── rotary/
│   └── cylinder/
└── plugins/
    ├── camera/
    └── coolant/
```

## Debug and Monitoring

### Signal Debug Channels

MeerK40t provides built-in signal monitoring via channels:

```python
# Monitor most signals (excludes console_update, statusmsg)
kernel.channel("signals").watch(lambda msg: print(f"Signal: {msg}"))

# Monitor ALL signals including noisy ones
kernel.channel("signals-all").watch(lambda msg: print(f"All signals: {msg}"))
```

**Signal channel output format:**
```
Signal: /device/laser0 device_connected: module.Class:listener_name(device_info)
```

### Console Commands

Currently, signal monitoring is primarily through channels. You can use these console commands:

```bash
# Watch signal channel
channel signals

# Watch all signals including noisy ones
channel signals-all

# Stop watching
channel signals --off
```

### Debugging Signal Issues

**Problem: Listener not receiving signals**

```python
# Check if listener is attached
print(f"Listeners for 'device_connected': {kernel.listeners.get('device_connected', [])}")

# Check last signal
origin, message = kernel.last_signal("device_connected")
print(f"Last signal: {origin} - {message}")

# Monitor signal channel
kernel.channel("signals").watch(print)
```

**Problem: Signals not processing**

```python
# Check if process_queue is being called (should be scheduled)
# Verify scheduler is running:
kernel.schedule()  # Make sure scheduler is started
```

**Problem: Listener called multiple times**

This usually means the listener is attached multiple times. Check:
```python
# Are you attaching in __init__ AND using @signal_listener?
# Solution: Use ONLY @signal_listener OR manual attach, not both

# Detach before reattaching
kernel.unlisten("signal_name", listener_func, lifecycle_object)
kernel.listen("signal_name", listener_func, lifecycle_object)
```

## Best Practices

### 1. Use `@signal_listener` Decorator

**✅ Recommended:**
```python
class MyService(Service):
    @signal_listener("device_connected")
    def on_device_connected(self, origin, device_info):
        pass
```

**❌ Avoid:**
```python
class MyService(Service):
    def __init__(self, kernel):
        super().__init__(kernel)
        kernel.listen("device_connected", self.on_device_connected)
        # Requires manual unlisten in cleanup
```

**Why:** Decorator pattern handles attachment/detachment automatically.

### 2. Always Use Lifecycle Objects

If you must use manual `listen()`, always provide lifecycle object:

**✅ Recommended:**
```python
kernel.listen("device_state", my_listener, lifecycle_object=self)
```

**❌ Avoid:**
```python
kernel.listen("device_state", my_listener)
# Risk of orphaned listeners and memory leaks
```

### 3. Signal Early, Process Later

Don't do heavy processing in signal emission:

**✅ Recommended:**
```python
# Emit signal immediately
kernel.signal("device_connected", device_path, device_info)
# Processing happens later in batch
```

**❌ Avoid:**
```python
# Don't do this:
kernel.signal("device_connected", device_path, expensive_calculation())
# Calculation done immediately, not batched
```

### 4. Use Descriptive Signal Names

**✅ Recommended:**
```python
kernel.signal("device_connection_established", path, device_info)
kernel.signal("element_property_changed", path, element_id, "fill", new_fill)
```

**❌ Avoid:**
```python
kernel.signal("update", path, data)  # Too generic
kernel.signal("x", path, y)  # Meaningless names
```

### 5. Document Signal Parameters

Always document what parameters your signals send:

```python
def connect_device(self, device_info):
    """
    Connect to device and signal connection.
    
    Signals:
        device_connected(device_path, device_info: dict)
            device_info contains: {
                "name": str,
                "type": str,
                "version": str
            }
    """
    self.kernel.signal("device_connected", self.context.path, device_info)
```

### 6. Handle Missing Messages Gracefully

Listeners should handle cases where expected message data is missing:

```python
@signal_listener("element_property_update")
def on_property_update(self, origin, *message):
    """Handle element property updates"""
    if len(message) < 3:
        return  # Invalid message format
    
    element_id, property_name, value = message[:3]
    # Process update
```

### 7. Avoid Signal Loops

Be careful not to create signal loops:

**❌ Avoid:**
```python
@signal_listener("setting_changed")
def on_setting_changed(self, origin, name, value):
    # Don't emit the same signal in the listener!
    self.kernel.signal("setting_changed", origin, name, value)  # Loop!
```

**✅ Use flags to prevent loops:**
```python
@signal_listener("setting_changed")
def on_setting_changed(self, origin, name, value):
    if self._updating:
        return
    self._updating = True
    try:
        # Process changes
        pass
    finally:
        self._updating = False
```

### 8. Signal Only Meaningful State Changes

Don't emit signals for every intermediate value:

**✅ Recommended:**
```python
def set_temperature(self, temp):
    if abs(temp - self._temperature) > 0.5:  # Threshold
        self._temperature = temp
        self.kernel.signal("temperature_changed", self.path, temp)
```

**❌ Avoid:**
```python
def set_temperature(self, temp):
    self._temperature = temp
    self.kernel.signal("temperature_changed", self.path, temp)
    # Spams signal on every tiny change
```

## Advanced Patterns

### Multi-Signal Listeners

Listen to multiple related signals:

```python
@signal_listener("emphasized")
@signal_listener("selected")
@signal_listener("modified")
def on_element_state_changed(self, origin, *message):
    """Unified handler for multiple element state signals"""
    # Determine which signal triggered this
    # (Unfortunately, signal name not passed to listener)
    self.refresh_display()
```

**Note:** Currently, listeners don't receive the signal name that triggered them. Consider separate handlers if you need to distinguish.

### Conditional Signal Emission

Only emit signals when state actually changes:

```python
def set_device_state(self, new_state):
    old_state = self._state
    if old_state != new_state:
        self._state = new_state
        self.kernel.signal("device_state_changed", self.path, old_state, new_state)
```

### Signal Aggregation

Aggregate multiple rapid signals:

```python
class PropertyManager:
    def __init__(self, kernel):
        self.kernel = kernel
        self._pending_updates = set()
        self._update_timer = None
    
    def mark_property_changed(self, element_id, property_name):
        """Mark property for deferred signal"""
        self._pending_updates.add((element_id, property_name))
        
        # Cancel existing timer
        if self._update_timer:
            self._update_timer.cancel()
        
        # Set new timer for batch signal
        self._update_timer = self.kernel.add_job(
            self._emit_batch_signal, 
            interval=0.1, 
            times=1
        )
    
    def _emit_batch_signal(self):
        """Emit single signal for all pending updates"""
        if self._pending_updates:
            self.kernel.signal("properties_changed", None, self._pending_updates)
            self._pending_updates.clear()
```

### Path-based Signal Filtering

Implement path-aware listeners:

```python
@signal_listener("device_connected")
def on_device_connected(self, origin, device_info):
    """Only process signals from laser devices"""
    if not origin.startswith("/device/laser"):
        return  # Ignore non-laser devices
    
    # Process laser device connection
    self.handle_laser_connection(device_info)
```

## Implementation Reference

### Signal Listener Decorator Implementation

```python
def signal_listener(param):
    """
    Flags a method as a @signal_listener. This will be listened when the module is opened.
    
    @param param: Signal name to listen for
    @return: Decorator function
    """
    def decor(func):
        if not hasattr(func, "signal_listener"):
            func.signal_listener = [param]
        else:
            func.signal_listener.append(param)
        return func
    return decor
```

### Signal Attachment During Lifecycle

```python
def _signal_attach(self, scan_object: Union[Service, Module, None] = None, cookie: Any = None) -> None:
    """
    Attaches any signals flagged as "@signal_listener" to listen to that signal.
    Called during service/module activation.
    """
    if cookie is None:
        cookie = scan_object
    
    obj_class = type(scan_object)
    for attr in dir(scan_object):
        func = getattr(scan_object, attr)
        if hasattr(func, "signal_listener"):
            # Attach all signals decorated with @signal_listener
            for signal_name in func.signal_listener:
                self.listen(signal_name, func, cookie)
```

### Signal Detachment During Cleanup

```python
def _signal_detach(self, cookie: Any) -> None:
    """
    Detach all signals attached against the given cookie.
    Called during service/module deactivation.
    """
    # Remove from active listeners
    with self._remove_lock:
        for signal in self.listeners:
            listens = self.listeners[signal]
            for listener, lso in listens:
                if lso is cookie:
                    self._removing_listeners.append((signal, listener, cookie))
    
    # Remove from pending additions (not yet processed)
    with self._add_lock:
        for i in range(len(self._adding_listeners) - 1, -1, -1):
            sl, func, lso = self._adding_listeners[i]
            if lso is cookie:
                del self._adding_listeners[i]
```

## Troubleshooting Guide

### Signal Never Received

**Possible causes:**
1. Listener not attached properly
2. Signal name mismatch
3. Process queue not being called

**Debug steps:**
```python
# 1. Verify listener attached
print("device_connected listeners:", kernel.listeners.get("device_connected"))

# 2. Enable signal monitoring
kernel.channel("signals-all").watch(print)

# 3. Check last signal
origin, msg = kernel.last_signal("device_connected")
print(f"Last signal: {origin} - {msg}")

# 4. Force queue processing
kernel.process_queue()
```

### Listener Called Multiple Times

**Cause:** Listener attached multiple times (common mistake).

**Solution:**
```python
# Use ONLY decorator OR manual attach, not both
# If using manual attach, detach before reattaching:
kernel.unlisten("signal", my_listener, lifecycle_object)
kernel.listen("signal", my_listener, lifecycle_object)
```

### Signal Not Processing Fast Enough

**Cause:** Queue processing interval too slow.

**Solution:**
The `process_queue()` is scheduled by the job scheduler. Check scheduler interval:
```python
# Scheduler runs every ~0.05 seconds by default
# If you need faster processing, manually call:
kernel.process_queue()
```

### Memory Leak from Orphaned Listeners

**Cause:** Listeners attached without lifecycle object and never detached.

**Solution:**
```python
# Always use lifecycle objects
kernel.listen("signal", listener, lifecycle_object=self)

# Or manually unlisten in cleanup:
def cleanup(self):
    kernel.unlisten("signal", self.listener)
```

## Performance Considerations

### Signal Overhead

Signals have minimal overhead:
- **Emission**: O(1) - just writes to dictionary
- **Processing**: O(n) where n = number of listeners for that signal
- **Queue management**: Constant time operations with locking

### When to Avoid Signals

Don't use signals for:
- High-frequency updates (>100Hz) - use direct calls or specialized buffers
- Large data transfers - use channels or direct references
- Time-critical operations - use direct method calls
- Message history required - use channels instead

### Optimization Tips

1. **Minimize listener count**: Each listener adds processing overhead
2. **Batch rapid signals**: Use timers to aggregate rapid state changes
3. **Use specific signals**: `element_property_changed` is better than generic `update`
4. **Avoid expensive listeners**: Do heavy work in scheduled jobs, not listeners
5. **Clean up listeners**: Always detach when done to prevent memory leaks

## Summary

The signal system provides robust event-driven communication in MeerK40t:

**Core Concepts:**
- ✅ State-oriented, last-message-only delivery
- ✅ Thread-safe queued batch processing
- ✅ Automatic lifecycle management with decorators
- ✅ Context-scoped signals for hierarchical organization

**Best Practices:**
- ✅ Use `@signal_listener` decorator for automatic management
- ✅ Provide lifecycle objects for manual listeners
- ✅ Signal only meaningful state changes
- ✅ Use descriptive signal names and document parameters
- ✅ Monitor signals via "signals" channel for debugging

**Remember:**
- Signals ≠ Channels (state vs stream)
- Only last message guaranteed (not all messages)
- New listeners get last message immediately
- Process queue is scheduler-driven
- Lifecycle objects prevent memory leaks

For continuous message streams, use **Channels** instead.
For direct method calls, use standard Python references.
For state changes and events, use **Signals**.

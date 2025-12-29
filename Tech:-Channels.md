## Overview

**Channels** are MeerK40t's primary mechanism for continuous message streams and logging. They provide a publish-subscribe pattern where multiple watchers can monitor data flows in real-time.

**Key Characteristics:**
- **Stream-oriented**: All messages delivered to all watchers
- **Buffering**: Optional message history with configurable buffer sizes
- **Multi-subscriber**: Multiple watchers can monitor the same channel simultaneously
- **Formatting support**: BBCode and ANSI color codes for rich output
- **Threading**: Thread-safe message delivery with optional threaded execution
- **Context-aware**: Channels are hierarchical and context-dependent

## Channels vs Signals Comparison

Understanding when to use channels versus signals is critical:

| Feature | Channels | Signals |
|---------|----------|---------|
| **Purpose** | Message streams & logging | State changes & events |
| **Delivery** | All messages delivered | Only last message guaranteed |
| **Threading** | Direct delivery with buffering | Queue-based batch processing |
| **Use Case** | "Console output", "USB log" | "Device connected", "setting changed" |
| **Rapid Calls** | Each message queued | Collapse into single trigger |
| **New Watchers** | Can receive buffered history | Receive last message immediately |
| **Performance** | Optimized for continuous streams | Optimized for frequent updates |

**When to use Channels:**
- Console output and command results
- USB communication logs
- Real-time status messages  
- Debug information streams
- Progress reporting with every step
- Server communication (web/network)
- File transfer logging

**When to use Signals:**
- Device state changes (connected/disconnected)
- Configuration changes (setting modified)
- User interface updates (selection changed)
- System events (plugin loaded, device activated)

## Core Concepts

### Channel Creation

Channels are created via `kernel.channel()` or `context.channel()`:

```python
# Basic channel (no buffering)
channel = kernel.channel("debug")

# Channel with buffer (last 500 messages retained)
usb_log = kernel.channel("usb_log", buffer_size=500)

# Channel with line endings
console = kernel.channel("console", line_end="\n")

# Channel with timestamp
timestamped = kernel.channel("log", timestamp=True)

# Channel with ANSI color support
colored = kernel.channel("output", ansi=True)

# Pure binary channel (no formatting)
binary = kernel.channel("raw_data", pure=True)
```

**Channel Constructor Parameters:**
```python
Channel(
    name: str,                  # Channel name/identifier
    buffer_size: int = 0,       # Number of messages to buffer (0 = no buffer)
    line_end: Optional[str] = None,  # Automatic line ending appended
    timestamp: bool = False,    # Prepend timestamps to messages
    pure: bool = False,         # Binary mode (no text processing)
    ansi: bool = False         # Enable ANSI color code support
)
```

### Sending Messages to Channels

Channels are callable - simply call them with your message:

```python
# Basic message
channel("Device connected")

# Formatted message with BBCode
channel("[green]Success![/green] Operation completed")

# Multiple arguments (concatenated)
channel("Temperature:", temp_value, "°C")

# Binary data
binary_channel(b'\x00\x01\x02\x03')

# With options
channel("Important message", indent=False, ansi=True)
```

**Message Options:**
```python
channel(
    message: Union[str, bytes, bytearray],
    *args,                     # Additional args concatenated
    indent: bool = True,       # Indent with 4 spaces
    ansi: bool = False,        # Process BBCode to ANSI
    execute_threaded=True,     # Use threaded execution if enabled
    **kwargs
)
```

### Watching Channels

Watch a channel to receive all messages sent to it:

```python
def my_watcher(message):
    print(f"Received: {message}")

# Start watching
channel.watch(my_watcher)

# Stop watching
channel.unwatch(my_watcher)

# Shorthand operators
channel += my_watcher  # Equivalent to channel.watch(my_watcher)
channel -= my_watcher  # Equivalent to channel.unwatch(my_watcher)
```

**Important**: New watchers receive:
1. The greet message (if set)
2. All buffered messages (if buffer_size > 0)
3. All subsequent messages

### Greet Messages

Channels can have a "greet" message sent to new watchers:

```python
# Static greet
channel.greet = "Welcome to the debug channel!"

# Dynamic greet (callable)
def get_status():
    return [
        "Current status:",
        f"  Devices: {device_count}",
        f"  Jobs: {job_count}"
    ]

channel.greet = get_status
```

When a watcher is attached, it immediately receives the greet message(s).

## Channel Hierarchy and Context

### Context Channels

Channels are context-aware and follow the hierarchical path structure:

```python
# Kernel-level channel (global)
kernel.channel("console")

# Device context channel
device.channel("usb")  # Becomes "/device/laser0/usb"
device.channel("status")  # Becomes "/device/laser0/status"

# Service context channel
service.channel(f"{service.safe_label}/debug")
```

**Path structure:**
```
console                    # Global console channel
usb_log                   # Global USB log
/device/laser0/usb        # Device-specific USB log
/device/laser0/status     # Device-specific status
/device/laser1/usb        # Different device USB log
```

### Common Channel Names

Standard channel naming conventions:

| Channel Name | Purpose | Typical Usage |
|--------------|---------|---------------|
| `console` | Main console output | Command results, user messages |
| `{device}/usb` | USB communication log | Low-level USB packet logging |
| `{device}/status` | Device status messages | Connection status, errors |
| `{device}/recv` | Received data | Data received from device |
| `{device}/send` | Sent data | Data sent to device |
| `debug` | Debug information | Development debugging output |
| `signals` | Signal monitoring | Signal system debugging |
| `signals-all` | All signals (verbose) | Complete signal monitoring |

## Buffering System

### Buffer Basics

Channels with `buffer_size > 0` maintain a rolling buffer of messages:

```python
# Create channel with 500-message buffer
usb_log = kernel.channel("usb", buffer_size=500)

# Send messages
usb_log("Message 1")
usb_log("Message 2")
# ... 498 more messages ...
usb_log("Message 500")
usb_log("Message 501")  # Oldest message (Message 1) is dropped

# New watcher receives all 500 buffered messages
usb_log.watch(my_watcher)  # Receives messages 2-501
```

**Buffer behavior:**
- Uses `collections.deque` for efficient FIFO queue
- Oldest messages dropped when buffer is full
- New watchers receive entire buffer history
- Buffer persists even with no watchers

### Checking Buffer State

```python
# Check if channel has buffering
if len(channel) > 0:
    print(f"Channel has {len(channel)} message buffer")

# Check if channel is active (has watchers or buffer)
if channel:  # Truthy if watchers exist or buffer_size > 0
    # Worth sending expensive-to-generate data
    channel(generate_expensive_data())
```

**Performance tip**: Use truthiness check to avoid expensive data generation:
```python
# ❌ Avoid: Always generates data even if nobody is listening
channel(expensive_calculation())

# ✅ Better: Only calculate if channel is active
if channel:
    channel(expensive_calculation())
```

## Formatting and Styling

### BBCode Support

Channels support BBCode-style formatting tags:

```python
# Colors
channel("[red]Error:[/red] Failed to connect")
channel("[green]Success:[/green] Operation completed")
channel("[yellow]Warning:[/yellow] Low power")

# Background colors
channel("[bg-red][white]CRITICAL ERROR[/white][/bg-red]")

# Text styling
channel("[bold]Important message[/bold]")
channel("[italic]Note:[/italic] Check settings")
channel("[underline]Section heading[/underline]")

# Combined styling
channel("[bold][green]✓[/green][/bold] All tests passed")

# Raw text (no formatting)
channel("[raw][This won't be parsed as tag][/raw]")
```

**Available BBCode tags:**

| Tag | Effect | Tag | Effect |
|-----|--------|-----|--------|
| `[black]` | Black text | `[bg-black]` | Black background |
| `[red]` | Red text | `[bg-red]` | Red background |
| `[green]` | Green text | `[bg-green]` | Green background |
| `[yellow]` | Yellow text | `[bg-yellow]` | Yellow background |
| `[blue]` | Blue text | `[bg-blue]` | Blue background |
| `[magenta]` | Magenta text | `[bg-magenta]` | Magenta background |
| `[cyan]` | Cyan text | `[bg-cyan]` | Cyan background |
| `[white]` | White text | `[bg-white]` | White background |
| `[bold]` | Bold text | `[/bold]` | End bold |
| `[italic]` | Italic text | `[/italic]` | End italic |
| `[underline]` | Underlined text | `[/underline]` | End underline |
| `[negative]` | Invert colors | `[positive]` | Normal colors |
| `[normal]` | Reset all styling | `[raw]...[/raw]` | Raw text |

### ANSI Color Codes

When `ansi=True` on channel creation, BBCode converts to ANSI escape codes:

```python
# Create channel with ANSI support
console = kernel.channel("console", ansi=True)

# BBCode automatically converted to ANSI
console("[green]Success[/green]")  
# → "\033[32mSuccess\033[0m"

# Without ansi=True, BBCode is stripped
plain = kernel.channel("plain", ansi=False)
plain("[green]Success[/green]")
# → "Success"
```

**ANSI escape codes:**
- `\033[30m` - Black text
- `\033[31m` - Red text
- `\033[32m` - Green text
- `\033[33m` - Yellow text
- `\033[34m` - Blue text
- `\033[35m` - Magenta text
- `\033[36m` - Cyan text
- `\033[37m` - White text
- `\033[1m` - Bold
- `\033[4m` - Underline
- `\033[0m` - Reset all

### Stripping Formatting

Convert BBCode to plain text:

```python
from meerk40t.kernel.channel import bbcode_to_plain, bbcode_to_ansi

formatted = "[green]Success![/green] Operation completed"

# Strip all BBCode tags
plain = bbcode_to_plain(formatted)
# → "Success! Operation completed"

# Convert to ANSI codes
ansi = bbcode_to_ansi(formatted)
# → "\033[0m\033[32mSuccess!\033[0m Operation completed\033[0m"
```

### Timestamps

Channels with `timestamp=True` prepend timestamps to all messages:

```python
channel = kernel.channel("log", timestamp=True)
channel("Event occurred")
# → "[14:23:45] Event occurred"

# Multi-line messages get timestamp on each line
channel("Line 1\nLine 2\nLine 3")
# → "[14:23:45] Line 1
#    [14:23:45] Line 2
#    [14:23:45] Line 3"
```

### Indentation

By default, channel messages are indented with 4 spaces:

```python
channel("Message")
# → "    Message"

# Disable indentation
channel("Message", indent=False)
# → "Message"

# Multi-line messages indent each line
channel("Line 1\nLine 2")
# → "    Line 1
#        Line 2"
```

## Channel Watching Patterns

### Simple Function Watcher

```python
def debug_watcher(message):
    print(f"DEBUG: {message}")

channel.watch(debug_watcher)
```

### Lambda Watcher

```python
channel.watch(lambda msg: print(f">> {msg}"))
```

### Method Watcher

```python
class LogPanel:
    def __init__(self, kernel):
        self.kernel = kernel
        self.channel = kernel.channel("console", buffer_size=1000)
        self.channel.watch(self.on_message)
    
    def on_message(self, message):
        # Update UI with message
        self.append_log(message)
    
    def cleanup(self):
        self.channel.unwatch(self.on_message)
```

### Channel-to-Channel Watching

Channels can watch other channels to create pipelines:

```python
# Create channels
debug_channel = kernel.channel("debug")
console_channel = kernel.channel("console")

# Debug channel watches console (debug gets all console messages)
console_channel.watch(debug_channel)

# Now messages to console also go to debug
console_channel("This appears in both channels")
```

### Built-in Print Watcher

Watch a channel directly to stdout:

```python
# Watch with print
channel.watch(print)

# Now all channel messages print to stdout
channel("This will be printed")

# Unwatch
channel.unwatch(print)
```

**Special behavior**: Console channel prevents double-printing when multiple channels route to stdout.

## Console Integration

### The Console Channel

The special `console` channel is the primary user interface output:

```python
# Get console channel
console = kernel.channel("console")

# Send messages to console
console("Command executed successfully")
console("[green]✓[/green] All tests passed")
console("[red]Error:[/red] Device not found")
```

**Console channel features:**
- Available globally as `kernel.channel("console")`
- Automatic routing to GUI console panel
- Command output appears here by default
- Can be watched for logging
- Prevents infinite loops (console can't watch itself)

### Console Commands for Channels

MeerK40t provides console commands to manage channels:

```bash
# List all active channels
channel

# List channels (alternative)
channel list

# Open/watch a channel in the console
channel open debug
channel open usb_log

# Close/stop watching a channel
channel close debug

# Save channel buffer to file
channel save usb_log output.txt

# Print channel buffer to console
channel print usb_log
```

**Console command details:**

#### `channel` or `channel list`
Lists all active channels with watch status:
```
----------
Channels Active:
* 1: console
  2: debug
* 3: usb_log
  4: signals
```
(`*` indicates channel is being watched in console)

#### `channel open <name> [--force|-f]`
Start watching a channel in the console:
```bash
channel open debug         # Watch debug channel
channel open usb_log       # Watch USB log channel
channel open new -f        # Force create new channel and watch it
```

- Watches channel output in console
- New watcher receives buffered messages
- Use `--force` or `-f` to create non-existent channel

#### `channel close <name>`
Stop watching a channel:
```bash
channel close debug
channel close usb_log
```

#### `channel save <name> <filename>`
Save channel buffer to file:
```bash
channel save usb_log output.txt
channel save debug debug_log.txt
```

Only works for buffered channels (`buffer_size > 0`).

#### `channel print <name>`
Print entire channel buffer to console:
```bash
channel print usb_log
```

Useful for reviewing buffered history.

## Common Usage Patterns

### USB Communication Logging

Standard pattern for device USB communication:

```python
class DeviceController:
    def __init__(self, service):
        self.service = service
        # Create USB log with 500-message buffer
        self.usb_log = service.channel(f"{service.safe_label}/usb", buffer_size=500)
    
    def send_packet(self, packet):
        # Log sent data
        self.usb_log(f"→ {packet.hex()}")
        self.device.write(packet)
    
    def receive_packet(self):
        packet = self.device.read()
        # Log received data
        self.usb_log(f"← {packet.hex()}")
        return packet
```

**Usage:**
```bash
# In console: watch USB communication
channel open /device/laser0/usb

# Save USB log for debugging
channel save /device/laser0/usb usb_debug.txt
```

### Status Message Streaming

```python
class DeviceStatus:
    def __init__(self, context):
        self.context = context
        self.status_channel = context.channel("status", buffer_size=100)
    
    def update_status(self, status):
        if status == "connected":
            self.status_channel("[green]● Connected[/green]")
        elif status == "disconnected":
            self.status_channel("[red]○ Disconnected[/red]")
        elif status == "busy":
            self.status_channel("[yellow]⟳ Busy[/yellow]")
```

### Progress Reporting

```python
class JobRunner:
    def __init__(self, kernel):
        self.progress = kernel.channel("progress")
    
    def run_job(self, job):
        total_steps = len(job.operations)
        for i, operation in enumerate(job.operations):
            # Report progress
            percent = (i + 1) / total_steps * 100
            self.progress(f"Progress: {percent:.1f}% [{i+1}/{total_steps}]")
            
            # Execute operation
            operation.execute()
        
        self.progress("[green]✓ Job completed[/green]")
```

### Debug Logging with Conditional Output

```python
class Module:
    def __init__(self, kernel):
        self.debug = kernel.channel("debug")
    
    def complex_operation(self):
        # Only generate debug output if someone is watching
        if self.debug:  # Check if channel has watchers or buffer
            self.debug("Starting complex operation")
            self.debug(f"  State: {self._get_expensive_state_dump()}")
        
        # Perform operation
        result = self._do_work()
        
        if self.debug:
            self.debug(f"Operation completed: {result}")
```

### Multi-Channel Routing

```python
class Logger:
    def __init__(self, kernel):
        self.console = kernel.channel("console")
        self.debug = kernel.channel("debug", buffer_size=1000)
        self.error_log = kernel.channel("errors", buffer_size=100)
    
    def info(self, message):
        # Info goes to console and debug
        self.console(message)
        self.debug(f"[INFO] {message}")
    
    def error(self, message):
        # Errors go to all channels
        self.console(f"[red]Error:[/red] {message}")
        self.debug(f"[ERROR] {message}")
        self.error_log(message)
```

### Server Communication Channel

```python
class WebServer:
    def __init__(self, kernel):
        self.request_log = kernel.channel("web/requests", buffer_size=500)
    
    def handle_request(self, request):
        # Log incoming request
        self.request_log(f"← {request.method} {request.path}")
        
        response = self.process_request(request)
        
        # Log response
        self.request_log(f"→ {response.status_code} ({response.size} bytes)")
        
        return response
```

## Threaded Channels

Channels can run in a dedicated thread for improved performance:

```python
# Create threaded channel
channel = kernel.channel("background")
thread = channel.start(kernel)

# Messages now queued and processed in background thread
channel("This is processed in background thread")
channel("No blocking of main thread")

# Stop threaded channel
thread.stop()
```

**Threaded channel features:**
- Messages queued and processed asynchronously
- Prevents blocking main thread
- Useful for high-frequency logging
- Automatic thread management

**When to use:**
- High-frequency USB logging
- Real-time sensor data streaming
- Network packet logging
- Any channel with potential blocking watchers

## Advanced Patterns

### Channel Forwarding

Create hierarchical channel routing:

```python
# Master log receives all device logs
master_log = kernel.channel("master_log", buffer_size=10000)

# Forward device channels to master
device1_log = kernel.channel("device1", buffer_size=500)
device1_log.watch(master_log)

device2_log = kernel.channel("device2", buffer_size=500)
device2_log.watch(master_log)

# Now master_log receives all device messages
```

### Filtered Watching

Watch with filtering logic:

```python
def error_filter(message):
    if "error" in message.lower() or "fail" in message.lower():
        print(f"ERROR DETECTED: {message}")

debug_channel.watch(error_filter)
```

### Channel Aggregation

Combine multiple channels:

```python
class ChannelAggregator:
    def __init__(self, kernel, source_channels, output_channel):
        self.output = output_channel
        
        for channel_name in source_channels:
            channel = kernel.channel(channel_name)
            channel.watch(self.forward)
    
    def forward(self, message):
        # Add source info and forward
        self.output(f"[{self._get_source()}] {message}")
```

### Binary Data Channels

Handle raw binary data:

```python
# Create pure binary channel
binary = kernel.channel("raw_packets", pure=True, buffer_size=1000)

# Send binary data
binary(b'\x00\x01\x02\x03')
binary(bytearray([0xFF, 0xFE, 0xFD]))

def binary_watcher(data):
    if isinstance(data, (bytes, bytearray)):
        print(f"Received {len(data)} bytes: {data.hex()}")

binary.watch(binary_watcher)
```

### Conditional Channel Creation

Create channels on-demand:

```python
class DynamicLogger:
    def __init__(self, kernel):
        self.kernel = kernel
        self._channels = {}
    
    def log(self, category, message):
        # Create channel on first use
        if category not in self._channels:
            self._channels[category] = self.kernel.channel(
                f"log/{category}",
                buffer_size=100
            )
        
        self._channels[category](message)
```

## Debugging and Monitoring

### Channel State Inspection

```python
# Get channel
channel = kernel.channel("debug")

# Check active watchers
print(f"Watchers: {len(channel.watchers)}")
for watcher in channel.watchers:
    print(f"  - {watcher}")

# Check buffer state
if channel.buffer is not None:
    print(f"Buffer size: {len(channel.buffer)} / {channel.buffer_size}")

# Check channel settings
print(f"Name: {channel.name}")
print(f"Line end: {channel.line_end}")
print(f"Timestamp: {channel.timestamp}")
print(f"Pure: {channel.pure}")
print(f"ANSI: {channel.ansi}")
print(f"Threaded: {channel.threaded}")
```

### Temporary Channel Watching

Watch a channel temporarily for debugging:

```python
# Watch temporarily
def temp_watcher(msg):
    print(f"TEMP: {msg}")

channel.watch(temp_watcher)

# ... do some operations ...

# Unwatch
channel.unwatch(temp_watcher)
```

### Channel Message Tracing

Trace all messages through a channel:

```python
def trace_watcher(message):
    import traceback
    print(f"Channel message: {message}")
    print("Call stack:")
    traceback.print_stack()

channel.watch(trace_watcher)
```

## Best Practices

### 1. Use Appropriate Buffer Sizes

**✅ Recommended:**
```python
# USB logs: 500 messages (~few KB)
usb_log = kernel.channel("usb", buffer_size=500)

# Console: 1000 messages (user scrollback)
console = kernel.channel("console", buffer_size=1000)

# Debug: 5000 messages (detailed history)
debug = kernel.channel("debug", buffer_size=5000)
```

**❌ Avoid:**
```python
# Too large: wastes memory
huge = kernel.channel("debug", buffer_size=1000000)

# Too small: loses history too quickly
tiny = kernel.channel("usb", buffer_size=10)
```

### 2. Check Channel Activity Before Expensive Operations

**✅ Recommended:**
```python
if debug_channel:  # Only true if watchers exist or buffer_size > 0
    expensive_data = generate_detailed_state()
    debug_channel(expensive_data)
```

**❌ Avoid:**
```python
# Always generates data even if nobody is listening
debug_channel(generate_detailed_state())
```

### 3. Always Unwatch in Cleanup

**✅ Recommended:**
```python
class Panel:
    def __init__(self, kernel):
        self.channel = kernel.channel("console")
        self.channel.watch(self.on_message)
    
    def on_message(self, msg):
        self.update_display(msg)
    
    def cleanup(self):
        self.channel.unwatch(self.on_message)  # Important!
```

**❌ Avoid:**
```python
class Panel:
    def __init__(self, kernel):
        self.channel = kernel.channel("console")
        self.channel.watch(self.on_message)
    # No cleanup - watcher leaks!
```

### 4. Use Meaningful Channel Names

**✅ Recommended:**
```python
usb_log = kernel.channel("device/laser0/usb", buffer_size=500)
status = kernel.channel("device/laser0/status", buffer_size=100)
debug = kernel.channel("module/rotary/debug", buffer_size=1000)
```

**❌ Avoid:**
```python
ch1 = kernel.channel("channel1")  # Meaningless names
log = kernel.channel("log")  # Too generic
x = kernel.channel("x")  # Useless
```

### 5. Use BBCode for User-Facing Messages

**✅ Recommended:**
```python
console("[green]✓[/green] Operation completed successfully")
console("[red]✗[/red] Error: Device not found")
console("[yellow]⚠[/yellow] Warning: Low power")
```

**❌ Avoid:**
```python
console("Operation completed successfully")  # Bland
console("ERROR: Device not found")  # All caps, no formatting
```

### 6. Create Context-Specific Channels

**✅ Recommended:**
```python
# Each device has its own USB channel
device1.channel("usb", buffer_size=500)
device2.channel("usb", buffer_size=500)
# Results in: /device/laser0/usb, /device/laser1/usb
```

**❌ Avoid:**
```python
# Global channel shared by all devices - confusing logs
kernel.channel("usb", buffer_size=500)
```

### 7. Use Binary Channels for Binary Data

**✅ Recommended:**
```python
# Binary data channel
binary = kernel.channel("packets", pure=True, buffer_size=1000)
binary(packet_bytes)
```

**❌ Avoid:**
```python
# Text channel with binary data - may cause encoding issues
text = kernel.channel("packets", buffer_size=1000)
text(packet_bytes)  # Bad: binary in text channel
```

### 8. Provide Greet Messages for Stateful Channels

**✅ Recommended:**
```python
status_channel = kernel.channel("status", buffer_size=100)
status_channel.greet = lambda: [
    "Device Status:",
    f"  State: {device.state}",
    f"  Position: {device.position}"
]
```

**❌ Avoid:**
```python
# New watchers have no context
status_channel = kernel.channel("status", buffer_size=100)
# No greet - new watcher doesn't know current state
```

## Performance Considerations

### Channel Overhead

Channels have minimal overhead:
- **Creation**: O(1) - just creates object
- **Message send**: O(n) where n = number of watchers
- **Buffering**: O(1) with deque (append + popleft)
- **Watching**: O(1) append to watchers list

### When to Use Buffering

**Use buffering when:**
- Late-joining watchers need history (UI panels)
- Debugging requires message replay
- Logging messages for later analysis
- Server clients connect at different times

**Skip buffering when:**
- Real-time only, no history needed
- High-frequency data (would waste memory)
- Temporary debug output
- One-time messages

### High-Frequency Channels

For very high-frequency logging:

```python
# Option 1: Use threaded channel
channel = kernel.channel("highfreq")
thread = channel.start(kernel)

# Option 2: Use conditional sending
if debug_channel:  # Only if someone is watching
    debug_channel(message)

# Option 3: Batch messages
class BatchedChannel:
    def __init__(self, channel, batch_size=100):
        self.channel = channel
        self.batch_size = batch_size
        self.buffer = []
    
    def log(self, message):
        self.buffer.append(message)
        if len(self.buffer) >= self.batch_size:
            self.flush()
    
    def flush(self):
        if self.buffer:
            self.channel("\n".join(self.buffer))
            self.buffer.clear()
```

### Memory Management

Buffer size directly impacts memory usage:

```python
# Estimate buffer memory usage
message_avg_size = 100  # bytes
buffer_size = 1000
estimated_memory = message_avg_size * buffer_size  # ~100 KB

# Monitor actual usage
import sys
channel = kernel.channel("test", buffer_size=1000)
memory = sys.getsizeof(channel.buffer) if channel.buffer else 0
print(f"Buffer memory: {memory} bytes")
```

**Memory tips:**
- Typical buffer: 100-1000 messages = ~10-100 KB
- Large buffer: 5000-10000 messages = ~500 KB - 1 MB
- Very large: >10000 messages - consider file logging instead

## Troubleshooting

### Messages Not Appearing

**Problem**: Channel messages not visible.

**Solutions:**
```python
# 1. Check if channel has watchers
if not channel.watchers:
    print("No watchers attached!")
    channel.watch(print)

# 2. Check if console channel is being watched
console = kernel.channel("console")
console.watch(print)

# 3. Verify channel name
channel = kernel.channel("debug")  # Check spelling
channel("Test message")
```

### Double Printing

**Problem**: Messages appear twice in output.

**Cause**: Multiple print watchers or channel-to-channel loops.

**Solution:**
```python
# Remove duplicate print watcher
if print in channel.watchers:
    channel.unwatch(print)

# Avoid circular watching
channel_a.watch(channel_b)
# channel_b.watch(channel_a)  # Don't do this!
```

### Memory Leak from Unwatched Channels

**Problem**: Memory grows from orphaned watchers.

**Solution:**
```python
class Panel:
    def __init__(self, kernel):
        self.channel = kernel.channel("console")
        self.channel.watch(self.on_message)
    
    def cleanup(self):
        # Always unwatch in cleanup
        self.channel.unwatch(self.on_message)
```

### Buffer Overflow

**Problem**: Buffer fills too quickly, losing messages.

**Solution:**
```python
# Increase buffer size
channel = kernel.channel("usb", buffer_size=5000)  # Was 500

# Or use file logging for high-frequency data
import logging
logging.basicConfig(filename='usb.log', level=logging.DEBUG)

def file_logger(msg):
    logging.debug(msg)

channel.watch(file_logger)
```

### BBCode Not Working

**Problem**: BBCode tags appear literally in output.

**Solution:**
```python
# Enable ANSI conversion
channel = kernel.channel("console", ansi=True)

# Or manually convert
from meerk40t.kernel.channel import bbcode_to_ansi
ansi_message = bbcode_to_ansi("[green]Success[/green]")
print(ansi_message)
```

## Summary

Channels provide robust message streaming in MeerK40t:

**Core Concepts:**
- ✅ Stream-oriented, all-messages-delivered pattern
- ✅ Optional buffering with configurable history
- ✅ Multi-subscriber watch pattern
- ✅ BBCode and ANSI formatting support
- ✅ Context-aware hierarchical naming

**Best Practices:**
- ✅ Use appropriate buffer sizes (100-1000 typical)
- ✅ Check channel activity before expensive operations
- ✅ Always unwatch in cleanup to prevent leaks
- ✅ Use meaningful, hierarchical channel names
- ✅ Use BBCode for user-facing formatted output
- ✅ Create context-specific channels for clarity

**Remember:**
- Channels ≠ Signals (streams vs state)
- All messages delivered (not just last)
- New watchers get buffer history + greet
- Watchers must be manually unwatched
- Check truthiness before expensive data generation

For state changes and events, use **Signals** instead.
For direct method calls, use standard Python references.
For message streams and logging, use **Channels**.

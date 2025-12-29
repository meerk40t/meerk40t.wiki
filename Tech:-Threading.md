## Overview

MeerK40t uses a sophisticated threading model to handle background operations, scheduled tasks, and UI responsiveness. Understanding the threading architecture is crucial for plugin developers and anyone working on MeerK40t internals.

## Threading Architecture

### Core Threading Components

MeerK40t's kernel manages three primary threading contexts:

1. **Main Thread** - For GUI operations and main thread jobs
2. **Scheduler Thread** - Dedicated daemon thread for background job processing
3. **Custom Threads** - User-created threads via `kernel.threaded()`

## Console Commands Threading Model

**Important:** Console commands execute **synchronously in a single thread** by default.

- Commands are processed sequentially through the `console()` method
- Each command completes before the next one starts
- Commands can be chained with pipes (`|`) but still execute sequentially
- The `_console_parse()` method processes one command at a time

### Running Commands in Background Thread

To execute a console command in a background thread, use the `threaded` console command:

```python
# Run a command in background thread
threaded <your_command_here>
```

This is useful for long-running operations that would otherwise block the console or GUI.

## Kernel Scheduler System

### The Scheduler Thread

The kernel automatically creates a **dedicated scheduler thread** during boot:

```python
self.scheduler_thread = self.threaded(self.run, thread_name="Scheduler", daemon=True)
```

This daemon thread continuously checks scheduled jobs and executes them based on their timing and conditions.

### Job Configuration

Jobs can be scheduled with fine-grained control:

```python
job = kernel.add_job(
    run=my_function,           # Function to execute
    name="my_job",             # Unique job name
    args=(arg1, arg2),         # Arguments for the function
    interval=1.0,              # Execute every 1 second
    times=None,                # Run indefinitely (or specify a count)
    run_main=False,            # Run in scheduler thread (False) or main thread (True)
    conditional=lambda: True   # Optional: only run if this returns True
)
```

### Main Thread vs Background Thread Jobs

Jobs have two execution contexts controlled by the `run_main` parameter:

**Background Thread Jobs** (`run_main=False`, default):
- Execute in the scheduler thread
- Suitable for background processing, I/O operations, calculations
- Do not block the GUI
- Controlled by `kernel.scheduler_handles_default_thread_jobs`

**Main Thread Jobs** (`run_main=True`):
- Execute in the main GUI thread
- Required for GUI operations (wx widgets are not thread-safe)
- Should be quick to avoid blocking the UI
- Controlled by `kernel.scheduler_handles_main_thread_jobs`
- Examples: GUI updates, signal processing

### Job Scheduling Example

```python
# Background job - runs every 2 seconds, 10 times
kernel.add_job(
    run=background_task,
    name="background_processor",
    interval=2.0,
    times=10,
    run_main=False
)

# Main thread job - runs every 0.1 seconds indefinitely
kernel.add_job(
    run=update_gui,
    name="gui_updater", 
    interval=0.1,
    times=None,
    run_main=True
)

# Conditional job - only runs when condition is met
kernel.add_job(
    run=check_status,
    name="status_checker",
    interval=5.0,
    conditional=lambda: kernel.device.is_connected
)
```

### Job Management

```python
# Remove a job
kernel.remove_job(job)

# Unschedule a job
kernel.unschedule(job)

# Cancel a job (sets remaining = -1)
job.cancel()
```

### Console Command Timers

Users can create timer-based console commands:

```
timer<name> <times> <duration> <command>
```

Example:
```
timer1 5 2.0 echo "Hello every 2 seconds"
```

Options:
- `--gui` or `-g`: Run in GUI thread
- `--off` or `-o`: Cancel the timer

## Thread Management with kernel.threaded()

### Creating Managed Threads

The `kernel.threaded()` method creates threads that are automatically tracked and managed:

```python
thread = kernel.threaded(
    func=my_function,          # Function to run
    arg1, arg2,                # Positional arguments
    thread_name="worker",      # Thread name for identification
    result=result_handler,     # Optional: called when func completes
    daemon=False,              # Daemon thread (True) or joinable (False)
    user_type=False,           # User thread (True) or system thread (False)
    info="Description"         # Additional info for monitoring
)
```

### Thread Tracking

All threads are registered in `kernel.threads` with metadata:

- Thread object
- Current status message
- User type flag (user-created vs system threads)
- Additional info string
- Start timestamp

### Thread Status Messages

Threads can update their status for monitoring:

```python
# Set status message
kernel.set_thread_message("worker_thread", "Processing file 1/100")

# Get status message
status = kernel.get_thread_message("worker_thread")

# Get all thread messages
messages = kernel.get_thread_messages(user_type_only=False)
```

### Console Commands for Threads

```
# List all threads
thread

# List scheduled jobs
schedule
```

## Thread Safety Mechanisms

### Kernel Locks

MeerK40t uses multiple locks for thread-safe operations:

- `thread_lock` - Prevents duplicate thread creation
- `_message_queue_lock` - Protects signal queue
- `_lookup_lock` - Protects lookup changes
- `_add_lock` - Protects listener additions
- `_remove_lock` - Protects listener removals  
- `_process_lock` - Protects signal processing

### Signal Processing Thread Safety

Signals are **queued** and processed in batches to ensure thread safety:

1. Signals are added to `_message_queue` with lock protection
2. The `process_queue()` job processes signals periodically
3. All listeners are called with the queued signal data
4. This prevents race conditions when multiple threads send signals

```python
# Thread-safe signal sending
kernel.signal("device_connected", "/device/laser", device_info)

# Signal processing happens in scheduled batches
```

### Channel Thread Safety

Channels support threaded mode for thread-safe message passing:

```python
channel = kernel.channel("my_channel")

# Start threaded channel
thread = channel.start(kernel.root)

# Now channel() calls are queued and processed in dedicated thread
channel("This message is queued and processed safely")
```

## Shutdown and Thread Cleanup

### Graceful Thread Shutdown

During kernel shutdown, all threads are properly cleaned up:

1. **Non-daemon threads** are stopped and joined (kernel waits for completion)
2. **Daemon threads** terminate automatically
3. Thread `stop()` method is called if available
4. Threads are removed from `kernel.threads` registry

```python
# During shutdown
for thread_name in list(self.threads):
    thread = self.threads[thread_name][0]
    if not thread.daemon:
        thread.stop()  # If available
        thread.join()  # Wait for completion
```

### Scheduler Thread Shutdown

The scheduler thread is a **daemon thread** that automatically terminates when the main thread ends. The kernel state is set to `"end"` to signal the scheduler to stop:

```python
self.state = "end"  # Signals scheduler to stop
if self.scheduler_thread and not self.scheduler_thread.daemon:
    self.scheduler_thread.join()
```

## Best Practices

### When to Use Main Thread Jobs

Use `run_main=True` for:
- GUI operations (wx widgets)
- Operations that modify GUI state
- Quick operations that need immediate UI updates

**Warning:** Long-running operations in main thread jobs will freeze the GUI!

### When to Use Background Thread Jobs  

Use `run_main=False` (default) for:
- I/O operations (file reading, network requests)
- Heavy computations
- Device communication
- Any operation that takes more than ~50ms

### Thread-Safe Plugin Development

When developing plugins:

1. **Use signals** for cross-thread communication
2. **Queue operations** instead of direct execution
3. **Use kernel.threaded()** for background work
4. **Lock shared resources** when necessary
5. **Prefer main thread jobs** for GUI operations

Example plugin pattern:

```python
def my_plugin(kernel, lifecycle):
    if lifecycle == "boot":
        # Background processing
        kernel.threaded(
            background_worker,
            thread_name="my_plugin_worker"
        )
        
        # GUI updates
        kernel.add_job(
            run=update_ui,
            name="my_plugin_ui",
            interval=0.5,
            run_main=True
        )
```

### Avoiding Deadlocks

- Don't hold locks while waiting for other threads
- Use timeouts on locks when possible
- Be careful with nested lock acquisition
- Process signals in batches rather than synchronously

## Advanced Topics

### Job Conditions

Jobs can have conditional execution:

```python
job = kernel.add_job(
    run=my_function,
    conditional=lambda: kernel.state == "active" and kernel.device.is_connected
)
```

The job only executes when the conditional returns `True`.

### Job Skipping

If a job takes longer than its interval to complete, subsequent runs are **skipped** until the current execution finishes. This prevents job backlog.

### Thread Local Storage

The kernel provides thread-local storage:

```python
kernel.thread_local.my_data = "thread-specific data"
```

### Scheduler Control

You can pause/resume the scheduler:

```python
kernel.state = "pause"   # Pause scheduler
kernel.state = "active"  # Resume scheduler  
kernel.state = "end"     # Stop scheduler
```

## Console Commands Reference

### Thread Commands

```
thread                    # List all registered threads
schedule                  # List all scheduled jobs  
timer<name> <times> <duration> <command>  # Create timer
timer<name> off           # Cancel timer
threaded <command>        # Run command in background thread
```

### Examples

```
# List threads
thread

# List scheduled jobs
schedule

# Create a timer that runs 10 times every 2 seconds
timer1 10 2.0 echo "Timer tick"

# Create a timer that runs forever
timer2 0 5.0 check_status

# Cancel a timer
timer1 off

# Run a long operation in background
threaded process_large_file input.svg
```

## Debugging Threading Issues

### Enable Thread Monitoring

Watch the threads channel:

```
channel open threads
```

### Enable Signal Monitoring

Watch the signals channel:

```
channel open signals
```

### Thread Status

Check thread status messages:

```python
messages = kernel.get_thread_messages()
for thread_name, status, user_type, info in messages:
    print(f"{thread_name}: {status} - {info}")
```

## Summary

- Console commands run **synchronously** in a single thread by default
- Use **`kernel.add_job()`** for scheduled recurring tasks
- Set **`run_main=True`** for GUI operations, **`False`** for background work
- Use **`kernel.threaded()`** for custom managed threads
- All threads are tracked and properly cleaned up during shutdown
- Signals are queued and processed in batches for thread safety
- The scheduler thread is a daemon that handles background job execution

Understanding this threading model is essential for developing robust MeerK40t plugins and avoiding concurrency issues.

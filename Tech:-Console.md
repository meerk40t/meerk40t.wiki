## Overview

The MeerK40t console system provides a powerful command-line interface with a pipelined architecture that allows commands to be chained together based on data context types. Commands are registered using decorators and can accept and return typed data contexts.

## Command Registration

### Basic Command Registration

Commands can be registered at three levels:

**1. Kernel-level commands** (available globally):
```python
from meerk40t.kernel.functions import kernel_console_command

@kernel_console_command("command_name", help=_("Description"))
def command_handler(command, channel, _, **kwargs):
    """Long help text goes in docstring"""
    channel(_("Command executed"))
    return "elements", data  # Optional: return context type and data
```

**2. Service-level commands** (within a Service class):
```python
from meerk40t.kernel.functions import console_command

class MyService(Service):
    def __init__(self, kernel):
        super().__init__(kernel)
    
    @console_command("service_command", help=_("Service command description"))
    def my_command(self, command, channel, _, **kwargs):
        """Long help text in docstring"""
        channel(_("Service command executed"))
        # self refers to the Service instance
```

**3. Kernel instance commands** (when you have kernel reference):
```python
def init_commands(kernel):
    @kernel.console_command("init_command", help=_("Init command"))
    def cmd_handler(command, channel, _, **kwargs):
        channel(_("Initialized command"))
```

### Command Decorator Parameters

The `console_command` decorator accepts the following parameters:

- **`registration`**: The kernel or service this is being registered to (None for kernel-level)
- **`path`**: Command name(s) - can be a string or tuple of strings for multiple names
- **`regex`**: Boolean - if True, command name matches regex patterns
- **`hidden`**: Boolean - if True, command doesn't show up in `help`
- **`help`**: Short help text (string)
- **`input_type`**: Incoming context type - string, tuple of strings, or None (base context)
- **`output_type`**: Outgoing context type - string or None (base context)
- **`all_arguments_required`**: Boolean - raises syntax error if any argument is unfilled
- **`force`**: Force registration destination ("kernel" or "service")

**Note**: The long help text comes from the function's docstring.

## Command Chaining (Pipelined Architecture)

Commands work with named contexts in a pipelined architecture. This allows commands to be chained together when their input/output types match.

### How Chaining Works

1. Commands with matching `output_type` → `input_type` can be chained
2. `None` refers to the base context (no specific type)
3. Commands can accept multiple input types: `input_type=("elements", "operations")`
4. Commands can output different types than they receive
5. If a command returns `None` or has `output_type=None`, chaining stops

### Example of Command Chaining

```python
# Command 1 outputs "elements" context
@kernel_console_command("select", output_type="elements")
def select_command(...):
    selected_nodes = [...]  # Get selected nodes
    return "elements", selected_nodes

# Command 2 accepts "elements" input
@kernel_console_command("delete", input_type="elements")
def delete_command(data, ...):
    # data contains the elements from previous command
    for node in data:
        node.remove()
    return None, None  # No output, chain ends
```

**Usage**: `select delete` - The select command's output is automatically passed to delete.

### Chaining Rules

- Commands are executed left-to-right
- Each command receives the output of the previous command as its `data` parameter
- If a command returns `None` or has `output_type=None`, remaining commands cannot be chained
- The console will show an error if chaining is attempted after a non-chaining command

## Command Arguments and Options

### Console Arguments

Arguments are positional parameters that commands accept:

```python
@kernel.console_argument("filename", help=_("File to process"))
@kernel.console_argument("count", type=int, help=_("Number of items"))
@kernel_console_command("process")
def process_command(filename, count, **kwargs):
    # filename and count are available as parameters
    pass
```

### Console Options

Options are named parameters (like `--option` or `-o`):

```python
@kernel.console_option("verbose", "v", action="store_true", help=_("Verbose output"))
@kernel.console_option("output", "o", type=str, help=_("Output file"))
@kernel_console_command("export")
def export_command(verbose=False, output=None, **kwargs):
    if verbose:
        channel(_("Exporting..."))
    # ...
```

### Argument Types

Arguments can have types that are automatically cast:
- `type=int` - Integer
- `type=float` - Float
- `type=str` - String (default)
- `type=bool` - Boolean
- Custom types that accept a string constructor

### Special Argument Features

- **`nargs`**: Number of arguments (can be `"*"` for variable number)
- **`default`**: Default value if not provided
- **`parallel_cast`**: Cast multiple values in parallel (for complex types)

## Command Execution Flow

1. **Command Parsing**: Console input is split into command and remainder
2. **Command Matching**: Kernel searches for commands matching the input_type context
3. **Argument Parsing**: Arguments and options are parsed from the remainder
4. **Function Execution**: Command function is called with parsed arguments
5. **Return Processing**: Return value is processed to determine next context
6. **Chaining**: If output_type is set, remaining text is processed as next command

### Command Function Signature

Command functions receive these parameters:
- **`command`**: The command name that was executed
- **`channel`**: Channel object for user messages
- **`_`**: Translation function (second parameter, often named `_`)
- **`data`**: Data from previous command in chain (if chaining)
- **`data_type`**: Type of data from previous command
- **`remainder`**: Remaining unparsed text
- **`**kwargs`**: Parsed arguments and options

### Return Values

Commands should return:
- **`None`**: No output, chain ends
- **`(context_type, data)`**: Tuple with output context type and data for next command

**Important**: If a command returns a value, it MUST be a tuple of `(context_type, data)`. Returning anything else will raise a `ValueError`.

## Command Registration Paths

Commands are registered at paths following this pattern:
```
command/{input_type}/{command_name}
```

For example:
- `command/None/help` - Base context help command
- `command/elements/delete` - Elements context delete command
- `command/operations/copy` - Operations context copy command

Multiple commands can be registered for the same name with different input types, allowing context-specific behavior.

## Error Handling

### Command Syntax Errors

Commands can raise `CommandSyntaxError` for invalid syntax:
```python
from meerk40t.kernel.functions import CommandSyntaxError

@kernel_console_command("validate")
def validate_command(value, **kwargs):
    if not value:
        raise CommandSyntaxError("Value is required")
```

### Command Match Rejection

Commands can raise `CommandMatchRejected` to allow other commands to be tried:
```python
from meerk40t.kernel.functions import CommandMatchRejected

@kernel_console_command("conditional")
def conditional_command(**kwargs):
    if some_condition:
        raise CommandMatchRejected()  # Try next matching command
```

## Service Commands

Service-level commands are only available when that service is active:

- Multiple services can be registered for the same domain
- Only the activated service's commands are accessible
- Deactivated services' commands remain registered but cannot be executed
- Use `kernel.activate("domain", service)` to switch active services

## Hidden Commands

Commands can be marked as `hidden=True` to exclude them from help listings. This is useful for:
- Internal/debug commands
- Commands that are only called programmatically
- Deprecated commands that should still work but not be advertised

## Regex Commands

Commands can use regex matching by setting `regex=True`:
```python
@kernel_console_command("pattern.*", regex=True)
def pattern_command(**kwargs):
    # Matches any command starting with "pattern"
    pass
```

## Best Practices

1. **Always use `_()` for user-facing strings** - Enables translation
2. **Use `channel()` for messages** - Never use `print()`
3. **Return proper tuples** - `(context_type, data)` or `None`
4. **Document commands** - Use docstrings for long help
5. **Handle errors gracefully** - Use `CommandSyntaxError` for user errors
6. **Consider chaining** - Design commands to work well in pipelines

## See Also

- [Tech: Kernel API System](Tech:-Kernel-API-System) - Kernel architecture details
- Console command implementation: `meerk40t/kernel/functions.py`
- Console parsing: `meerk40t/kernel/kernel.py` (`_console_parse` method)


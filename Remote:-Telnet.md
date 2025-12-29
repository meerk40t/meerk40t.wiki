# MeerK40t Console Server (Telnet)

The MeerK40t Console Server provides a text-based telnet interface for remote command-line control of your laser cutter. Connect using any telnet client to execute console commands and monitor output in real-time.

## Table of Contents

- [Overview](#overview)
- [Starting the Console Server](#starting-the-console-server)
- [Connecting via Telnet](#connecting-via-telnet)
- [Using the Console](#using-the-console)
- [Advanced Usage](#advanced-usage)
- [Security Considerations](#security-considerations)
- [Troubleshooting](#troubleshooting)

---

## Overview

The Console Server provides:
- **Direct console access** - Full command-line interface via telnet
- **Real-time console output** - See all console messages as they happen
- **Multi-line commands** - Use `|` to chain commands
- **Scriptable interface** - Perfect for automation and scripting
- **Low bandwidth** - Text-only interface for remote connections
- **Multiple connections** - Support for concurrent telnet sessions

**Use Cases:**
- Remote command execution over network
- Automated scripts and batch operations
- Headless server operation
- Integration with other systems
- Quick remote debugging

---

## Starting the Console Server

### From the Console

```
consoleserver
```

This starts the console server on the default port 23 (standard telnet port).

### With Custom Port

```
consoleserver -p 2323
```

Starts the server on port 2323 (useful if port 23 requires admin privileges).

### Command Options

```
consoleserver [options]
```

Available options:
- `-p, --port <port>` - Port to listen on (default: 23)
- `-s, --silent` - Do not echo server messages to console
- `-u, --suppress` - Suppress the input prompt `>>`
- `-q, --quit` - Shutdown the current console server

### From Command Line

```bash
python meerk40t.py --execute "consoleserver -p 2323"
```

### Stop the Server

```
consoleserver -q
```

Or simply close the MeerK40t application.

---

## Connecting via Telnet

### Windows

Using built-in telnet client:

```cmd
telnet localhost 23
```

Or with PowerShell:
```powershell
telnet localhost 23
```

**Note:** You may need to enable the telnet client feature in Windows:
```powershell
# Run as Administrator
dism /online /Enable-Feature /FeatureName:TelnetClient
```

### Linux / macOS

```bash
telnet localhost 23
```

Or using netcat:
```bash
nc localhost 23
```

### Remote Connection

From another computer on your network:

```bash
telnet 192.168.1.100 23
```

Replace `192.168.1.100` with your computer's IP address.

### Using PuTTY (Windows)

1. Open PuTTY
2. Select **Connection type:** `Telnet`
3. Enter **Host Name:** `localhost` (or IP address)
4. Enter **Port:** `23` (or your custom port)
5. Click **Open**

### Third-Party Telnet Clients

Popular alternatives:
- **PuTTY** (Windows) - Feature-rich SSH/Telnet client
- **KiTTY** (Windows) - PuTTY fork with extra features
- **iTerm2** (macOS) - Modern terminal with telnet support
- **Termius** (Cross-platform) - Modern SSH/Telnet client
- **Royal TSX** (macOS) - Connection manager

---

## Using the Console

### Connection Greeting

When you connect, you'll see:

```
MeerK40t 0.9.x Telnet Console.
>>
```

The `>>` prompt indicates you can enter commands.

### Executing Commands

Simply type any MeerK40t console command and press Enter:

```
>> help
>> status
>> circle 1in 1in 0.5in
>> home
>> laser
```

### Console Output

All console messages are streamed to your telnet session in real-time:
- Command results
- Device status updates
- Job progress
- Error messages
- System notifications

### Multi-Line Commands

Chain multiple commands using the pipe character `|`:

```
>> home | circle 2in 2in 1in | laser
```

This executes:
1. `home` - Home the device
2. `circle 2in 2in 1in` - Create a circle
3. `laser` - Start the laser job

**Note:** The `|` character acts as a command separator, not a Unix pipe.

### Suppress Input Prompt

If you're using the console programmatically, suppress the `>>` prompt:

```
consoleserver -u
```

This makes parsing output easier for scripts.

---

## Advanced Usage

### Automation Scripts

#### Using Shell Scripts

```bash
#!/bin/bash
# automation.sh - Automated laser job execution

{
    echo "status"
    sleep 1
    echo "home"
    sleep 2
    echo "circle 3in 3in 0.5in"
    sleep 1
    echo "laser"
} | telnet localhost 23
```

#### Using Expect (Interactive Automation)

```tcl
#!/usr/bin/expect
# automation.exp - Expect script for telnet automation

spawn telnet localhost 23
expect "Console."
send "status\r"
expect ">>"
send "home\r"
expect ">>"
send "circle 2in 2in 1in\r"
expect ">>"
send "laser\r"
expect ">>"
exit
```

Run with:
```bash
chmod +x automation.exp
./automation.exp
```

#### Using Python

```python
import telnetlib
import time

# Connect to console server
tn = telnetlib.Telnet('localhost', 23)

# Wait for greeting
response = tn.read_until(b"Console.\r\n", timeout=5)
print(response.decode())

# Send commands
commands = [
    "status",
    "home", 
    "circle 2in 2in 1in",
    "laser"
]

for cmd in commands:
    tn.write(cmd.encode('ascii') + b"\r\n")
    time.sleep(1)
    # Read response
    response = tn.read_very_eager()
    if response:
        print(response.decode())

# Close connection
tn.close()
```

#### Using Node.js

```javascript
const net = require('net');

const client = net.createConnection({ port: 23 }, () => {
    console.log('Connected to MeerK40t Console Server');
    
    // Send commands
    client.write('status\n');
    setTimeout(() => client.write('home\n'), 1000);
    setTimeout(() => client.write('circle 2in 2in 1in\n'), 2000);
    setTimeout(() => client.write('laser\n'), 3000);
    setTimeout(() => client.end(), 5000);
});

client.on('data', (data) => {
    console.log(data.toString());
});

client.on('end', () => {
    console.log('Disconnected from server');
});
```

### Integration Examples

#### Home Assistant Automation

```yaml
# configuration.yaml
shell_command:
  laser_status: 'echo "status" | nc localhost 23'
  laser_home: 'echo "home" | nc localhost 23'
  laser_circle: 'echo "circle 2in 2in 1in | laser" | nc localhost 23'

automation:
  - alias: "Check Laser Status Every Hour"
    trigger:
      platform: time_pattern
      hours: "/1"
    action:
      service: shell_command.laser_status
```

#### Cron Job Automation

```bash
# crontab -e
# Run laser job every day at 2 AM
0 2 * * * echo "home | open /path/to/job.svg | laser" | nc localhost 23 >> /var/log/meerk40t-cron.log 2>&1
```

#### MQTT Bridge

```python
import paho.mqtt.client as mqtt
import telnetlib

def on_message(client, userdata, msg):
    """Forward MQTT commands to MeerK40t console"""
    command = msg.payload.decode()
    tn = telnetlib.Telnet('localhost', 23)
    tn.read_until(b"Console.\r\n", timeout=5)
    tn.write(command.encode() + b"\r\n")
    tn.close()

# MQTT setup
client = mqtt.Client()
client.on_message = on_message
client.connect("mqtt.example.com", 1883)
client.subscribe("meerk40t/command")
client.loop_forever()
```

### Silent Mode

When running multiple console servers or redirecting output:

```
consoleserver -s
```

This prevents console messages from being echoed to the main console.

### Multiple Servers

Run multiple console servers on different ports:

```
consoleserver -p 2323
consoleserver -p 2324 -s
```

Useful for:
- Different automation scripts
- Separate monitoring and control
- Development and production environments

---

## Security Considerations

### Default Security Posture

⚠️ **WARNING:** The console server has **NO authentication or encryption**

- Anyone who can connect can execute **ANY command**
- All data is transmitted in **plain text**
- No authorization or access control
- Full control over your laser cutter

### Network Binding

The console server binds to all network interfaces (`0.0.0.0`), meaning:
- ✅ Easy to connect from any device
- ❌ Accessible to entire network
- ❌ Potentially exposed to internet if misconfigured

### Security Risks

**Connecting to the console server gives full control:**
- Execute any MeerK40t command
- Start/stop laser jobs
- Move laser head
- Modify settings
- Upload/execute g-code
- No logging of commands

### Recommended Security Measures

#### 1. Firewall Configuration

**Windows Firewall:**
```powershell
# Allow only from local network
New-NetFirewallRule -DisplayName "MeerK40t Console" -Direction Inbound -LocalPort 23 -Protocol TCP -Action Allow -RemoteAddress 192.168.1.0/24
```

**Linux iptables:**
```bash
# Allow only from local network
iptables -A INPUT -p tcp --dport 23 -s 192.168.1.0/24 -j ACCEPT
iptables -A INPUT -p tcp --dport 23 -j DROP
```

#### 2. Use Non-Standard Ports

```
consoleserver -p 2323
```

Makes it less discoverable to automated scanners.

#### 3. VPN Access

For remote access, use a VPN instead of exposing the port:
- Set up WireGuard or OpenVPN
- Connect via VPN, then use telnet to localhost

#### 4. SSH Tunnel

Create an encrypted tunnel:

```bash
# On remote machine
ssh -L 2323:localhost:23 user@laser-server.local

# Then connect to local port
telnet localhost 2323
```

#### 5. Network Segmentation

- Put laser cutter on isolated VLAN
- Use firewall rules to control access
- Separate IoT/automation network

#### 6. Physical Security

- Keep emergency stop accessible
- Monitor for unexpected activity
- Use a kill switch if needed

### Best Practices

1. **Local network only** - Never expose to internet
2. **Trusted users** - Only give access to trusted users
3. **Monitor console** - Watch for unexpected commands
4. **Use SSH tunnels** - For remote access
5. **Non-standard ports** - Make it less obvious
6. **Firewall rules** - Restrict by IP address
7. **Document access** - Know who has access

---

## Troubleshooting

### Server Won't Start

**Problem:** "Address already in use" error

**Solutions:**
- Another process is using port 23
- Try a different port: `consoleserver -p 2323`
- On Linux/Mac, port 23 requires root: `sudo` or use port > 1024
- Stop the conflicting process

### Can't Connect

**Problem:** "Connection refused" or timeout

**Solutions:**
1. Verify server is running: check MeerK40t console
2. Check correct port number
3. Verify IP address (use `ipconfig` or `ifconfig`)
4. Check firewall allows the port
5. Try connecting locally first: `telnet localhost 23`

### Commands Not Executing

**Problem:** Commands typed but no response

**Solutions:**
1. Check you pressed Enter after command
2. Verify command syntax (try `help`)
3. Check MeerK40t main application is running
4. Look for error messages in output
5. Try reconnecting

### Garbled Output

**Problem:** Strange characters or formatting issues

**Solutions:**
1. Use proper telnet client (not raw TCP)
2. Set terminal encoding to UTF-8
3. Check line ending settings (CRLF vs LF)
4. Try different telnet client

### Connection Drops

**Problem:** Connection randomly disconnects

**Solutions:**
1. Check network stability
2. Look for timeout settings in client
3. Check if server was restarted
4. Review MeerK40t console for errors

### Multiple Connections Interfering

**Problem:** Commands from different sessions conflict

**Solutions:**
1. This is expected behavior - all sessions share same console
2. Coordinate between sessions
3. Use different console servers on different ports
4. Use silent mode (`-s`) for automation sessions

---

## Comparison with Web Interface

| Feature | Console Server (Telnet) | Web Interface |
|---------|------------------------|---------------|
| **Interface** | Text-based | Visual/Graphical |
| **Bandwidth** | Very low | Moderate |
| **Automation** | Excellent | Good |
| **Monitoring** | Real-time text | Real-time GUI |
| **Client** | Telnet | Web browser |
| **Scripting** | Easy | Moderate |
| **User-friendly** | Technical | Beginner-friendly |
| **Job management** | Commands | Buttons/UI |
| **Multi-line commands** | Yes (with `\|`) | No |
| **Default Port** | 23 | 2080 |

**When to use Console Server:**
- Automation and scripting
- Headless operation
- Low-bandwidth connections
- Integration with other systems
- Command-line workflows
- Multiple concurrent operations

**When to use Web Interface:**
- Visual job monitoring
- Beginner-friendly control
- Job management with buttons
- Progress bars and status display
- Modern web browser access
- Camera integration (future)

---

## Related Documentation

- [Web Interface](Web-Interface.md) - Browser-based control panel
- [Console Commands](Console-Commands.md) - Complete command reference
- [Network Services](Network-Services.md) - Other network features
- [Automation Guide](Automation.md) - Advanced automation examples
- [Security Best Practices](Security.md) - General security guidelines

---

## Support

If you encounter issues or have questions:

1. Check the [Troubleshooting](#troubleshooting) section above
2. Visit the [MeerK40t GitHub Issues](https://github.com/meerk40t/meerk40t/issues)
3. Join the community discussions
4. Review console output for error messages

---

## Technical Details

### Protocol

- **Transport:** TCP
- **Protocol:** Telnet (RFC 854)
- **Line endings:** `\r\n` (CRLF)
- **Encoding:** UTF-8
- **Authentication:** None
- **Encryption:** None

### Server Implementation

- Based on Python's `socket` module
- Threaded connection handler for each client
- Non-blocking accept with timeout
- Graceful shutdown on module close

### Command Processing

1. Commands are buffered until newline (`\n`)
2. Pipe character (`|`) splits into multiple commands
3. Each command is executed in sequence
4. Output is streamed to all connected clients (if not silent)

---

**Last Updated:** December 2025  
**MeerK40t Version:** 0.9.x+

# MeerK40t Web Interface

The MeerK40t Web Interface provides a browser-based control panel for monitoring and controlling your laser cutter remotely. Access the full power of MeerK40t's console commands, job management, and device control from any web browser on your local network.

## Table of Contents

- [Overview](#overview)
- [Starting the Web Server](#starting-the-web-server)
- [Accessing the Interface](#accessing-the-interface)
- [Features](#features)
- [Command Execution](#command-execution)
- [API Usage](#api-usage)
- [Security Considerations](#security-considerations)
- [Troubleshooting](#troubleshooting)

---

## Overview

The web interface provides:
- **Real-time job monitoring** - View active and queued laser jobs with progress
- **Console command execution** - Run any MeerK40t console command
- **Device controls** - Pause, resume, and emergency stop
- **Job management** - Stop, remove, or manage individual jobs
- **Console output** - View recent console messages with ANSI color support
- **Auto-refresh** - Updates every 5 seconds (pausable)
- **Command history** - Quick access to recently executed commands

---

## Starting the Web Server

### From the GUI

1. Open MeerK40t
2. Navigate to **Menu → Network → Web Server**
3. Configure the port and bind address if needed
4. Click **Start Server**

### From the Console

```
webserver 8080
```

This starts the web server on port 8080. Default port is 23 if not specified.

### From Command Line

```bash
python meerk40t.py --execute "webserver 8080"
```

Or add to your startup configuration.

---

## Accessing the Interface

Once the server is running, open a web browser and navigate to:

```
http://localhost:8080
```

Replace `8080` with your configured port number. If you're accessing from another device on the network, replace `localhost` with your computer's IP address:

```
http://192.168.1.100:8080
```

**Note:** By default, the server binds to `127.0.0.1` (localhost only) for security. To allow remote access, you must configure the bind address to `0.0.0.0` when starting the server.

---

## Features

### 1. Job Monitoring

The main interface displays:
- **Job ID** - Display index of each job
- **Status** - Running, Queued, Paused, Error, or Idle
- **Progress** - Visual progress bar and percentage
- **Elapsed Time** - Time since job started
- **Device** - Which laser device is handling the job

### 2. Device Controls

Control your laser device directly from the web interface:
- **⏸ Pause** - Pause the device (affects all jobs)
- **▶ Resume** - Resume from pause
- **⏹ Stop** - Emergency stop (halts all operations)

### 3. Job Controls

Individual job operations:
- **Stop Job** - Stop a specific job
- **Remove Job** - Remove job from queue

### 4. Console Commands

Execute any MeerK40t console command:
- Type commands in the text area
- Press **Ctrl+Enter** to submit quickly
- Press **ESC** to clear the input
- Select from command history dropdown

### 5. Console Output

View the last 50 console messages with:
- ANSI color support (colors preserved from terminal)
- Auto-scroll to bottom
- Real-time updates

### 6. Auto-Refresh

- Updates every 5 seconds automatically
- Countdown timer shows time until next refresh
- **⏸** button to pause/resume auto-refresh
- **↻** button for manual refresh
- Auto-pauses when typing commands

---

## Command Execution

### Via Web Interface

1. Type your command in the "Console Commands" section
2. Click **Execute Command** or press **Ctrl+Enter**
3. View results in the console output section

Examples:
```
help
status
circle 1in 1in 0.5in
home
pause
resume
```

### Via URL Parameters (GET)

Execute commands by passing them as URL parameters:

```
http://localhost:8080/?cmd=help
http://localhost:8080/?cmd=status
http://localhost:8080/?cmd=circle%201in%201in%200.5in
```

**Note:** Special characters must be URL-encoded (spaces as `%20`, etc.).

### Via POST Requests

Submit commands via HTTP POST with form data:

```bash
curl -X POST http://localhost:8080/ -d "cmd=help"
curl -X POST http://localhost:8080/ -d "cmd=status"
```

---

## API Usage

The web interface can be used programmatically for automation and integration.

### GET Requests

#### Execute a Command

```http
GET /?cmd=<command> HTTP/1.1
Host: localhost:8080
```

Example:
```bash
curl "http://localhost:8080/?cmd=help"
```

Returns the full HTML page with command execution result.

### POST Requests

#### Execute a Console Command

```http
POST / HTTP/1.1
Host: localhost:8080
Content-Type: application/x-www-form-urlencoded

cmd=<command>
```

Example:
```bash
curl -X POST http://localhost:8080/ \
     -H "Content-Type: application/x-www-form-urlencoded" \
     -d "cmd=status"
```

#### Control a Job

```http
POST / HTTP/1.1
Host: localhost:8080
Content-Type: application/x-www-form-urlencoded

job_cmd=<job_id>:<operation>
```

Operations:
- `stop_job` - Stop the specific job
- `remove_job` - Remove job from queue
- `pause_device` - Pause the device
- `resume_device` - Resume the device

Examples:
```bash
# Stop job #1
curl -X POST http://localhost:8080/ \
     -d "job_cmd=1:stop_job"

# Remove job #2 from queue
curl -X POST http://localhost:8080/ \
     -d "job_cmd=2:remove_job"

# Pause the device
curl -X POST http://localhost:8080/ \
     -d "job_cmd=1:pause_device"
```

### Response Format

All requests return HTML pages. For programmatic access, you may want to:
- Parse the HTML response
- Use the console output section
- Build a dedicated API endpoint (future enhancement)

---

## Security Considerations

### Default Bind Address

By default, the web server binds to `127.0.0.1` (localhost only), which means:
- ✅ Only accessible from the same computer
- ✅ Safe for local development and testing
- ❌ Not accessible from other devices on your network

### Remote Access

To allow remote access from other devices:

1. Bind to all interfaces: `0.0.0.0`
2. Configure firewall rules if needed
3. **⚠️ WARNING:** This exposes your laser cutter to your entire network

**Security Risks:**
- Anyone on your network can control your laser
- No authentication or authorization
- No encryption (HTTP, not HTTPS)
- Commands execute with full MeerK40t permissions

**Recommendations:**
- Use only on trusted networks (home LAN)
- Do not expose to the internet
- Consider using a VPN for remote access
- Monitor the console output for unexpected activity
- Use the emergency stop if needed

### Best Practices

1. **Keep it local** - Use `127.0.0.1` unless you specifically need remote access
2. **Trusted networks only** - Only use on networks you control
3. **Firewall rules** - Block the port from untrusted networks
4. **Physical security** - Keep emergency stop accessible
5. **Monitor activity** - Watch console output for unauthorized commands

---

## Troubleshooting

### Server Won't Start

**Problem:** "Address already in use" error

**Solution:** 
- Another process is using the port
- Try a different port: `webserver 8081`
- Or stop the conflicting process

### Can't Access from Other Devices

**Problem:** Connection refused or timeout

**Solutions:**
1. Check bind address is `0.0.0.0` (not `127.0.0.1`)
2. Check firewall allows connections to the port
3. Use correct IP address of host computer
4. Ensure both devices are on same network

### Commands Not Executing

**Problem:** Commands typed but nothing happens

**Solutions:**
1. Check console output for error messages
2. Verify command syntax (try `help` command)
3. Ensure device is connected and initialized
4. Check MeerK40t main application is running

### Page Not Updating

**Problem:** Job status or console not updating

**Solutions:**
1. Check auto-refresh is not paused
2. Manually refresh with ↻ button
3. Hard refresh browser (Ctrl+F5)
4. Check network connection

### Jobs Not Showing

**Problem:** No jobs visible in job list

**Solutions:**
1. Ensure jobs are actually queued (check main application)
2. Refresh the page
3. Check device is selected and active
4. Try executing a simple command: `circle 1in 1in 0.5in`

---

## Configuration Options

### Port Configuration

Default: `23`

Change with:
```
webserver <port>
```

Common ports:
- `80` - Standard HTTP (requires admin/root on Linux)
- `8080` - Common alternative HTTP port
- `8000` - Common development port
- `3000` - Common Node.js convention

### Bind Address Configuration

Default: `127.0.0.1` (localhost only)

Options:
- `127.0.0.1` - Local only (secure)
- `0.0.0.0` - All interfaces (allow remote access)

**Note:** Bind address configuration may need to be set programmatically or in configuration files (check MeerK40t documentation).

---

## Advanced Usage

### Automation Scripts

Use curl or similar tools to automate laser operations:

```bash
#!/bin/bash
# Simple automation script

# Check status
curl "http://localhost:8080/?cmd=status"

# Home the device
curl -X POST http://localhost:8080/ -d "cmd=home"

# Load and execute a job
curl -X POST http://localhost:8080/ -d "cmd=open%20myfile.svg"
curl -X POST http://localhost:8080/ -d "cmd=laser"
```

### Integration with Other Tools

The web interface can be integrated with:
- **Home automation systems** (Home Assistant, Node-RED)
- **Monitoring dashboards** (Grafana, custom web apps)
- **IoT platforms** (MQTT bridges, webhooks)
- **Scheduling tools** (cron jobs, task schedulers)

Example Node-RED flow:
```javascript
// HTTP Request node
{
    "method": "POST",
    "url": "http://localhost:8080/",
    "payload": "cmd=status"
}
```

### Parsing Console Output

For programmatic access, parse the HTML response:

```python
import requests
from bs4 import BeautifulSoup

response = requests.get("http://localhost:8080/?cmd=status")
soup = BeautifulSoup(response.text, 'html.parser')
console_output = soup.find('div', {'id': 'console-output'})
print(console_output.get_text())
```

---

## Future Enhancements

Potential improvements for the web interface:

- [ ] REST API endpoints (JSON responses)
- [ ] WebSocket support for real-time updates
- [ ] Authentication and authorization
- [ ] HTTPS/TLS support
- [ ] Multi-user support
- [ ] Camera feed integration
- [ ] File upload functionality
- [ ] Job template management
- [ ] Settings configuration interface
- [ ] Mobile-responsive design improvements
- [ ] Dark mode theme

---

## Related Documentation

- [Console Commands](Console-Commands.md) - Complete list of available commands
- [Network Services](Network-Services.md) - Other network features
- [Remote Control](Remote-Control.md) - Alternative remote control methods
- [Security Best Practices](Security.md) - General security guidelines

---

## Support

If you encounter issues or have questions:

1. Check the [Troubleshooting](#troubleshooting) section above
2. Visit the [MeerK40t GitHub Issues](https://github.com/meerk40t/meerk40t/issues)
3. Join the community discussions
4. Check the console output for error messages

---

**Last Updated:** December 2025  
**MeerK40t Version:** 0.9.x+

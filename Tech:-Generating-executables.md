**First and foremeost: MeerK40t is a Python application - there's no time/performance benefit of running an executable versus running from source!**

## Overview

MeerK40t can be built into standalone executables for Windows, Linux, and macOS using PyInstaller. The build process involves several steps including plugin preparation, file renaming, and PyInstaller execution.

## Prerequisites

### Required Software

- **Python 3.6+** - Python environment with MeerK40t installed from source
- **PyInstaller** - Install via `pip install pyinstaller`
- **ImageMagick** - Required for icon generation (all platforms)
  - Windows: Download from https://imagemagick.org and add to PATH
  - Linux: `sudo apt-get install imagemagick` (Ubuntu/Debian) or equivalent
  - macOS: `brew install imagemagick`

### Build Environment Setup

The build scripts assume you have a working Python environment where you can run MeerK40t from source:

```bash
# Install MeerK40t in development mode
pip install -r requirements.txt
pip install -r requirements-dev.txt  # Optional: for development
```

## Build Process Overview

The build process follows these steps:

1. **Plugin Preparation**: Swap external plugins file for build version
2. **File Renaming**: Rename `meerk40t.py` to `mk40t.py` (PyInstaller naming conflict)
3. **PyInstaller Execution**: Run PyInstaller with platform-specific spec file
4. **Cleanup**: Restore original file names and plugin files

## Windows Build

### Using Build Script

The easiest way to build on Windows:

```cmd
tools\build_win.cmd
```

### Manual Build Process

If you need to build manually:

```cmd
REM 1. Prepare plugins
move meerk40t\external_plugins.py meerk40t\external_plugins.unused
move meerk40t\external_plugins_build.py meerk40t\external_plugins.py

REM 2. Rename main file (PyInstaller naming conflict)
move meerk40t.py mk40t.py

REM 3. Run PyInstaller
pyinstaller .github\workflows\win\meerk40t.spec

REM 4. Restore files
move mk40t.py meerk40t.py
move meerk40t\external_plugins.py meerk40t\external_plugins_build.py
move meerk40t\external_plugins.unused meerk40t\external_plugins.py
```

### Windows Build Variants

**Standard Build** (`.github/workflows/win/meerk40t.spec`):
- Includes basic dependencies
- Hidden imports: `usb`, `wx._adv`, `wx._xml`, `barcodes`
- Includes libusb0.dll
- Includes translation files (.mo) for multiple languages

**All Features Build** (`.github/workflows/win/meerk40t-all.spec`):
- Includes all optional features
- Hidden imports: `usb`, `wx._adv`, `wx._xml`, `barcodes`, `potrace`, `pyclipr`, `numba`
- Includes libusb0.dll, libusb-1.0.dll, libusb-1.0.lib
- Includes all translation files

### Windows Executable Output

- **Location**: `dist/MeerK40t.exe`
- **Type**: Single-file executable (console=False, windowed)
- **Icon**: Uses `meerk40t.ico` (must be generated first)
- **Version Info**: Embedded from `.github/workflows/win/file_version.txt`

## Linux Build

### Using Build Script

```bash
chmod +x tools/build.sh
./tools/build.sh
```

The script automatically detects PyInstaller location:
- Checks `venv/bin/pyinstaller` first
- Falls back to `~/.local/bin/pyinstaller`
- Finally uses system `pyinstaller`

### Manual Build Process

```bash
# 1. Prepare plugins
mv meerk40t/external_plugins.py meerk40t/external_plugins.unused
mv meerk40t/external_plugins_build.py meerk40t/external_plugins.py

# 2. Rename main file
mv meerk40t.py mk40t.py

# 3. Run PyInstaller
pyinstaller .github/workflows/linux/meerk40t.spec

# 4. Restore files
mv mk40t.py meerk40t.py
mv meerk40t/external_plugins.py meerk40t/external_plugins_build.py
mv meerk40t/external_plugins.unused meerk40t/external_plugins.py

# 5. Rename output directory
mv dist/MeerK40t dist/MeerK40t-Linux-Ubuntu-22.04
```

### Linux Build Configuration

**Standard Build** (`.github/workflows/linux/meerk40t.spec`):
- Hidden imports: `usb`, `wx._adv`, `wx._xml`, `barcodes`, `potrace`
- Includes all translation files
- UPX compression enabled
- Console disabled (windowed mode)

### Linux Executable Output

- **Location**: `dist/MeerK40t` (renamed to `dist/MeerK40t-Linux-Ubuntu-22.04`)
- **Type**: Single-file executable
- **Icon**: Uses `meerk40t.ico`

## macOS Build

### Using Build Script

```bash
chmod +x tools/build.sh
./tools/build.sh
```

### Manual Build Process

macOS builds require additional steps:

```bash
# 1. Generate icons first
tools/build_icon.sh "0.9.75"  # Use version number
cp meerk40t.icns .github/workflows/mac/meerk40t.icns

# 2. Prepare plugins
cd meerk40t
mv external_plugins.py external_plugins.unused
mv external_plugins_build.py external_plugins.py
cd ..

# 3. Rename main file
mv meerk40t.py mk40t.py

# 4. Run PyInstaller
pyinstaller \
  --hidden-import wx._adv \
  --hidden-import wx._xml \
  --hidden-import meerk40t \
  --windowed \
  --noconfirm \
  -i .github/workflows/mac/meerk40t.icns \
  --add-data 'locale/:locale/' \
  --name MeerK40t \
  mk40t.py

# 5. Restore files
mv mk40t.py meerk40t.py
cd meerk40t
mv external_plugins.py external_plugins_build.py
mv external_plugins.unused external_plugins.py
cd ..
```

### macOS Build Notes

- Requires `.icns` icon file (not `.ico`)
- Uses `--windowed` flag for GUI application
- Includes locale directory as data
- May require code signing for distribution
- Universal2 architecture builds are not currently supported

## Icon Generation

Icons must be generated before building executables. The icon generation process creates platform-specific icon files with version information embedded.

### Windows Icon Generation

```cmd
tools\build_icon.cmd 0.9.75
```

This creates `meerk40t.ico` with:
- Multiple sizes: 16x16, 32x32, 48x48, 64x64, 128x128, 256x256
- Version number overlaid in red text
- Transparent background (green1 color removed)

### Linux/macOS Icon Generation

```bash
tools/build_icon.sh 0.9.75
```

This creates:
- `meerk40t.ico` - Windows icon
- `meerk40t.icns` - macOS icon (if iconutil available)
- `meerk40t.png` - 256x256 PNG for AppImage

**Requirements**:
- ImageMagick installed (`convert` command available)
- On macOS: Xcode command line tools for `.icns` generation (`xcode-select --install`)

## External Plugins in Builds

### The Problem

PyInstaller creates "frozen" executables that don't have access to Python entry points. External plugins loaded via entry points won't work in frozen builds.

### The Solution

The build process swaps `external_plugins.py` with `external_plugins_build.py`:

- **`external_plugins.py`**: Dynamically loads plugins via entry points (source builds)
- **`external_plugins_build.py`**: Hardcoded list of approved plugins (frozen builds)

### Checking if Running Frozen

Code can check if running in a frozen build:

```python
import sys

if getattr(sys, "frozen", False):
    # Running in PyInstaller executable
    # External plugins are disabled
else:
    # Running from source
    # External plugins can be loaded
```

### Adding Plugins to Builds

To include an external plugin in builds:

1. Add import and append to `meerk40t/external_plugins_build.py`
2. Ensure plugin is installed in build environment
3. Add to `hiddenimports` in spec file if needed

Example from `external_plugins_build.py`:
```python
from barcodes.main import plugin as barplugin
plugins.append(barplugin)
```

## PyInstaller Spec Files

Spec files are located in `.github/workflows/{platform}/`:

- **Windows**: `.github/workflows/win/meerk40t.spec`
- **Linux**: `.github/workflows/linux/meerk40t.spec`

### Spec File Structure

```python
a = Analysis(['../../../mk40t.py'],
             pathex=['../../../build/meerk40t-import'],
             binaries=[...],      # DLLs and binary files
             datas=[...],         # Data files (translations)
             hiddenimports=[...], # Modules PyInstaller misses
             ...)

exe = EXE(pyz,
          a.scripts,
          a.binaries,
          a.zipfiles,
          a.datas,
          [],
          name='MeerK40t',
          console=False,          # Windowed mode
          upx=True,               # UPX compression
          icon='...',             # Icon file
          version='...')          # Version info (Windows)
```

### Common Spec File Modifications

**Adding Hidden Imports**:
```python
hiddenimports=['usb', 'wx._adv', 'wx._xml', 'barcodes', 'new_module']
```

**Adding Binary Files**:
```python
binaries=[
    ('./libusb0.dll', '.'),
    ('./other.dll', '.'),
]
```

**Adding Data Files**:
```python
a.datas += [('locale/de/LC_MESSAGES/meerk40t.mo', 'locale/de/LC_MESSAGES/meerk40t.mo', 'DATA')]
```

## Troubleshooting

### Common Issues

**1. PyInstaller Naming Conflict**
- **Problem**: `meerk40t.py` conflicts with `meerk40t` package name
- **Solution**: Build scripts automatically rename to `mk40t.py` during build

**2. Missing Modules**
- **Problem**: Import errors in executable
- **Solution**: Add missing modules to `hiddenimports` in spec file

**3. Missing DLLs**
- **Problem**: USB or other libraries not found
- **Solution**: Add DLL files to `binaries` section in spec file

**4. Antivirus False Positives**
- **Problem**: Antivirus flags executable during build
- **Solution**: This is a known issue with PyInstaller. Add exception or use different AV

**5. Icon Not Found**
- **Problem**: Build fails with icon error
- **Solution**: Generate icons first using `build_icon` scripts

**6. External Plugins Not Working**
- **Problem**: External plugins don't load in executable
- **Solution**: This is expected - external plugins are disabled in frozen builds. Use `external_plugins_build.py` for hardcoded plugins

### Debugging Builds

**Enable Console Output**:
Change `console=False` to `console=True` in spec file to see error messages.

**Check PyInstaller Logs**:
PyInstaller creates detailed logs in `build/` directory.

**Test Import Detection**:
```bash
pyinstaller --collect-all meerk40t mk40t.py
```
This shows what PyInstaller detects.

## CI/CD Builds

The project uses GitHub Actions for automated builds:

- **Windows**: `.github/workflows/win.yml`, `win-all.yml`, `win-minimal.yml`
- **Linux**: `.github/workflows/ubuntu.yml`, `appimage.yml`
- **macOS**: `.github/workflows/macos-preliminary.yml`, `mac11_pyinst.yml`

These workflows handle:
- Environment setup
- Dependency installation
- Icon generation
- Build execution
- Artifact creation

## Best Practices

1. **Always generate icons first** - Icons are required for builds
2. **Test builds before committing** - Ensure spec files work locally
3. **Keep spec files in sync** - Update all platforms when adding dependencies
4. **Document hidden imports** - Comment why each hidden import is needed
5. **Version icons** - Include version number in icon generation
6. **Clean build directory** - Remove `build/` and `dist/` between builds for clean state

## File Locations Reference

- **Build scripts**: `tools/build_win.cmd`, `tools/build.sh`
- **Icon scripts**: `tools/build_icon.cmd`, `tools/build_icon.sh`
- **Spec files**: `.github/workflows/{platform}/meerk40t.spec`
- **Plugin files**: `meerk40t/external_plugins.py`, `meerk40t/external_plugins_build.py`
- **Icons**: `meerk40t.ico`, `meerk40t.icns`, `meerk40t.png`
- **Output**: `dist/MeerK40t.exe` (Windows), `dist/MeerK40t` (Linux)

## See Also

- [PyInstaller Documentation](https://pyinstaller.org/)
- [ImageMagick Documentation](https://imagemagick.org/)
- Build workflow files in `.github/workflows/`


**Last Updated**: December 2025

A comprehensive guide for setting up a MeerK40t development environment on Windows, Linux, and macOS. This guide covers everything from initial setup through your first pull request.

---

## Table of Contents

1. [Overview](#overview)
2. [Prerequisites](#prerequisites)
3. [Platform-Specific Setup](#platform-specific-setup)
   - [Windows Setup](#windows-setup)
   - [Linux Setup](#linux-setup)
   - [macOS Setup](#macos-setup)
4. [IDE Recommendations](#ide-recommendations)
5. [Getting the Source Code](#getting-the-source-code)
6. [Installing Dependencies](#installing-dependencies)
7. [Running MeerK40t from Source](#running-meerk40t-from-source)
8. [Development Workflow](#development-workflow)
9. [Code Quality Tools](#code-quality-tools)
10. [Testing](#testing)
11. [Understanding Pull Requests](#understanding-pull-requests)
12. [Creating Your First Pull Request](#creating-your-first-pull-request)
13. [Best Practices](#best-practices)
14. [Troubleshooting](#troubleshooting)
15. [Resources](#resources)

---

## Overview

MeerK40t is a Python-based laser cutting software with a wxPython GUI. To contribute to MeerK40t, you'll need:

- **Python 3.8+** (3.9-3.11 recommended)
- **Git** for version control
- **IDE/Text Editor** with Python support
- **Required Python libraries** (wxPython, numpy, Pillow, etc.)
- **GitHub account** for contributing

**Development Process Overview**:
```
1. Fork repository on GitHub
2. Clone your fork locally
3. Create a feature branch
4. Make changes and test
5. Commit changes with clear messages
6. Push to your fork
7. Create Pull Request
8. Address review feedback
9. Merge (by maintainer)
```

---

## Prerequisites

### Skills Recommended
- Basic Python knowledge
- Basic Git/GitHub understanding
- Familiarity with command line/terminal
- Understanding of version control concepts

### Accounts Needed
- **GitHub Account**: Sign up at [github.com](https://github.com)
- **Git Configuration**: Set your name and email
  ```bash
  git config --global user.name "Your Name"
  git config --global user.email "your.email@example.com"
  ```

---

## Platform-Specific Setup

### Windows Setup

#### 1. Install Python

**Option A: Official Python Installer (Recommended)**

1. Download Python 3.9-3.11 from [python.org](https://www.python.org/downloads/)
2. Run installer
3. **IMPORTANT**: Check "Add Python to PATH" during installation
4. Verify installation:
   ```powershell
   python --version
   pip --version
   ```

**Option B: Microsoft Store**

1. Open Microsoft Store
2. Search "Python 3.11"
3. Install Python 3.11
4. Verify installation as above

**Option C: Chocolatey (Package Manager)**

```powershell
# Install Chocolatey first (run as Administrator)
Set-ExecutionPolicy Bypass -Scope Process -Force
[System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072
iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))

# Install Python
choco install python311
```

#### 2. Install Git

**Option A: Official Git Installer**

1. Download from [git-scm.com](https://git-scm.com/download/win)
2. Run installer (default options are fine)
3. Verify:
   ```powershell
   git --version
   ```

**Option B: GitHub Desktop**

1. Download [GitHub Desktop](https://desktop.github.com/)
2. Install and sign in with your GitHub account
3. Git command-line tools are included

**Option C: Chocolatey**

```powershell
choco install git
```

#### 3. Install C++ Build Tools (Required for some dependencies)

wxPython and some other packages may require C++ build tools:

1. Download [Visual Studio Build Tools](https://visualstudio.microsoft.com/downloads/#build-tools-for-visual-studio-2022)
2. Run installer
3. Select "Desktop development with C++"
4. Install (this may take a while)

**Alternative**: Install full Visual Studio Community (includes Build Tools)

#### 4. Windows-Specific Notes

- **PowerShell vs CMD**: PowerShell is recommended (comes with Windows)
- **Path Issues**: If `python` command not found, add Python to PATH manually:
  - Search "Environment Variables" in Start Menu
  - Edit "Path" variable
  - Add Python installation directory (e.g., `C:\Users\YourName\AppData\Local\Programs\Python\Python311`)
- **Long Path Support**: Enable if you encounter path length issues:
  ```powershell
  # Run as Administrator
  New-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\FileSystem" -Name "LongPathsEnabled" -Value 1 -PropertyType DWORD -Force
  ```

---

### Linux Setup

#### 1. Install Python

**Ubuntu/Debian**:
```bash
# Update package list
sudo apt update

# Install Python 3.11 and development headers
sudo apt install python3.11 python3.11-dev python3.11-venv python3-pip

# Verify
python3.11 --version
pip3 --version
```

**Fedora/RHEL/CentOS**:
```bash
# Install Python
sudo dnf install python3.11 python3.11-devel python3-pip

# Verify
python3.11 --version
pip3 --version
```

**Arch Linux**:
```bash
# Install Python
sudo pacman -S python python-pip

# Verify
python --version
pip --version
```

#### 2. Install Git

```bash
# Ubuntu/Debian
sudo apt install git

# Fedora/RHEL/CentOS
sudo dnf install git

# Arch Linux
sudo pacman -S git

# Verify
git --version
```

#### 3. Install Build Dependencies

wxPython requires GTK+ and other development libraries:

**Ubuntu/Debian**:
```bash
sudo apt install build-essential libgtk-3-dev libnotify-dev \
                 libsdl2-dev libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev \
                 libwebkit2gtk-4.0-dev libjpeg-dev libtiff-dev \
                 libmspack-dev libsecret-1-dev
```

**Fedora/RHEL/CentOS**:
```bash
sudo dnf install gcc gcc-c++ make gtk3-devel libnotify-devel \
                 SDL2-devel gstreamer1-devel gstreamer1-plugins-base-devel \
                 webkit2gtk3-devel libjpeg-turbo-devel libtiff-devel
```

**Arch Linux**:
```bash
sudo pacman -S base-devel gtk3 gstreamer webkit2gtk libjpeg-turbo libtiff
```

#### 4. Install USB Device Access (for K40 lasers)

```bash
# Add your user to dialout group for USB access
sudo usermod -a -G dialout $USER

# You may need to log out and back in for this to take effect
```

#### 5. Linux-Specific Notes

- **Python Command**: Use `python3` instead of `python` on most Linux systems
- **pip Command**: Use `pip3` instead of `pip`
- **Virtual Environments**: Highly recommended on Linux to avoid system Python conflicts
- **X11/Wayland**: MeerK40t GUI works on both, but X11 is more tested

---

### macOS Setup

#### 1. Install Xcode Command Line Tools

```bash
xcode-select --install
```

Follow the prompts to install.

#### 2. Install Homebrew (Package Manager)

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Follow the instructions to add Homebrew to your PATH.

#### 3. Install Python

```bash
# Install Python via Homebrew
brew install python@3.11

# Verify
python3.11 --version
pip3 --version
```

**Alternative**: Download from [python.org](https://www.python.org/downloads/macos/)

#### 4. Install Git

```bash
# Install Git via Homebrew
brew install git

# Or use the one included with Xcode Command Line Tools
git --version
```

#### 5. macOS-Specific Notes

- **Python Versions**: macOS comes with Python 2.7 (deprecated) - always use `python3`
- **Gatekeeper**: You may need to allow unsigned packages: System Preferences → Security & Privacy
- **USB Permissions**: May need to grant Terminal access to USB devices
- **Rosetta 2** (Apple Silicon): Some dependencies may require Rosetta 2:
  ```bash
  softwareupdate --install-rosetta
  ```

---

## IDE Recommendations

Choose an IDE based on your preferences. All work well with MeerK40t:

### Visual Studio Code (Recommended for Beginners)

**Why**:
- Free, lightweight, extensible
- Excellent Python support
- Integrated terminal, Git, and debugging
- Cross-platform

**Installation**:
- Download from [code.visualstudio.com](https://code.visualstudio.com/)
- Install Python extension from Microsoft

**Recommended Extensions**:
- **Python** (Microsoft) - Essential
- **Pylance** (Microsoft) - Enhanced language server
- **GitLens** - Advanced Git integration
- **Black Formatter** - Code formatting
- **isort** - Import sorting
- **autoDocstring** - Generate docstrings

**Configuration for MeerK40t**:
```json
{
    "python.defaultInterpreterPath": "python3",
    "python.linting.enabled": true,
    "python.linting.flake8Enabled": true,
    "python.formatting.provider": "black",
    "editor.formatOnSave": true,
    "python.testing.unittestEnabled": true,
    "python.testing.unittestArgs": [
        "-v",
        "-s",
        "./test",
        "-p",
        "test_*.py"
    ]
}
```

### PyCharm (Professional IDE)

**Why**:
- Full-featured Python IDE
- Advanced debugging, profiling
- Built-in database tools
- Excellent refactoring

**Installation**:
- Community Edition (Free): [jetbrains.com/pycharm/download](https://www.jetbrains.com/pycharm/download/)
- Professional Edition (Paid, free for students)

**Configuration**:
- Open MeerK40t directory
- PyCharm will auto-detect virtual environments
- Set interpreter: Settings → Project → Python Interpreter

### Sublime Text (Lightweight)

**Why**:
- Very fast, minimal
- Excellent for quick edits
- Package ecosystem

**Installation**:
- Download from [sublimetext.com](https://www.sublimetext.com/)
- Install Package Control
- Install Anaconda plugin for Python

### Vim/Neovim (Command Line Power Users)

**Why**:
- Extremely lightweight
- Available on all platforms
- Powerful once learned

**Setup**:
```bash
# Install vim-plug for plugin management
curl -fLo ~/.vim/autoload/plug.vim --create-dirs \
    https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim

# Add to ~/.vimrc:
call plug#begin()
Plug 'dense-analysis/ale'           " Linting
Plug 'davidhalter/jedi-vim'        " Python completion
Plug 'tpope/vim-fugitive'          " Git integration
call plug#end()
```

---

## Getting the Source Code

### 1. Fork the Repository

1. Go to [github.com/meerk40t/meerk40t](https://github.com/meerk40t/meerk40t)
2. Click the **Fork** button (top right)
3. This creates a copy under your GitHub account: `https://github.com/YOUR_USERNAME/meerk40t`

**Why Fork?**
- You can't push directly to the main repository
- Your fork is where you'll push your changes
- Pull requests are created from your fork to the main repo

### 2. Clone Your Fork

**Via Command Line**:
```bash
# Clone your fork
git clone https://github.com/YOUR_USERNAME/meerk40t.git
cd meerk40t

# Add upstream remote (to sync with main repo)
git remote add upstream https://github.com/meerk40t/meerk40t.git

# Verify remotes
git remote -v
# Should show:
# origin    https://github.com/YOUR_USERNAME/meerk40t.git (fetch)
# origin    https://github.com/YOUR_USERNAME/meerk40t.git (push)
# upstream  https://github.com/meerk40t/meerk40t.git (fetch)
# upstream  https://github.com/meerk40t/meerk40t.git (push)
```

**Via GitHub Desktop**:
1. Open GitHub Desktop
2. File → Clone Repository
3. Select your fork from the list
4. Choose local path
5. Click "Clone"

### 3. Configure Git

```bash
# Set your identity (if not already done)
git config user.name "Your Name"
git config user.email "your.email@example.com"

# Optional: Set default branch name to 'main'
git config --global init.defaultBranch main
```

---

## Installing Dependencies

### 1. Create Virtual Environment (Recommended)

Virtual environments isolate your project dependencies from system Python.

**Windows (PowerShell)**:
```powershell
# Create virtual environment
python -m venv venv

# Activate
.\venv\Scripts\Activate.ps1

# If you get execution policy error:
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

**Linux/macOS**:
```bash
# Create virtual environment
python3 -m venv venv

# Activate
source venv/bin/activate
```

**Deactivate** (when done):
```bash
deactivate
```

**Why Use Virtual Environments?**
- Isolates project dependencies
- Prevents version conflicts
- Easy to recreate environment
- Safe to delete and recreate

### 2. Upgrade pip

```bash
# Upgrade pip to latest version
python -m pip install --upgrade pip
```

### 3. Install MeerK40t Dependencies

**Option A: Install Everything (Recommended for Development)**:
```bash
# Install all dependencies including optional and dev tools
pip install -e .[all]
pip install -r requirements-dev.txt
```

**Option B: Core Dependencies Only**:
```bash
# Install required dependencies
pip install -r requirements.txt
```

**Option C: No GUI (Headless/Server)**:
```bash
# Install without wxPython (for testing cutplan algorithms, etc.)
pip install -r requirements-nogui.txt
```

### 4. Platform-Specific Optional Dependencies

**Windows**:
```bash
pip install -r requirements-optional-win.txt
```

**Linux**:
```bash
pip install -r requirements-optional-linux.txt
```

**macOS**:
```bash
pip install -r requirements-optional-macos.txt
```

### 5. Development Tools

```bash
# Install development tools (linting, formatting, testing)
pip install -r requirements-dev.txt

# This installs:
# - pytest (testing framework)
# - flake8 (linting)
# - black (code formatting)
# - isort (import sorting)
# - mypy (type checking)
# - polib (translation tools)
# - chardet (encoding detection)
```

### 6. Verify Installation

```bash
# Check installed packages
pip list

# Key packages should include:
# - wxPython
# - numpy
# - Pillow
# - pyusb
# - pyserial
# - ezdxf
# - opencv-python-headless
```

---

## Running MeerK40t from Source

### Basic Execution

**Windows (PowerShell)**:
```powershell
# Ensure virtual environment is activated
.\venv\Scripts\Activate.ps1

# Run MeerK40t with GUI
python meerk40t.py

# Or use module syntax
python -m meerk40t.main
```

**Linux/macOS**:
```bash
# Ensure virtual environment is activated
source venv/bin/activate

# Run MeerK40t with GUI
python3 meerk40t.py

# Or use module syntax
python3 -m meerk40t.main
```

### Command Line Options

```bash
# Display help
python meerk40t.py --help

# Run without GUI (console mode)
python meerk40t.py --no-gui

# Execute a console command
python meerk40t.py --execute "help"

# Run in console mode
python meerk40t.py --console

# Disable plugins
python meerk40t.py --no-plugins

# Enable debug logging
python meerk40t.py --debug
```

### Troubleshooting First Run

**Issue: wxPython import error**
```bash
# Reinstall wxPython
pip uninstall wxPython
pip install wxPython
```

**Issue: USB access errors (Linux)**
```bash
# Add user to dialout group
sudo usermod -a -G dialout $USER
# Log out and back in
```

**Issue: OpenCV errors**
```bash
# Reinstall OpenCV
pip uninstall opencv-python opencv-python-headless
pip install opencv-python-headless
```

---

## Development Workflow

### 1. Always Start from Updated Main Branch

```bash
# Switch to main branch
git checkout main

# Fetch latest changes from upstream
git fetch upstream

# Merge upstream changes
git merge upstream/main

# Push updates to your fork
git push origin main
```

### 2. Create a Feature Branch

**NEVER commit directly to main branch!**

```bash
# Create and switch to new branch
git checkout -b feature/my-new-feature

# Or for bug fixes
git checkout -b fix/bug-description

# Branch naming conventions:
# - feature/description - New features
# - fix/description - Bug fixes
# - docs/description - Documentation
# - refactor/description - Code refactoring
# - test/description - Adding tests
```

### 3. Make Changes

- Edit files in your IDE
- Test changes locally
- Run tests to ensure nothing breaks

### 4. Commit Changes

```bash
# Check what files changed
git status

# Add files to staging
git add path/to/file.py

# Or add all changed files
git add .

# Commit with clear message
git commit -m "Add feature: short description

Detailed explanation of what changed and why.
- Bullet points if needed
- References issue #123"

# Commit message best practices:
# - First line: short summary (50 chars or less)
# - Blank line
# - Detailed explanation (wrap at 72 chars)
# - Use imperative mood: "Add feature" not "Added feature"
# - Reference related issues
```

### 5. Push to Your Fork

```bash
# Push branch to your fork
git push origin feature/my-new-feature

# If branch doesn't exist on remote yet, Git will tell you the command
```

### 6. Keep Branch Updated

If your work takes time, keep your branch updated with main:

```bash
# Fetch latest from upstream
git fetch upstream

# Rebase your branch on top of latest main
git rebase upstream/main

# Or merge if you prefer
git merge upstream/main

# Push updated branch (may need force push after rebase)
git push origin feature/my-new-feature --force-with-lease
```

---

## Code Quality Tools

MeerK40t uses several tools to maintain code quality. Run these before submitting PRs:

### 1. Black (Code Formatter)

```bash
# Format all Python files
black meerk40t/

# Check formatting without changes
black --check meerk40t/

# Format specific file
black meerk40t/gui/wxutils.py
```

**Configuration**: Defined in `pyproject.toml`
- Line length: 88 characters
- Target Python version: 3.6+

### 2. isort (Import Sorting)

```bash
# Sort imports
isort meerk40t/

# Check without changes
isort --check-only meerk40t/

# Sort specific file
isort meerk40t/gui/wxutils.py
```

**Configuration**: Uses Black profile for compatibility

### 3. flake8 (Linting)

```bash
# Check code style
flake8 meerk40t/

# Check specific file
flake8 meerk40t/gui/wxutils.py

# Common warnings to fix:
# - E501: Line too long (max 88)
# - W503: Line break before binary operator
# - F401: Imported but unused
# - E302: Expected 2 blank lines
```

**Configuration**: Defined in `.flake8` or `setup.cfg`

### 4. pylint (Comprehensive Linting)

```bash
# Run pylint (may be slow)
pylint meerk40t/

# Run on specific module
pylint meerk40t.gui.wxutils
```

### 5. mypy (Type Checking)

```bash
# Type check code
mypy meerk40t/

# Note: svgelements.py is excluded from type checking
```

### 6. All-in-One Check Script

Create a script to run all checks:

**check.sh** (Linux/macOS):
```bash
#!/bin/bash
echo "Running Black..."
black --check meerk40t/ || exit 1

echo "Running isort..."
isort --check-only meerk40t/ || exit 1

echo "Running flake8..."
flake8 meerk40t/ || exit 1

echo "All checks passed!"
```

**check.ps1** (Windows PowerShell):
```powershell
Write-Host "Running Black..."
black --check meerk40t/
if ($LASTEXITCODE -ne 0) { exit 1 }

Write-Host "Running isort..."
isort --check-only meerk40t/
if ($LASTEXITCODE -ne 0) { exit 1 }

Write-Host "Running flake8..."
flake8 meerk40t/
if ($LASTEXITCODE -ne 0) { exit 1 }

Write-Host "All checks passed!"
```

---

## Testing

### Running Tests

**Run all tests**:
```bash
# Using unittest
python -m unittest discover test -v

# Or using pytest
pytest test/ -v
```

**Run specific test file**:
```bash
python -m unittest test.test_drivers_grbl -v
```

**Run specific test class**:
```bash
python -m unittest test.test_drivers_grbl.TestGRBLDriver -v
```

**Run specific test method**:
```bash
python -m unittest test.test_drivers_grbl.TestGRBLDriver.test_grbl_commands -v
```

### Important Test Suites

**Core functionality**:
```bash
python -m unittest test.test_kernel -v
python -m unittest test.test_core_elements -v
```

**Cut planning** (CRITICAL - run if modifying cutplan):
```bash
python -m unittest test.test_cutplan_optimization -v
python -m unittest test.test_cutplan_travel_optimization -v
python -m unittest test.test_grouped_inner_enhancement -v
```

**Device drivers**:
```bash
python -m unittest test.test_drivers_grbl -v
python -m unittest test.test_drivers_lihuiyu -v
python -m unittest test.test_drivers_ruida -v
```

### Writing Tests

```python
# test/test_myfeature.py
import unittest
from meerk40t.kernel import Kernel

class TestMyFeature(unittest.TestCase):
    def setUp(self):
        """Run before each test"""
        self.kernel = Kernel()
        # Initialize kernel
    
    def tearDown(self):
        """Run after each test"""
        self.kernel.shutdown()
    
    def test_feature_works(self):
        """Test description"""
        # Arrange
        expected = "result"
        
        # Act
        actual = self.kernel.my_feature()
        
        # Assert
        self.assertEqual(expected, actual)
```

### Test Coverage

```bash
# Install coverage tool
pip install coverage

# Run tests with coverage
coverage run -m unittest discover test

# Generate coverage report
coverage report

# Generate HTML report
coverage html
# Open htmlcov/index.html
```

---

## Understanding Pull Requests

### What is a Pull Request (PR)?

A **Pull Request** is a way to propose changes to a project:
- You make changes in your fork
- You ask maintainers to "pull" your changes into the main repository
- Maintainers review your code
- After approval, changes are merged

### PR Workflow Diagram

```
┌─────────────────────────────────────────────────────────┐
│ Original Repository (meerk40t/meerk40t)                 │
│ Branch: main                                            │
└─────────────────────────────────────────────────────────┘
                    │
                    │ Fork
                    ▼
┌─────────────────────────────────────────────────────────┐
│ Your Fork (YOUR_USERNAME/meerk40t)                      │
│ Branch: main                                            │
└─────────────────────────────────────────────────────────┘
                    │
                    │ Clone locally
                    ▼
┌─────────────────────────────────────────────────────────┐
│ Local Repository                                        │
│ Branches:                                               │
│   - main (synced with upstream)                         │
│   - feature/my-feature (your work)                      │
└─────────────────────────────────────────────────────────┘
                    │
                    │ Push feature branch
                    ▼
┌─────────────────────────────────────────────────────────┐
│ Your Fork (YOUR_USERNAME/meerk40t)                      │
│ Branch: feature/my-feature                              │
└─────────────────────────────────────────────────────────┘
                    │
                    │ Create Pull Request
                    ▼
┌─────────────────────────────────────────────────────────┐
│ Pull Request on Original Repository                     │
│ From: YOUR_USERNAME/meerk40t:feature/my-feature         │
│ To:   meerk40t/meerk40t:main                            │
└─────────────────────────────────────────────────────────┘
                    │
                    │ Review & Approval
                    ▼
┌─────────────────────────────────────────────────────────┐
│ Original Repository (meerk40t/meerk40t)                 │
│ Branch: main (now includes your changes)               │
└─────────────────────────────────────────────────────────┘
```

### PR Review Process

1. **Automatic Checks**: GitHub Actions run tests
2. **Code Review**: Maintainers review your code
3. **Feedback**: You may receive comments requesting changes
4. **Revisions**: Make requested changes and push to same branch
5. **Approval**: Maintainer approves PR
6. **Merge**: Changes are merged into main repository

### Types of Merges

- **Merge Commit**: Creates a merge commit (preserves all history)
- **Squash and Merge**: Combines all commits into one (cleaner history)
- **Rebase and Merge**: Replays commits on top of main (linear history)

MeerK40t typically uses **Squash and Merge** for feature PRs.

---

## Creating Your First Pull Request

### Step-by-Step Guide

#### 1. Ensure You're on a Feature Branch

```bash
# Check current branch
git branch

# Should NOT be on main - if you are, create a branch
git checkout -b feature/my-first-pr
```

#### 2. Make Your Changes

- Fix a typo in documentation
- Add a comment to clarify code
- Fix a small bug
- Add a test

**Example**: Fix a typo in README.md

```bash
# Edit README.md in your IDE
# Fix: "lazer" → "laser"

# Check changes
git diff

# Stage changes
git add README.md

# Commit
git commit -m "Fix typo in README: lazer -> laser"
```

#### 3. Push to Your Fork

```bash
# Push feature branch to your fork
git push origin feature/my-first-pr
```

#### 4. Create Pull Request on GitHub

1. Go to your fork: `https://github.com/YOUR_USERNAME/meerk40t`
2. You'll see a banner: "Compare & pull request" - click it
3. **Fill out PR form**:
   - **Title**: Clear, concise summary (e.g., "Fix typo in README")
   - **Description**: Explain what and why
     ```
     ## Changes
     - Fixed typo in README.md: "lazer" → "laser"
     
     ## Why
     Correct spelling for better readability
     
     ## Testing
     Verified README renders correctly
     ```
4. **Select base repository**: Should be `meerk40t/meerk40t` and branch `main`
5. **Select head repository**: Your fork and your feature branch
6. Click "Create pull request"

#### 5. Wait for Review

- Maintainers will be notified
- GitHub Actions will run tests automatically
- Check back for comments/feedback

#### 6. Address Feedback

If changes are requested:

```bash
# Make requested changes
# Edit files in your IDE

# Commit changes
git add .
git commit -m "Address review feedback: clarify comment"

# Push to same branch
git push origin feature/my-first-pr

# PR automatically updates!
```

#### 7. PR Gets Merged

Once approved:
- Maintainer will merge your PR
- Your changes are now in the main repository!
- Delete your feature branch (optional):
  ```bash
  git branch -d feature/my-first-pr
  git push origin --delete feature/my-first-pr
  ```

---

## Best Practices

### Code Style

1. **Follow PEP 8**: Python style guide
2. **Use Black**: Automatic formatting
3. **Sort imports**: Use isort
4. **Add docstrings**: Document classes and functions
5. **Type hints**: Use where appropriate
6. **Line length**: Max 88 characters

### Git Commit Messages

**Good commit messages**:
```
Add GRBL variant detection to controller

Implements automatic detection of GRBL variants (1.1, 0.9, etc.)
to adjust buffer size and command compatibility. This fixes
issues where some GRBL boards would reject commands.

- Add detect_grbl_variant() method
- Apply variant-specific buffer sizes
- Add tests for variant detection

Fixes #123
```

**Bad commit messages**:
```
fix bug
wip
more changes
asdf
```

### PR Best Practices

1. **One feature per PR**: Don't combine unrelated changes
2. **Keep PRs small**: Easier to review
3. **Write clear descriptions**: Explain what and why
4. **Add tests**: Cover your changes
5. **Update documentation**: If you change behavior
6. **Reference issues**: Use "Fixes #123" syntax
7. **Respond to feedback**: Be open to suggestions
8. **Be patient**: Reviews take time

### Code Review Etiquette

**As a contributor**:
- Be receptive to feedback
- Ask questions if unclear
- Explain your reasoning
- Don't take criticism personally

**As a reviewer**:
- Be constructive and kind
- Explain why changes are needed
- Suggest alternatives
- Praise good work

---

## Troubleshooting

### Git Issues

**Problem**: Merge conflicts

```bash
# Fetch latest
git fetch upstream

# Merge main into your branch
git checkout feature/my-feature
git merge upstream/main

# Git will mark conflicts in files
# Edit files to resolve conflicts
# Look for <<<<<<< HEAD markers

# After resolving
git add .
git commit -m "Resolve merge conflicts with main"
```

**Problem**: Accidentally committed to main

```bash
# Don't push! Create branch from current state
git branch feature/my-changes

# Reset main to upstream
git checkout main
git reset --hard upstream/main

# Switch to feature branch
git checkout feature/my-changes
```

**Problem**: Need to undo last commit

```bash
# Keep changes but undo commit
git reset --soft HEAD~1

# Discard changes completely (CAREFUL!)
git reset --hard HEAD~1
```

### Python/Dependency Issues

**Problem**: wxPython won't install

```bash
# Try installing from wheel
pip install -U wxPython

# If fails, check platform compatibility
# May need C++ build tools (Windows)
# May need GTK3 development libraries (Linux)
```

**Problem**: Import errors

```bash
# Reinstall in editable mode
pip install -e .

# Or reinstall dependencies
pip install -r requirements.txt --force-reinstall
```

**Problem**: Virtual environment issues

```bash
# Delete and recreate
deactivate
rm -rf venv
python -m venv venv
source venv/bin/activate  # Linux/Mac
.\venv\Scripts\Activate.ps1  # Windows
pip install -r requirements.txt
```

### Testing Issues

**Problem**: Tests fail on your machine but pass in CI

- Check Python version (CI uses specific versions)
- Check installed packages: `pip list`
- Run tests in clean virtual environment

**Problem**: Tests are slow

```bash
# Run specific test files instead of all
python -m unittest test.test_specific_file -v

# Use pytest with markers (if configured)
pytest test/ -v -m fast
```

---

## Resources

### Official Documentation

- **MeerK40t Wiki**: [github.com/meerk40t/meerk40t/wiki](https://github.com/meerk40t/meerk40t/wiki)
- **MeerK40t Discussions**: [github.com/meerk40t/meerk40t/discussions](https://github.com/meerk40t/meerk40t/discussions)
- **Issue Tracker**: [github.com/meerk40t/meerk40t/issues](https://github.com/meerk40t/meerk40t/issues)

### Learning Git and GitHub

- **Git Handbook**: [guides.github.com/introduction/git-handbook](https://guides.github.com/introduction/git-handbook/)
- **GitHub Flow**: [guides.github.com/introduction/flow](https://guides.github.com/introduction/flow/)
- **Learn Git Branching**: [learngitbranching.js.org](https://learngitbranching.js.org/)
- **Pro Git Book**: [git-scm.com/book](https://git-scm.com/book/en/v2)

### Python Resources

- **Python Tutorial**: [docs.python.org/3/tutorial](https://docs.python.org/3/tutorial/)
- **PEP 8 Style Guide**: [pep8.org](https://pep8.org/)
- **wxPython Documentation**: [docs.wxpython.org](https://docs.wxpython.org/)

### MeerK40t-Specific

- **AI Coding Instructions**: `.github/copilot-instructions.md` in repository
- **Tech Documentation**: Wiki pages (Channels, Choices, Contexts, etc.)
- **Example Code**: Look at existing drivers and GUI components

### Community

- **Discord/Forums**: Check README for community links
- **Ask Questions**: Use GitHub Discussions
- **Report Bugs**: Use GitHub Issues

---

## Quick Reference

### Essential Commands

```bash
# Setup
git clone https://github.com/YOUR_USERNAME/meerk40t.git
cd meerk40t
python -m venv venv
source venv/bin/activate  # or .\venv\Scripts\Activate.ps1
pip install -e .[all]
pip install -r requirements-dev.txt

# Development workflow
git checkout main
git pull upstream main
git checkout -b feature/my-feature
# Make changes...
git add .
git commit -m "Clear commit message"
git push origin feature/my-feature
# Create PR on GitHub

# Code quality
black meerk40t/
isort meerk40t/
flake8 meerk40t/

# Testing
python -m unittest discover test -v

# Run MeerK40t
python meerk40t.py
```

### Common File Locations

- **Main entry point**: `meerk40t.py` or `meerk40t/main.py`
- **Kernel**: `meerk40t/kernel/`
- **Core**: `meerk40t/core/`
- **GUI**: `meerk40t/gui/`
- **Drivers**: `meerk40t/{grbl,lihuiyu,ruida,moshi,newly,balormk}/`
- **Tests**: `test/`
- **Configuration**: `pyproject.toml`, `setup.py`, `setup.cfg`

---

**Congratulations!** You now have a complete development environment set up and understand the contribution process. Start small, ask questions, and have fun contributing to MeerK40t!

**Remember**: Every expert was once a beginner. The MeerK40t community welcomes contributions of all sizes, from fixing typos to implementing major features. Happy coding! 🚀

# Installing from source

Download Python if you do not already have it installed: https://python.org
Be sure to check the box to Add to Path when it comes up during install.
**At the time of writing this article (03/2025) we do not recommend to run MeerK40t under Python 3.13, as this is completely functional but does not support some inline compilation, which will result in poorer performance for image dithering. So our recommendation is to install any Python version between 3.8 and 3.12.**

Install git on your system:
- Windows: download the latest version from [here](https://git-scm.com/downloads/win) and install it
- Linux: ``sudo apt install git``

## Cloning from github
Open a terminal. Clone the MeerK40t repository:
```
git clone https://github.com/meerk40t/meerk40t.git
cd meerk40t
```

## Optional (but recommended): Create a virtual environment
```
python3 -m venv venv
source venv/bin/activate
```

## Upgrade the package installation programm
```
python3 -m pip install --upgrade pip
```

## Required steps for Linux
1) If you need to build wxpython yourself, you need to install the gtk development libraries
```
sudo apt install libgtk-3-dev libpython3-dev
```
2) pypotrace is used for faster bitmap vectorisation - I was able to install it via
```
sudo apt install libagg-dev libpotrace-dev
pip3 install pypotrace
```
3) pyclipr (used for faster and better offset calculation eg with kerf) needed
```
sudo apt install cmake libeigen3-dev
pip3 install pyclipr
```

## Install required modules:
In all cases:
```
pip3 install -r requirements.txt
```
(This might take a while if the systems needs to compile wxPython)

Optional modules - Windows:
```
pip3 install -r requirements-optional-win.txt
```

Optional modules - Linux:
```
pip3 install -r requirements-optional-linux.txt
```

## Run MeerK40t
```
python3 meerk40t.py
```

# Getting a newer version
Change to the Meerk40t directory and pull the latest version from github
```
cd meerk40t
git pull
```



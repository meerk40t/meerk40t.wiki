The precompiled binaries are out of date for newer RaspberryPi OS builds, so git will have to be used.

A snapshot build of wxPython 4.x is required (available at https://wxpython.org/Phoenix/snapshot-builds/ ). On a Pi 3 B+ this process will take about 5 to 6 hours. To prevent running out of memory, lower the simultaneous jobs option.  2 works on 1GB ram with full GUI.  A newer Pi with more ram can use more jobs for a faster build.

Download the appropriate wxPython-4.x dev. (For example; at the time of this writing the current latest version is named wxPython-4.2.2.dev5733+656020b8.tar.gz)

The commands for these steps are as follows done in the home directory (~), or whatever nested directory you prefer:
1. sudo apt install libgtk-3-dev python3-pil python3-usb python3-six python3-ezdxf
2. wget https://wxpython.org/Phoenix/snapshot-builds/wxPython-4.2.2.dev5733+656020b8.tar.gz
3. tar -zxvf wxPython-4.2.2.dev5733+656020b8.tar.gz
4. cd wxPython-4.1.0a1.dev4561+9407f765
5. python3 build.py build --jobs=2
6. cd ..

Now you're ready for MeerK40t. 
At the time of this writing, 0.9.8100 is the released version, adjust the branch as needed, or leave off the parameter to try the latest development version.
The --depth 1 parameter prevents downloading the whole version history, if you need it leave it off as well.

7. git clone --depth 1 --branch 0.9.8100 https://github.com/meerk40t/meerk40t.git
8. cd meerk40t
9. python3 MeerK40t.py

If your laser has a camera, install openCV to make use of it
1. sudo apt install python3-opencv

Optional self contained installations can then be created by adding pyinstaller. 
1. sudo apt install pyinstaller python3-pyinstaller
2. cd meerk40t (if you aren't already in the directory)
3. pyinstaller --windowed --onefile MeerK40t.py
The compiled application will be placed in a new directory named dist.

## Running from source headless (tiger12506 - 10/4/2024, Raspberry Pi OS Lite, Bookworm)
```
git clone https://github.com/meerk40t/meerk40t
cd meerk40t

python3 -m venv py311
. py311/bin/activate

sudo apt install libopenblas0 libopenjp2-7
pip install ezdxf
pip install -r requirements-nogui.txt
```
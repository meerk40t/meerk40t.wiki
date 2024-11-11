**First and foremeost: MeerK40t is a Python application - there's no time/performance benefit of running an executable versus running from source!**

Creating an executable is still a bit of a dark art. Github actions should automatically create executables for Windows and Linux (but do curently fail or Linux). So we have a couple of helper scripts that try to generate properly working files:

# Windows
``tools\build_win.cmd`` builds an exe that should contain most if not all of the regular and optional components of MeerK40t.
```
echo Building Meerk40t executable v.0.1
echo This script assumes that you have a working python environment where you can run meerk40t from source
echo Making sure plugins are loaded
move meerk40t\external_plugins.py meerk40t\external_plugins.unused
move meerk40t\external_plugins_build.py meerk40t\external_plugins.py

echo Renaming main file for the build
rem pyinstaller struggles with meerk40t.py having the same name as the package meerk40t. Rename for the build
move meerk40t.py mk40t.py
pyinstaller .github\workflows\win\meerk40t-all.spec
echo Moving files back to their original places
move mk40t.py meerk40t.py
move meerk40t\external_plugins.py meerk40t\external_plugins_build.py
move meerk40t\external_plugins.unused meerk40t\external_plugins.py
move dist\MeerK40t.exe dist\MeerK40t-win-all.exe
```
Please note: the selfexectracting nature of the file that pyinstaller creates might trigger some **false** Virus alarms. If you are feeling uncomfortable with that, please run from source

# Linux
``tools/build.sh`` does the same under Linux.
```
#!/bin/sh
echo Building Meerk40t executable v.0.1
echo This script assumes that you have a working python environment where you can run meerk40t from source
echo Making sure plugins are loaded
mv meerk40t/external_plugins.py meerk40t/external_plugins.unused
mv meerk40t/external_plugins_build.py meerk40t/external_plugins.py

echo Renaming main file for the build
## pyinstaller struggles with meerk40t.py having the same name as the package meerk40t. Rename for the build
mv meerk40t.py mk40t.py
pyinstaller .github/workflows/linux/meerk40t.spec
echo Moving files back to their original places
mv mk40t.py meerk40t.py
mv meerk40t/external_plugins.py meerk40t/external_plugins_build.py
mv meerk40t/external_plugins.unused meerk40t/external_plugins.py
echo Renaming file
mv dist/MeerK40t dist/MeerK40t-Linux-Ubuntu-22.04
```

# Darwin
This is an extremely time consuming exercise:
```
I run a .sh script on each mac (since running over SSH has limitations). It does the pyinstaller build which includes mac specific entitlements among other things, then runs a bunch of  plutil  commands to edit the internal info.plist for the app to set things like version, copyright/license info, and some app settings. Then it codesigns each of the internal components with my developer account (you can see the internals by right clicking the app, and "Show Package Contents"). Then the app put in a .dmg file. Finally the script opens the signed binary to verify it functions without a crash... After that, I run a script on my main machine (not a build box), which grabs the mac versions and runs the new notarization tool (since it's not available on the older systems). That uploads the DMG files to Apple servers for the process. Once that's complete (processing takes a few minutes), both DMGs get the notarization tickets stapled to the DMG as a final step to make them ready for distribution. I have a python script that uploads to github for other systems, but the wget commands are somehow incomplete and only run on linux (never figured out what the specific problem is). Don't matter as much though, since the notary and staple process takes a variable amount of time. 
Then, there's another applescript on my main machine that can ssh into any of my Pi build boxes or VMs (can even boot those VMs remotely); to run the build scripts for each of those system. Thankfully the upload_asset.py scripts do run on those machines, so they auto-upload the finished products to github when they are done.
That main script used to be more automated, but manually verifying mac builds didn't crash especially, made it less logical to maintain full automation. The scripts also look to the host machine for the version number, and pull the version from meerk40t.py -V as well for some things including the github tag. 
```
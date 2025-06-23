The MeerK40t CLI:
```
usage: meerk40t.py [-h] [-V] [-o OUTPUT] [-z] [-Z] [-w] [-b BATCH] [-c] [-e [EXECUTE]] [-v] [-q] [-a] [-s [key=value]]
                   [-P PROFILE] [-p] [-A] [-X] [-L LANGUAGE] [-f PROFILER] [-u] [-U] [-m] [-M] [-d]
                   [input]

positional arguments:
  input                 input file

optional arguments:
  -h, --help            show this help message and exit
  -V, --version         MeerK40t version
  -o OUTPUT, --output OUTPUT
                        output file name
  -z, --no-gui          run without gui
  -Z, --gui-suppress    completely suppress gui
  -w, --simpleui        use simple rather than regular UI
  -b BATCH, --batch BATCH
                        console batch file
  -c, --console         start as console
  -e [EXECUTE], --execute [EXECUTE]
                        execute console command
  -v, --verbose         display verbose debugging
  -q, --quit            quit on spooler complete
  -a, --auto            start running laser
  -s [key=value], --set [key=value]
                        set a device variable
  -P PROFILE, --profile PROFILE
                        Specify a settings profile index
  -p, --no-plugins      Do not load meerk40t.plugins entrypoints
  -A, --disable-ansi    Disable ANSI colors
  -X, --nuke-settings   Don't load config file at startup
  -L LANGUAGE, --language LANGUAGE
                        force default language (en, de, es, fr, hu, it, ja, nl, pt_BR, pt_PT, zh)
  -f PROFILER, --profiler PROFILER
                        run meerk40t with profiler file specified
  -u, --lock-device-config
                        lock device config from editing
  -U, --lock-general-config
                        lock general config from editing
  -m, --minimized       start window minimized
  -M, --maximized       start window maximized
  -d, --daemon          keep MeerK40t in background
```

---
### Authors
The MeerK40t team is grateful for the help from @tatarize in creating this page. If **you** think it can be improved still further, please feel free to edit the page and add your userid to this list. 😃
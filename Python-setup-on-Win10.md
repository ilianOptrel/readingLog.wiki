- Install Python
- Intallation path: 
```
>>> import os
>>> import sys
>>> os.path.dirname(sys.executable)
'C:\\Python25'
```
- Install [virtualenv](https://virtualenv.pypa.io/en/latest/installation.html#via-pip)
```
>>> python -m pip install --user virtualenv
>>> python -m virtualenv --help
Installing collected packages: distlib, platformdirs, filelock, virtualenv
  WARNING: The script virtualenv.exe is installed in 'C:\Users\ilja\AppData\Local\Packages\PythonSoftwareFoundation.Python.3.10_qbz5n2kfra8p0\LocalCache\local-packages\Python310\Scripts' which is not on PATH.
  Consider adding this directory to PATH or, if you prefer to suppress this warning, use --no-warn-script-location.
Successfully installed distlib-0.3.6 filelock-3.8.0 platformdirs-2.5.2 virtualenv-20.16.5
```
- Add `Scripts` folder to path
- Install [virtualenvwrapper-win](https://pypi.org/project/virtualenvwrapper-win/)
   - 
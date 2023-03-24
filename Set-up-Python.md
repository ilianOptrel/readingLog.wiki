# Ubuntu 22.04
- Python3 is per default installed on Ubuntu
- [Install `python-is-python3`](https://wiki.ubuntuusers.de/Python/#Python3-als-als-python-aufrufen) (not mandatory): In order to call python3 as python, run: `sudo apt install python-is-python3`.
- If necessary install pip: `sudo apt install python3-pip`
- [Install `pipx`](https://pypi.org/project/pipx/):
```bash
python3 -m pip install --user pipx
python3 -m pipx ensurepath
```
- Install `venv`: `sudo apt install python3.10-venv`
- [Install virtualenv](https://virtualenv.pypa.io/en/latest/installation.html) with pipx: `pipx install virtualenv`
- [Install virtualenvwrapper](https://virtualenvwrapper.readthedocs.io/en/latest/install.html): 
```bash
pip install virtualenvwrapper
export WORKON_HOME=$HOME/.virtualenvs
export PROJECT_HOME=$HOME/dev
source .local/bin/virtualenvwrapper.sh
```



# Windows 10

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
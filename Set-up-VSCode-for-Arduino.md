- Install VSCode
- Install [PlatformIO Extension](https://platformio.org/install/ide?install=vscode)
- Install [MinGW](https://code.visualstudio.com/docs/cpp/config-mingw)
   - Note to step 4: Make sure to type in all the `pacman` commands in the correct console: The [UCRT64 environment](https://www.msys2.org/docs/environments/)
- To check installation: As noted in the guide, open a **new** `cmd` prompt to run
```bash
gcc --version
g++ --version
gdb --version
```
So don't use the `ucrt` prompt!
- in order to have a run button in VSCode, install the "Code Runner" extension.

## VSCode basics
https://code.visualstudio.com/docs/editor/codebasics
# Shortcuts
- `CTRL+SHIFT+P`: Command palette
- ``CTRL+` ``: Show Console
- `CTRL+P`: Goto Anything

# Commands (Command palette)
- `vmen`: "Viev:Toggle Menu"

# Projects
- [Projects](https://www.sublimetext.com/docs/projects.html)

# Key Bindings
```json
[
  { "keys": ["ctrl+7"], "command": "toggle_comment", "args": { "block": false } },
  { "keys": ["ctrl+shift+7"], "command": "toggle_comment", "args": { "block": true } },
  { "keys": ["ctrl+shift+l"], "command": "move", "args": {"by": "lines", "forward": false, "extend": true} },
  { "keys": ["enter"], "command": "move", "args": {"by": "characters", "forward": true}, "context":
    [
      { "key": "following_text", "operator": "regex_contains", "operand": "^[)'}\"\\]]", "match_all": true },
      { "key": "auto_complete_visible", "operator": "equal", "operand": false }
    ]
  },
]
```

# Add repo to safe repos
- open cmd
- if git isn't in path, type whole path: `"C:\Users\ilja\AppData\Local\SublimeMerge\Git\cmd\git.exe"`
- insert command copied from sublime merge cmd: `git config --global --add safe.directory "Q:/F_E/04_Infrastruktur_Projekte/4109_Roboglue 2/02_Software/Steuerung/Dev"`
- remove `git`
- replace single ticks with double ticks
- final command:
```
Z:\>"C:\Users\ilja\AppData\Local\SublimeMerge\Git\cmd\git.exe" config --global --add safe.directory "%(prefix)///sr11e/daten/F_E/04_Infrastruktur_Projekte/4109_Roboglue 2/02_Software/Steuerung/Dev"
```
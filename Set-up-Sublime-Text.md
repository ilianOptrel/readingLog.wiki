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
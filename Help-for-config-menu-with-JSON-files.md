## Content 
1. What parts of menus can be configured?
2. Filling or addition?
3. Different menus for different lexers or shared menu for all?
4. File format.
of file `menu.json` (as default for config menu) has the format.
File structure is dict with pairs
```
    {<menu_pre_key>:{<configs-pre>}, <menu_pre_key>:{<config-pre>} ...}
<menu_pre_key> from list                            (default menu entries)
    "top" "top-file" "top-edit" "top-sel" "top-sr" "top-view" "text"
<config-pre> is dict with pairs
    "how": "clear"|"add"                            ("add" to append (default), "clear" to 
remove prev content)
    "sub": [<config-item> ,<config-item> ...]
<config-item> is dict with pairs
    "cap": <visible name>|"-"                       ("-" for separator)
    "cmd": <int command code>|<py-module,method>    (for cmd-item, ignored if "cap"=="-")
    "sub":[<config-item> ,<config-item> ...]        (for submenu, ignored if "cmd")
```
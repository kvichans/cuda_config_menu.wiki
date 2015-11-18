## Content 
1. What parts of menus can be configured? [>>>](https://github.com/kvichans/cuda_config_menu/wiki/Help-for-config-menu-with-JSON-files/#what-parts-of-menus-can-be-configured)
2. Filling or addition? [>>>](https://github.com/kvichans/cuda_config_menu/wiki/Help-for-config-menu-with-JSON-files/#filling-or-addition)
3. Different menus for different lexers or shared menu for all?
4. JSON file format.

#### What parts of menus can be configured?
CudaText (for version `"0.9.8"`) allows:
 - Change all items of `File` except submenu `Open recent`.
 - Change all items of `Edit`, `Selection`, `Search`, `View`. 
 - No changeable items in `Plugins`, `Options`, `Help` (but its are complemented).
 - Change all items of local menu for main text.
 - No changeable items in other local menus.
 - Add/skip/rename/move items in main menu (File-Edit-...).

#### Filling or addition?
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
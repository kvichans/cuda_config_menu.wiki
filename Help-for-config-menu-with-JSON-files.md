## Content 
1. What parts of menus can be configured? [>>>](https://github.com/kvichans/cuda_config_menu/wiki/Help-for-config-menu-with-JSON-files/#what-parts-of-menus-can-be-configured)
2. Settings [>>>](https://github.com/kvichans/cuda_config_menu/wiki/Help-for-config-menu-with-JSON-files/#settings)
3. JSON file format [>>>](https://github.com/kvichans/cuda_config_menu/wiki/Help-for-config-menu-with-JSON-files/#json-file-format)

#### What parts of menus can be configured?
CudaText (for version `"0.9.8"`) allows:
 - Change all items of main menu (File/Edit/...).
 - Change all items of `File` except submenu `Open recent`.
 - Change all items of `Edit`, `Selection`, `Search`, `View`. 
 - No changeable items in `Plugins`, `Options`, `Help` (but its are complemented).
 - Change all items of local menu for main text.
 - No changeable items in other local menus.

*Change all* means that you can rename/skip/move all native items and can add any others.
Indeed you can at first clear all native items and then to fill with needed. Or save native and add needed to the end.

Three submenus (`Plugins`, `Options`, `Help`) dont allow to clear but allow to add new items.

Filling likes to create a tree as you can add not only commands but submenus too. Note that some submenus are autofilled:  
 - `"recents"` - recent-files submenu (natively in `File`)
 - `"themes"` - `Color-themes` submenu (natively in `Options`)
 - `"plugins"` - `Plugins` submenu (natively as item of main menu)

Need commands you can find in two collections:
 - Part of native commands (see names into `py\cudatext_cmd.py` start with `cmd_` or `cCommand_`)
 - All plugin commands (see `install.inf` files for all installed plugin or/and items of `settings\plugins.json`)

#### Settings 
After plugin installation (and once app start) file `menu.json` appears in directory `settings`.
It allows to repeat (not all but almost) native menu and it is good to start experiments.
Settings for plugin:
- Option `"config_menus_from"` point to config file name (as `"menu.json"`) which will be searched into directory `settings`.
- Option `"config_menus_on_start"` with values `true` or `false` to apply config file when app starts.

Better to rename file `menu.json` to `my-menu.json` and to write new value in `user.json` for key `"config_menus_from"`. Source `menu.json` can be updated in the future with upgrade of plugin/app.

Note that key `"config_menus_from"` can has different values for different lexers. Thus you can use adaptive menus. For this you can open current lexer settings (`Options/Settings - more/Settings - lexer overide`) and set value for key `"config_menus_from"`.

Example:
 - In `settings/user.json`
    * `"config_menus_from":"menu.json"`
 - In `settings/lexer Python.json`
    * `"config_menus_from":"menu Python.json"`
 - In `settings/lexer JSON.json`
    * `"config_menus_from":"menu JSON.json"`

#### JSON file format
Brief view of file content:
```
{
  "top-file":{"how":"clear", ...all new items for native File menu...},
  "top-help":{"how":"add", ...additional items for native Help menu...},
}
```
Notes
 - Root keys (like "top-file"and "top-help" above) must be only from the list
  *  "top","top-file","top-edit","top-sel","top-sr","top-view","top-op","top-help","text"
 - Root key "top" uses to rebuild main menu. You can use other names (Find instead Search), change order, skip something (Help?) or add new items.
 - Root key "text" uses to rebuild context (local) menu 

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
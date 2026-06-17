# Configuration Profiles

> [中文版](../zh/Configuration)

---

### What is a Configuration Profile?

A **configuration profile** (or "config") stores all the mappings you've created, along with the current master switch state. You can have multiple configs and quickly switch between them for different scenarios.

For example:
- `VRChat-Flight` — mappings optimized for flight worlds
- `Racing-Games` — mappings optimized for steering wheels
- `Default` — general-purpose mappings

[IMAGE: File menu showing multiple configuration names in the Load Config submenu]

### Where Config Files Are Stored

All configuration files are stored at:
```
%APPDATA%\VRCHOTAS\configs\
```

You can open this directory in one click via **File → Show Config Folder**.

[IMAGE: File Explorer window showing the configs folder with multiple .json files]

---

### Creating a New Config

1. Click **File → New** (or press `Ctrl+N`)
2. Enter a name for the new config
3. A blank mapping list appears in the main window

[IMAGE: New Config dialog asking for a configuration name]

> ⚠️ Creating a new config does not delete your previous one — your old mappings remain saved in the previous file.

---

### Saving Configs

- **Save (Ctrl+S)**: Save the current mapping list to the current config file
- **Save As (Ctrl+Shift+S)**: Save the current mapping list as a **new** config file

[IMAGE: Save As dialog with a name input field]

VRCHOTAS shows the current config name in the window title bar. If there's a **`*`** next to the name, it means you have unsaved changes.

[IMAGE: Window title bar showing "MyConfig *" with the asterisk indicating unsaved changes]

> 💡 When you close the software, VRCHOTAS **auto-saves** any unsaved changes. You can also manually press `Ctrl+S` before exiting to be sure.

---

### Loading a Config

Through **File → Load Config**, you can see all your existing config files. Click any config name to switch immediately.

[IMAGE: File menu expanded showing the Load Config submenu with 4 configuration names listed]

After switching configs:
- The mapping list updates instantly to show the new config's contents
- The master switch retains its previous state (on or off)
- The new config's mappings take effect immediately

---

### Setting a Default Config

You can designate one config as the **default** — the software loads it automatically every time it starts.

1. Click **File → Set Default Config**
2. Choose the config you want as default from the submenu
3. The selected config shows a checkmark ✓ next to its name

[IMAGE: File menu showing Set Default Config submenu with one config checked]

---

### Refreshing the Config List

If you manually add or delete config files outside the software (e.g., in File Explorer), click **File → Refresh Config List** to update the menu with the latest file list.

# Hotkey System

> [中文版](../zh/Hotkeys)

---

### What Are Hotkeys?

Hotkeys are **global shortcuts** that let you quickly perform actions without looking at the desktop screen — especially useful when wearing a VR headset.

VRCHOTAS provides 3 configurable hotkeys:

| Hotkey | Function | Use Case |
|--------|----------|----------|
| **Previous Config** | Switch to the previous mapping config in the list | Quickly swap mapping schemes in-game |
| **Next Config** | Switch to the next mapping config in the list | Same as above, cycle through |
| **Toggle Master Switch** | Enable or disable all mappings | Temporarily disconnect mappings when needed |

[IMAGE: Preferences window showing hotkey configuration with all 3 slots]

---

### Configuring Hotkeys

1. Open **File → Preferences**
2. In the **Hotkey Settings** area, select the hotkey slot you want to configure
3. Choose the binding type:
   - **Keyboard**: press a key (optionally hold Ctrl/Shift/Alt as modifiers)
   - **Game Device**: press a button on a connected device

[IMAGE: Hotkey binding dialog — keyboard tab showing key capture field and modifier checkboxes]

[IMAGE: Hotkey binding dialog — joystick tab showing device selector and button capture]

> ⚠️ A hotkey cannot be bound to a device input already used by a mapping. If a conflict is detected, the software will prompt you to choose a different binding.

---

### Hotkey Usage Notes

- Hotkeys are **global** — they respond even when the VRCHOTAS window is not in the foreground
- When you switch configs, the VR overlay shows a toast notification to confirm the switch
- Keyboard hotkeys support **modifier combinations** (e.g., Ctrl+Shift+F1) to avoid conflicts with other software
- Hotkey settings are saved in preferences and persist across restarts

---

### Recommended Hotkey Configurations

| Scenario | Suggested Binding |
|----------|-------------------|
| Flight stick user | Bind "Toggle Master Switch" to an infrequently used button on your stick |
| Multi-game switching | Bind "Previous/Next Config" to keyboard F1/F2 |
| Steering wheel user | Bind "Toggle Master Switch" to a function button on your wheel |

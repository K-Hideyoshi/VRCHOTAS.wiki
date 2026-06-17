# Features Overview

> [中文版](Features-zh)

---

### Main Window Layout

The VRCHOTAS main window is the center of your daily operation.

[IMAGE: Main window annotated with numbered callouts — ① Menu Bar, ② Mapping Grid, ③ Mapping Controls, ④ Master Switch, ⑤ Device Monitor, ⑥ Status Bar]

| # | Area | Purpose |
|---|------|---------|
| ① | **Menu Bar** | File management, view toggles, help |
| ② | **Mapping List** | Shows all mapping entries, supports drag-and-drop reordering |
| ③ | **Mapping Controls** | Add, edit, delete, and locate mappings |
| ④ | **Master Switch** | One-click enable/disable all mappings |
| ⑤ | **Device Monitor** | Real-time display of physical device axes, buttons, and POV state |
| ⑥ | **Status Bar** | Driver heartbeat, sync rate, controller mode |

---

### Device Monitor

View your physical device state in real time: multi-device support, analog axis monitoring, button grid, POV hat, joystick position indicator.

[IMAGE: Device monitor panel expanded, showing axis progress bars, button grid, and POV hat indicator]

---

### Mapping System

A **mapping** defines "which physical device input → controls what VR controller function."

[IMAGE: Mapping list with several entries of different types]

**Supported Target Types:**

| Type | Description |
|------|-------------|
| 🕹️ **Thumbstick (X/Y)** | Control thumbstick horizontal/vertical movement |
| 🧭 **Thumbstick Vector** | Control direction by angle + magnitude |
| 🔫 **Trigger** | Control the trigger axis |
| ✊ **Grip** | Control the grip axis |
| 🔘 **VR Buttons** | Thumbstick click, face buttons, system button, etc. |
| 🖐️ **Controller Pose** | Control position (X/Y/Z) and rotation |
| 🔄 **Pose Reset** | One-click reset to anchor |
| ⌨️ **Keyboard Input** | Send keyboard key presses to specific windows |

👉 Detailed tutorial: [Mapping Guide](Mapping-Guide-en)

---

### Configuration Profiles

Create multiple mapping configs for different scenarios. New, Save, Save As, Load, Set as Default.

👉 Details: [Configuration](Configuration-en)

---

### Master Switch

One-click enable/disable all mappings. Green = ON, Gray = OFF.

[IMAGE: Master Switch button in both states — green and gray]

---

### Hotkey System

3 global hotkeys: Previous Config, Next Config, Toggle Master Switch. Bind to keyboard combos or device buttons.

👉 Details: [Hotkeys](Hotkeys-en)

---

### VR Overlay

In-headset status indicator (always-visible marker) and Toast notifications (temporary popups).

👉 Details: [VR Overlay](VR-Overlay-en)

---

### Pose Mapping & Preview

Control VR controller's 3D position and rotation via physical axes. Pose Preview window for real-time visualization.

👉 Details: [Pose Mapping](Pose-Mapping-en)

---

### Logging & Diagnostics

Real-time log, four-level filtering (Debug/Info/Warning/Error), auto-scroll, log folder access.

[IMAGE: Log window showing timestamped entries]

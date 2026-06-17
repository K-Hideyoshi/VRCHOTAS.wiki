# Features Overview

> [中文版](Features-zh)

---

### Main Window Layout

The VRCHOTAS main window is the center of your daily operation. It is divided into several key areas:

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

The device monitor lets you **view your physical device state in real time**, confirming that everything is working.

[IMAGE: Device monitor panel expanded, showing axis progress bars, button grid, and POV hat indicator]

**Details:**

- **Multi-device support** — Automatically detects and lists all connected DirectInput devices
- **Analog axis monitoring** — Real-time display of each axis position as progress bars with numeric values (X, Y, Z, RX, RY, RZ, etc.)
- **Button status** — Grid display showing press/release state of all buttons
- **POV hat** — Shows the current direction of the directional hat (Up/Down/Left/Right/Center)
- **Joystick position indicator** — X/Y crosshair visualization of current joystick position
- **Connection status** — Shows device connected/disconnected state

---

### Mapping System

Mapping is the core functionality of VRCHOTAS. A **mapping** defines "which physical device input → controls what VR controller function."

[IMAGE: Mapping list with several entries of different types — axis mappings, button mappings, keyboard mappings]

**Supported Target Types:**

| Type | Description |
|------|-------------|
| 🕹️ **Thumbstick (X/Y)** | Control the VR controller thumbstick horizontal/vertical movement |
| 🧭 **Thumbstick Vector** | Control thumbstick direction by angle + magnitude |
| 🔫 **Trigger** | Control the VR controller trigger axis |
| ✊ **Grip** | Control the VR controller grip axis |
| 🔘 **VR Buttons** | Map to thumbstick click, primary/secondary face buttons, system button, etc. |
| 🖐️ **Controller Pose** | Control VR controller position (X/Y/Z) and rotation (Yaw/Pitch/Roll) |
| 🔄 **Pose Reset** | One-click reset VR controller to anchor position |
| ⌨️ **Keyboard Input** | Send physical inputs as keyboard key presses to specific windows |

👉 Detailed tutorial: [Mapping Guide](Mapping-Guide-en)

---

### Configuration Profiles

Create multiple **mapping configuration profiles** to quickly switch between different games or usage scenarios.

[IMAGE: File menu showing config list submenu with multiple configuration names]

- **New Config** — Create a blank configuration from scratch
- **Save (Ctrl+S)** — Save changes to the current configuration
- **Save As** — Save current mappings as a new configuration
- **Load Config** — Quickly switch configurations from the menu
- **Set as Default** — Specify which config auto-loads at startup
- **Config Folder** — Open the configuration files directory in one click

👉 Details: [Configuration](Configuration-en)

---

### Master Switch

The **Master Switch** button in the center of the main window is the global control for all mappings.

[IMAGE: Master Switch button in both states — green (ON) and gray (OFF)]

- **ON (green)**: All enabled mappings work normally — physical inputs are converted to VR inputs in real time
- **OFF (gray)**: All mappings are paused — physical device inputs no longer affect VR controllers
- Use case: quickly disconnect when you don't need VR control, such as preventing accidental input while on desktop

---

### Hotkey System

VRCHOTAS provides 3 global hotkeys so you can switch configurations or toggle mappings without taking off your headset.

[IMAGE: Preferences window showing Hotkey configuration tab]

| Hotkey | Function |
|--------|----------|
| **Previous Config** | Switch to the previous mapping configuration in the list |
| **Next Config** | Switch to the next mapping configuration in the list |
| **Toggle Master Switch** | Enable/disable all mappings |

Hotkeys can be bound to **keyboard combinations** (with Ctrl/Shift/Alt modifiers) or **game device buttons**.

👉 Details: [Hotkeys](Hotkeys-en)

---

### VR Overlay

When you're in VR, VRCHOTAS can display useful information in your field of view.

[IMAGE: VR headset view showing the overlay status indicator and a toast notification]

**Two display types:**

- **Status Indicator** — A small, always-visible marker showing whether mappings are active
- **Toast Notifications** — Temporary popup messages shown when switching configurations or toggling the master switch

The overlay's position, size, color, and opacity are all customizable.

👉 Details: [VR Overlay](VR-Overlay-en)

---

### Pose Mapping & Preview

Pose mapping lets you control the VR controller's **3D position and rotation** using physical device axes.

[IMAGE: Pose Preview window showing real-time 3D axis visualization with position coordinates and Euler angles]

The Pose Preview window provides real-time visualization:
- 3D axis display (X red, Y green, Z blue)
- Position coordinates (X, Y, Z)
- Euler angles (Yaw/Pitch/Roll)
- Velocity vectors (Linear/Angular)

👉 Details: [Pose Mapping](Pose-Mapping-en)

---

### Logging & Diagnostics

The log window helps you understand the software's running state and troubleshoot issues.

[IMAGE: Log window showing timestamped entries with different severity colors]

- **Real-time log** — Displays all software events with timestamps
- **Four-level filtering** — Debug, Info, Warning, Error — filter by severity
- **Auto-scroll** — Latest log entries scroll into view automatically
- **Log folder** — Open the log file directory in one click

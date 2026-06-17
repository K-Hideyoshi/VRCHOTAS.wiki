# Features Overview

> [中文版](zh/Features)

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

👉 Detailed tutorial: [Mapping Guide](en/Mapping-Guide)

---

### Configuration Profiles

Create multiple **mapping configuration profiles** to quickly switch between different games or usage scenarios.

- **New Config** — Create a blank configuration from scratch
- **Save (Ctrl+S)** — Save changes to the current configuration
- **Save As** — Save current mappings as a new configuration
- **Load Config** — Quickly switch configurations from the menu
- **Set as Default** — Specify which config auto-loads at startup

👉 Details: [Configuration](en/Configuration)

---

### Master Switch

The **Master Switch** button in the center of the main window is the global control for all mappings.

[IMAGE: Master Switch button in both states — green (ON) and gray (OFF)]

- **ON (green)**: All enabled mappings work normally
- **OFF (gray)**: All mappings are paused

---

### Hotkey System

VRCHOTAS provides 3 global hotkeys so you can switch configurations or toggle mappings without taking off your headset.

| Hotkey | Function |
|--------|----------|
| **Previous Config** | Switch to the previous mapping configuration |
| **Next Config** | Switch to the next mapping configuration |
| **Toggle Master Switch** | Enable/disable all mappings |

👉 Details: [Hotkeys](en/Hotkeys)

---

### VR Overlay

When you're in VR, VRCHOTAS can display useful information in your field of view.

[IMAGE: VR headset view showing the overlay status indicator and a toast notification]

- **Status Indicator** — A small, always-visible marker
- **Toast Notifications** — Temporary popup messages

👉 Details: [VR Overlay](en/VR-Overlay)

---

### Pose Mapping & Preview

Pose mapping lets you control the VR controller's **3D position and rotation** using physical device axes.

[IMAGE: Pose Preview window showing real-time 3D axis visualization]

👉 Details: [Pose Mapping](en/Pose-Mapping)

---

### Logging & Diagnostics

The log window helps you understand the software's running state and troubleshoot issues.

[IMAGE: Log window showing timestamped entries with different severity colors]

- **Real-time log** — Displays all software events with timestamps
- **Four-level filtering** — Debug, Info, Warning, Error
- **Auto-scroll** — Latest log entries scroll into view automatically

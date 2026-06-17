# Preferences

> [中文版](Preferences-zh)

---

### Opening Preferences

Click **File → Preferences** to open the settings window.

[IMAGE: Preferences window with all tabs/sections visible]

Preferences include the following configuration categories:

---

### ⌨️ Hotkey Settings

Configure bindings for the three global hotkeys.

[IMAGE: Hotkey configuration section showing 3 hotkey slots — Previous Config, Next Config, Toggle Master Switch]

Each hotkey can be bound to:
- **Keyboard combination**: choose a key, optionally with Ctrl, Shift, or Alt modifiers
- **Game device button**: choose a button from any connected device

> ⚠️ You cannot bind a hotkey to an input source already used by a mapping — this prevents conflicts.

👉 More details: [Hotkeys](Hotkeys-en)

---

### 🔄 Euler Angle Settings

Controls the math behind pose rotation calculations.

[IMAGE: Euler angle settings section showing rotation order dropdown and axis reference options]

**Rotation Order**: Determines the calculation order for Yaw/Pitch/Roll. 6 permutations available:

- Pitch-Yaw-Roll
- Pitch-Roll-Yaw
- Yaw-Pitch-Roll
- Yaw-Roll-Pitch
- Roll-Pitch-Yaw
- Roll-Yaw-Pitch

**Axis Reference**:
- **World**: referenced to a fixed world coordinate system
- **Local**: referenced to the controller's own coordinate system

> 💡 If you're unsure, the default Pitch-Yaw-Roll + World works for most scenarios.

---

### 🎮 Controller Output Mode

Choose the virtual controller output mode — determines which VR controllers are driven by physical devices.

[IMAGE: Controller output mode section with 3 radio button options]

| Mode | Left Controller | Right Controller |
|------|----------------|------------------|
| **Full Virtual** | Driven by mappings | Driven by mappings |
| **Hybrid: Keep Left Real** | Real controller kept | Driven by mappings |
| **Hybrid: Keep Right Real** | Driven by mappings | Real controller kept |

Use case examples:
- **Full Virtual**: both hands operated via HOTAS/joystick (recommended default)
- **Hybrid modes**: hold a real VR controller in one hand, control the other via physical device

---

### 👁️ VR Overlay Settings

Configure the appearance of in-headset status indicators and notifications.

[IMAGE: VR overlay preferences section with all controls visible]

#### Basic Toggles

- **Enable Overlay**: master switch — when off, no VRCHOTAS content appears in the headset
- **Show Status Indicator**: whether to show the always-on marker indicating mapping activity
- **Hide When Dashboard Visible**: auto-hide the overlay when the SteamVR dashboard is open

#### Toast Notification Settings

Toasts are temporary popup messages shown when switching configs or toggling the master switch.

[IMAGE: Toast notification preview area showing sample text with current settings]

- **Duration**: 1–30 seconds (default 2.0)
- **Vertical Position**: 0.0–1.0 (0=bottom, 1=top)
- **Text Size**: 15–100 points (default 32)
- **Background Color**: color picker (ARGB format)
- **Background Opacity**: 0.0–1.0

#### Status Indicator Settings

The status indicator is a small, always-visible marker in your field of view.

- **Size**: 0–20 pixels (default 5)
- **Opacity**: 0.0–1.0
- **Position**: clickable canvas panel — drag the marker position intuitively (X/Y both 0.0–1.0)
- **Custom Icon**: choose a PNG image to replace the default marker

#### Overlay Positioning

- **Distance**: 0.2–2.0 meters (default 0.8 — how far the overlay appears from you)
- **Size Scale**: 0.5–3.0× (default 1.2×)

👉 More details: [VR Overlay](VR-Overlay-en)

---

### 📂 Default Config File

Specify which mapping configuration profile loads automatically at startup.

[IMAGE: Default config file dropdown showing available configuration names]

Select an existing config from the dropdown. The next time you launch VRCHOTAS, this config loads automatically.

# Mapping Guide

This is the core functionality page of VRCHOTAS. The mapping system transforms your physical device actions into VR controller inputs.

> [中文版](zh/Mapping-Guide)

---

### What is a Mapping?

A **mapping** defines three elements:

```
Physical Device Input  →  Signal Processing  →  VR Controller Target
      (Source)             (Parameters)            (Target)
```

- **Source**: An axis or button on your physical device
- **Processing**: Signal adjustments via deadzone, curve, saturation, and other parameters
- **Target**: Which part of the VR controller is controlled

[IMAGE: Diagram showing the mapping pipeline — Physical Joystick → Processing → VR Controller]

---

### Mapping Editor Layout

How to open the mapping editor:
- Click **"Add Mapping"** to create a new mapping
- Select an existing mapping and click **"Edit Mapping"** to modify it

[IMAGE: Mapping Editor window — ① Source Detection, ② Target Selection, ③ Keyboard Mapping, ④ Curves & Parameters, ⑤ State Panel]

| Area | Purpose |
|------|---------|
| **Source Detection** | Auto-detect the physical input (axis or button) |
| **Target Selection** | Choose which VR controller function the input controls |
| **Keyboard Mapping** | (Keyboard target only) Configure key and target window |
| **Curves & Parameters** | Adjust deadzone, curve, saturation, etc. |
| **State Panel** | Configure toggle, inversion, and other advanced behaviors |

---

### Target Type Details

#### 🕹️ Thumbstick Axis (Thumbstick X / Thumbstick Y)

Controls the horizontal or vertical movement of the VR controller's thumbstick.

[IMAGE: Mapping editor with Thumbstick X selected]

- Best for: flight stick pitch/roll axes, steering wheel turn axis
- Output range: -1.0 (full left/down) to +1.0 (full right/up)
- Multiple mappings can combine on the same thumbstick axis

#### 🧭 Thumbstick Vector

Controls the thumbstick by **angle + magnitude**, ideal for mapping buttons to fixed directions.

[IMAGE: Mapping editor with Thumbstick Vector selected, showing angle slider and arrow preview]

- **Angle**: 0°–360° (0°=up, 90°=right, 180°=down, 270°=left)
- **Magnitude**: 0.0–1.0
- Editor shows an **arrow preview**

#### 🔫 Trigger

Controls the VR controller's trigger axis. Output range: 0.0 to 1.0.

#### ✊ Grip

Controls the VR controller's grip axis. Output range: 0.0 to 1.0.

#### 🔘 VR Buttons

Map physical inputs to various VR controller buttons.

| Button Target | VR Controller Action |
|---------------|---------------------|
| **Thumbstick Click** | Press the thumbstick |
| **Primary Face Button** | A (right) / X (left) |
| **Secondary Face Button** | B (right) / Y (left) |
| **System Button** | System/menu button |
| **Recenter Hand** | Reset hand position |

#### 🖐️ Controller Pose

Control the VR controller's 3D position and rotation using physical axes.

**Position:** X (left/right), Y (up/down), Z (forward/back)
**Orientation:** Yaw, Pitch, Roll
**Velocity:** Linear and Angular velocity

> 💡 Pose mappings are best used with the [Pose Preview window](en/Pose-Mapping).

#### 🔄 Pose Action

Trigger reset operations: Reset Position, Reset Orientation, Reset Hand.

#### ⌨️ Keyboard Mapping

Convert physical device actions into keyboard key presses.

**Options:**
- **Target Key**: Choose which keyboard key to send
- **Modifiers**: Attach Ctrl, Shift, or Alt
- **Target Window (optional)**: Match by window title or process name

---

### Advanced Parameters

#### 📏 Deadzone

Filters out small jitter near the joystick's center position.

[IMAGE: Curve preview panel showing deadzone effect]

- Range: 0.0 – 1.0 (default 0.0)
- Recommended: 0.02–0.05 for most joysticks

#### 📈 Curve

Adjusts the input-to-output response curve.

[IMAGE: Curve preview panel showing positive and negative curves]

- Range: -1.0 – +1.0 (default 0.0 = linear)
- **Positive (>0)**: finer control near center
- **Negative (<0)**: more aggressive near edges

#### 📊 Saturation

Scales the maximum output magnitude. Range: 0.0 – 2.0+ (default 1.0).

#### 🔄 Invert

Flips the input or output direction.

#### 🎚️ Button Threshold

When using an **axis** as source mapped to a **button** target.

[IMAGE: Mapping editor showing button threshold slider]

- Range: 0.0 – 1.0 (default 0.95)
- **Bidirectional**: absolute value exceeds threshold → triggers
- **Unidirectional**: only positive values trigger

#### 🔘 Toggle Mode

Converts a momentary button into a **toggle switch**: press once to activate, press again to deactivate.

[IMAGE: Mapping editor state panel with Toggle checkbox enabled]

---

### Managing the Mapping List

- **Drag & Drop Reorder**: Mappings execute top to bottom
- **Enable/Disable**: Temporarily disable individual mappings
- **Locate Mapping**: Highlights active mapping when device is used
- **Duplicate Detection**: Identical source+target mappings are highlighted

[IMAGE: Mapping list showing drag-and-drop reordering]

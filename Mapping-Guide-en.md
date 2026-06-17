# Mapping Guide

This is the core functionality page of VRCHOTAS. The mapping system transforms your physical device actions into VR controller inputs.

> [中文版](Mapping-Guide-zh)

---

### What is a Mapping?

A **mapping** defines three elements: **Source** (physical axis/button) → **Processing** (deadzone/curve/saturation) → **Target** (VR controller function)

[IMAGE: Diagram showing the mapping pipeline — Physical Joystick → Processing → VR Controller]

---

### Mapping Editor

[IMAGE: Mapping Editor window — ① Source Detection, ② Target Selection, ③ Keyboard Mapping, ④ Curves & Parameters, ⑤ State Panel]

| Area | Purpose |
|------|---------|
| **Source Detection** | Auto-detect physical input |
| **Target Selection** | Choose VR controller function |
| **Keyboard Mapping** | Configure key and target window |
| **Curves & Parameters** | Deadzone, curve, saturation, etc. |
| **State Panel** | Toggle, inversion, etc. |

---

### Target Type Details

#### 🕹️ Thumbstick Axis (X/Y)
Controls thumbstick horizontal/vertical. Range -1.0 to +1.0. Multiple mappings can combine.

#### 🧭 Thumbstick Vector
Angle (0°–360°) + Magnitude (0.0–1.0). Editor shows arrow preview.

#### 🔫 Trigger / ✊ Grip
Controls trigger and grip axes. Range 0.0 to 1.0.

#### 🔘 VR Buttons
Map to thumbstick click, primary/secondary face buttons, system button, recenter hand.

#### 🖐️ Controller Pose
Control 3D position (X/Y/Z), rotation (Yaw/Pitch/Roll), and velocity.

> 💡 Use with the [Pose Preview window](Pose-Mapping-en) for real-time feedback.

#### 🔄 Pose Action
Reset position, reset orientation, reset hand.

#### ⌨️ Keyboard Mapping
Send keyboard keys. Optional window targeting (by title or process name). Supports Ctrl/Shift/Alt modifiers.

---

### Advanced Parameters

| Parameter | Range | Description |
|-----------|-------|-------------|
| **Deadzone** | 0.0–1.0 | Filter center jitter, recommend 0.02–0.05 |
| **Curve** | -1.0–+1.0 | Pos=finer center, Neg=more aggressive edges |
| **Saturation** | 0.0–2.0+ | Scale max output |
| **Invert** | on/off | Flip input or output direction |
| **Button Threshold** | 0.0–1.0 | Axis→button trigger, bidirectional/unidirectional |
| **Toggle Mode** | on/off | Press once on, press again off |

[IMAGE: Curve preview panel showing deadzone/curve/saturation effects]

---

### Managing the Mapping List

- **Drag & Drop Reorder**: Mappings execute top to bottom
- **Enable/Disable**: Checkbox to temporarily disable individual mappings
- **Locate Mapping**: Highlights active entry when device is used
- **Duplicate Detection**: Identical source+target pairs highlighted

[IMAGE: Mapping list showing drag-and-drop reordering]

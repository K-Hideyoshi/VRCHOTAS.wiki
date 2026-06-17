# Mapping Guide

This is the core functionality page of VRCHOTAS. The mapping system transforms your physical device actions into VR controller inputs.

> [中文版](Mapping-Guide-zh)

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

[IMAGE: Diagram showing the mapping pipeline — Physical Joystick → Processing (Deadzone/Curve/Saturation) → VR Controller]

---

### Mapping Editor Layout

How to open the mapping editor:
- Click **"Add Mapping"** to create a new mapping
- Select an existing mapping and click **"Edit Mapping"** to modify it

[IMAGE: Mapping Editor window with all sections labeled — ① Source Detection, ② Target Selection, ③ Keyboard Mapping, ④ Curves & Parameters, ⑤ State Panel]

The mapping editor has five areas:

| Area | Purpose |
|------|---------|
| **Source Detection** | Auto-detect the physical input you want to map (axis or button) |
| **Target Selection** | Choose which VR controller function the input controls |
| **Keyboard Mapping** | (Keyboard target only) Configure the key to send and target window |
| **Curves & Parameters** | Adjust signal processing (deadzone, curve, saturation, etc.) |
| **State Panel** | Configure toggle, inversion, and other advanced behaviors |

---

### Target Type Details

#### 🕹️ Thumbstick Axis (Thumbstick X / Thumbstick Y)

Controls the horizontal or vertical movement of the VR controller's thumbstick.

[IMAGE: Mapping editor with Thumbstick X selected, showing the axis target dropdown]

- Best for: flight stick pitch/roll axes, steering wheel turn axis
- Output range: -1.0 (full left/down) to +1.0 (full right/up)
- Multiple mappings can **combine** on the same thumbstick axis (e.g., two physical axes mapped to X and Y separately)

---

#### 🧭 Thumbstick Vector

Controls the thumbstick by **angle + magnitude**, ideal for mapping buttons to fixed directions.

[IMAGE: Mapping editor with Thumbstick Vector selected, showing angle slider and visual arrow preview]

- **Angle**: 0°–360°, controls which direction the thumbstick points (0°=up, 90°=right, 180°=down, 270°=left)
- **Magnitude**: 0.0–1.0, controls how far the stick is pushed
- The editor shows an **arrow preview** to visualize the current angle and magnitude
- Common use: mapping a single button to "push forward at full strength"

---

#### 🔫 Trigger

Controls the VR controller's trigger axis.

[IMAGE: Mapping editor with Trigger selected as target]

- Output range: 0.0 (not pressed) to 1.0 (fully pressed)
- Best for: flight stick throttle axis, racing pedal brake/accelerator axis

---

#### ✊ Grip

Controls the VR controller's grip axis.

[IMAGE: Mapping editor with Grip selected as target]

- Output range: 0.0 (released) to 1.0 (fully gripped)
- Best for: controlling grab actions via axis or button

---

#### 🔘 VR Buttons

Map physical inputs to various VR controller buttons.

[IMAGE: Mapping editor with Button target showing the button type dropdown list]

Supported VR button targets:

| Button Target | Corresponding VR Controller Action |
|---------------|-------------------------------------|
| **Thumbstick Click** | Press the thumbstick |
| **Primary Face Button** | A button (right hand) / X button (left hand) |
| **Secondary Face Button** | B button (right hand) / Y button (left hand) |
| **System Button** | System/menu button |
| **Recenter Hand** | Reset hand position |

---

#### 🖐️ Controller Pose

Control the VR controller's 3D position and rotation using physical axes.

[IMAGE: Pose Preview window with a controller pose mapping active, showing position changing]

**Position Control:**
- X axis: left/right movement
- Y axis: up/down movement
- Z axis: forward/backward movement

**Rotation Control:**
- Yaw: left/right rotation
- Pitch: up/down rotation
- Roll: rotation around the forward axis

**Velocity Control:**
- Linear velocity (X/Y/Z): control movement speed
- Angular velocity (X/Y/Z): control rotation speed

> 💡 Pose mappings are best used with the [Pose Preview window](Pose-Mapping-en) to see the effect in real time.

---

#### 🔄 Pose Action

Trigger reset operations for the VR controller's pose.

- **Reset Position (X/Y/Z)**: Reset a specific position axis to its anchor point
- **Reset Orientation (Pitch/Roll/Yaw)**: Reset a specific rotation axis to its anchor point
- **Reset Hand**: Reset all position and rotation at once

---

#### ⌨️ Keyboard Mapping

Convert physical device axis/button actions into keyboard key presses.

[IMAGE: Mapping editor with Keyboard target selected, showing key selection and window targeting options]

**Configuration options:**
- **Target Key**: Choose which keyboard key to send
- **Modifiers**: Attach Ctrl, Shift, or Alt
- **Target Window (optional)**:
  - Match by window title substring
  - Match by process name
  - Leave blank to send globally (current active window)

> 💡 Keyboard mapping automatically focuses the target window before sending the key, then restores the previous window focus afterward.

---

### Advanced Parameters

#### 📏 Deadzone

Filters out small jitter and noise near the joystick's center position.

[IMAGE: Curve preview panel showing the deadzone effect — a flat region near the center of the input-output graph]

- Range: 0.0 – 1.0 (default 0.0)
- How it works: creates a "dead zone" near center where input produces zero output
- Recommended: 0.02–0.05 for most joysticks

---

#### 📈 Curve

Adjusts the input-to-output response curve, changing how the joystick sensitivity feels.

[IMAGE: Curve preview panel showing positive curve (S-shaped, finer control near center) and negative curve (more aggressive near edges)]

- Range: -1.0 – +1.0 (default 0.0 = linear)
- **Positive curve (>0)**: finer control near center, good for precision adjustments
- **Negative curve (<0)**: more aggressive near edges, good for quick reactions
- The editor provides a **real-time curve preview graph** with a red marker at the current input position

---

#### 📊 Saturation

Scales the maximum output magnitude.

[IMAGE: Curve preview panel showing saturation effect — the output line stops at a lower value]

- Range: 0.0 – 2.0+ (default 1.0 = no scaling)
- **< 1.0**: reduces maximum output (e.g., set to 0.5 and pushing all the way outputs only half strength)
- **> 1.0**: amplifies output (exceeds normal range; generally not recommended above 1.0)

---

#### 🔄 Invert

Flips the input or output direction.

- **Input Invert**: reverses the physical input direction (push left = output right)
- **Output Invert**: reverses the processed output direction

---

#### 🎚️ Button Threshold

When using an **axis** as source mapped to a **button** target, a threshold determines what counts as "pressed."

[IMAGE: Mapping editor showing button threshold slider with bidirectional/unidirectional option]

- Range: 0.0 – 1.0 (default 0.95)
- **Bidirectional mode**: axis absolute value exceeds threshold → triggers (push left OR right counts as pressed)
- **Unidirectional mode**: only positive values exceeding threshold trigger (only push right counts as pressed)
- **Trigger Invert**: reverses the threshold logic (below threshold counts as pressed)

---

#### 🔘 Toggle Mode

Converts a momentary button into a **toggle switch**: press once to activate, press again to deactivate.

[IMAGE: Mapping editor state panel with Toggle checkbox enabled]

- Best for: switch-type operations that need to stay on (like holding a trigger continuously)
- Each mapping maintains its own **independent toggle state**
- When used with pose actions: press once to reset, press again to cancel

---

### Managing the Mapping List

#### Reordering with Drag & Drop

Mappings execute **top to bottom** in the list order. Drag entries to change their priority.

[IMAGE: Mapping list showing drag-and-drop reordering of a mapping entry]

> 💡 When multiple mappings point to the same target, the lower one in the list overwrites the one above.

#### Enable/Disable Individual Mappings

Each mapping has a checkbox on the left — you can **temporarily disable** it without deleting.

[IMAGE: Mapping list with one entry unchecked/disabled, shown in gray]

#### Locate Mapping

After clicking the **"Locate Mapping"** button, when you operate a physical device, the corresponding mapping entry **flashes/highlights** in the list.

[IMAGE: Mapping list with one entry highlighted/flashing when its source input is activated]

This is extremely useful when you have many mappings — it helps you quickly find "which mapping responds to this button."

#### Duplicate Detection

If two mappings have identical source and target, they are marked with a **special color** in the list, alerting you to a possible conflict.

[IMAGE: Mapping list showing duplicate mappings highlighted with a warning color]

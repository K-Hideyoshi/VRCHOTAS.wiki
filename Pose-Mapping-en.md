# Pose Mapping

> [中文版](Pose-Mapping-zh)

---

### What is Pose Mapping?

Pose mapping lets you control the VR controller's **3D position and rotation** using physical device axes. This goes beyond simple button and thumbstick mappings — you can make the VR controller move, rotate, and even simulate hand motion in response to your joystick.

[IMAGE: Pose Preview window showing a virtual controller model with position and rotation data changing in real time]

---

### Pose Preview Window

The Pose Preview window is the key tool for understanding and debugging pose mappings. Open it via **View → Pose Preview**.

[IMAGE: Pose Preview window with all sections labeled]

The Pose Preview window displays:

| Area | Content |
|------|---------|
| **Position Coordinates** | Real-time X (left/right), Y (up/down), Z (forward/back) values |
| **Quaternion** | W, X, Y, Z components |
| **Euler Angles** | Yaw, Pitch, Roll values in degrees |
| **Linear Velocity** | Movement speed in X/Y/Z directions |
| **Angular Velocity** | Rotation speed in X/Y/Z directions |
| **3D Axes** | Red=X, Green=Y, Blue=Z — visual orientation of the controller |

[IMAGE: Close-up of the 3D axis visualization — colored arrows showing controller orientation]

---

### Types of Pose Mappings

In the mapping editor, after selecting **"Controller Pose"** as the target type, you can map to these specific targets:

#### Position

Control the VR controller's spatial position:

| Target | Effect |
|--------|--------|
| **Position X** | Move controller left/right |
| **Position Y** | Move controller up/down |
| **Position Z** | Move controller forward/backward |

> 💡 Typical use: map a flight stick's X/Y axes to position X/Y to move the virtual hand with the stick.

#### Orientation

Control the VR controller's rotation:

| Target | Effect |
|--------|--------|
| **Yaw** | Rotate left/right (shake head) |
| **Pitch** | Rotate up/down (nod) |
| **Roll** | Rotate around the forward axis (tilt head) |

> 💡 The calculation order and reference coordinate system for rotations can be adjusted in [Preferences](Preferences-en).

#### Velocity

Control the VR controller's movement speed (rather than directly controlling position):

| Target | Effect |
|--------|--------|
| **Linear Velocity X/Y/Z** | Control movement speed and direction |
| **Angular Velocity X/Y/Z** | Control rotation speed and direction |

---

### Pose Actions

In addition to directly controlling pose, you can map physical inputs to **pose actions** — trigger-based operations:

| Action | Effect |
|--------|--------|
| **Reset Position X/Y/Z** | Restore a specific position axis to its anchor point |
| **Reset Orientation** | Restore a specific rotation axis to its anchor point |
| **Reset Hand** | Restore all position and rotation at once |

> 💡 Combine with toggle mode: press once to reset to anchor, press again to cancel.

---

### Anchor System

An anchor is the **reference origin** for pose mapping. Each configuration profile automatically saves a pair of left/right hand anchor data.

[IMAGE: Conceptual diagram showing anchor point as the reference origin for pose mapping]

- When you use a "reset" action, the controller returns to the anchor position
- Anchors are automatically saved and loaded with each configuration profile
- When switching or deleting configs, the corresponding anchor data is also cleaned up

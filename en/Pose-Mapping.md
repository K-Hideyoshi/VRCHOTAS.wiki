# Pose Mapping

> [中文版](zh/Pose-Mapping)

---

### What is Pose Mapping?

Pose mapping lets you control the VR controller's **3D position and rotation** using physical device axes.

[IMAGE: Pose Preview window showing virtual controller model with real-time data]

---

### Pose Preview Window

Open via **View → Pose Preview**.

[IMAGE: Pose Preview window with all sections labeled]

| Area | Content |
|------|---------|
| **Position Coordinates** | Real-time X/Y/Z values |
| **Quaternion** | W, X, Y, Z components |
| **Euler Angles** | Yaw/Pitch/Roll in degrees |
| **Linear Velocity** | Movement speed in X/Y/Z |
| **Angular Velocity** | Rotation speed in X/Y/Z |
| **3D Axes** | Red=X, Green=Y, Blue=Z |

---

### Types of Pose Mappings

After selecting **"Controller Pose"** in the mapping editor:

#### Position
| Target | Effect |
|--------|--------|
| **Position X** | Left/right |
| **Position Y** | Up/down |
| **Position Z** | Forward/back |

#### Orientation
| Target | Effect |
|--------|--------|
| **Yaw** | Left/right rotation |
| **Pitch** | Up/down rotation |
| **Roll** | Rotation around forward axis |

> 💡 Rotation order and coordinate system can be adjusted in [Preferences](en/Preferences).

#### Velocity
| Target | Effect |
|--------|--------|
| **Linear Velocity X/Y/Z** | Movement speed/direction |
| **Angular Velocity X/Y/Z** | Rotation speed/direction |

---

### Pose Actions

| Action | Effect |
|--------|--------|
| **Reset Position X/Y/Z** | Restore to anchor |
| **Reset Orientation** | Restore to anchor |
| **Reset Hand** | Restore all at once |

> 💡 Combine with toggle mode: press once to reset, press again to cancel.

---

### Anchor System

An anchor is the **reference origin** for pose mapping. Each config auto-saves left/right hand anchor data.

[IMAGE: Conceptual diagram showing anchor point]

- Reset actions return controller to anchor position
- Anchors auto-save/load with each config
- Anchors are cleaned up when switching or deleting configs

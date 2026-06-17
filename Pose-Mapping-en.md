# Pose Mapping

> [中文版](Pose-Mapping-zh)

---

Control the VR controller's **3D position and rotation** using physical device axes.

[IMAGE: Pose Preview window showing virtual controller model]

---

### Pose Preview Window

Open via **View → Pose Preview**.

| Display | Details |
|---------|---------|
| Position | Real-time X/Y/Z values |
| Euler Angles | Yaw/Pitch/Roll in degrees |
| Velocity | Linear and Angular |
| 3D Axes | Red=X, Green=Y, Blue=Z |

[IMAGE: Close-up of 3D axis visualization]

---

### Mapping Types

**Position**: X (left/right), Y (up/down), Z (forward/back)

**Orientation**: Yaw, Pitch, Roll  
> 💡 Rotation order and coordinate system adjustable in [Preferences](Preferences-en).

**Velocity**: Linear X/Y/Z, Angular X/Y/Z

---

### Pose Actions

| Action | Effect |
|--------|--------|
| Reset Position X/Y/Z | Restore to anchor |
| Reset Orientation | Restore to anchor |
| Reset Hand | Restore all at once |

> 💡 Combine with toggle mode: press once to reset, press again to cancel.

---

### Anchor System

Anchor is the **reference origin** for pose mapping. Each config auto-saves left/right hand anchors. Reset actions return controller to anchor.

[IMAGE: Conceptual diagram showing anchor point]

# VR Overlay

> [中文版](VR-Overlay-zh)

---

### What is the VR Overlay?

The VR overlay is the information interface that VRCHOTAS displays inside your VR headset. It consists of two parts:

[IMAGE: VR headset view showing both the status indicator (small dot) and a toast notification popup]

1. **Status Indicator** — a small, always-visible marker
2. **Toast Notifications** — temporary popup text messages

---

### Status Indicator

The status indicator is a **small marker** always visible in your VR field of view. Its purpose is to let you know at a glance whether mappings are active.

[IMAGE: Close-up of the status indicator in VR — a small colored dot in the peripheral vision]

- When the master switch is **ON**, the indicator shows (mappings are working)
- When the master switch is **OFF**, the indicator hides (mappings are paused)

Through [Preferences](Preferences-en), you can customize the indicator's:
- Size
- Opacity
- Position in your field of view
- Icon (can use a custom PNG image)

---

### Toast Notifications

Toasts are **brief popup text messages** that appear when:

- Switching mapping configuration profiles (shows the new config name)
- Turning the master switch on or off (shows current state)
- Other events that need your attention

[IMAGE: Toast notification in VR showing "Config: VRChat-Flight loaded" text]

Toasts disappear automatically after a few seconds. Through [Preferences](Preferences-en), you can adjust:
- Display duration (1–30 seconds)
- Text size
- Background color and opacity
- Vertical position in your field of view

---

### Auto-Hide with Dashboard

If you open the SteamVR dashboard (system menu) while in VR, the overlay can **automatically hide** to avoid obstructing the dashboard interface.

Enable this by checking **"Hide When Dashboard Visible"** in [Preferences](Preferences-en).

[IMAGE: Preferences window with "Hide When Dashboard Visible" checkbox highlighted]

---

### Disabling the Overlay

If you don't need the overlay, uncheck **"Enable Overlay"** in [Preferences](Preferences-en). When disabled, no VRCHOTAS content appears in the headset.

# Troubleshooting

> [中文版](zh/Troubleshooting)

---

### Quick Diagnostics

First verify: Is VRCHOTAS running? SteamVR? Device connected? Master Switch **ON** (green)?

[IMAGE: Main window status bar showing driver heartbeat active]

---

### Virtual Controllers Not Visible in SteamVR

1. **Driver not deployed**: Check `%LOCALAPPDATA%\openvr\drivers\vrchotas\` for required files. Close SteamVR, restart VRCHOTAS.
2. **Driver not registered**: Restart VRCHOTAS. Try running as administrator once if needed.
3. **Multi-driver not enabled**: VRCHOTAS auto-configures this. Close SteamVR and restart VRCHOTAS.
4. **Cache issue**: Close and restart SteamVR, or restart your computer.

[IMAGE: SteamVR dashboard showing two virtual controllers detected]

---

### Input Not Responding

1. Verify **Master Switch is ON** (green)
2. Verify **device is detected** (device monitor shows value changes)
3. Verify **mappings exist and are enabled** (checkboxes ticked)
4. Verify **mapping target is correct** (double-click to edit)
5. Use **"Locate Mapping"** to find the matching entry

---

### Mapping Behavior Not as Expected

| Issue | Fix |
|-------|-----|
| Too sensitive / not sensitive | Adjust **Curve** parameter |
| Jitter at center | Increase **Deadzone** (start at 0.02) |
| Max output insufficient | Check **Saturation** is 1.0 |
| Buttons not responding | Check **Button Threshold** (default 0.95) |
| Direction reversed | Enable **Invert** |

[IMAGE: Mapping editor curves panel showing deadzone, curve, saturation sliders]

---

### Other Issues

- **Config file won't load**: Check `%APPDATA%\VRCHOTAS\configs\` for file existence
- **VR overlay not showing**: Check "Enable Overlay" in preferences, verify opacity isn't 0

### Viewing Logs

**View → Log Window**. Logs are at `%APPDATA%\VRCHOTAS\logs\`.

[IMAGE: Log window showing entries filtered by Warning and Error levels]

If unresolved, report on GitHub Issues with relevant logs attached.

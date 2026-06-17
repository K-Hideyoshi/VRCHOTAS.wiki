# Troubleshooting

> [中文版](Troubleshooting-zh)

---

### Quick Diagnostics

Verify: VRCHOTAS running? SteamVR? Device connected? Master Switch **ON** (green)?

[IMAGE: Main window status bar showing driver heartbeat active]

---

### Virtual Controllers Not Visible

1. **Driver not deployed**: Check `%LOCALAPPDATA%\openvr\drivers\vrchotas\`. Close SteamVR, restart VRCHOTAS.
2. **Driver not registered**: Restart VRCHOTAS. Try admin once if needed.
3. **Multi-driver not enabled**: VRCHOTAS auto-configures. Close SteamVR, restart.
4. **Cache issue**: Restart SteamVR or computer.

[IMAGE: SteamVR dashboard showing two virtual controllers]

---

### Input Not Responding

1. Verify **Master Switch ON** (green)
2. Verify **device detected** (monitor shows changes)
3. Verify **mappings exist & enabled** (checkboxes ticked)
4. Verify **mapping target correct** (double-click to edit)
5. Use **"Locate Mapping"** to find matching entry

---

### Mapping Behavior Issues

| Issue | Fix |
|-------|-----|
| Too sensitive/not | Adjust **Curve** |
| Center jitter | Increase **Deadzone** (from 0.02) |
| Max output too low | Check **Saturation**=1.0 |
| Buttons not working | Check **Button Threshold**=0.95 |
| Direction reversed | Enable **Invert** |

[IMAGE: Mapping editor curves panel]

---

### Other

- **Config won't load**: Check `%APPDATA%\VRCHOTAS\configs\`
- **Overlay not showing**: Check "Enable Overlay" and opacity in preferences

### Logs

**View → Log Window**. Files at `%APPDATA%\VRCHOTAS\logs\`.

[IMAGE: Log window]

Report unresolved issues on GitHub Issues with logs attached.

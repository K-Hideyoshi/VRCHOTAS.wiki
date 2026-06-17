# Troubleshooting

> [中文版](../zh/Troubleshooting)

---

### Quick Diagnostics

Before diving into specific issues, verify these basics:

1. Is VRCHOTAS running?
2. Is SteamVR running?
3. Is your physical device properly connected to the computer?
4. Is the Master Switch **ON** (green)?

[IMAGE: Main window status bar showing driver heartbeat active and sync rate displayed]

---

### Issue: Virtual Controllers Not Visible in SteamVR

**Possible causes and solutions:**

#### 1. Driver Not Deployed

VRCHOTAS auto-deploys the driver on first launch. If this process fails:

- **Check**: open `%LOCALAPPDATA%\openvr\drivers\vrchotas\` and confirm these files exist:
  - `driver.vrdrivermanifest`
  - `bin\win64\driver_vrchotas.dll`
- **Fix**: close SteamVR, restart VRCHOTAS to let it retry deployment

#### 2. Driver Not Registered

- **Fix**: close SteamVR, restart VRCHOTAS. The software auto-registers the driver.
- If it still doesn't work, try running VRCHOTAS as administrator once.

#### 3. Multi-Driver Support Not Enabled

SteamVR needs to allow loading multiple drivers.

- **Fix**: VRCHOTAS configures this automatically. If it fails, close SteamVR and restart VRCHOTAS.

#### 4. SteamVR Cache Issue

- **Fix**: close SteamVR, then restart it. If the issue persists, restart your computer and try again.

[IMAGE: SteamVR dashboard showing two virtual controllers detected and active]

---

### Issue: Input Not Responding

Virtual controllers are visible in SteamVR, but physical device inputs aren't coming through.

#### Check Steps:

1. **Verify Master Switch is ON** — the button in the main window should be green
   [IMAGE: Master Switch button highlighted, showing green/enabled state]

2. **Verify device is detected** — in the device monitor, operating your physical device should show value changes
   [IMAGE: Device monitor showing axis values changing in real time]

3. **Verify mappings exist and are enabled** — check that mapping entries exist and their checkboxes are ticked
   [IMAGE: Mapping list with Enabled checkboxes checked]

4. **Verify mapping target is correct** — double-click a mapping entry to open the editor and verify the target and parameters
   [IMAGE: Mapping editor showing a correctly configured mapping]

5. **Use "Locate Mapping"** — click the Locate Mapping button, then operate your physical device. If a mapping responds, its entry will highlight.

---

### Issue: Mapping Behavior Not as Expected

#### Joystick too sensitive / not sensitive enough

- Adjust the mapping's **Curve** parameter (Mapping Editor → Curves panel)
- Positive curve gives finer control near center, negative curve is more aggressive near edges

#### Joystick jitter at center

- Increase the **Deadzone** parameter (try starting from 0.02)

#### Pushing stick to max but VR only moves halfway

- Check if the **Saturation** parameter has been lowered (default should be 1.0)

#### Buttons not responding

- If using an axis as source mapped to a button, check if the **Button Threshold** is set appropriately (default 0.95)
- Check if the correct threshold direction mode (bidirectional/unidirectional) is selected

#### Direction is reversed

- Enable the **Invert** option in the mapping editor

[IMAGE: Mapping editor curves panel showing deadzone, curve, and saturation sliders with live preview]

---

### Issue: Config File Won't Load

- **Check**: open `%APPDATA%\VRCHOTAS\configs\` and confirm the config file exists
- **Fix**: if the file is corrupted, restore from backup or delete the problem file and recreate the config
- Click **File → Refresh Config List** to update the file list in the menu

---

### Issue: VR Overlay Not Showing

- Check that **"Enable Overlay"** is ticked in preferences
- If the SteamVR dashboard is open, check the **"Hide When Dashboard Visible"** setting
- Verify that the status indicator's **Opacity** is not set to 0

---

### Viewing Logs

Log files contain detailed runtime information, very helpful for diagnosing issues.

1. Click **View → Log Window** to see real-time logs
2. Click the **"Open Log Folder"** button in the log window to browse historical log files
3. Log files are located at: `%APPDATA%\VRCHOTAS\logs\`

[IMAGE: Log window showing entries filtered by Warning and Error levels]

If the above steps don't resolve your issue, please report it on the project's GitHub Issues page and attach the relevant log files.

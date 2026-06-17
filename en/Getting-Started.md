# Getting Started Guide

> [中文版](../zh/Getting-Started)

---

### Step 1: Download and Extract

Download the latest VRCHOTAS portable package (`VRCHOTAS-<version>-portable.zip`) from the releases page and extract it to a folder of your choice.

[IMAGE: Download page with the portable zip highlighted]

> ⚠️ Do not place the software in a folder that requires administrator permissions (e.g., `C:\Program Files`). Desktop or user folders are recommended.

### Step 2: Close SteamVR

Before launching VRCHOTAS, **make sure SteamVR is completely closed**.

- Right-click the SteamVR icon in the system tray and select "Exit"
- If Steam is also running, it's recommended to close it as well

[IMAGE: SteamVR system tray icon with Exit option highlighted]

> ❓ Why close SteamVR? VRCHOTAS needs to deploy the driver and configure settings before SteamVR starts.

### Step 3: Launch VRCHOTAS

Double-click `VRCHOTAS.exe` to start the application. On first launch, the software will automatically:

- ✅ Detect your SteamVR installation
- ✅ Deploy the virtual controller driver
- ✅ Register the driver with SteamVR
- ✅ Enable multi-driver support

[IMAGE: VRCHOTAS main window on first launch]

### Step 4: Verify Device Connection

In the **Device Monitor** area of the main window, you should see your connected physical device.

- Expand the device monitor panel (if collapsed)
- Move a joystick axis or press a button and observe the values changing in the UI
- If your device doesn't appear, check that it's properly connected to your computer

[IMAGE: Device monitor panel showing an active joystick with axes and buttons responding]

### Step 5: Create Your First Mapping

Let's create a simple mapping to quickly experience the functionality:

1. Click **"Add Mapping"** in the mapping list
2. In the mapping editor, the **Source Detection** area will automatically wait for your input
3. Move the joystick axis you want to use (e.g., push the X axis left/right)
4. In the **Target** area, select "Thumbstick X"
5. Click **"OK"** to save the mapping

[IMAGE: Mapping Editor window with Source Detection detecting an axis and Thumbstick X selected as target]

> 💡 This mapping means: when you move your physical joystick left or right, the VR virtual controller's thumbstick moves left or right as well.

### Step 6: Start SteamVR

Now start SteamVR. Once SteamVR is fully loaded:

- The **Driver Heartbeat** indicator in VRCHOTAS should show green/active
- The **Sync Rate** should display a steady value (e.g., 90 Hz)

[IMAGE: VRCHOTAS main window with driver heartbeat and sync rate indicators active]

### Step 7: Turn On the Master Switch

Click the **Master Switch** button in the VRCHOTAS main window. The button turns green to indicate it's enabled.

[IMAGE: Master Switch button highlighted in green, enabled state]

Now put on your VR headset. In the SteamVR dashboard, you should see two virtual controllers. Move your physical joystick — the virtual controller's thumbstick moves in sync!

[IMAGE: SteamVR dashboard showing two virtual controllers with thumbstick position responding]

### Startup Order Summary

```
① Extract software
② Close SteamVR
③ Launch VRCHOTAS
④ Verify devices, create mappings
⑤ Start SteamVR
⑥ Turn on Master Switch
⑦ Start using!
```

### Next Time You Use It

For daily use, just:

1. Launch VRCHOTAS
2. Start SteamVR
3. Turn on the Master Switch

Your configuration and mappings are loaded automatically — no need to set up again.

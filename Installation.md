# Installation Guide - RadioMaster TX16S

Step-by-step guide for installing RF2-dashboards widget on RadioMaster TX16S.

## Prerequisites

- RadioMaster TX16S (or compatible EdgeTX color-screen radio)
- EdgeTX **v2.11.3 or higher**
- Rotorflight v2.2 flight controller
- USB cable

To check EdgeTX version: `MENU > RADIO SETUP > ABOUT > version`

## Installation Steps

### 1. Download the Widget

1. Visit [https://github.com/offer-shmuely/RF2-dashboards](https://github.com/offer-shmuely/RF2-dashboards)
2. Click **Code** → **Download ZIP**
3. Extract the ZIP file on your computer

### 2. Copy Files to SD Card

**Connect the radio via USB:**
1. Connect TX16S to your computer with a USB cable
2. On the radio: `MENU > RADIO SETUP > USB Mode` → select **Storage (SD)**
3. The SD card appears as a removable drive on your computer

**Copy the following folders** from the extracted ZIP to the SD card:

```
SD-CARD/
 ├── SCRIPTS/
 │   └── RF2-dashboards/    ← Copy entire folder from download
 └── WIDGETS/
     ├── rf2_dashboard/     ← Copy from download
     └── rf2_server/        ← Copy from download
```

> **Important:** Both the `WIDGETS/rf2_dashboards/` and `WIDGETS/rf2_server/` folders are required. The dashboard widget (`rf2_dashboard`) reads and displays telemetry, while the server widget (`rf2_server`) handles communication with the flight controller in the background.

Safely eject the SD card from your computer before unplugging.

### 3. Add the Server Widget (Topbar)

The `rf2_server` widget must run in the **topbar** at all times to relay telemetry to the dashboard.

1. Power on TX16S and select your model
2. Press **MENU** → **SCREEN SETUP** (or **WIDGETS**)
3. Select the **topbar** area
4. Tap a widget zone → **Select widget** → choose **rf2_server**

### 4. Add the Dashboard Widget

1. Press **MENU** → **SCREEN SETUP** (or **WIDGETS**)
2. Select a screen layout (recommend **Full screen** for the main dashboard)
3. Tap a widget zone → **Select widget** → choose **rf2_dashboard**

### 5. Configure (Optional)

Long-press the `rf2_dashboard` widget → **Widget settings** to configure:

| Setting | Description |
|---|---|
| **Dashboard style** | Style 1, Style 2, Style 3 (Nitro), or Post-flight |
| **Color theme** | Select color scheme |
| **Reserve capacity** | Battery reserve percentage (0–40%) |

### 6. Verify Installation

**Without a connection:** Widget displays the RF2 logo with "No Connection" — this is normal.

**With a connection:** Power on the Rotorflight flight controller and establish a radio link. You should see:
- Battery voltage and current
- RPM (head speed)
- Temperature
- GPS data (if available)
- `rf2_server` widget shows green dots indicating active communication

---

## Dashboard Styles

**Style 1**

![Style 1](https://github.com/user-attachments/assets/e64ba49f-81d0-454a-ad93-c7a7bf33ffdf)

**Style 2**

![Style 2](https://github.com/user-attachments/assets/db48e464-5c2c-479f-8128-add91d624189)

**Style 3 (Nitro)**

![Style 3](https://github.com/user-attachments/assets/bdba767d-804b-4709-94d4-8bbf7fca5566)

**Post-flight Summary** — automatically displayed after disarm, showing flight statistics and min/max sensor values.

**Style 1**

![Post-flight](https://github.com/user-attachments/assets/49349776-cbca-45e4-8ce9-95eb2cde1b9f)

**Style 2**


---

## Troubleshooting

**Widget not appearing in the selection list?**
- Verify the files are in the correct folders:
  - `SD:/WIDGETS/rf2_dashboard/main.lua`
  - `SD:/WIDGETS/rf2_server/main.lua`
- Restart the radio
- Confirm EdgeTX version is ≥ 2.11.3

**Black screen or Lua error?**
- Make sure both `rf2_dashboard` **and** `rf2_server` widgets are added
- Check the Lua console for error messages: `MENU > RADIO SETUP > Lua CONSOLE`

**No telemetry data displayed?**
- Confirm the flight controller is powered on
- Verify telemetry is enabled: `MENU > MODEL SETUP > TELEMETRY`
- Check that the radio link is active

**Widget disappeared after an EdgeTX update?**
- This is a known issue with EdgeTX versions below 2.11.3
- Update to EdgeTX 2.11.3 or later
- Re-add the widgets after updating


# Flight Controller Settings

### Telemetry settings (ELRS)
- VFR or RQly (signal-quality)
- TPWR (transmit-power)
- ARM (armed-status)
- ARMD (disable-flags)
- Vbat (bat-voltage)
- Vbec (bec-voltage)
- Hspd (head-speed)
- Curr (current)
- Tesc (esc-temperature)
- Capa (capacity)
- PID# (pid-profile)
- RTE# (rate-profile)
- Thr (throttle)


<img width="909" height="734" alt="image" src="https://github.com/user-attachments/assets/f214388b-4554-4c2f-9266-65f5111f4abe" />


<img width="689" height="891" alt="image" src="https://github.com/user-attachments/assets/655865e9-c09a-4778-a9b4-e5d1ea76dff2" />

<img width="698" height="711" alt="image" src="https://github.com/user-attachments/assets/d0f6b25a-2704-46b8-8aeb-187c1309fbfc" />




## Telemetry setting for FrSky protocol (Vantac 007)
if you use Frky protocol accst or access, you need to change the name of the sensors manually to the following:

<img width="1179" height="777" alt="image" src="https://github.com/user-attachments/assets/22230791-31e1-43b5-9a54-a7700d17a6c3" />

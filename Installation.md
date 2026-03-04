# Installation Guide - RadioMaster TX16S

Step-by-step guide for installing RF2-dashboards widget on RadioMaster TX16S.

## Prerequisites

- RadioMaster TX16S (or compatible EdgeTX color screen radio)
- EdgeTX v2.11.3 or higher
- Rotorflight v2.2 flight controller
- USB cable

To check EdgeTX version: `MENU > RADIO SETUP > ABOUT > version`

## Installation Steps

### 1. Download the Widget

1. Visit https://github.com/offer-shmuely/RF2-dashboards
2. Click **Code** → **Download ZIP**
3. Extract the ZIP file

### 2. Copy Files to SD Card

**Connect via USB:**
- Connect TX16S to computer via USB cable
- On the radio: `MENU > RADIO SETUP > USB Mode: Storage (SD)`
- SD card will appear as a drive on your computer

**Copy Files:**
```
SD-CARD/
 ├── SCRIPTS/
 │   └── RF2-dashboards/    ← Copy entire folder from download
 └── WIDGETS/
     ├── rf2_dashboard/     ← Copy from download
     └── rf2_server/        ← Copy from download
```

**Important**: Copy both `SCRIPTS/RF2-dashboards/` and `WIDGETS/rf2_dashboard/` + `WIDGETS/rf2_server/`

Safely eject the SD card from your computer.


### 3. Add server Widget to Your Model
1. Power on TX16S and select your model
2. Press **MENU** → **US-SETUP** (or **SCREEN SETUP/WIDGETS**)
3. Select the topbar
4. Tap widget zone → **Select widget** → Choose **rf2_server**

### 4. Add dashboard Widget to Your Model
1. Power on TX16S and select your model
2. Press **MENU** → **SCREEN SETUP** (or **WIDGETS**)
3. Select a screen layout (recommend "Full screen" for main widget)
4. Tap widget zone → **Select widget** → Choose **rf2_dashboard**

### 4. Configure (Optional)
Long-press the rf2_dashboard widget → **Widget settings** to configure:
- **Dashboard style**: Choose between different dashboard layouts (Style 1, Style 2, Post-flight)
- **Color themes**: Select color scheme for the dashboard
- **Reserve capacity**: Set battery reserve percentage (0-40%)

### 5. Verify Installation

**Without Connection**: Widget displays RF2 logo with "No Connection"

**With Connection**: Connect Rotorflight flight controller to see live telemetry:
- Battery voltage/current
- RPM (head speed)
- Temperature
- GPS data (if available)
- The rf2_server widget will display green dots indicating active communication

## Dashboard Styles

**Style 1:**  
![Style 1](https://github.com/user-attachments/assets/e64ba49f-81d0-454a-ad93-c7a7bf33ffdf)

**Style 2:**  
![Style 2](https://github.com/user-attachments/assets/db48e464-5c2c-479f-8128-add91d624189)

## Troubleshooting

**Widget not in list?**
- Verify files in correct folders: `SD:/WIDGETS/rf2_dashboard/main.lua` and `SD:/WIDGETS/rf2_server/main.lua`
- Restart radio
- Check EdgeTX version ≥ 2.11.3

**Black screen or error?**
- Add both `rf2_dashboard` AND `rf2_server` widgets
- Check Lua console: `MENU > RADIO SETUP > Lua CONSOLE` for errors

**No telemetry data?**
- Power on flight controller
- Check telemetry enabled: `MENU > MODEL SETUP > TELEMETRY`
- Verify radio link active

**Widget disappeared after EdgeTX update?**
- Known issue with EdgeTX < 2.11.3
- Update to EdgeTX 2.11.3+ (recommended)
- Re-add widgets if needed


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

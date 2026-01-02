1. Download the latest release from this repository
1. Copy the SCRIPTS folder to the root of your radio's SD card
1. Copy the WIDGETS folder to the root of your radio's SD card
1. Restart your radio or reload the scripts

## File Structure

```
/
├── SCRIPTS/
│   └── RF2-dashboards/       # Core Widget implementations 
└── WIDGETS/
    ├── rf2_dashboard/        # Main dashboard widget
    └── rf2_server/           # Server widget
```

## Usage

1. Add the RF2_server widget to the top of your screen layout through the EdgeTX widget configuration
2. Add the RF2_dashboard widget to a "fullscreen" layout through the EdgeTX widget configuration
1. **Setup**: Configure your model to use custom-telemetry over your radio link (ELRS, Crossfire, etc.)
3. **Configure**: Each widget has customizable options accessible through the widget settings
4. **Fly**: The dashboard will automatically display telemetry data when your model is powered on and connected

### Telemetry settings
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




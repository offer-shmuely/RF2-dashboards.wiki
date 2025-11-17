1. Download the latest release from this repository
1. Copy the SCRIPTS folder to the root of your radio's SD card
1. Copy the WIDGETS folder to the root of your radio's SD card
1. Restart your radio or reload the scripts
1. Add the widgets to your screen layout through the EdgeTX widget configuration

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

1. **Setup**: Configure your model to use MSP telemetry over your radio link (ELRS, Crossfire, etc.)
2. **Add Widgets**: On your radio, go to the screen setup and add the RF2 widgets you want to use
3. **Configure**: Each widget has customizable options accessible through the widget settings
4. **Fly**: The dashboard will automatically display telemetry data when your model is powered on and connected




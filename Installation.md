1. Download the latest release from this repository
1. Copy the SCRIPTS folder to the root of your radio's SD card
1. Copy the WIDGETS folder to the root of your radio's SD card
1. Restart your radio or reload the scripts
1. Add the widgets to your screen layout through the EdgeTX widget configuration


/
├── SCRIPTS/
│   └── RF2-dashboards/
│       ├── rf2.lua               # Core RF2 library
│       ├── rf2tlm.lua            # Custom telemetry decoder
│       ├── rf2tlm_sensors.lua    # Sensor definitions
│       ├── background_init.lua   # Background initialization
│       ├── MSP/                  # MSP protocol handlers
│       └── widgets/              # Widget implementations
└── WIDGETS/
    ├── rf2_dashboard/            # Main dashboard widget
    ├── rf2_capacity/             # Capacity widget
    ├── rf2_name/                 # Name widget
    ├── rf2_image/                # Image widget
    └── rf2_server/               # Server widget
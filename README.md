TODO
aggregat-1917-avionics/
│
├── README.md                              # Project overview, quick-start, hardware BOM table
├── LICENSE                                # Open-source license (MIT/Apache)
│
├── firmware/                              # ══ ALL ONBOARD CODE (runs on the rocket) ══
│   │
│   ├── primary/                           # U1 — Primary Flight Computer — Raspberry Pi Pico H
│   │   ├── main.py                        # Entry point: init sensors → arm → poll loop → log → TX
│   │   ├── config.py                      # Pin map, I²C/UART/SPI IDs, loop rates, thresholds
│   │   ├── boot.py                        # MicroPython boot file (runs before main.py)
│   │   │
│   │   ├── drivers/                       # One file per peripheral (hardware abstraction)
│   │   │   ├── lsm6ds3.py                 # IMU (LSM6DS3) — I²C accel + gyro
│   │   │   ├── bmp280.py                  # Barometer (BMP280) — I²C pressure + temp + altitude
│   │   │   ├── ina219.py                  # Power monitor (INA219) — I²C bus voltage/current
│   │   │   ├── gnss.py                    # GNSS receiver — UART NMEA parser
│   │   │   ├── e220.py                    # LoRa transceiver (E220-900T22D) — UART radio
│   │   │   └── sdcard.py                  # microSD card — SPI FAT filesystem
│   │   │
│   │   ├── lib/                           # Third-party MicroPython libraries (vendored)
│   │   │   ├── lsm6ds3_mpy/               # Pimoroni LSM6DS3 driver package
│   │   │   ├── bme280_float.py            # robert-hh BMP280/BME280 driver
│   │   │   ├── lora_e220.py               # xreef EByte E220 driver
│   │   │   ├── sdcard.py                  # Standard MicroPython SDCard class
│   │   │   └── pygps2/                    # GNSS NMEA parser
│   │   │
│   │   └── tasks/                         # Logical task modules imported by main.py
│   │       ├── sensor_task.py             # Poll all I²C/UART sensors on a schedule
│   │       ├── servo_task.py              # PWM output to M1–M3 servos (DS3218 Pro class)
│   │       ├── log_task.py                # Write CSV rows to SD1
│   │       └── telemetry_task.py          # Pack JSON, TX over RF1 (E220)
│   │
│   ├── recorder/                          # U2 — Independent Data Recorder — Raspberry Pi Pico H
│   │   ├── main.py                        # Entry point: poll sensors → write SD2 only (NO servo, NO radio)
│   │   ├── config.py                      # Pin map for U2's own sensors, I²C bus, SPI card
│   │   ├── boot.py
│   │   ├── drivers/
│   │   │   ├── lsm6ds3.py                 # IMU2 (LSM6DS3) — independent copy
│   │   │   ├── bmp280.py                  # PT2 (BMP280) — independent copy
│   │   │   └── sdcard.py                  # SD2 microSD — independent log
│   │   └── lib/                           # Same vendored libs (only those needed)
│   │
│   └── backup/                            # R2 — Backup Recovery System (COMMERCIAL unit)
│       ├── README.md                      # Notes: model chosen, arming procedure, wiring diagram
│       ├── arming_checklist.md            # Step-by-step pre-flight arm/disarm
│       └── telemetry_adapter.py           # Optional: parse R2's own telemetry (if unit has UART)
│
├── ground_station/                        # ══ ALL LAPTOP-SIDE CODE ══
│   ├── backend/
│   │   ├── app.py                         # Flask + SocketIO server; bridges serial ↔ browser
│   │   ├── serial_reader.py               # Background thread: read E220 UART, parse JSON, emit
│   │   ├── packet_schema.json             # JSON schema of telemetry packets (for validation)
│   │   ├── requirements.txt               # flask, flask-socketio, pyserial, python-socketio
│   │   └── run.sh                         # Launch script
│   │
│   └── frontend/
│       ├── index.html                     # Single-page dashboard shell
│       ├── templates/
│       │   └── index.html                 # Flask-rendered template (if using Jinja)
│       └── static/
│           ├── css/
│           │   └── style.css              # Judge-friendly layout, dark theme, big numbers
│           └── js/
│               └── dashboard.js           # Socket.IO client; Chart.js updaters; status cards
│
├── tools/                                 # ══ DEV / TEST UTILITIES ══
│   ├── simulator.py                       # Fake telemetry generator — test UI without hardware
│   ├── flash_firmware.sh                  # mpremote command to copy firmware/ to Pico
│   ├── bench_test.py                      # Pico-side script: print one reading per sensor
│   └── log_analyzer.py                    # Post-flight: plot CSVs from SD1/SD2 side-by-side
│
└── docs/                                  # ══ REVIEW / JUDGE MATERIALS ══
    ├── architecture.md                    # Block diagram (matches Rev D sheet 3)
    ├── pinout.md                          # Exact GPIO map for U1 and U2
    ├── telemetry_schema.md                # Field names, units, ranges
    ├── failure_modes.md                   # F7–F15 cross-reference
    └── judge_demo_script.md               # What to show the judges, in order

# KneeTrack

A low-cost, fault-tolerant, dual-node system that monitors knee gait for osteoarthritis rehabilitation.
Built for **SIT210/730 Embedded Systems Development** (Task 11.1HD, project SIH25004) by Harsimran Kaur.

- Report: _[add link]_
- Demo video: _[add link]_

> **KneeTrack is a research prototype, not a medical device, and it does not diagnose anything.**
> Reference ranges are provisional. The "mild" and "significant" gait classes used for development
> are simulated by healthy volunteers. The measured angle is **shin tilt**, a proxy for knee motion,
> not the true knee angle.

## What it does

A wearable on the shin measures shin tilt and foot height at 50 Hz, counts steps, and checks the walk
against simple rules. It sends data over Bluetooth Low Energy to a Raspberry Pi hub. A second node, a
gas-sensing base station, reports hazards to the same hub. The hub stores everything locally, serves a
web dashboard to phones on the same network, and produces per-session results and PDF reports. The
system runs standalone with only the Pi powered, with no laptop and no internet.

## Architecture

```
 Knee module (Arduino Nano 33 IoT)                    Base station (Arduino Uno R3)
 IMU + ultrasonic + buzzer + RGB LED                  MQ-2 gas sensor + buzzer + 2 LEDs
        |  BLE, 17-byte packets, 50 Hz                        |  USB serial, JSON, 1 Hz
        v                                                     v
 +--------------------- Raspberry Pi 4 hub (Python, systemd service) ---------------------+
 |  BLE receiver | serial listener | alert processor | SQLite (WAL) writer | Flask + WebSocket |
 +--------------------------------------------------------------------------------------+
        |  HTTP and WebSocket over the local network
        v
 React dashboard in a phone browser: live view, sessions, trends, PDF reports, user roles

 Training (off the Pi): Google Colab notebook cleans data, trains a small 1D CNN, exports models.
```

## Repository layout

| Folder | Contents |
|---|---|
| `firmware/phase3_wearable/` | Knee module sketch. Keep the three files together: `phase3_wearable.ino`, `kneetrack_tiny.h`, `kneetrack_weights.h`. |
| `firmware/phase2_base_station/` | Base station sketch. |
| `hub_pi/` | Pi code: BLE receiver, serial listener, alerts, database, Flask API, analytics, PDF reports, tools, `kneetrack.service`. |
| `hub_pi/ml/` | Shared preprocessing (`kneetrack_prep.py`, used by Colab and the Pi) and ONNX inference. |
| `hub_pi/tools/` | `export_csv.py` (export labelled walks), `make_fake_data.py` (synthetic data for testing only), `ble_dump.py`. |
| `dashboard/` | React + Vite source. It is built into static files and served by the Pi. |
| `notebook/` | Colab notebook: cleaning, training, ONNX export, weights export. |

## Hardware

**Knee module:** Arduino Nano 33 IoT (built-in LSM6DS3 IMU), HC-SR04 ultrasonic sensor on the shoe facing down
(TRIG D2, ECHO D3 through a voltage divider), active buzzer on D5 through a transistor, RGB LED on D9/D10/D11,
powered from a 5 V USB power bank.

**Base station:** Arduino Uno R3, MQ-2 gas sensor on A0, active buzzer, green LED on D6 and red LED on D7.

**Hub:** Raspberry Pi 4 (5 V 3 A supply), Raspberry Pi OS, Python 3.13.

## How it works

- **Stance and swing** come from foot height. The ground distance is measured per wearer at power-on, so
  different strap heights are handled. Thresholds are derived from the measured noise. If the ultrasonic
  fails, the IMU decides.
- **Shin angle** uses a complementary filter and is zeroed at power-on (stand straight and still).
- **Gait check on the Nano:** a rule-based classifier (range of motion, stance ratio, foot clearance) gives
  green, amber or red with a double beep for red.
- **Fault tolerance:** sensor validation with fallback, a 4 s watchdog on the Nano, a 30 s RAM buffer (10 Hz)
  that is replayed after a Bluetooth reconnect, a systemd watchdog on the Pi, and SQLite in WAL mode.
- **Dashboard:** roles (patient, physio, admin), sessions, a literature band comparison for cadence and
  stance (by age group), a personal baseline (first 3 valid sessions, z-score thresholds 1.5 and 2.5), and
  PDF reports. A physio sees patients assigned to them by an admin.

## Setup

### Knee module
1. Arduino IDE: install the board package **Arduino SAMD Boards** and the libraries `Arduino_LSM6DS3`,
   `ArduinoBLE` and `Adafruit SleepyDog Library`.
2. Open `firmware/phase3_wearable/phase3_wearable.ino` (the folder name must match the file name).
3. Upload. After the LED blinks blue, strap it on, stand straight with the foot flat, and keep still while it
   calibrates. Type `z` in the Serial Monitor (115200) to re-zero.
4. Bench test: set `STEP_TEST_MODE 1` (cyan = stance, white = swing) and compare `steps=` with your count.
   Set it to `0` before recording data.
5. If the angle is wrong, set `IMU_DEBUG 1`, find the mounting axes, and set `AXIS_DOWN`, `AXIS_FWD`,
   `AXIS_GYRO` and `GYRO_SIGN` at the top of the sketch.

### Base station
Upload `firmware/phase2_base_station/phase2_base_station.ino` to the Uno (Board: Arduino Uno) and plug it into
the Pi with a data USB cable. It warms up for 20 s, then sends `{"gas_level": N, "hazard": 0/1}` once a second.
The hazard thresholds are provisional.

### Raspberry Pi hub
```bash
cd hub_pi
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
python main.py            # the first run prints the admin password ONCE: save it
```
To set the admin password yourself on the first run, set `KNEETRACK_ADMIN_PASSWORD` first. Data is stored in
`~/kneetrack_data/`. To start at boot:
```bash
sudo cp kneetrack.service /etc/systemd/system/
sudo systemctl daemon-reload && sudo systemctl enable --now kneetrack
```
Open `http://<pi-ip>:5000` from a phone on the same network. In our tests the Pi joins a phone hotspot.
Keep the dashboard on the local network only.

### Dashboard (built on a laptop)
```bash
cd dashboard
echo PI_URL=http://<pi-ip>:5000 > .env     # development only
npm install
npm run dev                                # http://localhost:5173
npm run build
scp -r dist/* pi@<pi-ip>:~/KneeTrack/hub_pi/web/static/
```
The built files have no external dependencies, so the dashboard works offline.

### Training (Google Colab)
1. Record labelled walks (normal, mild, significant) from several volunteers with a session on the dashboard.
2. Export each walk: `python tools/export_csv.py --label normal --subject S01 --age 19 --sex female --height 155 --weight 56 --start <t0> --end <t1>`
   (anonymous subject IDs only).
3. Upload the CSVs to Google Drive `KneeTrack/raw/`, open the notebook, and run all cells.
4. Copy `best.onnx` and `model_meta.json` to `~/kneetrack_data/models/` on the Pi.

## Status

| Area | State |
|---|---|
| Pi backend, API, roles, sessions, PDF reports | Built; tested on synthetic data and live on the Pi |
| React dashboard | Built; opened on a phone over a phone hotspot |
| Auto-start service and standalone use | Tested with a reboot and the laptop off |
| Knee module: step counting, shin angle, foot-height calibration | Bench-tested; being re-tested on a replacement board |
| Base station gas sensing | Built; thresholds not yet tuned with a gas source |
| Colab cleaning and training pipeline | Run on synthetic data; trained on one volunteer only as a rehearsal |

## Limitations

- **TinyML is not finished.** The model-inference code for the Nano is written and checked against a
  reference calculation on a PC, but it has not run on the board, and no model has been trained on enough
  real data. The Nano currently uses the rule-based classifier.
- **No validated accuracy yet.** A fair accuracy needs 4 to 5 or more volunteers, split by person. Any number
  from a single volunteer is not meaningful.
- Reference ranges (cadence 100 to 120 steps/min, or 100 to 115 for over 60; stance 58 to 65 %) are provisional,
  from the literature, not measured with this hardware. Sex, height and weight are stored but not used yet.
- Stance timing from an ultrasonic sensor is less accurate than a force sensor, and weight-bearing asymmetry
  is not measured. The HC-SR04 can drop echoes when the foot tilts.
- One shin sensor measures shin tilt only. A true knee angle needs a second IMU on the thigh.
- Telemetry is linked to sessions by time only, so sessions cannot overlap and only one person can record at a time.
- The Pi's own Wi-Fi hotspot was unstable in testing, so the Pi joins an existing network or a phone hotspot.
- The Pi has no battery-backed clock, so dates can be wrong after a power cycle without internet.
- Hardware has been used on breadboards and has not been worn for long periods.

## Future work

- Train the 1D CNN on real data from several volunteers, check accuracy by volunteer, and run it on the Nano.
- Use the ONNX model on the Pi for on-demand analytics and connect measured reference ranges (by age and sex).
- A second IMU on the thigh for a true knee angle.
- Gas hazard notification to the clinic admin by email or SMS (needs internet).
- A battery-backed clock (DS3231) and a USB Wi-Fi adapter or travel router for a stable hotspot.
- Secure remote access for patients at home, with consent and encrypted storage.

## Privacy and safety

No volunteer data is stored in this repository. The database, CSV exports and `.env` files are excluded by
`.gitignore`. Use anonymous subject IDs and get consent before recording anyone. Never power the board from
a source you have not measured with a multimeter first, and never connect a battery and USB together.

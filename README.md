<div align="center">

# Fine Timing Measurement Indoor Positioning System

**3-D indoor positioning with ESP32-S3 boards and Wi-Fi 802.11mc time-of-flight ranging**

EE 250 Final Project · **Olu Olowe** & **Leo Luo**

[![Paper](https://img.shields.io/badge/Read_the_paper-PDF-B31B1B?logo=adobeacrobatreader&logoColor=white)](docs/FTM-IPS_paper.pdf)

![ESP-IDF](https://img.shields.io/badge/ESP--IDF-v6.1-E7352C?logo=espressif&logoColor=white)
![Qt](https://img.shields.io/badge/Qt-6.5%2B-41CD52?logo=qt&logoColor=white)
![C](https://img.shields.io/badge/C-firmware-A8B9CC?logo=c&logoColor=white)
![C++17](https://img.shields.io/badge/C%2B%2B-17-00599C?logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)

</div>

<p align="center">
  <img src="docs/images/visualizer.png" alt="The visualizer during a live run: top view, side view, z over time, anchor status and raw serial output" width="900">
</p>

## What it does

Five or six ESP32-S3 **anchors** sit at known spots in a room. A **mobile** ESP32-S3 measures its distance to each anchor with Wi-Fi **Fine Timing Measurement** (IEEE 802.11mc FTM, time of flight), computes its own **x, y, z position on board about 14 times a second**, and streams the results over USB to a **Qt desktop app** on the laptop. The app plots the position live, logs it, and sends rate/mode settings back to the mobile.

<p align="center">
  <img src="docs/images/pipeline.png" alt="Signal processing pipeline: FTM session, screening, median and EMA filtering, then three paths (FTM, RSSI, FTM integrated changes) to a position" width="100%">
</p>

## Paper

Our 2-page write-up, [**Indoor Positioning System with Wi-Fi Fine Timing Measurement (FTM-IPS) & Raw RF Signal Strength Measurement**](docs/FTM-IPS_paper.pdf), covers the background, the components, the signal processing and position calculation, and what we learned from hardware testing.

## Folder layout

| Path | What's inside |
|---|---|
| [`station/`](station/) | Anchor firmware (ESP-IDF, C): SoftAP + FTM responder |
| [`mobile/`](mobile/) | Mobile firmware (ESP-IDF, C): FTM ranging, filtering, calibration, trilateration, tracking |
| [`visual/`](visual/) | Laptop visualizer (Qt 6, C++) |
| [`tools/`](tools/) | Python tools: `calib.py`, `survey.py`, `gen_config.py`, `log_stats.py`, `sim_walk.py`, `ips_ref.py` (reference solver) |
| [`tests/`](tests/) | Python unit tests |
| [`config/anchors.json`](config/anchors.json) | Room size, anchor positions and per-anchor calibration (the single source of truth; the mobile build reads it) |
| [`eval/`](eval/) | Logs, calibration recordings, screenshots |
| [`DesignLog.txt`](DesignLog.txt) | Original idea and the design spec we refined while building |
| [`ImprovementLog.txt`](ImprovementLog.txt) | What we changed after each round of hardware testing |

> [!TIP]
> Each of `station/`, `mobile/` and `visual/` has its own README with more detail.

## What you need

- **Hardware:** 6–7 ESP32-S3 boards (one mobile, the rest anchors), USB cables, USB power for the anchors, a laptop
- **Software:** ESP-IDF v6.1, Qt 6.5+ (with SerialPort), CMake 3.22+, a C++17 compiler, Python 3.10+ with NumPy

## How to build and run

All commands start in the repository root. Use a terminal with ESP-IDF activated (`. $IDF_PATH/export.sh`) for steps 1 and 3.

### 1. Flash the anchors

Flash each anchor with its own ID (0, 1, 2, …):

```bash
cd station
./flash_anchor.sh 0 <port>
./flash_anchor.sh 1 <port>        # and so on
```

Then power each anchor from any USB supply and place it in the room.

### 2. Tell the system where the anchors are

Put the anchor positions into `config/anchors.json`, either by hand (meters, origin at a floor corner, z up) or with the visualizer's **Anchor setup…** window (step 4), which can measure them automatically.

### 3. Build and flash the mobile

The build turns `anchors.json` into a C header, so rebuild after every change to that file.

```bash
cd mobile
idf.py set-target esp32s3         # first time only
idf.py build
idf.py -p <port> flash
```

### 4. Build and run the visualizer

```bash
cd visual
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j8

./build/ips_visual                                    # auto-detects the mobile's USB port
./build/ips_visual --port <port>                      # or pick the port
./build/ips_visual --replay ../eval/logs/<file>.csv   # replay a log
```

If CMake can't find Qt, add `-DCMAKE_PREFIX_PATH=<your Qt install>`.

> [!NOTE]
> Only one program can open the serial port at a time, so close `idf.py monitor` first.

### 5. Calibrate the anchors (optional)

Record the mobile at a few measured spots (visualizer **Calibrate anchors…** window, or **Start logging**), then:

```bash
python3 -m tools.calib @1,1,0.75=eval/logs/p1.csv @4,3,1.5=eval/logs/p2.csv --write
```

and rebuild/reflash the mobile (step 3).

## Tests

```bash
python3 -m unittest discover -s tests              # Python: 52 tests

cd visual && ./build/ips_visual_tests
QT_QPA_PLATFORM=offscreen ./build/ips_visual_gui_tests
QT_QPA_PLATFORM=offscreen ./build/ips_visual_setup_tests
```

Host builds of the solver and pipeline live in `mobile/test` (see [`mobile/README.md`](mobile/README.md)).

## External libraries and tools

- **ESP-IDF v6.1** (Espressif): `esp_wifi` (802.11mc FTM initiator/responder), FreeRTOS, NVS flash storage, USB-Serial/JTAG console
- **Qt 6.5+**: Core, Gui, Widgets, SerialPort, Test
- **NumPy**: Python numeric arrays and least squares
- **CMake**, Python 3 standard library

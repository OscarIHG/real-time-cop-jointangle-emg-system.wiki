This page summarizes how to install, configure and run the acquisition software once the hardware modules are assembled. The main repository `README.md` is the authoritative reference.

## Supported Platforms
* **Raspberry Pi 4 / Raspberry Pi OS 64-bit** (primary target) via `setup.sh`.
* **Windows 10/11** via `setup.ps1`.

Both scripts create an isolated Python 3.11 environment in `venv/` inside the repository folder; the system Python is not modified. Every download is pinned to a fixed version and verified automatically (GPG fingerprint for the Phidgets apt repository, SHA-256 for Micromamba, `uv` and the Windows Phidget22 installer). Both scripts are safe to run again: anything already installed is skipped.

## Installation on the Raspberry Pi

```bash
git clone https://github.com/OscarIHG/real-time-cop-jointangle-emg-system.git
cd real-time-cop-jointangle-emg-system
./setup.sh
```

The script asks for your `sudo` password once, then:

1. Installs system packages: camera tools, BlueZ BLE stack, and OpenCV runtime libraries.
2. Installs the Phidget22 driver from the vendor's signed apt repository.
3. Installs the force plate `udev` rule, adds your user to `plugdev`, `video`, and `bluetooth`, and ensures `bluetooth.service` is active.
4. Creates `venv/` (Python 3.11 + conda-forge `pyqt=5`, `pyqtgraph`, `tk`) and installs `requirements.txt` (including `bleak`, `mediapipe`, `Phidget22`).
5. Runs the diagnostic.

If it added you to a group, **log out and back in** before using the force plate or Bluetooth.

To rebuild the Python environment from scratch: `./setup.sh --clean`.

## Installation on Windows

```powershell
git clone https://github.com/OscarIHG/real-time-cop-jointangle-emg-system.git
cd real-time-cop-jointangle-emg-system
.\setup.ps1
```

If PowerShell refuses to run scripts, use `powershell -ExecutionPolicy Bypass -File .\setup.ps1` once. The script installs pinned `uv`, launches the **Phidget22 driver installer**, creates `venv\` with Python 3.11 + `requirements.txt` (including `bleak` for native WinRT BLE), and runs the diagnostic. Options: `-Clean` and `-SkipDriver`.

No manual Bluetooth pairing or COM port setup is needed for the ESP32-C3 sEMG PCB.

## Diagnostic

```bash
./venv/bin/python -m acquisition_systems.doctor           # Raspberry Pi
.\venv\Scripts\python.exe -m acquisition_systems.doctor   # Windows
```

It prints `OK` / `WARN` / `FAIL` for:

* Python 3.11 and every required library (`numpy`, `scipy`, `matplotlib`, `cv2`, `mediapipe`, `Phidget22`, `bleak`, GUI toolkit).
* `config.yaml` (strict validation).
* The PhidgetBridge (`1046_1`).
* The camera (USB UVC or CSI).
* Live BLE scan for the ESP32-C3 sEMG PCB (`ESP32Roquiva`).
* The graphical display and Linux user groups.

Missing hardware is only a warning: each module runs independently, and EMG falls back to the built-in simulator under `emg_source: auto`. Use `--quick` to skip opening hardware or scanning BLE.

## Configuration (`config.yaml`)

| Key | Purpose |
|-----|---------|
| `gui_backend` | `qt` (PyQtGraph, default and fastest) or `tk` (Tkinter + Matplotlib, paper Fig. 3) |
| `emg_source` | `auto` (BLE, falling back to simulator), `ble` or `simulated` |
| `emg_ble_name` / `emg_ble_address` | BLE device name (`ESP32Roquiva`) and optional MAC/UUID filter |
| `emg_sample_rate_hz` | Must match `SAMPLE_RATE_HZ` in `esp32_firmware.ino` (`100`) |
| `emg_notch_method` | `fft` (paper: alias-aware FFT → remove → inverse FFT) or `iir` (streaming, lowest CPU) |
| `cop_gain` | Manufacturer factor in kg per V/V: 200 kg / 1.0 mV/V = `200000`; scalar or list of four |
| `cop_x_dist_cm` / `cop_y_dist_cm` | Distances between load-cell **centres**: `48.38` / `33.04` cm (not the plate size) |
| `cop_interval_ms` | PhidgetBridge data interval: `8` ms = 125 Hz (paper requires ≥ 80 Hz) |
| `cop_flip_x` / `cop_flip_y` / `cop_swap_xy` | Orientation of the CoP plot |
| `cam_backend` / `cam_index` | `auto`, `opencv` (USB), `rpicam` (CSI) or `file`; USB camera index |
| `cam_rotation` / `cam_constant_fps` | Physical rotation of the camera (`0/90/180/270`); keep UVC frame rate in dim light |

Boolean values must be `true` or `false`. The loader reports malformed values as errors rather than silently using defaults.

## Running the Application

```bash
./venv/bin/python -m acquisition_systems.app_gui              # Raspberry Pi
./venv/bin/python -m acquisition_systems.app_gui --gui tk     # Tkinter GUI
.\venv\Scripts\python.exe -m acquisition_systems.app_gui      # Windows
```

> [!TIP]
> Type CLI options with **two** hyphens (`--gui`). Copying commands from some apps converts `--` into an en dash, which Python rejects.

1. When the window opens, the hardware connects and the force plate is **tared**, so keep the plate unloaded until the status bar shows live rates.
2. Set the recording length in seconds and an optional **Filename**.
3. Press **Start** (**Stop** ends early), then **Save**.
4. Use **Tare** to re-zero the plate whenever idle (plate unloaded).

**Save** writes these files to `sessions/<date>/`:

| File | Content |
|------|---------|
| `<name>.csv` | All streams merged on the EMG timeline |
| `<name>_emg.csv`, `<name>_cop.csv`, `<name>_pose.csv` | Each stream at its native rate |
| `<name>_meta.json` | Configuration, effective rates, tare, dropped samples, leads-off & overload counts |
| `<name>_emg_processed.csv` / `.png` | Post-processing (Butterworth 6th order 10 Hz + Hilbert envelope) |

### Over SSH
* GUI on the Pi's screen: `export DISPLAY=:0 XAUTHORITY=~/.Xauthority QT_QPA_PLATFORM=xcb`, then run the command above.
* Without a GUI: `./venv/bin/python -m acquisition_systems.session --duration 20`.

## Post-Processing
The GUI runs it automatically on **Save** (pure NumPy/SciPy, no `pandas` required). To run it again:

```bash
./venv/bin/python scripts/post_process_emg.py [path/to/<name>_emg.csv] [--no-show] [--png out.png]
```

## Verifying the Installation
```bash
./venv/bin/python -m unittest discover -s tests -v              # 46 unit tests
./venv/bin/python hardware/emg_pcb/scripts/verify_pcb.py        # PCB Rev 2.0 & firmware parity
./venv/bin/python scripts/hw_benchmark.py cop                   # PhidgetBridge rate & jitter
./venv/bin/python scripts/hw_benchmark.py pose                  # camera fps & MediaPipe fps
./venv/bin/python scripts/hw_benchmark.py emg --source ble      # BLE EMG rate & notch
```

## Common Problems

| Symptom | Cause / Fix |
|---------|-------------|
| Not sure what is wrong | Run `python -m acquisition_systems.doctor`; it prints a fix for each problem |
| `unrecognized arguments: -gui tk` | The option lost a hyphen when copied. Type `--gui` with two hyphens |
| `Phidgets were detected, but access is denied` | Group membership not active yet or rule not applied. Log out and in, then unplug and replug the PhidgetBridge |
| `No Phidgets were detected at all` | Another program (the GUI, benchmark, or Phidget Control Panel) is using the bridge |
| CoP point not visible | Total load is below `cop_min_load_kg` (5 kg), so CoP is undefined. Step on the plate |
| EMG shows `simulated` | The sEMG PCB was off or out of range and `emg_source: auto` fell back to the simulator |
| Status bar shows `[LEADS-OFF]` | An EMG electrode detached (`LOD+`/`LOD−` high). Re-seat electrodes; gaps are logged as `NaN` |
| BLE scan fails on Linux | Ensure `sudo systemctl enable --now bluetooth` is running and your user is in the `bluetooth` group |
| Low camera frame rate | Dim light lowers USB UVC frame rate. Add light or set `cam_constant_fps: true` |

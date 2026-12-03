The EMG acquisition unit is a portable, battery-powered **sEMG PCB (Rev 2.0)** built around the **AD8232** biopotential front-end and an **ESP32-C3-WROOM-02-N4** microcontroller. It oversamples the conditioned sEMG at **1000 Hz**, computes the anti-aliased activation envelope on-chip, and streams it at **100 Hz** (the rate in the paper) over **BLE 5.0 Nordic UART Service (NUS)**.

> [!NOTE]
> **About the "AD8832".** The paper names the front-end "AD8832", which does not exist. The actual integrated circuit is Analog Devices' **AD8232**. Because the AD8232 outputs a bipolar 20–450 Hz signal centered at `VREF = 1.65 V`, PCB Rev 2.0 scales it cleanly into the ESP32-C3's linear ADC range (`0–2.27 V`) and performs digital 60 Hz notch, precision full-wave rectification, and 4th-order 10 Hz Butterworth smoothing inside the ESP32-C3 before decimating to 100 Hz.

## Dedicated sEMG PCB (Rev 2.0)

The complete KiCad 10 project (0 ERC / 0 DRC errors, 16 official IPC-7351 footprints), Gerbers, JLCPCB Economic PCBA BOM & CPL, SPICE simulations, 3D-printable enclosure ([`hardware/3d_prints/emg_enclosure/`](https://github.com/OscarIHG/real-time-cop-jointangle-emg-system/tree/master/hardware/3d_prints/emg_enclosure)), and 8-step validation plan live directly in the main repository:

**[`hardware/emg_pcb/README.md`](https://github.com/OscarIHG/real-time-cop-jointangle-emg-system/blob/master/hardware/emg_pcb/README.md)**

Key specifications of PCB Rev 2.0:

| Parameter | Value |
|---|---|
| Analog front-end (`AD8232ACPZ-R7`) | Bandpass **21.6–467 Hz**, gain **G = 1013 (60.1 dB)**, RLD, Fast Restore, DC leads-off (`LOD+`/`LOD−`) |
| ADC input (`GPIO4 / ADC1_CH4`) | Scaled `0–2.27 V` (`R23 = 10 kΩ` / `R29 = 22 kΩ`, `C13 = 10 nF`) — stays inside the ESP32-C3's linear `0–2.5 V` ADC window |
| On-MCU DSP (`esp_timer` @ 1000 Hz) | Pre-rectification 60 Hz notch (`Q = 15`) → full-wave rectifier (`×1.8`) → 4th-order 10 Hz Butterworth (`-56.2 dB` @ 50 Hz Nyquist) → 10:1 decimation |
| Wireless output | **100 Hz** unipolar envelope (`0.0–3.3 V`) via **BLE 5.0 NUS** (`ESP32Roquiva`), 4 samples per notification (`25 notifies/s`) |
| Leads-off & battery telemetry | Sends `"NaN\r\n"` when an electrode detaches (`GPIO5`/`GPIO6`); responds to `'B'` with `VBAT:x.xxx\r\n` (`GPIO3`) |
| Power | 1S LiPo (`3.7 V`) + `TP4054` USB-C charger + `AO3401A`/`B5819W` load-sharing + `AP2112K-3.3` (`600 mA` LDO) + `SW1` on LDO `EN` (`< 1 µA` off) |

> [!WARNING]
> **Electrical Safety:** Operate **strictly on battery power** whenever electrodes are attached to a person. Disconnect the electrode jack before plugging in the USB-C cable for charging or flashing.

## Sampling and Data Format
* An `esp_timer` periodic timer triggers ADC acquisition every `1000 µs` (`1000 Hz`), independent of BLE latency, and emits one decimated sample every `10 ms` (`SAMPLE_RATE_HZ = 100`). This matches `emg_sample_rate_hz: 100` in `config.yaml`.
* Each sample is formatted as `"0.1234\r\n"` (or `"NaN\r\n"` during electrode detachment) and grouped 4 lines per BLE notification for zero packet loss on Windows, Raspberry Pi, and macOS.
* Streaming starts when the host writes `'1'` and stops on `'2'` (`emg_start_token` / `emg_stop_token`) or automatically on BLE disconnect (which also puts the AD8232 into low-power `SDN` shutdown).
* The host reconstructs per-sample timestamps from the 100 Hz sample clock, preserves exact timing across `[LEADS-OFF]` `NaN` gaps, and applies the paper's alias-aware real-time FFT notch (60 Hz → 40 Hz at 100 Hz) and offline Butterworth + Hilbert post-processing.

## Firmware Installation (Native USB-C)
Because the `ESP32-C3-WROOM-02-N4` has built-in USB-Serial/JTAG (`GPIO18`/`GPIO19`) and the Rev 2.0 PCB includes a load-sharing power-path, you can flash directly over USB-C even without a battery attached:

1. **Disconnect electrodes from `J1`** and flip `SW1` to **ON**.
2. Plug the PCB into your PC or Raspberry Pi via USB-C (enumerates as `/dev/ttyACM0` on Linux or `COMx` on Windows).
3. Install the **"esp32 by Espressif Systems"** board package in Arduino IDE or `arduino-cli` *(both Core 2.x and 3.x work with BLE 5.0 and `esp_timer`)*.
4. Open `esp32_firmware/esp32_firmware.ino`:
   * `#define EMG_SIMULATED 0` (default): physical AD8232 front-end on `GPIO4`.
   * `#define EMG_SIMULATED 1`: synthetic sEMG signal for bench testing without electrodes.
5. Select **Board:** `ESP32C3 Dev Module` with **USB CDC On Boot: Enabled**, and upload.

From the command line:

```bash
arduino-cli core install esp32:esp32
arduino-cli compile --fqbn esp32:esp32:esp32c3:CDCOnBoot=cdc esp32_firmware
arduino-cli upload  --fqbn esp32:esp32:esp32c3:CDCOnBoot=cdc -p /dev/ttyACM0 esp32_firmware
```

*(If a blank board does not enter bootloader automatically, hold `SW3 (BOOT)` while tapping `SW2 (EN)`.)*

## Connecting to the Host (No OS Pairing Required)
Unlike Bluetooth Classic (SPP), **BLE 5.0 does not require OS pairing or COM ports**:

1. Unplug USB-C, connect the LiPo battery, and switch `SW1` to **ON** (white LED on `GPIO10` blinks at 1 Hz).
2. In `config.yaml`, keep `emg_source: auto` (or set `emg_source: ble`) and `emg_ble_name: "ESP32Roquiva"`.
3. Run `python -m acquisition_systems.doctor` — it scans via `bleak` and reports `OK` when `ESP32Roquiva` is advertising.

## Testing Without Hardware (Built-in Simulator)
Both the firmware (`EMG_SIMULATED 1`) and the host Python fallback (`emg_source: simulated` or `auto` when the PCB is off) generate the **exact same** synthetic 100 Hz sEMG sequence (shared `xorshift32` PRNG):

* `0.30 V` baseline + rectified, smoothed Gaussian tonic activity.
* 1 s raised-cosine burst every 5 s (first at 2 s), ~1.2 V peak.
* Deliberate **60 Hz** interference (`0.10 V`, aliased to 40 Hz at 100 Hz) to verify the software notch.

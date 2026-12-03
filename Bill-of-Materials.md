To replicate the hardware system, you will need the following core components:

## 1. Central Hub
* **Raspberry Pi 4 Model B** (Recommended: 4GB or 8GB RAM for MediaPipe processing).
* **Power Supply:** Official USB-C Power Supply (15W / 5.1V 3A).
* **Cooling:** Active cooling fan is highly recommended due to continuous CPU load from MediaPipe.

## 2. Electromyography (EMG) System (PCB Rev 2.0)
The sEMG unit is a dedicated, low-cost 2-layer PCB (`78 × 48 mm`) optimized for **JLCPCB Economic PCBA**. Complete KiCad 10 files, Gerbers, verified BOM/CPL, simulations and test plan are in [`hardware/emg_pcb/`](https://github.com/OscarIHG/real-time-cop-jointangle-emg-system/tree/master/hardware/emg_pcb). Main parts:
* **ESP32-C3-WROOM-02-N4** (`C2934560`) — RISC-V MCU with **BLE 5.0** and **native USB-Serial/JTAG** (no external USB-UART bridge needed). Performs 1 kHz oversampling, 60 Hz notch, digital full-wave rectification, and 4th-order 10 Hz Butterworth anti-aliasing filtering on-chip.
* **AD8232ACPZ-R7** (`C43216`) — biopotential analog front-end (`21.6–467 Hz`, `G = 1013`, RLD, DC leads-off). *(The published paper calls it "AD8832", which is a typographical error for the AD8232.)*
* **Power:** 1S LiPo battery (3.7 V, ≥ 1000 mAh with PCM protection), `TP4054` USB-C charger (`500 mA`), `AO3401A` + `B5819W` load-sharing power-path, and `AP2112K-3.3TRG1` (`600 mA` low-noise 3.3 V LDO).
* **Electrodes:** 3-lead cable with a 3.5 mm TRS plug (`CUI SJ1-3523N`) and disposable Ag/AgCl surface electrodes.
* **Enclosure:** compact 3D-printed plastic casing with 1S LiPo battery bay and waist-strap ears ([`hardware/3d_prints/emg_enclosure/`](https://github.com/OscarIHG/real-time-cop-jointangle-emg-system/tree/master/hardware/3d_prints/emg_enclosure)).

> [!NOTE]
> The original paper prototype used two 9 V batteries (±9 V) and Bluetooth Classic SPP. PCB Rev 2.0 runs from a single 3.7 V LiPo cell regulated to 3.3 V and streams over cross-platform BLE 5.0 (Nordic UART Service), eliminating external op-amps and OS COM-port issues.

## 3. Force Plate (Center of Pressure)
* **PhidgetBridge 4-Input** (SKU: `1046_1`) — 24-bit differential voltage resolution. [Official Datasheet & API](https://www.phidgets.com/?prodid=1027)
* **4× Phidget Button Load Cells** (SKU: `3137`) — Capacity 200 kg per cell. [Official Datasheet & Specifications](https://www.phidgets.com/?prodid=228)
* **Structural Plates:** Two rigid aluminum plates (`55.88 cm × 40.54 cm`, 4.76 mm base / 6.35 mm top).
* **Fasteners:** M3 screws and spacers to mount the load cells securely between the plates.

## 4. Kinematics (Camera)
> [!NOTE]
> **Paper Compatibility Note:** the published study used an **Rpi P5V04A V1.3** CSI camera. The software still supports it (Raspberry Pi only, through `rpicam-vid`), but it has not been validated with the current release. The recommended and validated camera is a standard USB UVC camera (**HBVCAM-W202012HD**), which works on both Windows and Raspberry Pi OS.
* **Camera Module:** HBVCAM-W202012HD V33 (OV9726 sensor, 1 MP, 1280×720) or any compatible UVC camera.
* **Mounting:** 3D-printed enclosure ([`hardware/3d_prints/camera_enclosure/`](https://github.com/OscarIHG/real-time-cop-jointangle-emg-system/tree/master/hardware/3d_prints/camera_enclosure)) on a standard tripod.

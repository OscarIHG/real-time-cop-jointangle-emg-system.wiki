# Real-Time CoP, Joint Angle, and EMG Acquisition System

Welcome to the project Wiki! Modules 1–3 provide step-by-step instructions to replicate the physical components of the system, and Module 4 covers installing and configuring the acquisition software on the Raspberry Pi or Windows.

## System Architecture

The following diagram illustrates the hardware communication pathways and power supply arrangement for the complete multimodal acquisition system (with the **sEMG PCB Rev 2.0** and recommended **USB UVC camera**):

```mermaid
graph TD
    %% Power Supply
    subgraph Power ["Portable Power Source (PCB Rev 2.0)"]
        Bat("LiPo 1S battery<br><i>3.7 V, USB-C TP4054 charger</i>")
        PP("Power-Path (AO3401A + B5819W)<br><i>+ AP2112K 3.3 V 600 mA LDO</i>")
        Bat --> PP
    end

    %% EMG System
    subgraph EMG ["Electromyography (EMG) System"]
        Elec("Abdominal Electrodes")
        AD8232("AD8232 front-end<br><i>21.6–467 Hz, G=1013 + RLD + Leads-Off</i>")
        ESP32("ESP32-C3-WROOM-02-N4<br><i>1 kHz ADC + Notch/Rect/10 Hz LPF → 100 Hz</i>")

        Elec -- "3.5 mm jack" --> AD8232
        AD8232 -- "Scaled 0–2.27 V (GPIO4)" --> ESP32
        PP -. "+3V3A (FB1)" .-> AD8232
        PP -. "+3V3" .-> ESP32
    end

    %% Force Plate System
    subgraph ForcePlate ["Center of Pressure (CoP) Force Plate"]
        Plates("Aluminum Plates<br><i>55.88 x 40.54 cm</i>")
        Cells("4x Phidget Button Load Cells<br><i>(3137, 200 kg)</i>")
        Bridge("PhidgetBridge 4-Input<br><i>(1046_1, 125 Hz)</i>")

        Plates -- "Force Distribution" --> Cells
        Cells -- "Analog Strain" --> Bridge
    end

    %% Camera System
    subgraph Vision ["Kinematics"]
        Cam("HBVCAM-W202012HD<br><i>(USB UVC camera, recommended)</i>")
    end

    %% Main Hub
    RPi("Raspberry Pi 4 Model B<br><i>(Central Processing Hub)</i>")

    %% Connections to Hub
    ESP32 -- "BLE 5.0 NUS<br><i>(bleak, 100 Hz)</i>" --> RPi
    Bridge -- "USB" --> RPi
    Cam -- "USB" --> RPi
```

## Navigation
Use the sidebar on the right to navigate through the detailed Bill of Materials (BOM), the assembly modules, and the software installation guide.

1. [Bill of Materials](Bill-of-Materials): components to purchase.
2. [Module 1: Force Plate](Module-1-Force-Plate): mechanical assembly and PhidgetBridge wiring.
3. [Module 2: ESP32 EMG](Module-2-ESP32-EMG): sEMG PCB Rev 2.0 (`ESP32-C3` + `AD8232`), 1 kHz DSP → 100 Hz BLE 5.0, USB-C flashing, simulator.
4. [Module 3: Camera & Raspberry Pi](Module-3-Camera-and-Raspberry-Pi): recommended USB camera, placement, USB permissions, OS requirements.
5. [Module 4: Software Installation](Module-4-Software-Installation): one-command `setup.sh` / `setup.ps1`, diagnostic, `config.yaml`, running and post-processing.

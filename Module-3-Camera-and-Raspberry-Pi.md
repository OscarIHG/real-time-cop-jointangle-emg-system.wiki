The Raspberry Pi 4 acts as the central hub: it runs the Python acquisition software, processes the computer vision model and receives the synchronized data streams via USB and Bluetooth.

## Camera

| Camera | Status | Connection | Notes |
|--------|--------|------------|-------|
| **HBVCAM-W202012HD (USB UVC)** | **Recommended**, validated on the Raspberry Pi 4 | USB | Works on Raspberry Pi and Windows |
| Rpi P5V04A V1.3 (CSI, OV5647) | Used in the published paper; supported but **not validated** | CSI ribbon | Raspberry Pi only, through libcamera (`rpicam-vid`) |

The software captures at **640×480** and runs MediaPipe Pose (`model_complexity: 0`) on the newest frame from a dedicated capture thread. On the Raspberry Pi 4 it processes ~7–10 frames/s, against ~2 frames/s in the paper's prototype.

## Hardware Connections

1. **Camera Mounting & Enclosure:** to mount the HBVCAM-W202012HD on a standard action-camera tripod (like a GoPro mount), 3D print the custom enclosure. The `.stl` files are in [hardware/3d_prints/camera_enclosure/](https://github.com/OscarIHG/real-time-cop-jointangle-emg-system/tree/master/hardware/3d_prints/camera_enclosure).
2. **Camera Position:** following the paper's protocol, place the camera **2 m in front of the subject at 1 m height**, with a clear view of the whole body. The pelvic obliquity is computed from both hips (landmarks 23 and 24), so they must be visible.
3. **Camera Connection:** plug the camera into one of the blue USB 3.0 ports.
4. **Force Plate:** plug the PhidgetBridge into another USB port.
5. **Power:** connect the official 15 W USB-C power supply.

## Software Prerequisites
Your Raspberry Pi must run **Raspberry Pi OS 64-bit**, because MediaPipe does not provide Python wheels for 32-bit ARM.

Once the hardware is connected, follow [Module 4: Software Installation](Module-4-Software-Installation) to run `setup.sh`, configure `config.yaml`, and verify the sEMG PCB over BLE with `doctor`.

## Force Plate USB Permissions
`setup.sh` installs a `udev` rule that grants the Phidget device to the `plugdev` group with mode `0660`, and adds your user to that group. The membership only takes effect after you **log out and back in** (or reboot). If the application reports `Phidgets were detected, but access is denied`, unplug the PhidgetBridge, wait two seconds and plug it back in so the rule is applied to the device.

## Camera Configuration

| Key | Use |
|-----|-----|
| `cam_backend: auto` | Uses a detected CSI camera; otherwise the USB camera at `cam_index`. Use `opencv` to force the USB camera |
| `cam_index` | USB camera index; usually `0`. If the GUI shows no video, list the devices with `ls /dev/video*` and try the next index |
| `cam_rotation` | `0`, `90`, `180` or `270` if the camera is mounted rotated. Do not flip the image in code: an upside-down person inverts the sign of the angle |
| `cam_constant_fps` | Many UVC cameras halve their frame rate in dim light (7.6 instead of ~19 fps measured on the Pi 4). `true` keeps the frame rate at the cost of a darker image |

**CSI camera (not validated):** check that libcamera detects it with `rpicam-hello --list-cameras`, then use `cam_backend: rpicam` or `auto`. OpenCV cannot open CSI cameras on current Raspberry Pi OS, which is why the `rpicam-vid` backend exists.

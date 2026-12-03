A custom-built force plate constructed to accurately calculate the subject's Center of Pressure (CoP).

## Mechanical Assembly

1. **Plates:** Use two rigid aluminum plates measuring 55.88 cm x 40.54 cm. Rigidity is critical to avoid flexing which skews load cell readings.
2. **Load Cells Placement:** mount the 4 Phidget Button Load Cells (200 kg each) in a rectangle with each cell centre **3.75 cm** from both plate edges. This gives **48.38 cm** between cell centres along the long side and **33.04 cm** along the short side. Those two distances, not the plate size, are `cop_x_dist_cm` and `cop_y_dist_cm` in `config.yaml`; using the plate size would overestimate the CoP by 15–23 %.

<p align="center">
  <img src="images/force-plate.png" width="450" alt="Force Plate Layout">
</p>

3. **Sandwich Structure:** Secure the load cells between the top and bottom plates using appropriate spacers and M3 screws. Ensure the force is applied directly to the center nub of the button load cells.

<p align="center">
  <img src="images/load-cell.png" width="450" alt="Load Cell Dimensions">
</p>

## Wiring to the PhidgetBridge

The PhidgetBridge 4-Input connects to the load cells using 4 wires per cell (Wheatstone bridge configuration):

* **+5V (Excitation +):** Red Wire
* **GND (Excitation -):** Black Wire
* **IN+ (Signal +):** White (or Green) Wire
* **IN- (Signal -):** Green (or White) Wire

> [!WARNING]
> Always verify your specific load cell datasheet for the correct color coding, as manufacturer wire colors can vary.
> * [Phidget Button Load Cell (3136_0 / 3137) Datasheet](https://www.phidgets.com/?prodid=228)
> * [PhidgetBridge 4-Input (1046_1) Datasheet](https://www.phidgets.com/?prodid=1027)

Connect each load cell to channels 0, 1, 2, and 3 on the PhidgetBridge block, following the corner layout of the paper's Fig. 1A (viewed from above):

| Channel | Corner |
|---------|--------|
| CH0 | Top-left |
| CH1 | Top-right |
| CH2 | Bottom-right |
| CH3 | Bottom-left |

Finally, connect the PhidgetBridge to the Raspberry Pi using the mini-USB cable.

## Calibration and Sampling
* **Tare:** the software zeroes the plate automatically when the application starts, after the 1046_1 finishes its ~3 s self-calibration. **Keep the plate unloaded while it starts.** The **Tare** button repeats it at any time.
* **Kilograms:** `cop_gain` is the manufacturer factor in kg per V/V, capacity / rated output = 200 kg / 1.0 mV/V = **200000**. For better accuracy, use the rated output printed on each cell's certificate (a list of four gains is accepted) and check with a known weight.
* **Sampling:** the bridge delivers data in multiples of 8 ms; `cop_interval_ms: 8` gives **125 Hz** (the paper requires at least 80 Hz).
* **Unloaded plate:** below `cop_min_load_kg` (5 kg) the CoP is undefined and is not plotted.
* **Check:** `python scripts/hw_benchmark.py cop` prints the real rate, the jitter and the tare stability.

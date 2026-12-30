# 12 V to 5 V Buck Converter

A step-down DC-DC converter I'm designing and building over winter break: hand calculations first, then a Python calculator, then an LTspice simulation, then a breadboard build.

## Design numbers
| | Value |
|---|---|
| Input | 12 V |
| Output | 5 V |
| Inductor | 100 µH (3 A toroid) |
| Output cap | 470 µF, 25 V |
| Switch | IRF9540N P-MOSFET (S8050 driver) |
| Diode | 1N5822 Schottky |
| Switching frequency | 100 kHz |
| Ripple current | 0.29 A |

## What I found in simulation
- With D = 0.417 (5/12) the output settled at **4.8 V**, not 5 V. The missing 0.2 V is the Schottky diode's forward drop.
- Raising the duty cycle to **D = 0.433** brought the output to **5.0 V**.
- At startup the output overshoots to about **8.8 V** because the inductor and capacitor ring. A real build needs soft-start and closed-loop control.

![Schematic](sim/buck_schematic.png)
![Output at D = 0.417 (4.8 V)](sim/buck_vout.png)

![Schematic at D = 0.433](sim/buck_schematic_5v.png)

![Output at D = 0.433 (5.0 V)](sim/buck_vout_5V.png)

## Files
- `tools/buck_calc.py`: duty cycle and ripple current at 25 to 200 kHz
- `sim/buck.asc`: LTspice schematic

## Next steps
- Build it on a breadboard and measure efficiency at 3 loads
- Closed-loop 5 V control with an ESP32
- Two-layer PCB in KiCad

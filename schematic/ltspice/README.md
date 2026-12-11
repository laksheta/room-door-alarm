# Magnetic door alarm in LTspice

[Back to wiring and pin connections](../README.md)

[Open or download the editable .asc](door-alarm.asc)

[![Schematic open in LTspice](screenshot.jpg)](screenshot.jpg)

## Run the simulation

Open the schematic in LTspice and click **Run**. Click a labeled wire to plot its voltage or a component to plot its current. The built-in measurements appear in **View → SPICE Error Log**.

The 4.5 V source represents the supply after the arm switch. The reed conducts while the magnet is near. The simulated door opens at 200 ms and closes at 600 ms.

Probe V(GATE) and I(Rbuzzer). The 330 Ω load represents the approximate supply current of a self-driven piezo buzzer. The simulation covers the driver’s electrical response.

## LTspice 26.2.1 reference run

The simulation measured less than 1 nA with the door closed and 13.63 mA while it was open.

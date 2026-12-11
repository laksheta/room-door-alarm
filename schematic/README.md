# Wiring schematic

[Back to Room Door Alarm](../README.md) · [Bill of materials](../bom/README.md)

A 47 kΩ pull-up turns the AO3400A on when the reed contact opens. With the door shut, the reed pulls the gate to ground and the piezo stays quiet.

[![Open full-size wiring schematic](wiring.svg)](wiring.svg)

[Run the LTspice model or view its screenshot](ltspice/README.md)

## Connections

| From | To | Notes |
| --- | --- | --- |
| BAT1 + | SW1 → V_ARM | Nominal 4.5 V from 3×AA |
| V_ARM | BZ1 + and R1 top | Switched battery supply |
| R1 bottom | Q1 gate and SEN1 lead 1 | 47 kΩ pull-up to V_ARM |
| SEN1 lead 2, Q1 source | BAT1 − | Common return |
| Q1 drain | BZ1 − | Switched piezo return |

## Wiring checks

- Use a self-driven piezo buzzer. Observe its polarity and verify it works with three alkaline cells across their usable voltage range.
- Choose the sensor by continuity test because vendor NC/NO descriptions vary. [MC-38 contact behavior reference](https://abra-electronics.com/electromechanical/switches/magnetic-reed-switches/sec-100-magnetic-door-sensor-nc.html)

# Build and test plan

[Project overview](../README.md) · [Wiring schematic](../schematic/README.md) · [Bill of materials](../bom/README.md)

## First build

The first version uses discrete components. It sounds immediately on opening and goes quiet again when the door closes or the switch is turned off.

1. Use a continuity meter to confirm the MC-38 conducts with the magnet next to it and opens when you move the magnet away.
2. Wire the reed, MOSFET and buzzer. Test with the magnet held in place before inserting batteries and arming.
3. Mount the wired contact on the frame and align the magnet on the door. Move the door slowly through its travel and adjust the gap until triggering is reliable.
4. Test all three states: disarmed, armed with the door closed, and armed with the door open. A future controller can add an exit delay and debounce.

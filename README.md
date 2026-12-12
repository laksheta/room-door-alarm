# Room Door Alarm

A battery-powered door alarm that sounds a buzzer when the armed door opens. A magnetic contact senses the door position and a toggle switch arms the circuit. Parts for the base build cost about **Rp54.000–101.000** before shipping and tools.

[![Battery-powered door alarm with a magnetic door contact, an arm switch, and a buzzer](visuals/overview.svg)](visuals/README.md)

## Project files

- [Visual overview](visuals/README.md) of the door contact and alarm circuit
- [Bill of materials](bom/README.md) with quantities, prices, and purchase links
- [Wiring schematic](schematic/README.md) for the magnetic contact, arm switch, and buzzer
- [LTspice simulation](schematic/ltspice/README.md) of the buzzer driver, with a screenshot and reference measurements

## First build

The first version uses discrete components. It sounds immediately on opening and goes quiet again when the door closes or the switch is turned off.

1. Use a continuity meter to confirm the MC-38 conducts with the magnet next to it and opens when you move the magnet away.
2. Wire the reed, MOSFET and buzzer. Test with the magnet held in place before inserting batteries and arming.
3. Mount the wired contact on the frame and align the magnet on the door. Move the door slowly through its travel and adjust the gap until triggering is reliable.
4. Test all three states: disarmed, armed with the door closed, and armed with the door open. A future controller can add an exit delay and debounce.

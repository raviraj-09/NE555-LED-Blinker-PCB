
# Design Notes – NE555 LED Blinker

## Circuit Operation

The NE555 timer IC is configured in astable mode to generate continuous output pulses.

The timing network consists of R1, R2 and C1.

## Pin Configuration

- Pin 1: GND
- Pin 2: Trigger
- Pin 3: Output
- Pin 4: Reset
- Pin 5: Control Voltage
- Pin 6: Threshold
- Pin 7: Discharge
- Pin 8: VCC

## Capacitor Configuration

- C1 (10uF): Timing capacitor.
- C2 (10nF): Connected between control voltage pin and GND.
- C3 (100nF): Supply decoupling capacitor between VCC and GND.

## PCB Design

- Designed using KiCad 9.0.
- Two-layer PCB.
- GND copper zone implemented on B.Cu.
- Gerber and Excellon drill files generated.

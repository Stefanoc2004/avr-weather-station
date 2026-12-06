# AVR Weather Station 🌦️

**A weather-station project based on Arduino Uno / ATmega328P, developed with a low-level hardware-oriented approach.**

The project reads environmental temperature and relative humidity through a DHT22 sensor, measures the microcontroller's internal temperature, and displays the selected value on a four-digit seven-segment display. A push button changes the visualization mode.

> This repository preserves the original implementation supplied for publication. The source file has intentionally not been refactored or silently modified.

## Project goals

The main educational goal is to understand how software interacts with the microcontroller hardware, moving beyond high-level Arduino calls and exploring the AVR peripherals and registers.

The implementation includes:

- GPIO access through AVR registers (`DDRx`, `PORTx`, `PINx`), wrapped in custom helper functions;
- Timer1 configured in CTC mode, with a compare interrupt intended to run every millisecond;
- multiplexing of a four-digit seven-segment display;
- button handling and visualization-mode selection;
- bit-level acquisition and decoding routines for a DHT-family sensor;
- ADC setup and an attempted internal-temperature measurement;
- optional serial diagnostic output.

## Hardware

- Arduino Uno (ATmega328P)
- DHT22 temperature and humidity sensor
- Four-digit seven-segment display
- Push button
- Current-limiting / pull-up resistor(s), as represented in the circuit

## Visualization modes

The intended interface provides four modes:

1. Automatic rotation between the available measurements
2. Environmental temperature
3. Relative humidity
4. Internal microcontroller temperature

## Circuit and simulation

- [Open the Wokwi simulation](https://wokwi.com/projects/419451217195558913)
- Wiring diagram: [`assets/wiring-diagram.webp`](assets/wiring-diagram.webp)

## Source layout

```text
.
├── README.md
├── src/
│   └── weather_station_original.ino
├── docs/
└── assets/
    ├── wiring-diagram.webp
    └── project-assignment.webp
```

The source is kept as a single original sketch for this first publication. A future refactoring could separate GPIO, timer, display, sensor, ADC and button responsibilities into independent modules without losing the original version's history.

## Important implementation notes

This is an educational project snapshot, not a claim of a fully bare-metal AVR application. The original sketch directly accesses AVR registers for several peripherals, but it also retains Arduino-core elements such as `setup()`, `loop()`, `millis()`, `micros()` and `Serial`.

The physical/simulated sensor selected for the project is **DHT22**. The preserved source still contains DHT11-oriented comments and a DHT11-style data interpretation routine. The source has not been changed in this publication, so the DHT22 decoding should be validated and updated in a separate, explicitly documented revision before relying on the measurements.

Likewise, the internal-temperature ADC routine is preserved as originally supplied and should be checked against the ATmega328P datasheet before treating its result as calibrated temperature data.

## Build and run

The original project is available in Wokwi using the link above. The `.ino` file is retained as the original Arduino-style sketch. This repository does not yet provide a standalone AVR-GCC / bare-metal build configuration.

## Learning context

The project was developed in the context of Computer Architecture, with particular relevance to AVR microcontrollers, memory-mapped I/O, timers, interrupts and interrupt-driven scheduling.

## License

No license is applied in this initial publication. Add a license only after confirming the copyright holder and the terms under which the source may be redistributed.

# Project notes

## Original implementation

The original sketch is preserved in `src/weather_station_original.ino`. It combines GPIO helpers, Timer1 setup, display multiplexing, button handling, DHT communication, ADC access and optional serial diagnostics in one source file.

## Suggested future modularization (not applied to the original source)

A later revision could split responsibilities into:

- `gpio`: pin configuration and digital I/O primitives;
- `timer`: Timer1 configuration and timebase;
- `display`: seven-segment encoding, digit buffer and multiplexing;
- `dht`: start sequence, pulse timing, bit acquisition, checksum and sensor-specific decoding;
- `adc`: ADC configuration and internal-temperature channel handling;
- `button`: sampling, debounce and mode-change events;
- `usart`: serial initialization and diagnostic output;
- `main`: initialization and foreground scheduling.

Keep interrupt service routines short: update counters or flags in the ISR and perform longer operations in the foreground whenever possible.

## Validation items for a future revision

- Confirm DHT22-specific frame decoding and signed/fractional temperature handling.
- Verify the ATmega328P internal-temperature ADC channel selection, reference configuration and conversion formula against the datasheet.
- Review calls to Arduino-core timing and serial functions from interrupt context.
- Add bounded timeouts to all sensor-protocol wait loops.
- Provide an AVR-GCC build configuration if moving to a standalone bare-metal target.

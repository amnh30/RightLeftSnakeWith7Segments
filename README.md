# Right-Left Snake on 7-Segments

One lit segment walks around a 7-segment display in either direction depending
on a two-switch input, and freezes on the last position when both switches are
off.

## Hardware

| Signal | Pin |
| --- | --- |
| 7-segment segments | PORTA (active low) |
| Two switches | PB0, PB1, pull-ups (active low) |

`PINB` values: `0b11111110` walks right, `0b11111101` walks left, `0b11111100`
holds the current segment.

## Structure

- `Main.c` — `CheckRotation()` dispatches to `RightCycle()`, `LeftCycle()` and
  `StopCycle()`; a segment index array drives the display.
- `STD_Types.h` — fixed-width typedefs.
- `.cproject`, `.project`, `.settings/` — Eclipse AVR project files.
- `Test.mp4` — demo video.

## Build and run

Target is an AVR ATmega32 at 8 MHz.

```sh
avr-gcc -mmcu=atmega32 -DF_CPU=8000000UL -Os -o main.elf Main.c
avr-objcopy -O ihex main.elf main.hex
avrdude -c usbasp -p m32 -U flash:w:main.hex
```

## License

MIT, see [LICENSE](LICENSE).

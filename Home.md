This page describes the settings that are configurable in Roxy Tool when using the Roxy board.

Other possible combinations include [[arcin (with Roxy firmware)|ArcinRoxy]] or [[arcin (with stock firmware)|ArcinStock]].

## Configuration Options (Roxy)

| Option | Version | Description |
|:------:|:-------:|:------------|
| Board Label | v1.1+ | Appends an additional string to the device name (max 11 characters).<br />Useful for differentiating multiple boards. |
| Hide Serial Number | v1.1+ | Hides the serial number associated with the board. |
| Invert QE1 | v1.1+ | Inverts the direction of QE1. |
| Invert QE2 | v1.1+ | Inverts the direction of QE2. |
| LED1 always on | v1.1 ONLY | Turns LED1 on. It remains off otherwise. |
| Analog Input (Not QE) | v1.1+ | Switches the analog inputs to use the ADC, commonly used for "SDVX AC Knobs" or other potentiometers. |
| Enable Analog Buttons | v1.1+ | Enables conversion of Analog inputs into Joystick buttons. This option is for games where the Joystick Axes are not supported. The Axes are not disabled. |
| QE1 Sensitivity | v1.1+ | Changes ratio that is applied to QE1's rotation. Set this so one rotation of your encoder is as close to 1 full swing through the Axis as possible. |
| QE2 Sensitivity | v1.1+ | Same as above for QE2. |
| PS2 Mode| v1.1+ | Enables PS2 support through the SPI2 port. **This is not currently implemented.** |
| RGB Interface | v1.1+ | Selects the method used to output to RGB lights. |
| RGB Brightness | v1.1+ | Sets the brightness of the RGB lights. The max value is 255. |
| Debounce Time | v1.1+ | Sets the debounce value, in milliseconds. This is a leading edge debounce, where after a state has changed, it cannot change again for the duration of the debounce. |
| RGB Mode | v1.1+ | Sets the mode of the RGBs. HID is always active for the RGBs if the appropriate values are set. |
| RGB Color | v1.1+ | Set either the color of the on-board RGB connectors in RGB Mode 1 or of the chasing lights in RGB Mode 2. |
| ASC Emulation | v1.1+ | Sets the controller VID/PID/Poll rate to match that of the official Konami controllers. Useful for playing Infinitas or SDVX Cloud. |
| Axis Debounce Time | v1.1+ | Sets the axis button debounce value, in milliseconds. Only functional if "Enable Analog Buttons" is enabled. This is again a leading edge debounce. |
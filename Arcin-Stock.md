**NOTE:** There are many types of arcin builds out there. Please be aware that this may not work for your firmware, and it is recommended that you use the configuration program provided to you.

## Configuration Options (arcin)

Below is a list of options that can be configured on the standard arcin firmware. Some options may not function depending on the firmware loaded.

| Option | Description |
| :----: | ----------- |
| Board Label | Appends an additional string to the device name (max 11 characters). |
| Hide Serial Number | Hides the serial number associated with the board. |
| Invert QE1 | Inverts the direction of QE1. |
| Invert QE2 | Inverts the direction of QE2. |
| LED1 always on | Turns LED1 on. It remains off otherwise. |
| LED2 always on | Turns LED2 on. It remains off otherwise. |
| Analog Input (Not QE) | Switches the analog inputs to use the ADC, commonly used for "SDVX AC Knobs" or other potentiometers. |
| QE1 Sensitivity | Changes ratio that is applied to QE1's rotation. Set this so one rotation of your encoder is as close to 1 full swing through the Axis as possible. |
| QE2 Sensitivity | Same as above for QE2. |
| PS2 Mode| Enables PS2 support through the SPI2 port. |
| WS2812B Mode | Selects whether to use the ws2812b interface on B9. |
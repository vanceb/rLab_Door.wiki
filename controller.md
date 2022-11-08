# Controller

![Controller Board](img/controller_3d.png)

The Kicad design for the board is part of [this repository](https://github.com/vanceb/rLab_Door)

The controller board provides all of the core capabilites to manage the opening of the rLab door except for the card reading, authentication, and authorization which is managed by the Pi.

The controller provides the following capabilities:

## Power management

  * Input power - 18V, up to 1.5A through either the barrel connector (Centre Positive), or through the polarized 2 pin connector.  Higher input voltages (up to 24 V) could be used in an emergency, but if the battery is low and drawing more than trickle current then the charging circuitry will get hot and the thermal cut out may operate to protect the chip.
  * Battery charging - The input power is routed through a trickle charge circuit which continuously keeps the battery charged.
  * 5V supply - A buck converter steps down the battery voltage to 5V, which is then used to drive the connected devices.
  * 3.3V supply - A linear regulator steps down from the 5V supply to provide power for the ESP32.

## Door actuation

There are 2 door actuation outputs that could control separate devices.  Initial deployment turns both outputs on together under the command of the Pi.

## Neopixel indication

The RFID scanner on the door has surrounding neopixels which are controlled by this board.

  * Idle - "Breathing" white indication
  * Open - Solid green indication
  * Fail - Solid red indication

## Status display

![LCD Display](img/display.jpg)

The character LCD display on the front of the enclosure provides information to assist with fault finding.

  * Top line includes icons for Pi, power/battery, and wifi connectivity
  * Second line - Shows card interactions, Accept and Reject (coming via the Pi)
  * Third line - Shows the state of the doors; lock or open.
  * Bottom line - Shows system up time


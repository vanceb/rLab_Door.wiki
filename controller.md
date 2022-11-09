# Controller

![Controller Board](img/controller_3d.png)

The Kicad design for the board is part of [this repository](https://github.com/vanceb/rLab_Door)

The controller board provides all of the core capabilites to manage the opening of the rLab door except for the card reading, authentication, and authorization which is managed by the Pi.

## Capabilities

The controller provides the following capabilities:

### Power management

  * Input power - 18V, up to 1.5A through either the barrel connector (Centre Positive), or through the polarized 2 pin connector.  Higher input voltages (up to 24 V) could be used in an emergency, but if the battery is low and drawing more than trickle current then the charging circuitry will get hot and the thermal cut out may operate to protect the chip.
  * Battery charging - The input power is routed through a trickle charge circuit which continuously keeps the battery charged.
  * 5V supply - A buck converter steps down the battery voltage to 5V, which is then used to drive the connected devices.
  * 3.3V supply - A linear regulator steps down from the 5V supply to provide power for the ESP32.

### Door actuation

There are 2 door actuation outputs that could control separate devices.  Initial deployment turns both outputs on together under the command of the Pi.

> **Warning**
> There are no [flyback diodes](https://en.wikipedia.org/wiki/Flyback_diode) on the controller board.  Depending on your actuator (inductive load) you may need to wire in some flyback diodes to protect the controller board.

> **Warning**
> The fuses on the door actuation outputs are only on the switched line.  The 12V supply is **not** fused, although the supply and battery fuses may blow if too much current is drawn.

### Neopixel indication

The RFID scanner on the door has surrounding neopixels which are controlled by this board.

  * Idle - "Breathing" white indication
  * Open - Solid green indication
  * Fail - Solid red indication

### Display

![LCD Display](img/display.jpg)

The character LCD display on the front of the enclosure provides information to assist with fault finding.

  * Top line includes icons for Pi, power/battery, and wifi connectivity
  * Second line - Shows card interactions, Accept and Reject (coming via the Pi)
  * Third line - Shows the state of the doors; lock or open.
  * Bottom line - Shows system up time

## Troubleshooting

### Status display

In case of a problem the first port of call should be the display on the front of the controller.  Check for the 3 icons on the first line of the display as shown [above](#status-display).

The system should continue to operate without wifi, and loss of power should be handled by the battery backup, although the power icon will change to a battery icon.  An "empty" battery icon means that the battery is running low and it may not be able to operate the door.

If the "Pi" icon is not showing then it is likely that the authorization service may not be running on the Pi and the door will not operate.

### Test Points

Power supply and door actuation test points are available on the bootom centre of the board. There are also LEDs close to the test points for visual quick reference.  The LEDs should be treated with caution as power supplies flow backwards through the circuit and will give false indication.

Target test point voltages:

* $17 < V_{in} < 20$
* $13.75 < V_{batt} < 13.85$
* $4.9 < V_{5} < 5.1$
* $3.0 < V_{3} < 3.4$

### Logs

More detailed information on system operation can be found by examining the logs using the serial/programming connector.  The connection details are `115200, 8, none, 1`

### Pushover notifications

In addition to the above, if the system has wifi then it should send notifications of critical failures to the pushover group, who can hopefully resolve the problems quickly.

## Software upgrade

[Software]((https://github.com/vanceb/rLab_Door_Code) can be updated through the serial/programming connector.  The [repository]((https://github.com/vanceb/rLab_Door_Code) contains the code as a [Platformio](https://platformio.org/) project, which is best accessed using [VSCode](https://code.visualstudio.com/).

### Suggested upgrade procedure

1. Test offline first - Don't try out your code on the operational door!
2. If you don't have acess to the full Pi authorization service code then run the [test service](https://github.com/vanceb/rLab_Door_Code/tree/main/pi) on the attached Pi.  This test service sends regular door open and card reject commands to allow the testing of the controller.
3. Once you are happy with the performance of the new code then upgrade the main controller board and test the operational door.
4. If the code fails on the operational door then you can substitute the spare controller into the operational door whilst you fix your code.
5. If the operational door works as expected then upgrade the spare controller board.  You should be able to upgrade the software on the spare board just using the serial/debug connection.  No external power should be required.

## Wifi and Pushover configuration

### Entering configuration mode

Resetting the controller board with the enclosure door open will put the controller into configuration mode.  If you need to reboot the board without it entering configuration mode then you should to hold the tamper switch, or short the tamper input using a jumper.

After around a minute the controller should bring up a wifi access point with SSID of ESP_xxxxxx, where the xxxxxx is the mac address of the ESP32.  The wifi icon on the main display should show an icon of a router rather than the "3 bars" client icon.  Once this icon is visible on the [status display](#display) you should be able to connect to the access point which should bring up the configuration portal.  If the portal is not shown automatically when you join the wifi network then navigate to `192.168.4.1`.

The SSID and password for the main controller are shown on the inside of the enclosure.

Once connected to the configuration portal you can configure the wifi connection details and the Pushover API keys.  Save the updated details and the controller should reboot and connect to the configured wifi network.  The wifi icon on the display should now show "3 bars".  If all goes well then reset the controller again with the tamper switch held in to perform a normal reset then make sure that the system comes up as expected.  If this fails then go through the configuration again.

## Schematic

[Schematic diagram](img/controller_schematic.pdf) for the controller and its interfaces.
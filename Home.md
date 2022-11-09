# rLab Door

## Introduction

[rLab](rlab.org.uk) is Reading's hackspace.  
Members get 24/7 access to the space.  
Access is controlled through an RFID card reader system.

Authentication is performed using a Raspberry Pi and does not form part of this project.
This project provides the ancillary parts of the system, such as:

* Power supply and battery backup
* Driving of the door actuators under the control of the Pi
* Driving the neopixel indicators
* Providing a display to ease fault finding
* Sending [pushover](https://pushover.net) alerts for important issues

The controller board has also been designed to allow it to interface with an RFID reader and a Weigand keypad, but these features are not presently coded.

![Controller Internals](img/internals.jpg)

As the controller is a custom board and door control is core to the operation of the hackspace, the installation includes a spare controller board. Other components are off the shelf and can be more easily replaced.

## Key information

* Input voltage - 18V, 1.5A, centre positive
* Fuses
  * Vin - 2A
  * Vbatt - 3A
  * Open1/2 - 2A
* Serial debug  - `115200, 8, None, 1`, pinout on [silkscreen](controller#controller)
  
## Project Repositories

* [rLab Door board designs (Kicad)](https://github.com/vanceb/rLab_Door)
* [rLab Door Controller code](https://github.com/vanceb/rLab_Door_Code)
 
## Wiki Main Pages

* [Controller Board](controller)
* [Pi Interface Board](pi_board)
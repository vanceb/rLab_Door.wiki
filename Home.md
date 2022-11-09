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
  
### Opening the enclosure

The enclosure has a nice feature where you can hinge the door.  To achieve this you need to remove the screws completely on the righthand side of the enclosure and then undo the lefthand side only half way.  This lefthand side will then form the hinge for the door.

## Project Repositories

* [rLab Door board designs (Kicad)](https://github.com/vanceb/rLab_Door)
* [rLab Door Controller code](https://github.com/vanceb/rLab_Door_Code)
* [CH340G USB - Serial Programmer](https://github.com/vanceb/CH340G_Programmer)
 
## Wiki Main Pages

* [Controller Board](controller)
* [Pi Interface Board](pi_board)
* [USB Serial Programmer](programmer)

## 3D Printed parts

The following STEP files were used to print parts to fit the PCBs and display into the [enclosure](https://amazon.co.uk/gp/product/B09M9116V5/).

* [PCB Mount](img/pcb_fixing.step)
* [Lid Mount](img/lid_mount.step)
* [Lid Cut Stencil](img/lid_cut_stencil.step)
* [Drawer](img/drawer.step)


## Commercial Parts Used

* [Enclosure](https://amazon.co.uk/gp/product/B09M9116V5/)
* [Pi Zero W](https://www.raspberrypi.com/products/raspberry-pi-zero-w/)
* [4x20 Character Display with I2C backpack](https://amazon.co.uk/gp/product/B07V6MCZTB)
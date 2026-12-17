# TNC3L
# !!! THIS RESPOSITORY IS WORK INPROGRESS !!!
## Current Status: Repository Updates

TNC3L was developed as an enhanced hardware version of Mobilinkd’s open-sourced TNC3.  
The goal was to make TNC3L easier to use and maintain from a hardware perspective and 
not to change/rewrite firmware developed for TNC3.  This would ensure application compatibility, 
including TNC3 firmware updates.  TNC3L is open-sourced and licensed under GPL-3.0.  This 
repository is a fork of 
 [Mobilinkd TNC3 Repository](https://github.com/mobilinkd/tnc3-firmware)

 
 TNC3L hardware specific files are in the TNC3L repository directory.  PCB files,
 schematics, BOM, and 3D printer STL files are included.
 
## TNC3L FCC Compliant

TNC3L was tested and found FCC compliant by Bay Area Compliance Laboratories Corp. (BACL).
See below for more information.


## TNC3L and TNC3 Differences

TNC3L firmware is almost identical to TNC3 firmware as posted on GitHub.  Minor firmware
changes have been made to accommodate hardware differences.  Functionally all applications 
compatible with the TNC3 should work with the TNC3L.  This repository is for TNC3 firmware
ported to TNC3L hardware.  The code changes are enabled with a define statement
in main.h, #define TNC3L.

TNC3L modified files from TNC3 are:
1) main.h
2) main.c
3) util.h (new)
4) LEDIndicator.cpp
5) IOEventTask.cpp
Search for #ifdef TNC3 in each to view modifications.

TNC3L was designed to be attached to an HT by simply plugging it in.  There are no 
cables or need to attach the device to the HT with rubber bands or Velcro.   Simply plug 
it in or out of the HT’s speaker and mic jacks.  This configuration allows the HT 
to be comfortably handheld, used with a belt clip, or inserted in the charging 
cradle without detaching the TNC3L from the HT.  Power button and status indicators
are visible and accessible from the front of the HT.

![TNC3L attached to HT](/assets/images/TNC3L_Radio.jpg)
![TNC3L Top](/assets/images/TNC3L_Top.jpg)
![TNC3L Bottom](/assets/images/TNC3L_Bottom.jpg)

### Rechargeable/Replaceable Battery
TNC3L uses a standard 14500 lithium Ion 3.7V battery.  Battery protection and
charging are provided on the circuit board.  Discharged batteries can be replaced without tools or 
charged via the USB port.  The TNC3L circuit board can accommodate other battery 
sizes with higher capacities.   However, the standard enclosure is designed for 
14500 batteries only.

### Power button
The push button located on the base of the TNC3L is used to power on and off the device.  
In the off position it disconnects the battery from other circuitry.  The MCU, Bluetooth module, 
LEDs, etc. do not consume any power in the off position.  It is a latching push button switch.  
The on or off position is clearly visible.  Powering the device directly with a push button 
eliminated the need for the MCU to be “on” to control power to other devices and to detect 
button presses to turn itself on or off.  This approach maximizes battery life.  
However, minor firmware modifications were needed.

### USB Type C Connector
A type C USB connector is used instead of a micro-USB.  It has the same connectivity as TNC3
and can be used for charging or programming.  Power is always on when the USB is plugged in
irrespective of the push button.

### Status Indicators (LEDs)
Two status indicators are on the TNC3L.  One is the same as TNC3 for radio, Bluetooth status 
and processor status.  The other is for battery charging.  TNC3L has three charging 
states; green for charging complete; red for charging; off if no USB or off if the USB 
is plugged in and there is a charging error.



### DFU MODE PINS
TNC3L uses a two-pin IDC header to place it into DFU mode for programming.  It does not have 
separate reset or DFU buttons.   
1) Power button in the off position
2) Short the IDC header (jumper wire)
3) Attach USB
4) Remove jumper

### Radio to TNC3L Interface
A TRRS 3.5mm jack and a 4 pin IDC header are available to interface the TNC3L to a radio.  
The 3.5mm TRRS jack has the same signals as the TNC3.  Cables compatible with TNC3 should also be 
compatible with TNC3L.  A second MIC/speaker interface was added to the TNC3L using 
a 4-pin IDC connector.  This port can be used for connecting the TNC3L to radios without
using a 3.5mm plug.  TNC3L K1 style docking adapter is an example.  It connects the TNC3L to the HT without a cable.

![TNC3L DOCK3](/assets/images/TNC3L_Dock3.jpg)

### 3D Printed Enclosure
The TNC3L enclosure and docking adapter are made from 3D printed parts.  FCC testing was
also performed using TNC3L as shown here.  TNC3L is not limited to the a specific enclosure.  Users are welcome to 
design custom enclosures to adopt various battery sizes and device orientation. 
 
![K Dock](/assets/images/K_Dock2R1.png)

# Firmware 
Please refer to Mobilinkd's TNC3 GitHub repository for building and installing firmware.  Do not use frimware
directly from their repository, use the firmware source provided in this repository.

 [Mobilinkd TNC3 Repository](https://github.com/mobilinkd/tnc3-firmware)    


 
# Supplier's Declaration of Conformity
47 CFR § 2.1077 Compliance Information

![TNC3L FCC](/assets/images/TNC3L_FCC_Logo.png)

## Unique Identifier: TNC3L
## Responsible Party – U.S. Contact Information:
Tri-L Data Systems, Inc.
98-025 Hekaha Street, Ste 5, Aiea Hawaii  96701
Tel: (808) 671-5133 / www.tri-ldata.com

## FCC Compliance Statement:
This device complies with Part 15 of the FCC Rules. Operation is subject to the following two conditions: (1) This device may not cause harmful interference, and (2) this device must accept any interference received, including interference that may cause undesired operation.

## Class B statement (for consumer/residential products, §15.105(b)):
NOTE: This equipment has been tested and found to comply with the limits for a Class B digital device, pursuant to part 15 of the FCC Rules. These limits are designed to provide reasonable protection against harmful interference in a residential installation. This equipment generates, uses and can radiate radio frequency energy and, if not installed and used in accordance with the instructions, may cause harmful interference to radio communications. However, there is no guarantee that interference will not occur in a particular installation. If this equipment does cause harmful interference to radio or television reception, which can be determined by turning the equipment off and on, the user is encouraged to try to correct the interference by one or more of the following measures:
– Reorient or relocate the receiving antenna.
– Increase the separation between the equipment and receiver.
– Connect the equipment into an outlet on a circuit different from that to which the receiver is connected.
– Consult the dealer or an experienced radio/TV technician for help.

## Modifications (§15.21): 
Changes or modifications not expressly approved by the party responsible for compliance could void the user's authority to operate the equipment.
![TNC3L FCC](/assets/images/TNC3L_FCC_Certificates.png)

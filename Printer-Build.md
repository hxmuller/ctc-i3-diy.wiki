These build instructions come from memory and notes taken on the Manual during the build.

NOTICE: All references to page numbers in the manual refer to the actual page number, not the number printed at the bottom of the Manual's pages.

# Additional tools needed to build the kit

The manufacturer provides a set of tools along with the kit to aid in the build. Additional tools to have available are:

* medium to large flat phillips head screwdriver
* 6 inch /152.6 mm or larger digital caliper (Harbor Freight has an inexpensive composite version that uses both inches and millimeters
* portable electric drill with 9/64 or 11/64 inch drill bit

The screwdriver included in the kit is inadequate for the job. Calipers will be needed for setup and further calibration. The drill is required to place a hole to mount the power supply.

Additionally, obtain a copy of the manual either at  www.ctcprinter.com or from this project's files (found in documents directory, the manual name starts with DIY and includes Chinese characters.

NOTE: There are errors throughout the manual, mostly in the electrical connections to the GT2560 board.

# Kit Inventory

Perform an inventory of the kit after it is received per the Manual instructions (page 48).   All parts included are identified in Appendix 1: Bill of Materials for DIY Printer (page 52-56). The larger assemblies are listed in the Introduction, 2. Materials and Parts (page 3-5).

It is useful to label major parts with tape during the build.

MISSING: The only item I found missing was the 2G SD Card.

ERROR: The item Names for 8 and 9 are switched.

ERROR: Item 13 should be labeled power socket and switch, with wiring.

ERROR: Item 18 specifications should read 4pin male 4pin female, qty should read 5

ERROR: Item 29, 30, 32, and 33 misspelled Assembly in the Name field.

ERROR: Item 31 is an LCD2004 with switch assembly, not an LED.

ERROR: The pictures for A2 and A3 in the Bill of Materials do not accurately represent the parts, use the pictures on page 5 as a guide.

OMISSION: Also received but not identified in the Bill of Materials was an M3 x 16mm button-head cap screw. If memory is correct, it was attached to the XZ frame when received with a washer and a nut.

# Frame Assembly (page 5-6)

The instructions were sufficient with the following exception.

EXCEPTION: When attaching the right side frame member (A3) to the XZ frame (A1), the middle screw should be the M3x16mm button-head cap screw. It will be the only one not like the others. If you do not use that screw, the XZ-carriage, labeled Q Assembly, will strike the regular M3x16mm screw head (6) when rising above or descending below that point.

# Fan Attachment to XZ-frame (page 6)

The instructions were sufficient. Ignore the fact that the picture only displays 2 support columns installed, do install all 4 per the instructions.

# Power Supply and Power Switch/Socket Attachment to Right side frame (page 6-7) and Wiring

ERROR: The instructions should refer to the A3 assembly (Right side frame), not A2.

ERROR: The instructions should read "power supply", not "motherboard".

ERROR/OMISSION: When attaching the power supply to the outside face of the right side frame (A3), you will only end up with two connection points. As you are looking at the power supply on the right side frame, the power supply is attached at the top left, and at the bottom right. There is a slot on the bottom right of the power supply and no hole for a screw to go through on the right side frame. Place blue painters tape on either side where the slot is to protect the plywood while drilling through it. Place the top left screw through the power supply and the right side frame and secure it loosely with a nut. slide it down to the bottom of the slot in the frame where it will rest, then mark the tape at the top of the slot at the bottom right of the power supply. Remove the power supply, then drill the hole. Afterwards the power supply may be secured to the right side frame.

OMISSION: It  does not explicitly state to do so here, but the Power Switch/Socket assembly is to be connected to the Power Supply at this time, using Figure 7.3 on page 7 as a guide. The cable can be run down the right side of the power supply and through a hole in the right side frame to the back of the switch/socket assembly.

# Motherboard attachment to Left side frame (page 7-8)

ERROR: The instructions should refer to the A2 assembly (Left side frame), not A3.

Otherwise mount the control board (motherboard) as shown in the instructions.

# Motherboard (GT2560 control board) ports (page 9-10)

ERROR: There are too many errors to point out. 

Instead of the printer manual, refer to page 6 of the GT2560 User Manual. A copy of the GT2560 User Manual is included in the documents folder in the project, otherwise you can find it online. The GT2560 User Manual more clearly labels the ports on the control board. The only information missing from the GT2560 User Manual, is the stepper driver module sockets are not labeled, but they do line up closely with the stepper motor power sockets. If the board is oriented with the power supply socket (12V-24V) at the top, then the stepper driver module sockets at the bottom of the board, from left to right are Extruder 2, Extruder 1, Z-axis, Y-axis, and X-axis. You should have modules in the four right sockets, only the left most socket should be  empty. The printer only has one extruder, so Extruder 2 is not required.

# Attach Power Supply to Control Board (page 11)

ERROR: The manual incorrectly identifies the board to power supply (PSU) cable as 18, it is 19.

OMISSION: The manual does not identify the routing path for the power cable between the PSU and control board.

Run the cable from the Left side frame, through the round hole at the top across the XZ frame and through the round hole at the top of the Right side frame, then connect the terminal connectors to the PSU as shown in Figure 17, and connect the other end to the 12V-24V socket on the controller board.

# Attach Heated Bed/Y-axis Assembly (P Assembly) to Frame (page 11-12)

Physically attach the P Assembly to the constructed frame using the instructions.

ERROR: The manual incorrectly identifies Power cable (19) to connect stepper motor to control board. Use  a Dupont cable (18) instead. Do not connect to port 12 per the instructions, this is the Z-axis stepper motor port. Instead connect to the Y-axis stepper motor port.

UNDER CONSTRUCTION - WORK STILL IN PROGRESS
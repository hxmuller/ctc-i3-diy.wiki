# Firmware Modification

## Arduino IDE

An integrated development environment (IDE) allowing you to create, edit, compile, and upload code to Arduino boards and clones. arduino-core also includes avrdude, a command line tool described by the Debian packaging system as:

> AVRDUDE is an open source utility to download/upload/manipulate the ROM and EEPROM contents of AVR microcontrollers using the in-system programming technique (ISP).

avrdude usage will be discussed separately in [Firmware Blob Backup and Restore](https://github.com/hxmuller/ctc-i3-diy/wiki/Firmware-Blob-Backup-and-Restore).

### Installation

The version supplied by Debian GNU/Linux 9 (stretch), is 1.0.5 and may be installed using the following command:

```
$ sudo apt-get install arduino arduino-core
```
### Configuration

To communicate with the GT2560 Rev. A board over USB, boards.txt must be modified. A modified copy is included in the arduino-IDE folder of this project. The original is stored in the /usr/share/arduino/hardware/arduino/ directory. Confirm the boards.txt location using the following:

```
$ find /usr -name boards.txt 2>/dev/null
```

The 'Arduino Mega 2560 or Mega ADK' section of the original boards.txt file is copied, then modified with the following:

```
gt2560.name=GT2560 Rev. A w/ATmega2560

gt2560.upload.protocol=wiring
gt2560.upload.maximum_size=258048
gt2560.upload.speed=57600

gt2560.bootloader.low_fuses=0xFF
gt2560.bootloader.high_fuses=0xD8
gt2560.bootloader.extended_fuses=0xFD
gt2560.bootloader.path=stk500v2
gt2560.bootloader.file=stk500boot_v2_mega2560.hex
gt2560.bootloader.unlock_bits=0x3F
gt2560.bootloader.lock_bits=0x0F

gt2560.build.mcu=atmega2560
gt2560.build.f_cpu=16000000L
gt2560.build.core=arduino
gt2560.build.variant=mega
```

The following lines were modified:

* The name is modified to explicitly name the GT2560 Rev. A board. 
* The upload.speed is changed to 57600, it will not communicate at a higher rate.
* In all lines, replaced leading "mega2560" with "gt2560"

No other changes were made to boards.txt

### Arduino usage

Plug the usb cable between the host and the printer, then start it in a terminal using the following:

```
$ arduino &
```

When first used, select the now available board:

```
Tools > Board > GT2560 Rev. A w/ ATmega2560
```
Then select the appropriate serial port,  modify the below per your local environment:

```
Tools > Serial Port > /dev/ttyUSB0
```

To open the firmware sketch:

```
File > Open > [Navigate to firmware sketch (.ino file)] > Open
```

To verify and compile the sketch:

```
[Ctrl] R
```

To compile and upload the sketch:

```
[Ctrl] U
```

# Host Software

## Pronterface (printrun)

Pronterface is a graphical host software interface for 3D Printers useful for printer setup and calibration. It is available in Debian GNU/Linux 9 (stretch), not in Jessie or earlier. The version installed by Debian GNU/Linux 9 (stretch), is 2015.03.10

### Installation

To use in Jessie or  earlier it is required to run from sources. If using Debian GNU/Linux 9 (stretch), it may be installed by using the following:

```
$ sudo apt-get install printrun
```

### Configuration

Configuration prior to usage is not required

### Usage

Plug the usb cable between the host and the printer, then start it in a terminal using the following:

```
$ pronterface &
```

### Post-installation Configuration

Select port: /dev/ttyUSB0 (modify if different)

Select correct speed: 250000

Modify the following settings:

```
Settings > Options > Printer Settings

* Serial Port: /dev/ttyUSB0
* Baud Rate: 250000
* RPC Server: [uncheck box]
* Width: 191
* Depth: 184
* Height: 194
* Y Offset: -17.00
```


# Design

Software required to design your pieces to be printed, which produce stl files for input into slicing software. If not designing, there are [other resources](https://www.printspace3d.com/10-alternative-websites-to-thingiverse-com/) you can use to get models to print.

## Tinkercad

No setup required, visit [Tinkercad](https://www.tinkercad.com) and setup an account.

# Slicing

## Cura

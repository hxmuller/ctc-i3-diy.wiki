# Introduction

The printer comes with firmware installed. The source used to create the firmware is not supplied. The firmware may be updated using Marlin sources and the Arduine IDE. Prior to performing such an operation, it may be desirable to backup the firmware and eeprom blobs on the printer.

# Backup the printer flash and/or eeprom

```
$ avrdude -c wiring -P /dev/ttyUSB0 -p m2560 -b 57600 -U flash:r:flash.raw:r
$ avrdude -c wiring -P /dev/ttyUSB0 -p m2560 -b 57600 -U eeprom:r:eeprom.raw:r
```

# Restore the printer flash and/or eeprom

```
$ avrdude -c wiring -P /dev/ttyUSB0 -p m2560 -b 57600 -D -U flash:w:flash.raw:r
$ avrdude -c wiring -P /dev/ttyUSB0 -p m2560 -b 57600 -D -U eeprom:w:eeprom.raw:r
```
# Configuration

## EasyDAQ relay

The EasyDAQ relay appears as a serial interface. Linux automatically allocates the device name. This is usually /dev/ttyUSB0 but not always. 

In July 2015, we started to experience issues with the EasyDAQ relay disconnecting periodically and then reconnecting. On reconnect, the device name switched from /dev/ttyUSB0 to /dev/ttyUSB1.

The standard approach is to configure a persistent name for an FTDI device based on the FTDI serial number, see [this blog entry](http://hintshop.ludvig.co.nz/show/persistent-names-usb-serial-devices/). Unfortunately, for some reason the EasyDaq relay does not report a serial number. However, as we only have one serial device we create a symbolic link based on the vendor and product.

We create the following file /etc/udev/rules.d/99-usb-serial.rules


     SUBSYSTEM=="tty", ATTRS{idVendor}=="0403", ATTRS{idProduct}=="6001", ATTRS{serial}=="0",SYMLINK+="ttyUSB.EasyDAQ" 
# Building NodeMCU Firmware
[Official documentation](https://nodemcu.readthedocs.io/en/master/en/build/)

Use the [Cloud Build Service](https://nodemcu-build.com/) to build the firmware. Select the modules you require -- they should be listed in the Dependencies page of this wiki. The firmware will be emailed to you.

# Flashing NodeMCU Firmware
[Official documentation](https://nodemcu.readthedocs.io/en/master/en/flash/)

To program the ESP Thing, the DTR pins must be connected. Depending on which particular board you have, there may be pins soldered which can be connected by plugging them into the same row on a breadboard, or you may have to improvise with wire. (The connection between the pins was cut so that the UART could be used.)

The command to flash the firmware is:

    esptool.py --port <usbport> write_flash -fm qio -fs 4m 0x0 <firmware_file>

# Cross-Compiling Lua Files

[Official documentation](https://nodemcu.readthedocs.io/en/master/en/build/)

Since the ESP Thing has limited space, compiling the Lua files before uploading them to the Thing is very important. If this is not done, the ESP will reset with a low memory error.

You will need to clone the [NodeMCU firmware](https://github.com/nodemcu/nodemcu-firmware) and build it. Refer to the official documentation to change the build settings appropriately. Then build the firmware with
    make

**Work in Progress:** Create an executable that will cross-compile Lua code with:

    lua tools/cross-lua.lua

in the main directory of that repository. This produces an executable called luac.cross.

# Uploading Lua Files

1. Open ESPlorer.
1. Set the baud rate to 115200 and set the correct USB port.
1. Click Upload and select Lua files.
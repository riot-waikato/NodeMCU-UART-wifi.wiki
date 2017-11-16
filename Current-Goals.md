# Cross-Compilation
Out-of-memory errors are being encountered at the moment. Compiled code will use significantly less space on the ESP8266 Thing.

## Progress

It is very simple to compile the NodeMCU firmware myself. The firmware contains a cross-compiler.

## Problems

The first attempt to cross-compile finished without errors on my Linux machine but would not execute when uploaded to the ESP Thing. "bad header in precompiled chunk". I recompiled the entire NodeMCU firmware at this point as I realized that the settings may not have been up-to-date, then re-flashed the device.

However, now the cross-compiler executable cannot be created.

### Resources

[Official Docs](https://nodemcu.readthedocs.io/en/master/en/build/)
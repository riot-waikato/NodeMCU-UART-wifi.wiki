Firmware: NodeMCU

NodeMCU modules:
* bit (for checksum operations)
* file
* GPIO
* net
* node
* RTC time
* timer
* UART
* Wifi

Libraries:
* https://github.com/davidm/lua-digest-crc32lua 
The CRC32 library says that it requires a specific bit library but we will use the NodeMCU module.


Tools:
* ESP8266 C cross-compiler and libraries (see [this blog](http://blog.mclemon.io/esp8266-contributing-to-the-nodemcu-ecosystem))
* [Eclipse Integration](https://github.com/prikril/ldt-nodemcu)
* [esptool.py](https://github.com/espressif/esptool)
* [ESPlorer](https://esp8266.ru/esplorer/)
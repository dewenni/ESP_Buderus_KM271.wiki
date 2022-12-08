# Major steps to get the software running

## Required Software
The software is created with [Visual Studio Code](https://code.visualstudio.com) and the [platformIO-Plugin](https://platformio.org).  
After installing the software you can clone the project from GitHub or you can download it as zip and open it in PlatformIO.

## Configuration
In the software tree you will find `/include/Credentials.h` where you have to enter your WiFi and MQTT settings.  
There is also a `/include/Config.h` with some general configuration and MQTT options.

## Download to ESP
For the first download you will need a USB zu Serial Adapter (e.g. CH340G).  
After the first download and a working WiFi connection, you can also use the OTA (over the air) update.  
To switch between cable and OTA Upload, you have to change the `upload_port` in the `platformio.ini`

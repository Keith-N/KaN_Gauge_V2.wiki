# Prepare

Using the Gauge and a Micro USB cable

Flash using ESP32S3 Flash Download Tool
[Found Here](https://www.espressif.com/en/support/download/other-tools)

Grab the required files for flashing the unprogrammed board, [0.42 Here](https://github.com/Keith-N/KaN_Gauge_V2/releases/download/v0.42/FlashFiles.zip)


***
## Flashing

Start Flash Download Tool and select
| | |
|---|---|
|ChipType| ESP32-S3|
|WorkMode| Develop|
|LoadMode| USB |

Press "OK" to continue

Select the listed files using the "..." button for each and type the corresponding address after the @

Make sure that the check boxes are checked for each file or it will not flash that file, 

Connect to the gauge using a micro USB and verify that the correct COM port is selected in Flash Download Tool

Press Start to flash

![image](https://github.com/user-attachments/assets/6a3dc2f2-d9d1-44a4-8faa-1a3c905d4e32)

|File|Address|
|---|---|
|bootloader|0x0|
|partitions|0x8000|
|boot_app0|0xe000|
|firmware|0x10000|


This is for the hardware version V1.1 

**1.Connect the `USB to UART module `(E.g. CH340,FT232) to BDsensor, that may require you to solder the wires or a burning fixture (2.0MM spacing,4Pin)**
the solder spot spacing on the BDsensor is 2.0mm
![](https://raw.githubusercontent.com/markniu/Bed_Distance_sensor/new/doc/images/flashC51.jpg) 

**2, Flash the firmware into BDsensor with [stc-isp-15xx](https://www.stcmicro.com/rjxz.html)**

* Run `stc-isp-15xx.exe`.
* plug` usb to uart module` into PC -- > Choose COM port-->Choose MCU type:STC15W408AS --> Open code File (choose the firmware file for the V1.1) --> Choose frequency 30.000 MHz-->Download/Program-->Power on the BDsensor-->waiting program-->finished.
![](https://raw.githubusercontent.com/markniu/Bed_Distance_sensor/new/doc/images/stcisp.jpg) 

for non windows as Wood Stock suggested: [https://github.com/grigorig/stcgal.git](https://github.com/grigorig/stcgal.git?fbclid=IwAR3oP8rvh_GC3ggeFsaS43GrOEwQCL6hlub_csnPtsEZnqWveDHpXiiTrzo_aem_AcwiMGzgpGnvyx6xZryXzd3A9fltHHEsBv0vU463RrZ7KBaHLw1ab4q6A9w8JOUqDiSElA7H2ItLU9TJhazzD-SF)  then run  `stcgal -P stc15 -p /dev/tty.wchusbserial210 ./V1_1BDsensor20240213.hex` 

[Flash video_0](https://www.youtube.com/watch?v=aoUF8Qr1ARE) , [Flash video_1](https://www.youtube.com/watch?v=B4kDgkx9y_M)

[Can't flash new firmware](https://www.stcisp.com/q_and_a_stcisp_english.html)
* Try to download the STC-ISP lower baud rate and the minimum and maximum baud rate adjusted to the same (for example, 4800BPS).
* Some USB to serial cable through RxD / TxD pin on the microcontroller power supply, led to download can not be completely powered down. Try the serial RxD, TxD pin 1K resistor in series with a switch or another installed to ensure that SCM can be completely powered down cold start. (Note: If the USB to serial chip of plate, not the chip is powered down, or USB to serial port will disappear)

[file issue](https://github.com/markniu/Bed_Distance_sensor/issues/74#issuecomment-1931326433)

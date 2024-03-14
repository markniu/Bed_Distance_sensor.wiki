
This is for the hardware version V1.1 

**1.Connect the `USB to UART module `to BDsensor, that may require you to solder the wires.**

![](https://raw.githubusercontent.com/markniu/Bed_Distance_sensor/new/doc/images/flashC51.jpg) 

**2, Flash the firmware into BDsensor with [stc-isp-15xx](https://www.stcmicro.com/rjxz.html)**

* Run `stc-isp-15xx.exe`.
* plug` usb to uart module` into PC -- > Choose COM port-->Choose MCU type:STC15W408AS --> Open code File (choose the firmware file for the V1.1) --> Choose frequency 30.000 MHz-->Download/Program-->Power on the BDsensor-->waiting program-->finished.
![](https://raw.githubusercontent.com/markniu/Bed_Distance_sensor/new/doc/images/stcisp.jpg) 

[Flash video](https://www.youtube.com/watch?v=B4kDgkx9y_M)

[Can't flash new firmware](https://github.com/markniu/Bed_Distance_sensor/issues/96)

[file issue](https://github.com/markniu/Bed_Distance_sensor/issues/74#issuecomment-1931326433)

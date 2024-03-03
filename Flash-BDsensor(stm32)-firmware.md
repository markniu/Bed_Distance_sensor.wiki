
this is for the hardware version >= V1.2 

**1.Connect the STlinkV2 to BDsensor, that may require you to solder the wires or a burning fixture(1.27MM spacing,5Pin).**

![](https://raw.githubusercontent.com/markniu/Bed_Distance_sensor/new/doc/images/stm32flash.jpg) 

**2, Flash the firmware into BDsensor with [STM32CubeProgrammer](https://www.st.com/en/development-tools/stm32cubeprog.html#overview)**

* Run `STM32CubeProgrammer `
* Connect STlink--> Read out Protection-->RDP -->set value(AA)-->Apply-->Full chip erase-->Browse firmware `firmware_stm32_V1.2b_20240128.hex`--> start Programming

the firmware `BDsensor_stm32_20240128.hex` is in https://github.com/markniu/Bed_Distance_sensor/blob/new/hex/

[Youtube Video](https://youtu.be/DtVXzSnVNEo?si=U8pbccL_JBU0Y_ew)


this is for the hardware version >= V1.2 

**1.Connect the STlinkV2 to BDsensor, that may require you to solder the wires or a burning fixture(1.25MM spacing,5Pin)**
> [!NOTE]  
> the SDA and CLK on the BDsensor are not for STlink, so don't connect them to the STlink.

![](https://raw.githubusercontent.com/markniu/Bed_Distance_sensor/new/doc/images/stm32flash.jpg) 

**2, Flash the firmware into BDsensor with [STM32CubeProgrammer](https://www.st.com/en/development-tools/stm32cubeprog.html#overview)**

* Run `STM32CubeProgrammer `
* Connect STlink--> Read out Protection-->RDP -->set value(AA)-->Apply-->Full chip erase-->Browse firmware `V1.2stm32_20240211.hex`--> start Programming

the firmware `V1.2stm32_20240211.hex` is in https://github.com/markniu/Bed_Distance_sensor/tree/new/hex/V1.3_STM32

[Youtube Video](https://youtu.be/DtVXzSnVNEo?si=U8pbccL_JBU0Y_ew)




## Step1. Mount the BDsensor near to the hot end


![](https://raw.githubusercontent.com/markniu/Bed_Distance_sensor/main/doc/Connection.jpg) 

After mounted we need to make sure that the bed plate is in the detection range of the BDsensor. Moving Z axis a little up about 0.6mm from the bed plate and check if there is a little light on from the BDsensor.

## Step2. Attach the sensor cable to the mainboard
the wires CKL and SDA of BDsensor can be connect to any GPIO pins of your mainboard. You can also connect the BDsensor cable into the Bltouch port directly if your mainboard has,for example:
```
 5V -- 5V
GND -- GND
 S  -- CLK
Zmin-- SDA
```  
## Step3. Configure & flash Marlin firmware

The BDsensor have been integrated to Marlin2.1.x(Since 2022.8.27),you can download the latest here: https://github.com/MarlinFirmware/Marlin
 What do you need is change the configure file and pins file. if you do not know how to integrate to your older stock firmware, you can pm me and I will help you to do that.

Uncomment

 ``` #define BD_SENSOR```     

in the Configuration.h

And

``` #define BABYSTEPPING```  

in the Configuration_adv.h 

Configure the pins for the SDA and SCL of the BDsensor in your pins file(E.g. pins_PANDA_PI_V29.h) by adding the following 3 lines:
``` 
#define  I2C_BD_SDA_PIN    PC6  // Change to the right number for your mainboard
#define  I2C_BD_SCL_PIN    PB2   // Change to the right number for your mainboard
#define  I2C_BD_DELAY  20
``` 
if you want to do the auto bed leveling probe (G29) before print like normal BLtouch,
Uncomment

`#define AUTO_BED_LEVELING_LINEAR`

and edit the value like the following
``` 
#define Z_CLEARANCE_DEPLOY_PROBE   0 // Z Clearance for Deploy/Stow
#define Z_CLEARANCE_BETWEEN_PROBES  1 // Z Clearance between probe points
#define Z_CLEARANCE_MULTI_PROBE     1 // Z Clearance between multiple probes
``` 
in the Configuration.h



## Step4. Calibration 
1)Move the Nozzle down until it just touch the bed plate(The BDsensor will use this position as the 0 point).

2)Reboot the printer, Send gcode M102 S-6,then it will move the z axis slowly up 0.1mm everytime until it reach to 4mm.done

you can check whether the BDsensor has been calibrated successful by sending gcode `M102   S-5 ` to read the raw calibration data from BDsensor.

## Step5. Test and printing

menu bed level

auto bed level




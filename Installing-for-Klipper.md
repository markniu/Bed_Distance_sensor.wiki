The code for BDsensor have been send to official klipper github: https://github.com/Klipper3d/klipper/pull/6031 
before it is merged to master branch you should instead the following command line
 
```
git clone https://github.com/Klipper3d/klipper
./klipper/scripts/install-octopi.sh
```

to

```
git clone https://github.com/markniu/klipper-for-pull.git
mv klipper-for-pull/ klipper
chmod 777 ./klipper/scripts/*
./klipper/scripts/install-octopi.sh
```
other steps are the same as official klipper documents: https://www.klipper3d.org/Installation.html

Add the following text into your printer.cfg, and also do not forgot to edit the sda_pin and scl_pin to yours

```
[BDsensor] 
sda_pin: PB0
scl_pin: PB1 
delay: 800000 
z_offset:0 
```
If there is [display] in your printer.cfg, you can just add in `BD_display:` for display distance value on the screen.
```
[display]
lcd_type: st7920
cs_pin: EXP1_4
sclk_pin: EXP1_5
sid_pin: EXP1_3
encoder_pins: ^EXP2_3, ^EXP2_5
click_pin: ^!EXP1_2
BD_display:
```

After installing, please test it by sending the following gcode command
```
M102   S-1     //Read sensor information
M102   S-2     //Read one distance value, only supported in klipper now
M102   S-5     //Read raw Calibrate data
```
Calibration:

1)Move the Nozzle down until it just touch the bed plate(The BDsensor will use this position as the 0 point).

2)Reboot the printer, Send gcode M102 S-6,then it will move the z axis slowly up 0.1mm everytime until it reach to 3.9mm.done

you can check whether the BDsensor has been calibrated successful by sending gcode M102   S-5  to read the raw calibration data from BDsensor.

```
M102   S-6     //Start Calibrate,before that make sure the nozzle is just touched the bed,and then the printer restarted. 
```
For understanding,please see the following example of the raw calibrate data that returned by M102 S-5,
![](https://raw.githubusercontent.com/markniu/Bed_Distance_sensor/main/doc/images/data.jpg) 

**Note**: 
* Don't run M102 S-6 before you install the sensor and ready to calibrate, for after sending this gcode command the sensor will erase all the calibrate data in memory.
* If the first raw calibration data returned by the M102 S-5 is greater than 600, that means the sensor is mounted too high and needs to be remounted closer to the bed. also make sure that the second data is greater than the first data value by more than 10
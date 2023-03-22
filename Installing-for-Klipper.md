**1. The source code of this BDsensor** have been pull request to official klipper github: https://github.com/Klipper3d/klipper/pull/6031 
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

* Install Fluidd

Please run the following command that will replace the klipper code from my forked link after you install the Fulidd, Mainsail or other clients,and do not forget to compile the firmware klipper.bin and flash again to MCU. also need to reboot the raspberry Pi after that.
```
cd ~ 
mv klipper klipper_bak
git clone https://github.com/markniu/klipper-for-pull.git
mv klipper-for-pull/ klipper
cd ~/klipper/
make menuconfig

```


**2. Add the section [BDsensor] into the printer.cfg** 
 
Edit the sda_pin and scl_pin to yours, also do not forgot to delete or comment other probe section like BLtouch because there can be only one probe section.

Here is an example of configuration for Creality V4.2.7
```
[BDsensor] 
sda_pin: PB0  #white wire SDA
scl_pin: PB1  #Green wire CLK
delay: 18000 # this value should be not less than 18000 for STM32F103
z_offset:0 # this `z_offset` must be set as 0. 
x_offset: -34
y_offset: 0
sample_retract_dist:0 # this `sample_retract_dist` must be set as 0. 
```

Here is an example of configuration for MKS_Robin_NanoV3 and BIGTREETECH Octopus
```
[BDsensor]
sda_pin: PB2  #white wire SDA,Octopus--->PB7
scl_pin: PA8  #Green wire CLK,Octopus--->PB6
delay: 20000  # this value should be not less than 20000 for STM32F407 and STM32F446
z_offset:0 # this `z_offset` must be set as 0. 
x_offset: -34
y_offset: 0
sample_retract_dist:0 # this `sample_retract_dist` must be set as 0. 
```
 If the communication of software i2c is not stable you can increase this `delay` value.

**Note**  the value of z_hop and horizontal_move_z should be smaller than klipper default 5mm, because the BDsensor no need to do z axis up/down and also the sensing range is under 4mm. 
here we set `z_hop:1.0` and `horizontal_move_z:0.8` as shown bellow.

```
[safe_z_home]
home_xy_position: 100, 100
z_hop: 1.0  
z_hop_speed: 5.0

[bed_mesh]
speed: 80
mesh_min: 40, 20
mesh_max: 180, 200
probe_count: 3, 3
horizontal_move_z:0.8

```


**3. Let the BDsensor works as an endstop while homing Z axis**.

Replace the endstop pin number to `probe:z_virtual_endstop` in `[stepper_z]`,and disable the `position_endstop` as follows 

```
[stepper_z]
step_pin: PB5
dir_pin: PB4
enable_pin: !PB8
microsteps: 16
rotation_distance: 8
endstop_pin: probe:z_virtual_endstop
#position_endstop: 0.5
```

**4. If there is [display] in your printer.cfg**, you can add in `BD_display:` that will let the distance value shown on the screen.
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

**5. After installing, please test it by sending the following gcode command**
```
M102   S-1     //Read sensor information,
M102   S-2     //Read one distance value, only supported in klipper now
M102   S-5     //Read raw Calibrate data
```
 **Check the connection** by `M102 S-1`. Here is an example of return messsage.
```
Send: M102 S-1
Recv: V1.0 pandapi3d.com
```

**6. Calibration:**

 * Move the Nozzle down until it just close to the bed plate (The BDsensor will use this position as the 0 point)，about one A4 paper height(0.1mm)

 * You should repower the printer, then sending `M102 S-6`, the printer will move the Z axis slowly up 0.1mm every time until it reach to 3.9 mm. 
Don't run M102 S-6 before you install the sensor and ready to calibrate, for after sending this gcode command the sensor will erase all the calibrate data in memory.
 * After that you can check whether the BDsensor has been calibrated successful by `M102 S-5` that return the raw calibration data store in BDsensor.

```
M102   S-6     //Start Calibrate,before that make sure the nozzle is just touched the bed, and then restart the printer. 
```

For understanding, please see the following example of the raw calibrate data that returned by M102 S-5,
![](https://raw.githubusercontent.com/markniu/Bed_Distance_sensor/main/doc/images/data.jpg) 

###  Check the Z endstop by `M119`

Please do not Homing Z until you have checked this step or else the nozzle maybe cashes the printer bed.

This is the return message after sending M119 command(Reporting endstop status).
```
Send: M119
Recv: x:open y:open z:open
```
 * make sure the z motors off/unlock 

 * move the z axis down with hand until the nozzle close the bed

 * send `M102 S-2`, the return value should be 0.00mm and then send M119 again, you can see the z endstop is triggered now.
 
```
Send: M119
Recv: x:open y:open z:TRIGGERED
```
 * If all above steps are right, then you can homing z axis now.

**Note**: 

* If the first raw calibration data returned by the M102 S-5 is greater than 600, that means the sensor is mounted too high and needs to be remounted closer to the bed. also make sure that the second data is greater than the first data value by more than 10
    + `FAQ: if calibration data begins with 1 and second value is 9 and third 24 what that means?`
    - `that means the resolution between 0-0.1mm is only 9,and the 0.1-0.2mm is 15.so recommend to calibate again let the first resolution 0-0.1mm bigger than 10`

* If you reset the klipper or MCU by software/reset command, the BDsensor should be reset too by hardware sometimes.

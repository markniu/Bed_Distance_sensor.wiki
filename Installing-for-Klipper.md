**1.Install patch into klipper firmware.** 

updadte klipper.
```
cd ~
mv klipper klipper_bak
git clone https://github.com/Klipper3d/klipper
```
After installing klipper you can run the following command to install the patch of BDsensor.

```
git clone https://github.com/markniu/Bed_Distance_sensor.git
python ~/Bed_Distance_sensor/klipper/install_BDsensor_patch.py 
cd ~/klipper/
make menuconfig
make clean
make
```
then flash again the klipper.bin into the control board.

**2. Add the section [BDsensor] into the printer.cfg** 
 
Edit the sda_pin and scl_pin to yours, also do not forgot to delete or comment other probe section like BLtouch because there can be only one probe section. you can connect the BDsensor on the mainboard or toolhead CAN module like BQ EBB or MKS THR

Here is an example of configuration for connecting to mainboard Creality V4.2.7
```
[BDsensor] 
sda_pin: PB0  #white wire SDA
scl_pin: PB1  #Green wire CLK
delay: 20 # 20us per pulse
z_offset:0 # this `z_offset` must be set as 0. 
x_offset: -34
y_offset: 0
sample_retract_dist:0 # this `sample_retract_dist` must be set as 0. 
#no_stop_probe: # enable this for fast probe, the toolhead will not stop at the probe point.
#position_endstop: 1.0 # the Z axis will stop at this position while homing z, the default value is 0
```

Here is an example of configuration for connecting to the MKS THR36 tool header CAN modules
```
[BDsensor] 
scl_pin:MKS_THR:gpio20
sda_pin:MKS_THR:gpio11
delay: 20 # 20us per pulse
z_offset:0 # this `z_offset` must be set as 0. 
x_offset: 34
y_offset: 0
#sample_retract_dist:0 # this `sample_retract_dist` must be set as 0. 
no_stop_probe: # enable this for fast probe, the toolhead will not stop at the probe point.
#position_endstop: 1.0 # the Z axis will stop at this position while homing z, the default value is 0
```

**Note**  The default value of `horizontal_move_z` is 5mm that is out of sensor range,
0.7~1.5mm is recommended, here I set `horizontal_move_z:1` as shown below. 

also don't forget to set the `horizontal_move_z` in the `[quad_gantry_level]` `[z_tilt]` if there they are.
```
[bed_mesh]
speed: 80
mesh_min: 40, 20
mesh_max: 180, 200
probe_count: 3, 3
horizontal_move_z:1

[quad_gantry_level]
....
horizontal_move_z:1

[z_tilt]
....
horizontal_move_z:1
```


**3. Let the BDsensor works as an endstop while homing Z axis**.

Replace the endstop pin number to `probe:z_virtual_endstop` in `[stepper_z]`,and disable the `position_endstop` as follows 

Set the `second_homing_speed` to 1 , the default software task rate is 10ms that is too high while in homing Z axis, so we need to set this value smaller.

```
[stepper_z]
step_pin: PB5
dir_pin: PB4
enable_pin: !PB8
microsteps: 16
rotation_distance: 8
endstop_pin: probe:z_virtual_endstop
#position_endstop: 0.5
homing_speed: 8
second_homing_speed: 0.5
```


**4. After installing, please test it by sending the following gcode command**
```
M102   S-1     //Read sensor information
M102   S-2     //Read one distance value
M102   S-5     //Read raw Calibrate data
```
 **Check the connection** by `M102 S-1`. Here is an example of return messsage.
```
Send: M102 S-1
Recv: V1.0 pandapi3d.com
```

**5. Calibration:**

 * Move the Nozzle down until it just close to the bed plate (The BDsensor will use this position as the zero position)，about one A4 paper height(0.1mm)

 * You should repower the printer, then sending `M102 S-6`, the printer will move the Z axis slowly up 0.1mm every time until it reach to 3.9 mm. 
Don't run M102 S-6 before you install the sensor and ready to calibrate, since that gcode command will erase all the calibrate data in sensor memory.
 * After that you can check whether the BDsensor has been calibrated successful by `M102 S-5` that will return the raw calibration data which stored in the BDsensor.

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

